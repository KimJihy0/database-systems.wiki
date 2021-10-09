# On-disk B+Tree Implementation


# 1. Considerations for building on-disk B+Tree

There are three big differences between given b+tree and on-disk B+Tree I will implement. These are as follows.
## Parameters
In-memory B+Tree uses a node pointer, while on-disk B+Tree uses a page number.  
Therefore, I changed the process of just receiving the node parameter in the In-memory B+Tree to the process of reading the page after receiving the pagenum_t parameter in the On-disk B+Tree.


## Record formats
In-memory B+Tree uses fixed length(4byte), while on-disk B+Tree uses variable length(50~112byte). But I don't think this makes a big difference in implementing on-disk B+Tree.  


## Representation of data in the index.
In-memory B+Tree represents data by refrence, while on-disk B+Tree represents data by value. In the in-memory B+Tree, both leaf node and internal node have pointers, but not in the on-disk B+Tree. So, In the on-disk B+Tree, operations at the internal node and the leaf node must operate differently.  
(e.g. merge_leaves() and merge_pages(), redistribute_leaves() and redistribute_pages())  

## Design on-disk B+Tree

Because insertion API in leaf node and internal node were implemented separately in the in-memory B+Tree, I implemented insertion API in the on-disk B+Tree similarly to in the in-memory B+Tree considering just first one(parameters).   

I value uniformity next to accuracy in implementing the code, and for the 3rd reason mentioned above, I implemented the deletion API similarly to the insertion API(separation of leaf page and internal page).  

The structure and call path of the APIs I implemented in the on-disk B+Tree are as follows. Details about flow of the structure modification(split, merge, redistribution) were annoatated in code.

# 2. Insertion call cath
`insert_into_leaf`　&nbsp;&nbsp;&nbsp;←　　**`db_insert`**　　　　　　&nbsp;&nbsp;→　　`start_tree`  
　　　　　　　　　　　　　　　　↓  
　　　　　　　　　　　　　`insert_into_leaf_split`  
　　　　　　　　　　　　　　　　↓  
`insert_into_page`　&nbsp;&nbsp;&nbsp;←　　`insert_into_parent`	　&nbsp;&nbsp;&nbsp;→　　`insert_into_new_tree`  
　　　　　　　　　　　　　　　　↓ ↑  
　　　　　　　　　　　　　`insert_into_page_split`
* ```cpp
	db_insert(table_id, key, value, val_size)
  ```

    if record corresponding key exists, returns -1.  
    if tree does not exist yet, **calls** `start_tree()` and **returns** 0.  
    if leaf has enough free spce to insert, **calls** `insert_into_leaf()`.  
	if leaf has no room for the new record, **calls** `insert_into_leaf_split()`.  
	**returns** 0.  

* ```cpp
	insert_into_leaf(table_id, leaf_pgnum, key, value, val_size)
  ```
	just inserts new record into a leaf.

* ```cpp
	insert_into_leaf_split(table_id, leaf_pgnum, key, value, val_size)
  ```
	inserts new record into a leaf splitting.
	**calls** `insert_into_parent()`.

* ```cpp
	insert_into_parent(table_id, left_pgnum, key, right_pgnum)
  ```
	if target page is root,
		**calls** `insert_into_new_root()` and **returns**.
	
	if # of keys < 248, 
		**calls** `insert_into_page()`.  
	if # of keys >= 248,
		**calls** `insert_into_page_split()`.

* ```cpp
	insert_into_page(table_id, p_pgnum, left_index, key, right_pgnum)
  ```
	just inserts new entry into a page.

* ```cpp
	insert_into_page_split(table_id, old_pgnum, left_index, key, right_pgnum)
  ```
	inserts new entry into a page splitting.
	**calls** `insert_into_parent()`.

* ```cpp
	start_tree(table_id, key, value, val_size)
  ```
	starts a new tree.

* ```cpp
	insert_into_new_root(table_id, left_pgnum, key, right_pgnum)
  ```
	creates a new root and inserts the appropriate key into the new root.

# 3. Deletion call path
&nbsp;&nbsp;&nbsp;&nbsp;　　　　　　　　　　　　**`db_delete`**  
`redistribute_leaves`　&nbsp;←　`delete_from_leaf`　　&nbsp;→　`end_tree`  
　　　　　　　　　　　　　　　　↓  
　　　　　　　　　　　　　`merge_leaves`  
　　　　　　　　　　　　　　　　↓  
　　　　　　　　　　　　　`delete_from_child`  
`redistribute_pages`　&nbsp;&nbsp;&nbsp;←　`delete_from_page`	　&nbsp;&nbsp;&nbsp;&nbsp;→　`adjust_root`  
　　　　　　　　　　　　　　　　↓ ↑  
　　　　　　　　　　　　　`merge_pages`  


* ```cpp
	db_delete(table_id, key)
  ```
	if record corresponding key not exists, **returns** -1.  
	**calls** `delete_from_leaf()`.  
	if target leaf is root and # of keys > 0, **returns** 0.  
	if target leaf is root and # of keys == 0,
		**calls** `end_tree()` and **returns** 0.  
	if free space < 2500, **returns** 0.  
	if free space >= 2500 and sibling has enough free space,
		**calls** `merge_leaves()`.  
	if free space >= 2500 and leaf cannot be merged,
		**calls** `redistribute_leaves()`.  
	**returns** 0.  

* ```cpp
	delete_from_leaf(table_id, left_pgnum, key)
  ```
	just deletes a record from the leaf.  

* ```cpp
	merge_leaves(table_id, leaf_pgnum, sibling_pgnum, sibling_index, k_prime)
  ```
	merges a leaf with a sibling.  
	**calls** `delete_from_child()`.  
	
* ```cpp
  	redistribute_leaves(table_id, leaf_pgnum, sibling_pgnum, sibling_index, k_prime_index)
  ```
	redistributes leaves.  

* ```cpp
	delete_from_child(table_id, p_pgnum, key, child_pgnum)
  ```
	**calls** `delete_from_page()`.  
	if target page is root and # of keys > 0, **returns**.  
	if target page is root and # of keys == 0,
		**calls** `adjust_root()` and **returns**.  
	
	if # of keys >= 124, **returns**.  
	if # of keys < 124 and sibling can accept additional entries,
		**calls** `merge_pages()`.  
	if # of keys < 124 and page cannot be merged,
		**calls** `redistribute_pages()`.  

* ```cpp
	delete_from_page(table_id, p_pgnum, key, child_pgnum)
  ```
	just deletes an entry from the page.    

* ```cpp
	merge_pages(table_id, p_pgnum, sibling_pgnum, sibling_index, k_prime)
  ```
	merges a page with a sibling.    
	**calls** `delete_from_child()`.  

* ```cpp
	edistribute_pages(table_id, p_pgnum, sibling_pgnum, sibling_index, k_prime_index, k_prime)
  ```
	redistributes pages.  

* ```cpp
	destroy_tree(table_id, root_pgnum)
  ```
	destroys a tree.  

* ```cpp
	adjust_root(table_id, root_pgnum)
  ```
	promotes the first child as the new root.  
