# Project6
> 본 Project6 에서는 Concurrency control이 만족시켜야 하는 특성인 ACID 중 Atomicity와 Durability를 지원하기 위한 Transaction Logging & Three-Pass Recovery를 구현하였다. 
- Analysis pass - Redo pass - Undo pass
- Consider redo/undo for fast recovery
- Compensate Log Record in abort/undo pass
- 'Undo Next Sequence' to make progress despite repeated failures

- No force & Steal policy
- Write Ahead Logging
- Recovery when initializing whole DBMS

## Abort and Rollback
* 트랜잭션이 데드락 등의 이유로 abort가 되면, 해당 트랜잭션이 변경한 모든 레코드들을 이전 상태로 rollback 하여야한다. Project5에서는 트랜잭션이 건 lock에 레코드가 변경이 되기 전의 맨 처음 값을 저장해두고 rollback이 일어난 경우 해당 lock에 저장된 값을 통해 rollback을 하였다. 그런데 이런 방식은 트랜잭션이 동일한 레코드를 여러번 변경하더라도 한번에 rollback 시킨다.  
* 해당 프로젝트에서는 rollback을 시킬 때마다 로그 레코드를 발급하여야 하기 때문에, 해당 과정을 다음과 같이 변경하였다.  
트랜잭션은 업데이트가 일어날때마다, 해당 트랜잭션 구조체 내에 해당 업데이트에 대한 정보를 리스트로 연결하여 저장해놓는다.  
Rollback이 일어나면 해당 업데이트리스트를 가장 최근 업데이트순서로 돌면서 이전 값으로 되돌린다. 

## Log Manager
* `struct LogRecord_t` : 로그레코드를 저장할 수 있는 구조체는 Compensate 로그레코드 포맷과 동일하게 구성된다. (LSN은 start offset 으로 설정하였습니다.)
* `LSN_t currentLSN` : 다음에 발급할 로그레코드의 LSN
* `LSN_t flushedLSN` : 로그파일에 write 할 다음 LSN
``` c
#define LOG_BUF_SIZE 200000
``` 
*로그 버퍼에 들어갈 수 있는 로그레코드의 개수는 200000 으로 설정하였다.  

> 처음 데이터베이스가 실행되면 주어진 로그파일을 통해 이전 실행에 발생했을지도 모를 Crash를 Recovery하는 작업이 수행된다. 해당 작업은 Analysis - Redo - Undo의 3단계로 이루어진다
## Analysis Pass 
* Analysis Pass 에서는 전체 로그파일의 로그레코드를 순회하며 Winner (Commit 혹은 Rollback이 모두 진행되어 끝난 트랜잭션)와 Loser (Commit도, Rollback도 되지 않고 수행 중간에 중단된 트랜잭션)을 구별한다.  
* 로그레코드를 돌며 ROLLBACK 이나 COMMIT 타입의 레코드를 찾으면, 해당 레코드를 발급한 트랜잭션을 체크해둔다. 
* 모든 레코드를 본 후, Undo pass를 위해 체크되지 않은 트랜잭션의 trx_id를 `loser`배열에 저장하여 이를 리턴한다. Recovery를 위해 Redo history 방식을 사용하기 때문에, winner에 대한 정보는 저장할 필요가 없다.  

## Page LSN
* 로그레코드를 Redo/Undo를 하려고 하는데, 만약 변경하려는 페이지를 마지막으로 변경한 로그레코드가 지금 수행하려는 Log보다 더 최신(Redo의 경우), 혹은 더 이전(Undo의 경우)이라면 해당 Log를 수행하는 것은 불필요하다.  
따라서 이런 경우를 Consider Redo/Undo로 취급하여 생략함을 통해 Recovery를 더 빠르게 하기 위해 index의 page에 해당 페이지를 변경한 가장 최신 로그의 LSN을 의미하는 `pageLSN`을 추가하여 이를 구현하였다.  

