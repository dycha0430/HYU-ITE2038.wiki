# Implementation of On-Disk B+ Tree
본 project2 에서는 주어진 in-memory B+ Tree를 on-disk B+ Tree로 변경하고, Disk I/O를 줄이기 위한 Delayed Merge를 추가하여 구현하였다.

## 1. Supporting commands
### 1. `open <pathname>`
*  Open existing data file using ‘pathname’ or create one if not existed
*  All other 3 commands below should be handled after open data file.
### 2. `insert <key> <value>`
*  Insert input ‘key/value’ (record) to data file at the right place.
*  Same key should not be inserted (no duplicate).
### 3. `find <key>`
*  Find the record containing input ‘key’ and return matching ‘value’.
### 4. `delete <key>`
*  Find the matching record and delete it if found.  

## 2. Required files  
`db_api.c`, `bpt.c`, `file.c` 세개의 파일과 각각의 헤더파일들로 구성되어 있다.  
`db_api.c`가 가장 상위 layer이고, 이는 `bpt.c`의 함수들을 이용한다. 그 다음 layer는 `bpt.c`가 되고 `file.c`의 기능을 이용한다. `file.c`는 가장 하위 Layer가 되어 disk에 접근하게 된다. 각 layer는 다른 layer의 동작에 영향을 끼치지 않는다.  

### 1. `db_api.c`, `db_api.h`  
*  사용자가 사용할 수 있는 API를 제공  
``` c
int open_table (char *pathname);
```
``` c
int db_insert (int64_t key, char * value);
```
``` c
int db_find (int64_t key, char * ret_val);
```
``` c
int db_delete (int64_t key);
```

### 2. `bpt.c`, `bpt.h`
*  DBMS 의 layered architecture에서 Index Manager를 담당한다.
*  B+ tree의 구조를 관리하고, 페이지 내에서 실제 레코드들의 탐색, 변경 등을 수행한다.
*  B+ tree 자료구조를 사용하여 레코드의 탐색을 빠르게 하기 위한 목적이다.
*  data file에 직접 접근하지 않고, file.c를 이용하여 page number를 통해 페이지를 메모리로 읽어와 사용한다.

### 3. `file.c`, `file.h`
*  DBMS 의 layered architecture에서 File Manager 및 Disk space Manager 의 역할을 담당한다.
*  Disk 에 접근하기 위해서 File System을 사용한다.
*  Open system call을 사용하여 실제 data file에 접근하여 data file의 내용을 바꾼다. 
*  상위 레이어에 제공하는 API
``` c
pagenum_t file_alloc_page ()
```
``` c
void file_free_page (pagenum_t pagenum)
```
``` c
void file_read_page (pagenum_t pagenum, page_t* dest)
```
``` c
void file_write_page (pagenum_t pagenum, const page_t* src)
```
``` c
bool open_file (char* pathname)
```

## 3. Disk Space Management
Data file에 직접 접근하여 Disk I/O를 수행하는 layer이며, `file.c` 를 통해 구현하였다.  
Disk에서 memory로 page를 가져올 때, `struct page_t` 타입에 page를 담는다.  
이때, 이 layer에서는 page의 종류에 관계없이 동작을 수행하므로, 본 구조체는 page size(4096 byte)의 크기를 갖는 char형 배열만을 가지고 있도록 하였다.  
``` c
// in-memory page structure
typedef struct page_t {
  char data[PAGE_SIZE];
} page_t;
```

여기서는 다섯개의 기능을 제공한다.  
1. `file_alloc_page` : data file에 page를 할당한다.  
이때, free page가 존재하면 존재하는 free page를 할당하고, 존재하지 않는다면 data file의 크기를 한 페이지 사이즈만큼 늘려 생성된 새로운 page를 할당한다.  
2. `file_free_page` : data file에서 주어진 page number에 해당하는 page를 free page list에 추가한다.  
3. `file_read_page` : 주어진 page number에 해당하는 page를 data file에서 읽어온다.  
4. `file_write_page` : source page를 data file에서 주어진 page number 부분에 쓴다.  
5. `open_file` : 주어진 path에 있는 data file을 open한다. 이때, 찾는 data file이 존재하지 않는다면 새로운 파일을 생성한다.  
새로운 파일을 생성할 때, 생성된 파일의 header page도 초기화해준다.   

## 4. Index Management
B+ tree의 구조를 관리하는 layer이며, `bpt.c`에 구현하였다.  
Insert, Delete, Find, Open(file)의 기능이 구현되어 있으며, 위의 Disk Space Manager를 통해 각 기능의 실행이 disk에 즉각적으로 반영된다.  
추가적으로 각 함수들이 잘 동작하는지 확인하기 위하여 tree를 print하는 함수도 구현되어있다.  

주어진 `bpt.c`를 on-disk B+ Tree로 바꾸기위해 변화시킨 것은 다음과 같다.    

1. Leaf page와 Internal page의 order이 각각 32와 249로 정해져있기 때문에 헤더파일에서 두개의 order를 따로 정의하였다.
``` c
#define LEAF_ORDER 32
#define INTERNAL_ORDER 249
```

2. 본 layer에서는 각 page의 구별이 필요하므로, 각 page의 구조체를 만들었다. 
- 이때, file.c에서는 각 page의 종류를 구별하지 않는다. 따라서 file.c의 함수들을 이용해 각 page들을 통째로 읽고 쓰고 하기 위해서 page layout에 따라 값이 들어가지 않고 비어있는 공간부분에 padding을 주어 각 구조체의 크기가 Page size인 4096 byte 에 맞춰지게 하였다. 
- 이렇게 하면 각 page 구조체가 byte단위로 명세에 주어진 data file의 page layout과 동일하게 되어, 그대로 `page_t`로 type casting하여 사용할 수 있다.  

