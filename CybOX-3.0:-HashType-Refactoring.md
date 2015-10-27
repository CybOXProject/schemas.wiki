### Issue Description

The current structure for characterizing cryptographic hashes in CybOX, the [HashType](http://stixproject.github.io/data-model/1.2/cyboxCommon/HashType/), is overly verbose and heavyweight for the capture of ubiquitous types of hash values such as MD5, SHA1, and SHA256. Currently, users must first specify the correct value from the default `HashNameVocab` vocabulary, populate the `Type` field with this value, and then finally populate the `Simple_Hash_Value` field with the actual hash value:

```xml
  <Type xsi:type="HashNameVocab-1.0">MD5</Type>
  <Simple_Hash_Value>3773a88f65a5e780c8dff9cdc3a056f3</Simple_Hash_Type>
```