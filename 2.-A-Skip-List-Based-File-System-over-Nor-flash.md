## A Skip-List-Based File System over Nor flash
### Fundamental Issue
* Pointer-Update propagation

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/2_pointer_update_propagation.png" alt="alt text" height=300 hspace=50>

* Garbage collection Deadlock
    * Garbage collection Deadlock

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/2_garbage_collection_deadlock.png" alt="alt text" height=300 hspace=50>

* Initialization scan
    * Anchored position: Worn out some block quickly
    * Logical pointer: Scan on boot time

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/2_initialization_scan.png" alt="alt text" height=300 hspace=50>