- 정의한 구조체는 `struct bpt_page_t`, `header_page_t`, `free_page_t` 세 종류가 있으며, `struct bpt_page_t`는 leaf page와 internal page 두 종류를 커버한다.  
- 또한 leaf page와 internal page의 레코드의 구성이 다르기 때문에 `struct bpt_page_t`의 레코드를 저장하는 멤버로 두 종류의 레코드 중 선택할 수 있는 `union records_t` 를 사용하여, page header 부분을 제외한 3968 byte를 채웠다.  

``` c
typedef struct bpt_page_t {
    pagenum_t parent;
    int is_leaf;
    int num_keys;
    int padding[26];
    pagenum_t special_pagenum;
    union records_t records;
} bpt_page_t;
```
``` c
typedef struct header_page_t {
    pagenum_t free_pagenum;
    pagenum_t root_pagenum;
    uint64_t num_pages;
    int padding[1018];
} header_page_t;
```
``` c
typedef struct free_page_t {
    pagenum_t next_free_pagenum;
    int padding[1022];
} free_page_t;
```

3. 실제 `bpt.c`의 코드에서는 전체적인 B+ tree의 기능은 이미 구현되어 있었기 때문에, 코드의 흐름을 따라가며 새로 만들어진 타입들에 따른 몇가지 변경만 해주면 되었다.  
* 각`node *`을 `pagenum_t`로 변경한 후 함수 내에서 page number를 통해 필요한 page를 읽어오고 변경이 일어난 페이지를 다시 write 해준다.  
* in-memory에서의 node 가 on-disk의 page로 바뀜에 따라 B+ tree에서 사용되는 페이지들은 `node *`이 아닌 `bpt_page_t *` 타입에 저장된다. 따라서 `node *`타입의 변수들이 사용된 곳들을 `bpt_page_t *` 구조체에 맞게 변경시킨다.  
* `order`를 위에 정의한 `INTERNAL_ORDER`와 `LEAF_ORDER`로 변경한다.  
* root page 가 바뀌는 경우 header page에 정보를 업데이트한다.  
* merge로 인해 페이지가 없어지거나, split으로 새 페이지가 필요한 경우, `file_free_page`, `file_alloc_page`를 통해 페이지를 해제하고, 할당받는다.  
* Leaf page의 neighbor page의 page number와, Internal page의 첫번째 key의 왼쪽 하위 page의 page number를 `special_pagenum`으로 따로 관리를 하고 있으므로 이것을 사용하는 부분들을 변경한다.  


## 5. DB API  
- Application Layer에서 command를 위해 사용하는 API이며, `db_api.c`에 구현하였다.  
- `db_insert`, `db_find`, `db_delete` 를 할 때, 이전에 `open_table`이 이루어지지 않아 file descriptor이 -1인 상태라면 기능을 수행하지 않는다.
- `open_table`이 이루어질때 마다 정적 변수 `unique_table_id`를 1씩 증가시켜 돌려준다.  
- 추가적으로 테스트를 위한 `main.c`에서는 switch 문을 통해 command를 입력받아 api를 호출하였다.

## 6. Delayed Merge
B+ Tree 에서는 한 page에서 최소로 가져야하는 key의 개수가 있다. 따라서 Tree에서 key를 delete한 뒤, 해당 page의 key의 개수가 이보다 작아지게 되면 이웃한 페이지에서 entry를 가져오는 redistribute 혹은 이웃한 페이지와 합치는 merge를 수행하게 된다.  

그런데 이러한 Redistribute나 Merge같이 B+ Tree의 구조를 바꾸는 structure modification의 경우, 많은 양의 Disk I/O가 발생할 수 있다. Disk에 접근하는 것은 memory내에서의 작업에 비해 시간이 오래걸리기 때문에, 이렇게 되면 데이터베이스의 성능이 하락한다.  

따라서 이를 개선하기 위한 방법으로 Delayed Merge를 적용한다. 본 프로젝트에서는 한 페이지에서 모든 key가 사라질때까지 structure modification을 진행하지 않고 기다린다. 그리고 페이지의 모든 key가 사라지게 되는 경우에 merge를 수행한다. 이를 위해 minimum allowable size of page인 `MIN_KEYS`를 1로 설정하고, 페이지의 key의 개수가 `MIN_KEYS`보다 적게 되는 경우 merge 혹은 redistribute를 수행하도록 하였다.    

이때, capacity를 초과하여 merge가 불가능한 경우에만 redistribute를 수행한다. 여기서 Leaf page의 경우, 두 page를 merge할 때, 각 page의 key들만 합치면 되므로 capacity는 `LEAF_ORDER`로 설정한다. 한편 Internal page의 경우, 두 page를 merge할 때, 두 page 사이에 있는 부모 페이지의 key값도 추가해야하기 때문에 capacity를 `INTERNAL_ORDER`-1 로 설정한다.  

이렇게 page가 가져야 하는 최소 key 개수의 제한을 완화시켜 structure modification의 횟수를 줄일 수 있다. 이를 통해 잦은 Disk I/O 에 의한 데이터베이스 성능의 하락을 막을 수 있다.