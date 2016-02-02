Given that CybOX 3.0 is a major release, we'd like to ensure that the Objects that make it into the release are viable and free of issues (as much as possible). This means that each Object from the CybOX 2.1 release that makes it into 3.0 may require significant refactoring (some of which has already been discussed, such as for the [Address](https://github.com/CybOXProject/schemas/wiki/CybOX-3.0:-Address-Object-Refactoring) and [File](https://github.com/CybOXProject/schemas/wiki/CybOX-3.0:-File-Object-Refactoring)). 

Accordingly, there is a need to define the set of Objects that will be part of the minimum viable product (MVP). This is particularly crucial because we need to properly scope CybOX 3.0 if we hope to have the release in the mid-summer period; as such, determining the set of CybOX Objects that make it into this release is paramount. 

### Work Product Implications

Besides possible refactoring, each Object that makes it into CybOX 3.0 will require the following:

1. A specification, with substantive documentation about the Object and its fields (more than currently exists in many cases)
1. A JSON Schema serialization
1. API support (specifics TBD)

### Other Implications

Besides this, there are additional implications that are associated with the set of CybOX Objects that are included in the 3.0 release, including:

1. Notionally, each user that claims to support CybOX 3.0 must also support the entire Object set. Thus, a smaller set of Objects would make it easier to fully implement CybOX 3.0.
1. Each Object may have its own set of semantics with regards to CybOX-based patterning (e.g., in STIX Indicators), which would need to be defined somewhere. 

### "Existing Objects" Approach