## Redo pass
* Redo pass에서는 모든 로그레코드에 대해 Redo를 수행한다. 
* 순회하는 로그레코드가 `BEGIN`, `COMMIT`, `ROLLBACK` 타입이라면 로그메세지만 출력하고 다음 레코드로 넘어간다.  
* 순회하는 로그레코드가 `UPDATE`나 `COMPENSATE` 타입이라면 해당 로그에 대한 Redo를 수행해야한다.  
1. 이때 Redo하려는 page의 `pageLSN`이 해당 log record의 LSN보다 크거나 같다면 consider redo 메세지를 출력하고 해당 redo는 생략한다.  
2. 그렇지 않다면 해당 로그에 기록되어있는 offset을 통해 읽어온 페이지의 내용을 수정한 후 다시 버퍼에 write해줌으로써 redo를 수행한다. 이때, 해당 페이지의 `pageLSN`은 현재 로그의 LSN으로 갱신해준다. 

## Undo pass
* Undo pass에서는 Loser trx이 발급한 로그에 대해서만 undo를 수행하여야 한다.  
* Undo 과정은 역순으로 진행되어야 하기 때문에, 우선 전체 로그를 순회하여 loser transaction들이 발급한 마지막 로그레코드를 찾는다. 이를 통해 각 loser 트랜잭션마다 이번에 undo해야 할 로그레코드를 담고있는 `need_to_undo` 배열을 얻을 수 있다. 이렇게 얻은 정보를 이용해 아래 과정을 반복하며 undo를 수행한다.   


* `need_to_undo`에 들어있는 로그레코드 중 가장 큰 LSN을 갖는 로그레코드가 이번에 undo해야할 대상이다.  
그런데 만약 찾은 최대 LSN 값이 -1이라면 모든 undo를 마친 것으로, 이 상황에 도달하면 undo과정을 끝내게 된다.  
그렇지 않다면 다음 과정을 거친다.  
1. 이번에 undo할 로그레코드가 `COMPENSATE` 타입인 경우, 값을 되돌리는 등의 일은 수행하지 않는다. 대신 `need_to_undo` 배열에서 해당 트랜잭션이 다음에 undo해야할 로그레코드를 지금 undo중인 로그레코드의 next_undo_LSN으로 설정하도록 한다. 
2. 이번에 undo할 로그레코드가 `UPDATE` 타입인 경우, 해당 로그가 업데이트했던 내역을 되돌려주는 일이 수행되어야한다. 그리고 `need_to_undo` 배열에서 해당 트랜잭션이 다음에 undo해야하는 로그레코드는 해당 트랜잭션이 현재 로그레코드 이전에 발급한 로그레코드여야하므로, prevLSN을 통해 배열을 갱신해준다.  
2-1. 만약 변경할 페이지의 `pageLSN`이 지금 undo중인 로그레코드의 LSN보다 이전이라면 undo를 수행할 필요없이 바로 다음 undo로 넘어간다.  
2-2. 그렇지 않다면 로그에 기록되어있는 offset을 통해 페이지의 내용을 undo해주고 해당 undo에 대한 CLR을 발급한다. 그리고 변경한 page의 pageLSN을 현재 발급한 CLR의 LSN으로 갱신한다. 
이때, 현재 발급한 CLR이 해당 트랜잭션의 마지막 undo로 발생한 CLR이라면 모든 undo작업이 끝난 것이므로, ROLLBACK 로그를 발급해, 다음 recovery부터는 해당 트랜잭션이 winner로 취급될 수 있도록 한다.  

## Simple test result
단일 스레드로 key {0~10}에 "commit1 %d" 로 업데이트를 진행하고 commit,  
key {0~20}에 "abort %d"로 업데이트를 진행하고 abort,  
key {5~20}에 "commit2 %d"로 업데이트를 진행하고 commit,  
key {0~20}에 "crash %d"로 업데이트를 진행하고 crash   
를 진행한 뒤, db를 재시작하고 리커버리 후 key {0~20}에 대한 value를 출력한 결과이다.  
커밋된 결과만 남아있다.  