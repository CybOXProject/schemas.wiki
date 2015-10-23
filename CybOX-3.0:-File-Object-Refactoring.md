#### Issue Description
There are several existing issues around the current implementation of the [File Object](http://stixproject.github.io/data-model/1.2/FileObj/FileObjectType/):

1. It conflates generic properties of a file (e.g., size) with those that are specific to its representation on a file system or disk (e.g., file_name).
1. The current file path related fields (e.g., file_path, full_path) overlap and are difficult to use consistently.
1. There are certain fields  (e.g., device_path) that may be specific to Windows and no other platforms.
