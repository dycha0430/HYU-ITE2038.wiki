# Buffer Management Layer  
 본 Project3에서는 이전 Project2에서 구현하였던 Disk space manger와 Index Manager 사이에 들어가는 Buffer management layer를 구현하였다.  
Buffer manager는 접근된 페이지들을 메모리에 담아두어 cache 역할을 하면서 Disk I/O를 줄인다. 이를 통해 상위 레이어에게  in-memory 에서 동작하는 것 같은 착각을 주면서 Disk와 Memory의 속도차를 메워준다.  

## 1. 추가된 API
### 1. `int init_db (int buf_num)`
buf_num만큼의 버퍼 풀을 초기화한다. 
### 2. `int open_table(char *pathname)`
pathname에 있는 data file을 open한다. 존재하지 않는다면 새로 생성한다.  
최대 10개까지 open할 수 있으며, unique 한 table id를 리턴한다.  
### 3. `int close_table(int table_id)`
해당 table_id에 속하는 페이지들을 모두 disk에 쓰고 테이블을 close한다.  
### 4. `int shutdown_db(void)`
버퍼에 있는 모든 페이지를 flush하고 버퍼를 모두 할당해제하고 모든 열려있는 테이블을 닫는다.  
### 5. `insert`, `delete`, `find`
인자로 table_id를 추가적으로 넘겨받아, 해당 테이블을 이용한다.  

## 2. Buffer block structure
``` c
typedef struct buf_block_t {
    page_t *frame;
    int table_id;
    pagenum_t page_num;
    char is_dirty;
    char is_pinned;
    struct buf_block_t* next;
    struct buf_block_t* prev;
    uint32_t pool_num;
} buf_block_t;
```
``` c
buf_block_t * buf_pool;
```
* Buffer에서 각 frame을 담는 구조체이다.  
* 처음에 `next`와 `prev`는 NULL로 초기화되고, page가 buffer에 올라가면 doubly linked list로 연결된다.  
* `init_buf`시에 `buf_pool`을 할당하는데, 0번째 인덱스는 리스트의 header로, 마지막 인덱스는 리스트의 tail로 설정된다.  

## 3. Table structure
``` c
typedef struct table_t {
    char* pathname;
    int table_fd;
} table_t;

```
``` c
table_t table_info[MAX_TABLE_NUM];
```
* 입력으로 받은 `pathname`과 해당 data file을 open했을 때 리턴되는 file descriptor를 `table_t`구조체에 저장해놓는다. 
* 해당 구조체를 최대 열수있는 테이블 개수만큼 배열로 만들어놓고 사용한다.  
* 이때, table_info의 index + 1 값이 해당 테이블의 unique table id가 된다.
* table id로 data file에 접근하는 방법   
`file.c`에서 data file에 접근하기 위해 사용하는 `fd`를 extern으로 설정하고, `buf_mgr.c`에서도 사용할 수 있도록 한다. 그리고 `buf_mgr.c`에서 table_id를 인자로 받는 함수들은 그 `fd`를 `table_info`배열의 `table_id`-1 의 인덱스의 `table_fd`로 설정한 뒤 `file.c`의 함수들을 사용하도록 한다. 

## 4. buf_mgr.c
### 1. `int init_buf(int buf_num)`
* `buf_bool`을 초기화한다. `buf_num`+2 만큼의 사이즈로 할당하여, 첫번째와 마지막 요소를 header와 tail로 사용한다.

### 2. `int buf_open_file(char* pathname)`
* 지금까지 열린 테이블의 개수만큼 `table_info` 배열을 돌며 이미 열린적 있던 테이블이라면 동일한 table_id를 리턴한다.  
* 지금까지 열린 테이블의 개수가 `MAX_TABLE_NUM`(10)이 되었다면 open을 하지 않는다.  
* 최대 테이블 개수를 넘지않았고, 이전에 열리지도 않은 테이블이라면 새로 file을 열고 `table_info`에 정보를 추가한다. 

