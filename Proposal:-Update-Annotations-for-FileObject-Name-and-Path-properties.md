**Status**: Unreleased  
**Comment Period Closes**: TBD  
**Affects Backwards Compatibility**: No  
**Relevant Issue**: https://github.com/CybOXProject/schemas/issues/23  

#### Background Information
The annotations for some properties on the FileObject were unclear, leading to ambiguous usage. Clarification would help improve interoperability between implementations

#### Proposal
Update the annotations for the following properties as described:

* **File_Name** - The base name of the file (including extension).
* **File_Path** - The relative or fully-qualified path to the file, not including the path to the device containing the file system.  Whether the path is relative or fully-qualified can be specified via the 'fully_qualified' attribute of this property.  The File_Path field may include a filename or just the path leading to the file.  The File_Path must end with either the File_Name, or a terminating path separator("\" or "/"), and must not conflict with the File_Name.
* **Device_Path** - The path to the device on which the file resides. 
* **Full_Path** - The Full_Path field specifies the complete path to the file, including the device path, and typically, the filename.  The Full_Path must end with either the File_Name, or a terminating path separator("\" or "/"), and must not conflict with the File_Name.
* **File_Extension** - The extension of the filename. The File_Extension field must not conflict with the ending of the File_Name and should not start with a ".", but may contain a "." in the case of a compound file extension, such as "tar.gz".

#### Impact
There are no backwards compatibility issues affecting the schema-validity of documents. However, older contents' usage of the properties whose annotations are modified by this proposal may contradict the annotations, so care should be taken when parsing older CybOX content.

#### Requested Feedback
1. Do these annotations make sense? Could any be worded more clearly?