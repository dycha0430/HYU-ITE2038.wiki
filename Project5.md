# Concurrency Control  
* 본 Project 5에서는 'Isolation'과 'Consistency'를 만족시킬 수 있는 transaction을 구현하였다. 이를 위해 Project 4에서 구현한 Lock Manager를 이용하여 Conflict-serializable한 스케줄을 보장해주는 Strict 2-Phase Locking 기능을 제공한다.  

## 1. APIs for database operations
* 본 프로젝트에서는 `db_find`와 `db_update`에 대해 transaction 기능을 제공한다. 
* 따라서 두 함수는 추가적으로 함수를 호출한 transaction id를 인자로 받는다.  
* Return value
    * 성공적으로 동작을 마친 경우 👉 return 0 (성공)
    * deadlock이 detect 되거나 레코드가 존재하지 않는 경우, 존재하지 않는 trx_id를 넘겨줬을 경우 👉 return non-zero (실패)
* operation이 실패한 경우, 내부에서 리턴 이전에 해당 transaction의 결과를 rollback하고 모든 lock을 release한다. 
* transaction 내 operation이 실패하여 transaction이 aborted된 경우, 이후에 그 transaction이 호출하는 모든 operation들은 동작을 하지않고 바로 에러코드(non-zero 값)를 리턴한다. 

## 2. Transaction Table
```c
typedef struct trx_t {
    int trx_id;
    struct lock_t* next;
    bool detect;
    bool aborted;
    UT_hash_handle hh;
} trx_t;

trx_t *trx_table;
```
* hash table을 이용해 transaction table을 만들어 현재 진행중인 트랜잭션들을 관리한다. (Lock table과 마찬가지로 uthash를 사용하여 hash table로 구현하였다.)
* 해당하는 trx가 걸어놓은 lock들을 linked list로 연결하여 관리한다.  
* `detect`는 deadlock detection에서 이미 탐지한 트랜잭션을 또 다시 탐지하지 않기 위해 사용한다.  
* `aborted`는 해당 trx가 abort되었음을 표시하기 위한 것이다. (앞선 operation이 실패하여 트랜잭션이 abort 될 수 있음)  

## 3. Lock Mode
* 여러 개의 transaction이 동일한 레코드에 접근하는 경우, 해당 레코드에 lock을 걸고 접근이 이루어져야한다. 이때 항상 한 레코드에 하나의 trx만이 접근하도록 하지 않고, lock mode를 Shared(S)와 Exclusive(X) mode로 나누어 더 많은 trx가 레코드에 접근할 수 있도록 한다. 즉, 여러 트랜잭션이 동일 레코드에 접근하는데, 적어도 하나가 X 모드로 접근하는 경우에만 conflict 상황으로 보고 뒤에 접근한 트랜잭션을 waiting하도록 한다.  

* 이를 구현하기 위해 Project 4의 `struct lock_t`에 몇가지 변수를 추가했다.
``` c
#define SHARED 0
#define EXCLUSIVE 1
#define WAITING 0
#define ACQUIRED 1

int lock_mode; // SHARED or EXCLUSIVE
int trx_id; // Transaction id that owns this lock
int status; // ACQUIRED or WAITING
```
### lock_acquire
* 레코드의 lock을 얻기 위한 `lock_acquire` 함수의 흐름은 다음과 같다.
1. 해당 레코드에 대한 lock list 를 모두 순회한다.  
* 이때, 자신의 `trx_id`와 같은 id를 갖고 있는 lock이 있는 경우. 얻고자하는 lock과 이미 갖고있는 lock의 모드에 따라 케이스가 나뉜다.
    * 얻고자하는 lock이 S 모드이거나, 순회하면서 찾은 lock이 X 모드인 경우 👉 현재 얻고자 하는 lock은 따로 리스트에 추가할 필요 없이 순회하면서 찾은 lock으로 통합해서 사용할 수 있다. 따라서 곧바로 찾은 lock을 리턴해준다.  
    * 얻고자하는 lock이 X모드인데, 순회하면서 찾은 lock이 S모드인 경우 👉 '같은 `trx_id`이면서 얻고자하는 lock은 X모드, 이미 존재하는 lock은 S모드인 lock'이 존재한다는 시그널(`sx_signal`)과, '얻고자하는 lock과 같은 `trx_id`가 아닌 lock'이 존재한다는 시그널(`other`)을 생성해 list를 순회하면서 체크해놓는다.  
        * `sx_signal`은 체크가 되어있고 `other` 시그널은 체크가 되어있지 않은 상태라면 이미 존재하던 S모드 lock을 X모드로 바꾸어 리턴한다.   
        * `sx_signal`에 체크가 되어있는데, `other` 시그널도 체크가 되어있는 경우는 데드락 상황이 되는데, 이는 따로 처리해주지 않아도 waiting 상태가 되어 진행되다 이후 deadlock detect에서 탐지될 수 있다. 

