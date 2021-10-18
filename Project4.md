# Lock Table  
Project4 에서는 Multiple threads의 lock object 들을 관리하는 모듈인 lock table을 구현한다.  
Hash table을 위해 외부에서 uthash.h 라는 헤더파일을 가져와 사용하였다.
[uthash](https://github.com/troydhanson/uthash) 

## 1. Structures
1. `lock_t`
``` c
typedef struct lock_t {
	struct lock_t* prev;
	struct lock_t* next;
	hash_entry_t* hash_entry;
	pthread_cond_t cond;
} lock_t;
```
* `prev`, `next` : Lock object들을 doubly linked list로 연결  
* `hash_entry` : 해당 lock object가 연결되어있는 hash table entry를 가리킴  
* `cond` : 해당 lock object를 대기시키거나, 다른 thread가 해당 object를 깨우기 위해 사용  

2. `hash_key_t`
``` c
typedef struct hash_key_t {
	int table_id;
	int64_t key;
} hash_key_t;
```
* Hash table에서 key값으로 사용하기 위한 구조체  

3. `hash_entry_t`
``` c
typedef struct hash_entry_t {
	hash_key_t hash_key;
	lock_t* head;
	lock_t* tail;
	UT_hash_handle hh;
} hash_entry_t;
```
* Hash table 에 들어가는 entry 를 위한 구조체  
* `head`, `tail` : 해당 `hash_key`에 해당하는 lock object들을 doubly linked list로 연결  
* `hh` : uthash 를 사용하기 위해 있어야함

## 2. Lock Table APIs

다음은 모든 thread가 공유하는 전역변수들이다.
``` c
pthread_mutex_t lock_table_latch;
```
* Lock table에 한번에 하나의 thread만이 접근할 수 있도록 acquire과 release 함수 내부에 lock을 건다.  
``` c
hash_entry_t *hash_map;
```
* 전체 Hash table 을 위한 변수이다.
* uthash를 사용하기 위해 NULL로 초기화되어 있어야한다.

### `int init_lock_table()`
* `lock_table_latch`와 `hash_map`을 초기화한다.

### `lock_t* lock_acquire(int table_id, int64_t key)`
먼저 Hash table에서 넘겨받은 table_id와 key의 조합 key를 갖는 entry를 찾는다.  
그 후 경우에 따라 두가지로 분기한다.  
1. 1에서 찾은 entry가 존재하지 않는 경우  
해당 table_id와 key를 갖는 hash table entry와, 새로운 lock object를 만들고 `hash_entry_t`의 `head`와 `tail`로 lock object를 연결한다.  
그리고 Hash table에 생성된 hash table entry를 Add 한다.  
2. 1에서 찾은 entry가 존재하는 경우
새로운 lock object를 만들고, 해당 object를 doubly linked list의 tail 바로 앞에 연결한다.  
그리고 해당 lock object의 conditional variable 을 이용해 `pthread_cond_wait`으로 해당 thread를 대기시킨다.  

### `int lock_release(lock_t* lock_obj)`
해당 함수는 두 경우로 나뉜다.  
1. Lock list에서 relase하고자 하는 `lock_obj` 뒤에 대기하는 lock object가 없는 경우  
해당 lock object가 속해있는 hash table entry를 hash table에서 삭제한다.  
lock object의 연결만 끊지않고 hash table에서 아예 삭제해버리는 것은, `lock_acquire`에서 해당 table_id와 key에 대해 lock을 걸고 실행중인 thread가 없는 경우를 entry가 존재하지 않는 것을 통해 구분하기 위함이다.  
2. 대기하는 lock object가 있는 경우  
해당 lock object를 list에서 제거하고, list에서 대기하고있는 다음 lock object의 conditional variable을 통해 `pthread_cond_signal`로 깨워준다. 