# A Skip-List-Based NOR-Flash File System: Exploiting the Use of Physical Pointers

## Introduction
### preface
* Shock-resistance, high density and power efficiency of Flash abstract embedded systems
* Flash substitute the traditional storage and be used widely on mobile/portable device
* Mobile/portable device is more powerful and Flash is too big that need to be managed efficiently
* Physical property of Flash <br>
    * Write-once, bulk-erasing, livespan <br>
    * Performance, wear leveling and out-place update
* Out-place update

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/1_outplace_update.png" alt="alt text" height=250 hspace=50>

* Out-place update with Logic pointer vs In-place update with physical pointer

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/1_logic_pointer_physical_pointer.png" alt="alt text" height=300 hspace=50>

* Drawbacks of Logic pointer
    * Scanning on boot to build translation layer and taking long initialization time
    * Memory space required to store the translation layer
* Motivation
    * To investigate the use of physical pointers for data management over flash memory
* Goals
    * To eliminate RAM-resident translation table
    * To eliminate the initial scan procedure
    * To serve as an efficient data repository for applications and file systems

### Skip list data structure
* Why skip list?
    * Keep technical problem of using pointer
    * Trade reads for writes by adjusting number of pointers
* Skip list
    * Singly linked list
    * Probability decide level of objects
    * Amortized O(logn)

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/1_skip_list.png" alt="alt text" height=150 hspace=50>

### Background and Related Work
* Block device emulation
    * FTL, NFTL
    * Translation table in ram for block mapping
* Native Filesystem
    * JFFS1/2/3, YAFFS1/2 [4][5]
        - Take into consideration physical property of flash
        - Translation table in ram for data object
        - Control metadata in ram for system control
* Index structure
    * B-tree and R-tree over FTL
    * Pack operations into reservation buffer to reduce influence of small writing
    * Node translation table for disorder info of operations on some node
* MicroHash
    * Physical pointer, good wear-leveling, good searching time
    * Specific application to sensor devices with temporal data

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

