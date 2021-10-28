# In-memory B+Tree Analysis
# 1. Insertion call path
`insert_into_leaf`　&nbsp;&nbsp;&nbsp;←　　**`insert`**　　　　　　　　&nbsp;→　　`start_new_tree`  
　　　　　　　　　　　　　　　　↓  
　　　　　　　　　　　　　`insert_into_leaf_after_splitting`  
　　　　　　　　　　　　　　　　↓  
`insert_into_node`　&nbsp;&nbsp;&nbsp;←　　`insert_into_parent`	　&nbsp;&nbsp;&nbsp;→　　`insert_into_new_tree`  
　　　　　　　　　　　　　　　　↓ ↑  
　　　　　　　　　　　　　`insert_into_node_after_splitting`


* ```cpp
    node* insert(node* root, int key, int value)
    ```
    if record corresponding key exists, **returns** root.  
    if tree does not exist yet, **returns** `start_new_tree()`.  
    if leaf has room for key and pointers, **returns** `insert_into_leaf()`.   
    if leaf must be split, **returns** `insert_into_leaf_after_splitting()`.  

* ```cpp
    node* insert_into_leaf(node* leaf, int key, record * pointer)
    ```
    inserts a new key & record into a leaf.  
    **returns** altered leaf.  

* ```cpp
    node* insert_into_leaf_after_splitting(node* root, node* leaf, int key, record * pointer)
    ```
    inserts a new key & record into a leaf so as to exceed the tree's order, causing the leaf to be split in half.  
    **calls** `insert_into_parent()`.  

* ```cpp
    node* insert_into_parent(node* root, node* left, int key, node* right)
    ```
    if target node is root, **returns** insert_into_new_root().  
    if the new key fits into the node, **returns** `insert_into_node()`.  
    if not, **returns** `insert_into_node_after_splitting()`.

* ```cpp
    node* insert_into_node(node* root, node* n, int left_index, int key, node* right)
    ```
    inserts a new key & pointer into a node which these can fit.

* ```cpp
    node* insert_into_node_after_splitting(node* root, node* old_node, int left_index, int key, node* right)
    ```
    inserts a new key & pointer causing the node's size to exceed the order, and causing the node to split into two.  
    **returns** `insert_into_parent()`.

* ```cpp
    node* start_new_tree(int key, record * pointer)
    ```
    starts a new tree.  
    **returns** new root.

* ```cpp
    node* insert_into_new_root(node* left, int key, node* right)
    ```
    creates a new root for two subtrees and inserts the appropriate key into the new root.  
    **returns** new root.

# 2. Deletion call path 
&nbsp;&nbsp;&nbsp;&nbsp;　　　　　　　　　　　　**`db_delete`**  
　　　　　　　　　　　　　　　　↓  
　　　　　　　　　　　　　`delete_entry`  
`redistribute_nodes`　&nbsp;&nbsp;&nbsp;←　`remove_entry_from_node`　→&nbsp;　`adjust_root`  
　　　　　　　　　　　　　　　　↓ ↑  
　　　　　　　　　　　　　`coalesce_nodes`  

* ```cpp
    node* db_delete(node* root, int key)
    ```

    if record corresponding key not exists, **returns** root.  
    **calls** `delete_entry()` and **returns** altered root.

* ```cpp
    node* delete_entry(node* root, node* n, int key, void * pointer)
    ```
    **calls** `remove_entry_from_node()`.  
    if target node is root, **calls** `adjust_root`.  
    if node stays at or above minimum, **returns** root.   
    if sibling can accept additional entries, **calls** `coalesce_nodes`.  
    if nodes cannot be coalesced, **calls** `redistribute_nodes`.

* ``` cpp
    node* remove_entry_from_node(node* n, int key, node* pointer)
    ```
    deletes an entry from the node.

* ```cpp
    node* coalesce_nodes(node* root, node* n, node* neighbor, int neighbor_index, int k_prime)
    ```
    merges a node with a sibling.
    **calls** `delete_entry()`.

* ```cpp
    node* redistribute_nodes(node* root, node* n, node* neighbor, int neighbor_index, int k_prime_index, int k_prime)
    ```
    redistributes nodes.

* ```cpp
    node* adjust_root(node* root)
    ```

    if root is not empty, **returns** root.  
    if root has a child, promote the first child as the new root and **returns** new root.  
    if root has no children, set the root to NULL and **returns** root.

# 3. Detail flow of split
    1. makes a temp node to store keys and pointers including new ones.
    2. stores keys and pointers of original node and new keys and pointers, sorting.
    3. splits a temp node half, and moves first half into the original node and second half into the new node.
    4-1. if node is leaf, copy the first key of new node as key and propagates up.
    4-2. if not, move the first key as key of new node and propagates up.

# 4. Detail flow of merge
    1. swaps neighbor with node if node is leftmost.
    2-1. if node is leaf, merges nodes.
    2-2. if node is internal, puts k_prime in between and merges nodes.
    3. chooses node as a node to delete, parent key between nodes as a key to delete, and propagates up recursivley until need not to be merged or redistributed, or root.

# 5. Detail flow of redistribute
    case: node has a neighbor to the left.
    1. pull the sibling's last key & pointer from the sibling's right to node's left end.
    2. shift keys and pointers of node accordingly.
    3-1. if node is leaf, set parent key between nodes to node's first key.
    3-2. if node is internal, set parent key between nodes to sibling's last key.
    
    case: node is leftmost.
    1-1. if node is leaf, set parent key between nodes to sibling's second key.
    1-2. if node is internal, set parent key between nodes to sibling's first key.
    2. moves the sibling's first key & pointer from the sibling's left to node's right end.
    3. shift keys and pointers of sibling accordingly.

# 6. Designs for building on-disk B+Tree
    continuing on to next page.