2. 위 경우가 아니라면, 아래 로직을 거쳐 lock 이 `ACQUIRED` 될지, `WAITING`할지 결정한다.  
    1) 만약 리스트의 마지막에 걸려있는 lock의 `status`가 `WAITING` 상태라면 이번에 얻을 lock도 waiting 해야한다.  
    2) 마지막에 걸려있는 lock이 `ACQUIRED`상태라면, 얻고자하는 lock의 모드에 따라 분기한다.  
        - S 모드인 경우, lock list를 순회하다가 `lock_mode`가 X 모드이면서 자신과  다른 `trx_id`를 가진 lock이 존재한다면 waiting해야한다. 그런 lock을 하나도 발견하지 못했다면 lock을 acquire할 수 있다.  
        - X 모드인 경우, lock list를 순회하다가 자신과 다른 `trx_id`를 가진 lock이 존재한다면 waiting해야한다. 이 경우도 마찬가지로 그런 lock이 하나도 없다면 lock을 acquire할 수 있다.  

3. 새로 생성된 lock의 `status`가 결정되었다면, 결정된 `status`에 따라 다음을 진행한다.  
    1) `status`가 `ACQUIRED`라면 바로 생성된 lock을 리턴해준다. 
    2) `status`가 `WAITING`이라면 deadlock을 detect 하고 detect되지 않았다면 해당 트랜잭션을 wait 시킨다.  
        * 만약 deadlock 이 detect 되었다면, NULL을 리턴한다.  

### lock_release
* `lock_release` 함수의 흐름은 다음과 같다.  
1. 해당 lock을 lock list에서 제거한다.  
2. 만약 1에서 제거한 lock이 `ACQUIRED`상태였던 유일한 lock이었다면, `WAITING`중인 다른 lock들을 깨워줘야한다.  
    1) 바로 다음에 기다리고 있는 lock의 `mode가 X모드인 경우
        * 해당 lock만 깨워준다.  
    2) 바로 다음에 기다리고 있는 lock의 mode가 S모드인 경우  
        * lock list를 순회하며 이후 lock들을 깨울지 말지 결정한다. 
            * 해당 lock과 `trx_id`가 같으면서 S모드인 lock은 무조건 깨운다.   
            * 해당 lock과 `trx_id`가 같으면서 X모드인 lock은 그 앞에 `trx_id`가 다른 lock을 깨운적이 있다면 깨우는 것을 종료한다.  
            * 해당 lock과 `trx_id`가 다르면서 S모드인 lock은 그 앞에 `trx_id`가 같으면서 X모드인 lock을 깨운적이 있다면 깨우는 것을 종료한다.  
            * 해당 lock과 `trx_id`가 다르면서 X모드인 락을 발견하면 무조건 깨우는 것을 종료한다.  

## 4. Deadlock Detection
  서로 다른 트랜잭션이 서로가 가진 lock을 기다릴 때, 누구도 작업을 하지 못하고 무한정 기다리게 되는 상황을 deadlock이라고 한다. 이를 해결하기 위해, 트랜잭션이 lock을 획득할 때, 데드락이 감지되었다면 해당 트랜잭션을 abort시키도록 한다.  
Deadlock을 detect하기 위해 `deadlock_detect`라는 함수를 만들어 재귀적으로 호출하는 방식을 구현하였다.  
``` c
bool deadlock_detect(lock_t* waiting_lock, int detect_trx_id)
```
* 본 함수는 인자로 들어오는 `waiting_lock`의 앞에 걸려있는 lock 중 `detect_trx_id`를 가진 lock이 있다면, 데드락이 발생한 것으로 True를 리턴한다.  
* 그리고 lock list을 `waiting lock` 까지 순회하고, 순회하는 lock에 대해 해당 lock을 갖고 있는 트랜잭션의 transaction table을 또 순회하며 해당 함수를 재귀적으로 호출한다. 
    * 여기서 하나라도 True가 리턴되면 해당 함수도 즉시 True를 리턴함으로써 데드락이 발생했음을 나타낼 수 있다. 
* 그런데 여기서 한 트랜잭션이 여러 lock을 걸 수 있기 때문에, 동일한 트랜잭션이 여러번 detect되는 상황이 발생할 수 있다. 따라서 트랜잭션 구조체의 `detect`변수를 통해 한번 돌아본 트랜잭션은 `detect`를 1로 하여 여러번 돌게되는 일이 없도록 한다. 

## 5. Abort and Rollback
* `lock_acquire` 과정에서 deadlock이 detect되거나, 찾는 레코드가 존재하지 않을 경우, 해당 트랜잭션은 abort된다.  
* operation이 fail된 경우엔, `db_update`, `db_find` 내부에서 lock release와 rollback을 모두 처리하고 에러코드를 리턴한다.  
* Trx abort 시에는 다음과 같은 작업을 처리한다.  
1. abort 이전에 update 하여 값이 바뀐 레코드들을 rollback한다.  
    * 이를 위해 `lock_t` 구조체의 `char* old_val` 변수를 이용한다.  
    * X모드로 lock을 얻을 때, `lock_acquire`함수에서 리턴받은 lock 객체의 `old_val`이 NULL 이라면 레코드의 값을 업데이트하기 전에 이전 값을 이 변수에 저장해둔다.  
    * 그리고 abort가 나면 트랜잭션 테이블에 연결되어있는 lock들 중 EXCLUSIVE 모드인 lock에 대해 해당 lock에 저장되어있는 `old_val`을 가지고 이 값으로 다시 update를 해준다.  
2. 해당 트랜잭션에 걸린 모든 lock들을 release하고, 트랜잭션 테이블에서 해당 트랜잭션을 제거한다.  