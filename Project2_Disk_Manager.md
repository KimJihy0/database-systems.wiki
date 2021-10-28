# Disk Space Mananger

When representing the DBMS in a layered architecture, the disk space manager is the lowest layer of DBMS.  
Disk space manager manages space on disk by:
* mapping pages to locations on disk.
* loading pages from disk to memory.
* saving pages back to disk & ensuring writes.

# file.h
* The database file consists of a set of 4KiB pages.
    ```cpp
    #define PAGE_SIZE 0x1000                                    // = 4096
    ```
* If a new file needs to be created, the default file size is 10MiB.
    ```cpp
    #define INITIAL_FILESIZE (10 * 0x100000)                    // = 10485760
    #define INITIAL_PAGENUM (INITIAL_FILESIZE / PAGE_SIZE)      // = 2560
    ```
* *page_t struct* (used for in-memory.)  
 
    | member | type | description |
    | --- | --- | --- |
    | `data` | *char*[4096] | data for page |
* *head_page struct*

    |member|type|description|
    |---|---|---|
    |`free_num`|*pagenum_t*|stands for free page number|
    |`page_num`|*pagenum_t*|stands for number of pages|
    |`data`|*char*[4080]|adjust page size|
* *free_page struct*  

    |member|type|description|
    |---|---|---|
    |`next_frpg`|*pagenum_t*|stands for next free page number|
    |`data`|*char*[4088]|adjust page size|
* *aloc_page struct*

    |member|type|description|
    |---|---|---|
    |`data`|*char*[4096]|adjust page size|
* *file struct*

    |member|type|description|
    |---|---|---|
    |`fd`|*int*|file descriptor|
    |`next`|*file**|link another file|
* global variable `files` stores file descriptors of files.
    ```cpp
    file* files;
    ```

# APIs description
* ```cpp
  int file_open_database_file(const char* pathname);
  ```
    If a file identified by `pathname` exists, opens the file.  
    Otherwise, creates the file and write 2560 pages  
    (1 header page with `page_num` = 2560, `free_num` = 2559,  
    2559 free pages with `next_frpg` = (page# - 1)).  
    Finally it inserts file descriptor into `files`, and returns file descriptor.

* ```cpp
  pagenum_t file_alloc_page(int fd);
  ```
    If a free page exists, allocates and returns that page #.  
    Otherwise, creates free pages as much as number of pages,then alocates and returns a free page #.

* ```cpp
  void file_free_page(int fd, pagenum_t pagenum);
  ```
    Frees a page corrsponding to `pagenum`.

* ```*cpp
  void file_read_page(int fd, pagenum_t pagenum, page_t* dest);
  ```
    Extracts information from a page corresponding to `pagenum` and stores them in **the page pointed by `dest`.

* ```cpp
  void file_write_page(int fd, pagenum_t pagenum, const page_t* src);
  ```
    Inserts information of the page pointed by `src` into a page corresponding to `pagenum`.  
   
* ```cpp
  void file_close_database_file();
  ```
    Closes all the database files opened before, traversing linked-list `files`.


# Unittests description
## File Initialization
* Open a database file and check if the file is opened.  
```cpp
ASSERT_TRUE(fd >= 0);
```

* Check the size of the initial file.  
```cpp
EXPECT_EQ(file_size, INITIAL_FILESIZE);
```
* Close all database files, remove the file, and check whether file is closed well.  
```cpp
ASSERT_EQ(is_removed, 0);
```
## Page Management
* Allocate 2 pages, free 1 page, and check free page number.
```cpp
EXPECT_EQ(header.free_num, 2558);
```
* Allocate 2559 pages, and check free page number.
```cpp
EXPECT_EQ(header.free_num, 5118);
```

## Page I/O
* Write "aaa...a"(4096 bytes) in an allocated page, read the page,  
and check whether the read page and written content are the same.
```cpp
for (int i = 0; i < 4096; i++) {
        EXPECT_EQ(a[i], dest.data[i]);
    }
```