### 3. `pagenum_t buf_alloc_page(int table_id)`
* `file_alloc_page()`를 통해 disk file에 먼저 page를 할당한다. 그리고 alloc된 페이지를 버퍼에 읽어온다.  
* `file_alloc_page()` 내에서 헤더페이지의 `num_pages`를 바꾸어 디스크에 저장한다. 이때, 버퍼에 헤더페이지가 올라와있을 수 있으므로 disk에서 헤더페이지를 읽어와 버퍼에 수정된 정보를 올려준다.  

### 4. `void buf_free_page(int table_id, pagenum_t pagenum)`
* 해당 페이지를 free page list에 연결한다. `file_free_page` 내에서 헤더페이지의 free page#을 바꾸어 디스크에 저장하므로, 위와 같이 버퍼에 수정된 정보를 올려준다.

### 5. `void buf_read_page(int table_id, pagenum_t pagenum, page_t* dest)`
* 버퍼에서 페이지를 읽어가는 경우 항상 해당 block에 pin값이 1로 올라, pin값을 내릴때까지 해당 페이지는 buffer에서 사라지지 않는다.  
* 또한 페이지를 읽어갈때마다 해당 block을 할당된 buffer block을 관리하는 doubly linked list의 header 바로 뒤로 연결하여, LRU를 구현하였다.  
따라서 header쪽에 있는 페이지일수록 최근에 접근된 페이지이다.  

**버퍼에서 페이지를 읽어오는 본 함수는 세가지 경우로 나뉜다.**  

**1. 버퍼에 찾는 페이지가 존재하는 경우**  
실제 페이지가 담겨있는 buffer list를 돌면서 해당 table_id와 page number에 맞는 페이지가 있으면 버퍼에서 바로 리턴한다.  

**2. 버퍼에 찾는 페이지가 존재하지 않는 경우**   
**2-1. buffer pool에 빈 frame이 존재하는 경우**  
Disk space manager를 통해 해당 페이지를 읽어와 빈 frame에 넣고, doubly linked list에 연결한다.  
**2-2. buffer pool에 빈 frame이 존재하지 않아서 frame replacement가 필요한 경우**  
LRU policy에 따라 가장 최근에 사용된적이 없는 frame을 eviction해야 하므로, doubly linked list의 tail쪽에서 부터 따라가며 pin값이 1이 아닌 (현재 index에서 읽어가서 사용중이 아닌) frame을 찾으면 해당 block을 eviction하고 새로운 페이지를 넣는다. 이때 해당 block에 dirty표시가 되어있다면 disk에 페이지를 write해준다.

### 6. `void buf_write_page(int table_id, pagenum_t pagenum, const page_t* src)`
* 할당된 block들을 관리하는 doubly linked list를 돌면서 해당 페이지를 찾는다.  
* 이때, 인자로 받은 src가 NULL이면 페이지에 변경이 없었다는 것이므로 pin만 내려준다.  
* src가 NULL이 아니라면 페이지에 변경이 있었다는 뜻이므로, 해당 버퍼 block에 src의 데이터를 복사해넣고, dirty값을 1로 올려준다.  

### 7. `int buf_close_table(int table_id)`
* doubly linked list를 돌면서 해당 table_id에 속하는 페이지들을 flush하고, 해당 block을 초기화한다. 그리고 해당 file을 close한 뒤 `table_info`에서 table_fd를 -1로 초기화한다.  

### 8. `int buf_shutdown_db()`
* doubly linked list를 돌면서 모든 페이지를 flush하고 초기화한다.  
* 모든 file을 close하고 `table_info`는 초기화하고 `buf_pool`을 할당해제한다.  
* 이때, `buf_write_page`와 `buf_shutdown_db` 모두 pin이 꽂혀있는 block을 발견하면 exit으로 프로그램을 종료해버리도록 하였다.  

## 5. bpt.c
 Project2에서는 함수 간 page#를 넘겨서 해당 함수에서 넘겨받은 page number로 disk에서 페이지를 읽어오도록 하였다. 이번 Project3에서는 호출되는 함수에서 똑같은 페이지를 사용한다면, 페이지 자체를 넘겨서 쓰고, 다 쓴 후 버퍼에 write해주도록 하였다.  