The "Existing Objects" approach is based on the principle of carrying over ALL existing CybOX Objects, unless they have major issues identified for them AND are not being used by the community (based on [CTI-stats](http://cyboxproject.github.io/cti-stats/)).

#### Pros/Cons

* (+) We don't have perfect visibility into the Objects that are being used, so it is much less likely that we not include an Object that a community members needs.
* (-) Odds are we won't be able to refactor and tweak each Object, based simply on the large number of Objects that are included. Accordingly, there will be some Objects with issues (known or unknown) that make it into the release.
* (-) This approach requires a much more significant amount of work for creating the JSON Schema, writing documentation, etc., based simply on the large number of Objects that are included.


#### Object List

Accordingly, this would entail carrying over everything except for the following currently identified Objects:

1. Network Packet
1. Network Flow
1. User Session

**Totals**

* Included Objects: 85
* Not Included Objects: 3

### "Green-field" Approach

The "green-field" approach is more radical and is based on the principle of carrying over only the existing CybOX Objects that are:

1. Known to be used today
    1. Concrete, verifiable proof based on the two biggest users of CybOX today
        1. [STIX, via CTI-stats](http://cyboxproject.github.io/cti-stats/)
        1. [MAEC schemas and/or utilities](https://github.com/MAECProject/) 
1. Free of major issues

Also, it's important to note that if a group identifies an object that they really need and can contribute the time/effort to refactor it, we would be willing to include it as part of this approach.

#### Pros/Cons

* (+) The Object set is much more constrained, making it more likely that we'll be able to refactor and tweak each Object as necessary.
* (+) There will be less work required to create the JSON schemas, documentation, etc., simply based on the smaller number of Objects that are included.
* (-) We don't have perfect visibility into the Objects that are being used, so there is a chance that we not include an Object that a community member needs.


#### Object List

|Object|Inclusion|Comments|
|------|---------|--------|
|Account|No|No known usage in CTI-stats or MAEC.|
|Address|**Yes**|Widely used, as reported in CTI-stats.|
|API|**Yes**|Used in the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo); no known use elsewhere.|
|Archive File|No|No known usage in CTI-stats or MAEC.|
|ARPCache|No|No known usage in CTI-stats or MAEC.|
|Artifact|**Yes**|Some known usage, as reported in CTI-stats.|
|AS|No|No known usage in CTI-stats or MAEC.|
|Code|*Maybe*|Used in MAEC for capturing [code snippets](http://maecproject.github.io/data-model/4.1/maecBundle/AssociatedCodeType/) associated with a malware instance.|
|Custom|*Maybe*|No known usage, but given the nature of the Object (as a custom set of key/value pairs), it would likely make sense to include.|
|Device|*Maybe*|No known usage in CTI-stats or MAEC. Requested for possible inclusion by COA WG.|
|Disk Partition|*Maybe*|No known usage in CTI-stats or MAEC. Requested for possible inclusion by COA WG.|
|DNS Cache|No|No known usage in CTI-stats or MAEC.|
|DNS Query|**Yes**|Used in the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo); no known use elsewhere.|
|DNS Record|**Yes**|No known separate usage, but used as a key component of the DNS Query Object.|
|Domain Name|**Yes**|Widely used, as reported in CTI-stats.|
|Email Message|**Yes**|Widely used, as reported in CTI-stats.|
|File|**Yes**|Widely used, as reported in CTI-stats.|
|GUI Dialog Box|No|No known usage in CTI-stats or MAEC.|
|GUI Window|**Yes**|Used in the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo); no known use elsewhere.|
|GUI|**Yes**|No known separate usage, but defined as the parent class of the GUI Window (and Dialog Box) Objects.|
|Hostname|**Yes**|Some known usage, as reported in CTI-stats.|
|HTTP Session|**Yes**|Some known usage, as reported in CTI-stats.|
|Image File|No|No known usage in CTI-stats or MAEC.|
|Library|**Yes**|Used in several MAEC utilities, including the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo), and [ThreatExpert to MAEC](https://github.com/MAECProject/threatexpert-to-maec).|
|Link|**Yes**|Some known usage, as reported in CTI-stats.|
|Linux Package|No|No known usage in CTI-stats or MAEC.|
|Memory|**Yes**|Some known usage, as reported in CTI-stats.|
|Mutex|**Yes**|Widely used, as reported in CTI-stats.|
|Network Connection|**Yes**|Some known usage, as reported in CTI-stats.|
|Network Flow|No|No known usage in CTI-stats or MAEC|
|Network Packet|No|No known usage in CTI-stats or MAEC; several [known issues](https://github.com/CybOXProject/schemas/issues?q=network+packet+is%3Aopen)|
|Network Route Entry|No|No known usage in CTI-stats or MAEC.|
|Network Route|No|No known usage in CTI-stats or MAEC.|
|Network Socket|**Yes**|Used in the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo); no known use elsewhere.|
|Network Subnet|No|No known usage in CTI-stats or MAEC.|
|PDF File|**Yes**|Some known usage, as reported in CTI-stats.|
|Pipe|**Yes**|Used in several MAEC utilities, including the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo), and [Anubis to MAEC](https://github.com/MAECProject/anubis-to-maec).|
|Port|**Yes**|Widely used, as reported in CTI-stats.|
|Process|**Yes**|Used in several MAEC utilities, including the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo), [Anubis to MAEC](https://github.com/MAECProject/anubis-to-maec), and [ThreatExpert to MAEC](https://github.com/MAECProject/threatexpert-to-maec)|.
|Product|*Maybe*|No known usage in CTI-stats or MAEC. Requested for possible inclusion by COA WG.|
|Semaphore|No|No known usage in CTI-stats or MAEC.|
|SMS Message|No|No known usage in CTI-stats or MAEC.|
|Socket Address|**Yes**|No known separate usage, but used as one of the key components of the Network Connection Object.|
|System|**Yes**|Used in MAEC for defining the [system(s) on which malware analysis was performed](http://maecproject.github.io/data-model/4.1/maecPackage/AnalysisSystemType/), and also used in the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo).|
|Unix File|No|No known usage in CTI-stats or MAEC.|
|Unix Network Route|No|No known usage in CTI-stats or MAEC.|
|Unix Pipe|No|No known usage in CTI-stats or MAEC.|
|Unix Process|No|No known usage in CTI-stats or MAEC.|
|Unix User Account|No|No known usage in CTI-stats or MAEC.|
|Unix Volume|No|No known usage in CTI-stats or MAEC.|
|URI|**Yes**|Widely used, as reported in CTI-stats.|
|URL History|No|No known usage in CTI-stats or MAEC.|
|User Account|*Maybe*|No known usage in CTI-stats or MAEC. Requested for possible inclusion by COA WG.|
|User Session|*Maybe*|No known usage in CTI-stats or MAEC; has [major issues](https://github.com/CybOXProject/schemas/issues/417). Requested for possible inclusion by COA WG.|
|Volume|No|No known usage in CTI-stats or MAEC.|
|WhoIS|**Yes**|Some known usage, as reported in CTI-stats.|
|Win Computer Account|No|No known usage in CTI-stats or MAEC.|
|Win Critical Section|No|No known usage in CTI-stats or MAEC.|
|Win Driver|**Yes**|Used in several MAEC utilities, including [Anubis to MAEC](https://github.com/MAECProject/anubis-to-maec), and [ThreatExpert to MAEC](https://github.com/MAECProject/threatexpert-to-maec).|
|Win Event Log|No|No known usage in CTI-stats or MAEC.|
|Win Event|No|No known usage in CTI-stats or MAEC.|
|Win Executable File|**Yes**|Some known usage, as reported in CTI-stats.|
|Win Filemapping|No|No known usage in CTI-stats or MAEC.|
|Win File|No|No known usage in CTI-stats or MAEC.|
|Win Handle|**Yes**|Used in the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo); no known use elsewhere.|
|Win Hook|No|No known usage in CTI-stats or MAEC.|
|Win Kernel Hook|**Yes**|Used in several MAEC utilities, including the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo), and [ThreatExpert to MAEC](https://github.com/MAECProject/threatexpert-to-maec).|
|Win Kernel|No|No known usage in CTI-stats or MAEC.|
|Win Mailslot|No|No known usage in CTI-stats or MAEC.|
|Win Hook|No|No known usage in CTI-stats or MAEC.|
|Win Memory Page Region|No|No known usage in CTI-stats or MAEC.|
|Win Mutex|**Yes**|Used in several MAEC utilities, including the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo), [Anubis to MAEC](https://github.com/MAECProject/anubis-to-maec), and [ThreatExpert to MAEC](https://github.com/MAECProject/threatexpert-to-maec).|
|Win Network Route Entry|No|No known usage in CTI-stats or MAEC.|
|Win Network Share|**Yes**|Used in the [ThreatExpert to MAEC](https://github.com/MAECProject/threatexpert-to-maec) utility.|
|Win Pipe|**Yes**|Used in the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo); no known use elsewhere.|
|Win Prefetch|No|No known usage in CTI-stats or MAEC.|
|Win Process|**Yes**|Used in several MAEC utilities, including the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo), [Anubis to MAEC](https://github.com/MAECProject/anubis-to-maec), and [ThreatExpert to MAEC](https://github.com/MAECProject/threatexpert-to-maec).|
|Win Registry Key|**Yes**|Widely used, as reported in CTI-stats.|
|Win Semaphore|No|No known usage in CTI-stats or MAEC.|
|Win Service|**Yes**|Used in several MAEC utilities, including the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo), [Anubis to MAEC](https://github.com/MAECProject/anubis-to-maec), and [ThreatExpert to MAEC](https://github.com/MAECProject/threatexpert-to-maec).|
|Win System|No|No known usage in CTI-stats or MAEC.|
|Win System Restore|No|No known usage in CTI-stats or MAEC.|
|Win Task|No|No known usage in CTI-stats or MAEC.|
|Win Thread|**Yes**|Used in the [Cuckoo Sandbox MAEC output module](https://github.com/MAECProject/cuckoo); no known use elsewhere.|
|Win User Account|No|No known usage in CTI-stats or MAEC.|
|Win Volume|No|No known usage in CTI-stats or MAEC.|
|Win Waitable Timer|No|No known usage in CTI-stats or MAEC.|
|X509 Certificate|*Maybe*|No known usage in CTI-stats or MAEC; however, it is supported in the [X509 to CybOX](https://github.com/CybOXProject/x509-to-cybox) utility,|

**Totals**

* Included Objects: 38
* Possibly Included Objects: 7
* Not Included Objects: 43