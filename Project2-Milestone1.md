# 1. Possible call path of the insert/delete operation
## 1. Insert  
### 1. `insert` function  
* key값의 중복을 허용하지 않기 때문에, 먼저 중복을 체크한다.
``` c
if (find(root, key, false) != NULL)
        return root;
```
* tree가 아직 존재하지 않는다면, 새 tree를 생성한다.
``` c
if (root == NULL) 
        return start_new_tree(key, pointer);
```
* tree가 존재한다면 key가 들어가야할 leaf node를 찾는다.  
찾은 leaf에 key와 pointer쌍이 들어갈 자리가 남아있는 경우  
``` c
if (leaf->num_keys < order - 1) {
        leaf = insert_into_leaf(leaf, key, pointer);
        return root;
    }
```
자리가 남아있지 않은 경우 -> split  
``` c
return insert_into_leaf_after_splitting(root, leaf, key, pointer);
```  

### 2-1. `start_new_tree` function
인자로 받은 key와 pointer를 갖는 루트로 쓸 leaf 노드를 하나 만든다.  

### 2-2. `insert_into_leaf` function  
새 key가 들어가야할 자리의 뒷부분을 한칸씩 밀고 빈 자리에 key와 pointer를 insert한다.  

### 2-3. `insert_into_leaf_after_splitting` function   
한 노드를 두 노드로 쪼개야 하므로 새로운 leaf를 하나 만든다.  
``` c
new_leaf = make_leaf();
```
전체 key, pointer를 절반씩 두개의 노드에 나눠담는다.  
split이 끝나면, parent 노드에 위에서 만든 `new_leaf`를 다시 insert해주는 과정으로 본 함수는 마무리된다. 
``` c
return insert_into_parent(root, leaf, new_key, new_leaf);
```

![insert_split](uploads/99a82df80dbc70e1349e75bf01d869bc/insert_split.png)

### 3. `insert_into_parent` function
1. root가 split되어 새 루트가 필요한 경우 `insert_into_new_root` 함수를 호출한다.  
2. parent 노드가 아직 꽉차지 않았다면 `insert_into_node` 함수를 호출한다.  
3. parent 노드가 꽉찼다면 `insert_into_node_after_splitting` 함수를 호출한다.  

### 4-1. `insert_into_new_root` function  
split된 두 노드를 하위 노드로 갖는 루트로 쓸 새 노드를 만든다. 

### 4-2. `insert_into_node` function
split 된 두 노드 중 왼쪽 노드의 parent에서의 index인 `left_index`를 기준으로 그 뒤의 key와 pointer들을 한칸씩 밀고 빈 자리에 key와 오른쪽 노드의 pointer를 insert한다.  

### 4-3. `insert_into_node_after_splitting` function
새로운 Internal Node를 하나 만들어 두 노드에 key,pointer들을 나누어 담는다. 이때도 위의 `insert_into_leaf_after_splitting`과 마찬가지로 새로 만들어진 new_node를 parent노드에 insert 해주어야한다.  
``` c
return insert_into_parent(root, old_node, k_prime, new_node);
```
![flow_insert](uploads/4eac054061d1aab85f005812760f7e3e/flow_insert.png)

## 2. Delete  
delete에 관한 것은 아래에서 다룰 것이므로, 여기서는 flow diagram만 첨부한다.  
![flow_delete](uploads/ab1ddf9a584524ae46749c91bdba91d0/flow_delete.png)


# 2. Detail flow of the structure modification
B+ tree에서 node를 삭제 시 발생하는 split, merge에 대해 분석한다.
## 1. Deletion function  
### 1. `delete` function
해당 key가 들어있는 leaf node와 record를 찾아 존재한다면, `delete_entry` 호출 후 record는 메모리 해제한다.  

### 2. `delete_entry` function 
우선, `delete_entry`가 호출되면 `remove_entry_from_node`를 호출하여 해당하는 entry를 지운다. 그 후 노드의 상황에 따라 아래와 같은 다른 루트를 거친다.  

``` c
if (n == root) 
        return adjust_root(root);
```
만약 root 노드에서 entry가 지워졌다면, 루트가 empty가 되는 상황을 위해 `adjust_root`함수를 호출하며 리턴한다.  

``` c
if (n->num_keys >= min_keys)
        return root;
```
entry를 지운 후에도 n에 들어있는 키의 개수가 `min_keys'(가져야하는 최소 key의 개수)를 넘는다면 아무것도 하지 않아도 된다.  

그렇지 않다면 split 혹은 merge가 필요하게 된다.  
여기서 neighbor은 노드 n의 left neighbor (단, n이 leftmost node일 경우 right neighbor)로 정한다.  

``` c
if (neighbor->num_keys + n->num_keys < capacity)
        return coalesce_nodes(root, n, neighbor, neighbor_index, k_prime);
```
두 노드의 key 개수의 합이 최대용량을 넘지 않는다면 두 노드를 merge한다.

``` c
else
        return redistribute_nodes(root, n, neighbor, neighbor_index, k_prime_index, k_prime);
