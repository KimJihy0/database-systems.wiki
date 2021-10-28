# Buffer Manager
Buffer manager caches on-disk pages.  
Disk manager APIs sholud be called only within the buffer manager layer.

# 1. Design

When a Page is Requested
* If requested page is in pool  
updates LRU.  
pins the page and returns its address.  
* If requested page is not in pool and pool is not full  
choose an empty frame.  
reads requested page into frame.  
updates LRU.  
pins the page and returns its address.  
* If requested page is not in pool and pool is full  
chooses an un-pinned(is_pinned == 0) frame for replacement.  
if frame “dirty”(is_dirty == 1), writes page to disk and marks “clean”(is_dirty = 0).  
reads requested page into frame.  
updates LRU.  
pins the page and returns its address  
* If all frame is pinned(is_pinned > 0)  
reads requested page into a new frame.  

After Requestor Finishes
* If page was not modified  
unpins it.
* If page was modified  
marks "dirty"(is_dirty = 1).  
unpins it.  

Replacement Policy(LRU)
* If new frame is allocated, adds frame into tail of LRU linked-list.
* If a frame is requested, moves frame to tail of LRU linked-list.
* If replacement is needed, searches frame from head to tail in LRU linked-list.

# 2. Implementation
*   ```cpp
    int get_first_LRU_idx();
    int get_last_LRU_idx();
    int get_buffer_idx(int64_t table_id, pagenum_t page_num);
    ```
    gets LRU indices that is first, last, or matched to arguements.

*   ```cpp
    int request_page(int64_t table_id, pagenum_t page_num);
    ```
    if replacement is needed, chooses a victim and write to disk(if dirty).  
    updates LRU and returns a buffer index(-1 if all frame is pinned).

*   ```cpp
    pagenum_t buffer_alloc_page(int64_t table_id);
    void buffer_free_page(int64_t table_id, pagenum_t page_num);
    ```
    performs similarly to APIs of disk manager. (file_alloc_page, file_free_page ...)  
    **but when doubling pages, it is inefficient to all new pages is cached, so writes pages to disk.**
    
*   ```cpp
    int buffer_read_page(int64_t table_id, pagenum_t page_num, page_t ** dest);
    ```
    pins the page and returns its address.  
    **if all buffers are in-use, reads page from disk.**
    
*   ```cpp
    void buffer_write_page(int64_t table_id, pagenum_t page_num, page_t * const * src);
    ```
    marks "dirty" and unpins the page.  
    **if page is not in pool, writes page to disk.**

*   ```cpp
    // bpt.cc
    int leaf_buffer_idx = buffer_read_page(table_id, leaf_pgnum, &leaf);    // pin
    int free_space = leaf->free_space;
    if (leaf_buffer_idx != -1) buffers[leaf_buffer_idx]->is_pinned--;       // unpin

    buffer_read_page(table_id, new_page->left_child, &child);               // pin
    child->parent = new_pgnum;
    buffer_write_page(table_id, new_page->left_child, &child);              // unpin
    ```
    if requestor finishes, unpins it as soon as.

Since a situation that all buffers are in-use, even if the buffer is very small (even 1), it is performed.  
However, in this case, the performance may be similar to or rather poor when there is no buffer manager.