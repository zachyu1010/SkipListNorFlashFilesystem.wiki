# A Skip-List-Based NOR-Flash File System: Exploiting the Use of Physical Pointers

## Introduction
### preface
* Shock-resistance, high density and power efficiency of Flash abstract embedded systems
* Flash substitute the traditional storage and be used widely on mobile/portable device
* Mobile/portable device is more powerful and Flash is too big that need to be managed efficiently
* Physical property of Flash <br>
    1. Write-once, bulk-erasing, livespan <br>
    2. Performance, wear leveling and out-place update
* Out-place update

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/1_outplace_update.png" alt="alt text" height=250 hspace=50>

* Out-place update with Logic pointer vs In-place update with physical pointer

<img src="https://github.com/zachyu1010/SkipListNorFlashFilesystem/blob/master/images/1_logic_pointer_physical_pointer.png" alt="alt text" height=300 hspace=50>

Drawbacks of Logic pointer
* Scanning on boot to build translation layer and taking long initialization time
* Memory space required to store the translation layer