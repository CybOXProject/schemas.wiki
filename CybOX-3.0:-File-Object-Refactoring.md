### Issue Description
There are several existing issues around the current implementation of the [File Object](http://stixproject.github.io/data-model/1.2/FileObj/FileObjectType/):

1. It conflates generic properties of a file (e.g., hashes) with those that are specific to its representation on a file system or disk (e.g., file_name).
1. The current file path related fields (e.g., file_path, full_path) overlap and are difficult to use consistently.
1. There are certain fields  (e.g., device_path) that may be specific to Windows and no other platforms.

### File Object Requirements

Before delving into potential solutions for the issues highlighted above, it is useful to discuss the requirements around the File Object in CybOX, as we see them today. Based on our defined use cases, in an ideal scenario, the File Object should be able to capture: 

#### 1. Generic file properties (i.e., as a "chunk of bits")

* Hashes
* Size
* Format information (MIMEType, etc.)
* **Applicable use cases**:
    * Indicator sharing
    * Malware characterization
    * Digital forensics

#### 2. Generic file system properties

* Name
* Size on disk
* Location on disk
* **Applicable use cases**:
    * Indicator sharing
    * Malware characterization
    * Digital forensics

#### 3. File-system specific properties
    
* NTFS-specific properties**
    * Permissions
* EXT2/3/4 specific properties**
    * Permissions
* **Applicable use cases**:
    * Malware characterization
    * Digital forensics

**Deciding which file systems to model and capture properties of is a difficult task owing to the many different file systems in use today. Accordingly, it may be sensible to keep this out of the scope of the CybOX File Object, and support file-system specific properties only via a user-defined extension point (e.g., as key/value pairs).

#### 4. Operating-system specific properties

* Windows-specific properties**
    * Device path
* Unix-specific properties**
    * Mount point
* **Applicable use cases**:
    * Malware characterization
    * Digital forensics
    
**Deciding which operating systems to capture file-related properties of is a difficult task owing to the many different operating systems in use today. Accordingly, it may be sensible to keep this out of the scope of the CybOX File Object, and support operating system specific file properties only via a user-defined extension point (e.g., as key/value pairs).

#### 5. Generic file on disk properties

* Sector allocation (i.e. the disk sectors that the file occupies)
* **Applicable use cases**:
    * Digital forensics 

#### Existing Fields

The existing fields on the File Object and the corresponding requirement(s) it addresses are given in the table below.

|Field|Applicable Requirement(s)|
|-----|--------------|
|File_Name|2.|
|File_Path|2.|
|Device_Path||

### Refactoring - File System/Disk Properties

