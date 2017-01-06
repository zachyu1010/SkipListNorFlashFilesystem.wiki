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
* Skip list data structure
    * Keep technical problem of using pointer
    * Trade reads for writes by adjusting number of pointers
* Skip list
    * Singly linked list
    * Probability decide level of objects
    * Amortized O(logn)

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/1_skip_list.png" alt="alt text" height=150 hspace=50>

