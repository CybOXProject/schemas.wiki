### Issue Description
There are several existing issues around the current implementation of the [File Object](http://stixproject.github.io/data-model/1.2/FileObj/FileObjectType/):

1. It conflates generic properties of a file (e.g., hashes) with those that are specific to its representation on a file system or disk (e.g., file_name).
1. The current file path related fields (e.g., file_path, full_path) overlap and are difficult to use consistently.
1. There are certain fields  (e.g., device_path) that may be specific to Windows and no other platforms.

### File Object Requirements

Before delving into potential solutions for the issues highlighted above, it is useful to discuss the requirements around the File Object in CybOX, as we see them today. The File Object should be able to capture: 

* Generic file properties (i.e., as a "chunk of bits")
    * Hashes
    * Size
* Generic file system properties
    * Name
    * Size on disk
    * Location on disk
* Generic file on disk properties
    * Sector allocation (i.e. the disk sectors that the file occupies)
* File-system specific properties
    * NTFS-specific properties
    * EXT2/3/4 specific properties
    * etc.



### Refactoring - File System/Disk Properties

