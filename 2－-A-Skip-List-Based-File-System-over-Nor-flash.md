# Fundamental Issue
* Pointer-Update propagation

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/2_pointer_update_propagation.png" alt="alt text" height=300 hspace=50>

* Garbage collection Deadlock
    * Garbage collection Deadlock

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/2_garbage_collection_deadlock.png" alt="alt text" height=300 hspace=50>

* Initialization scan
    * Anchored position: Worn out some block quickly
    * Logical pointer: Scan on boot time

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/2_initialization_scan.png" alt="alt text" height=300 hspace=50>

# A Skip List Implementation
* Physical Pointers and Block Layout
    * Context area
* store the object data with context
    * Pointer area
* All object in the same block share the pointer area
    * Ex: delete an object

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/2_physical_pointers_and_block_layout.png" alt="alt text" height=150 hspace=50>

* Physical Pointers and Block Layout
    * Style of pointer update with new layout

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/2_physical_pointer_and_block_layout_2.png" alt="alt text" height=450 hspace=50>

* Why partition?
    * Reduce mass in-pointers to number of max level of skip list

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/2_garbage_collection_and_partition.png" alt="alt text" height=450 hspace=50>