```
그렇지 않다면 두 노드의 entry를 재분배한다.  
(delete로 인해 min_keys의 조건을 위배하는 노드를 `n`, 노드 `n`과 merge 혹은 split을 하는 주변 노드를 `neighbor`이라고 할 것임.)  
  

## 2. Merge
``` c
node * coalesce_nodes(node * root, node * n, node * neighbor, int neighbor_index, int k_prime)
```
두 노드를 하나의 노드로 합쳐도 최대 용량을 넘지 않는 경우, `coalesce_nodes`함수를 통해 merge를 수행한다.  
오른쪽 노드(Node n)의 key와 pointer들을 왼쪽 노드(Node neighbor)로 옮기는데, Internal Node와 Leaf Node의 구성에 차이가 있기 때문에 두 경우를 나눠 진행한다.  

* Internal Node 일 경우
1. Parent Node의 `n`과 `neighbor`을 가리키는 포인터 사이에 있는 key값인 `k_prime`을 왼쪽노드(neighbor) key에 넣는다. 
2. n의 `keys`와 `pointers`를 차례로 왼쪽노드로 옮긴다.  
3. 옮겨진 `pointers`가 가리키는 하위 노드들의 `parent`가 `neighbor`을 가리키도록 한다.  
```c
for (i = 0; i < neighbor->num_keys + 1; i++) {
            tmp = (node *)neighbor->pointers[i];
            tmp->parent = neighbor;
        }
```

* Leaf Node 일 경우  
1. `n`의 `keys`와 `pointers`를 차례로 왼쪽노드로 옮긴다.  
2. Leaf Node의 `pointers`의 마지막 인덱스값은 다음 Leaf Node를 가리키므로 따로 옮겨준다.  
``` c
neighbor->pointers[order - 1] = n->pointers[order - 1];
```
두 노드가 합쳐졌으므로, parent 노드에 있는 `k_prime`과 `n`을 가리키는 pointer는 지운다.
``` c
root = delete_entry(root, n->parent, k_prime, n);
```
![delete_merge](uploads/c4fcaebf060d716f402dce3ca06ad34a/delete_merge.png)

## 3. Redistribute
``` c
node * redistribute_nodes(node * root, node * n, node * neighbor, int neighbor_index, 
        int k_prime_index, int k_prime)
```

두 노드의 key의 개수의 합이 최대 용량을 넘는경우, merge가 불가능하기 때문에 두 노드의 entry들을 재분배한다.  
즉, deletion 후에 entry개수가 부족해진 노드가 주변 노드에서 key와 pointer쌍을 받아온다.  

이때 경우는 두가지로 나뉜다.  
1. 노드 `n`의 왼쪽 `neighbor`이 존재하여 왼쪽에서 key, pointer 쌍을 받아오는 경우
-> 오른쪽 노드가 왼쪽 노드의 가장 큰 key를 받아온다.
2. 노드 `n`이 leftmost child로 오른쪽 `neighbor`에게서 key, pointer 쌍을 받아오는경우  
-> 왼쪽 노드가 오른쪽 노드의 가장 작은 key를 받아온다.  

각각의 경우에 또 두 노드가 Leaf이냐 Internal이냐에 따라 다른 루트를 거친다.
1. Leaf Node인 경우
노드 `n`이 `neighbor`의 처음 혹은 마지막 key값과 pointer를 가져온다.  
parent 노드의 key값은 `n`과 `neighbor`중 오른쪽 노드의 첫번째 key값으로 바뀐다.  
![delete_leaf_distribution](uploads/5596ae466a3416496a2d87ed406dbea6/delete_leaf_distribution.png)

2. Internal Node인 경우
노드 `n`이 `neighbor`의 처음 혹은 마지막 pointer만 가져오고, parent노드의 k_prime 값이 가져오는 key가 된다.  
그리고 parent 노드의 key값은 `neighbor` 노드의 처음 혹은 마지막 key값이 된다. 
이것은 노드 `n`, parent, `neighbor` 의 key값이 왼쪽 혹은 오른쪽으로 **rotation**되는 것과 같이 동작한다.  
![delete_internal_redistribution](uploads/b66aef9d46b758329023c35503ea0eca/delete_internal_redistribution.png)


# 3. (Naive) designs or required changed for building on-disk b+ tree
본 프로젝트는 이미 구현되어있는 in-memory b+ tree를 이용해 on-disk b+ tree를 구현하는 것이다.  

1. 주어진 bpt.c 의 구조체 `node`는 하나의 page와 같다. 이 `node` 대신 file.h의 `struct page_t`를 사용해야한다.  
* `node`의 경우, `pointers`에 하위 노드의 주솟값이 들어있는데, `struct page_t`에서는 하위 페이지의 page number가 들어가야한다.  
* Leaf Node에서 `pointers`의 마지막 index에는 right sibling 노드가 들어가고, Internal Node에서 `pointers`의 0번 index에는 첫번째 key보다 작은 키들을 가지고 있는 하위 노드가 들어간다. `struct page_t`에서는 위 값들을 따로 분리해서 저장하도록한다.

2. 기존 bpt.c 에서는 default order를 4로 지정하여 Leaf, Internal node에서 동일한 branch factor을 사용한다. 구현할 on-disk b+ tree에서는 Leaf Page의 경우 32, Internal Page의 경우 249의 branch factor을 갖도록 정해져 있으므로, 두 order를 따로 지정해야한다. 

3. bpt.c에 file.h를 include 하여 insert, delete등의 작업 시 File Manager API를 통해 bpt.c에서의 작업들이 disk 상에 반영되도록 해야한다. 이때, bpt.c에서는 직접 disk에 접근하지 않고 Page number를 통해 File Manager API를 사용해야한다.    
즉, insert/delete할 Leaf Page를 `file_read_page`를 통해 읽어온 뒤 key, value쌍을 넣고/지우고 결과 Page를 `file_write_page`를 통해 data file에 반영시킨다.  
* insert의 경우 split이 일어나면 `file_alloc_page`를 통해 새 페이지를 할당받는다. 
* delete의 경우 merge가 일어나 number of keys가 0이 된 페이지는 `file_free_page`를 통해 free page list에 추가한다.  