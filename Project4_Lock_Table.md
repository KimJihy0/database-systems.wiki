# Lock Table
Lock table manages lock objects of multiple threads.

# 1. Design
I designed a lock table as a hash table that maps a pair(table id & record id) and a lock list.  
each lock list has lock objects and only one of them can work, and rest of them sleep.  
For this, I declared C++ STL unordered_map with a pair(table id & record id) as a key and a entry(head & tail of list) as a value.  
Implementation of APIs is as follows.

# 2. Implementation
*   ```cpp
    lock_t* lock_acquire(int64_t table_id, int64_t key);
    ```
    allocates a new lock object.  
    links the lock object to the list.  
    if there is a predecessor's lock object in the lock list, sleeps using condition variable of the lock object.

*   ```cpp
    int lock_release(lock_t* lock_obj);
    ```
    dislinks the lock object from the list.  
    if there is a successor's lock object in the lock list, wakes up the successor's lock object using condition variable of that.  
    frees an old lock object.  