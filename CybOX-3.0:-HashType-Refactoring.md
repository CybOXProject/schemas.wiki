### Issue Description

There are two main issues with the current structure for characterizing cryptographic hashes in CybOX, the [HashType](http://stixproject.github.io/data-model/1.2/cyboxCommon/HashType/):

* The structure is overly verbose and heavyweight for the capture of ubiquitous types of hash values such as MD5, SHA1, and SHA256. Currently, users must first specify the correct value from the default `HashNameVocab` vocabulary, populate the `Type` field with this value and set its xsi:type to point to the vocabulary, and then finally populate the `Simple_Hash_Value` field with the actual hash value:

```xml
  <Type xsi:type="HashNameVocab-1.0">MD5</Type>
  <Simple_Hash_Value>3773a88f65a5e780c8dff9cdc3a056f3</Simple_Hash_Type>
```

* The structure has separate fields for capturing simple and fuzzy hash values (`Simple_Hash_Value` and `Fuzzy_Hash_Value`, respectively), both fundamentally string values. This seems an unnecessary distinction, as simply specifying the type of a hash (e.g., SSDeep) provides the necessary context for identifying it as simple or fuzzy.

### Refactoring

For the capture of ubiquitous hash values, we propose the creation of a new `CommonHashesType` with the following fields:

|Field|Type|Description|
|-----|----|-----------|
|md5_value|string|Specifies an MD5 hash value.|
|sha1_value|string|Specifies a SHA1 hash value.|
|sha256_value|string|Specifies a SHA256 hash value.|

Also, we propose refactoring the existing `HashType`, so that it has the following fields:

|Field|Type|Description|
|-----|----|-----------|
|type|ControlledVocabularyStringType|Specifies the type of hash used in the hash_value field; the default vocabulary for this field is the HashNameVocab.|
|hash_value|string|Specifies a single cryptographic hash value, of the type defined in the type field.|
|fuzzy_hash_structure|FuzzyHashStructureType|Enables the characterization of the key internal components of a fuzzy hash calculation with a given block size.|

Accordingly, the `HashNameVocab` will be updated to `HashNameVocab-1.1` and reduced to the following values:

|Value|Description|
|-----|-----------|
|MD6|Specifies the MD6 hashing algorithm.|
|SHA224|Specifies the SHA224 hashing algorithm.|
|SHA384|Specifies the SHA384 hashing algorithm.|
|SHA512|Specifies the SHA512 hashing algorithm.|
|SSDEEP|Specifies the SSDEEP hashing algorithm.|

