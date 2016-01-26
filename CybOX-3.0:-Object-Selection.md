### "Green-field" Approach

The "green-field" approach is based on the principle of carrying over only the existing CybOX Objects that are:

1. Known to be used today
    1. Based on CTI-stats and MAEC usage
1. Free of major issues

#### Object List

|Object|Inclusion (Yes/No/Maybe)|Comments|
|------|------------------------|--------|
|Account|**No**|No known usage in CTI-stats or MAEC.|
|Address|**Yes**|Widely used, as reported in CTI-stats.|
|API|**Maybe**|Used in the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo); no known use elsewhere.|
|Archive File|**No**|No known usage in CTI-stats or MAEC.|
|ARPCache|**No**|No known usage in CTI-stats or MAEC.|
|Artifact|**Yes**|Some known usage, as reported in CTI-stats.|
|AS|**No**|No known usage in CTI-stats or MAEC.|
|Code|**Maybe**|Used in MAEC for capturing [code snippets](http://maecproject.github.io/data-model/4.1/maecBundle/AssociatedCodeType/) associated with a malware instance.|
|Custom|**Maybe**|No known usage, but given the nature of the Object (as a custom set of key/value pairs), it would likely make sense to include.|
|Device|**No**|No known usage in CTI-stats or MAEC.|
|Disk Partition|**No**|No known usage in CTI-stats or MAEC.|
|DNS Cache|**No**|No known usage in CTI-stats or MAEC.|
|DNS Query|**Yes**|Used in the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo); no known use elsewhere.|
|DNS Record|**Yes**|No know separate usage; used as a key component of the DNS Query Object|
