### Issue Description

One of the biggest existing issues with CybOX that leads to multiple ways of producing semantically identical content is with regards to the inconsistent design around how CybOX Objects are related. What this boils down to that there are two different ways that CybOX Objects can be related - directly inside of another Object (in a field of that Object), or via an explicit [Object Relationship](http://stixproject.github.io/data-model/1.2/cybox/RelatedObjectType/). 

To help illustrate, here are examples of existing implementations of each approach:

* Direct embedding: For characterizing the partitions that exist on a disk, the [Disk Object](http://cybox.mitre.org/language/version2.1/xsddocs/objects/Disk_Object.html) imports and uses the [Disk Partition Object](http://cybox.mitre.org/language/version2.1/xsddocs/objects/Disk_Partition_Object.html) in its `Partition_List` field.
* Object relationships: Using the [Process Object](http://cybox.mitre.org/language/version2.1/xsddocs/objects/Process_Object.html) to characterize processes that were spawned by or parents of an existing process, one must use an Object Relationship with values of `Child_Of` and `Parent_Of`, respectively. There is no field with an embedded Object for this purpose.

#### Example

As previously mentioned, this inconsistency in CybOX design can lead to cases where two users of CybOX can create semantically identical but syntactically different CybOX content. As an example, let's look at how two users may create valid content for characterizing a particular partition that exists on a disk.

##### User A - embedded objects

User A chooses to use the embedded Disk Partition Object via the `Partition_List` field.

```xml
<Disk>
  <Partition_List>
    <Partition>
      <Device_Name>Part.1</Device_Name>
    </Partition>
  </Partition_List>
</Disk>

```

##### User B - object relationships

User B is more familiar with CybOX Object Relationships, and seeing that the `Partition_List` field is optional, chooses to use an Object Relationship (with a "Contains" value), which is completely valid per the CybOX schema.

```xml
<Disk>
  <Related_Objects>
    <Related_Object>
      <Properties xsi:type="DiskPartitionObj:DiskPartitionObjectType">
        <Device_Name>Part.1</Device_Name>
      </Properties>
      <Relationship>Contains</Relationship>
    </Related_Object>
  </Related_Objects>
</Disk>

```

#### Scope

Given that Object Relationships can be defined for ANY Object, this issue is really scoped around the CybOX Objects that embed other Objects. Accordingly, the diagram below helps illustrate the embedded Object hierarchy (as of CybOX v2.1) - each dashed arrow (- -  - >) represents an Object that embeds (i.e., has a dependency on) another in one of its fields.

![Embedded CybOX Objects](http://cyboxproject.github.io/cybox3.0/cybox_object_imports.png)

The table below provides more detail about each embedded object:

|Parent Object|Embedded Object|Field(s)|
|-------------|---------------|--------|
|ARP Cache|Address|[ARPCacheEntryType/Address](http://stixproject.github.io/data-model/1.2/ARPCacheObj/ARPCacheEntryType/)|
|Disk|Disk Partition|[PartitionListType/Partition](http://stixproject.github.io/data-model/1.2/DiskObj/PartitionListType/)|
|DNS Cache|DNS Record|[DNSCacheEntryType/DNS_Entry](http://stixproject.github.io/data-model/1.2/DNSCacheObj/DNSCacheEntryType/)|
|DNS Query|DNS Record|[DNSResourceRecordsType/Resource_Record](http://stixproject.github.io/data-model/1.2/DNSQueryObj/DNSResourceRecordsType/)|
|DNS Record|URI|[DNSRecordObjectType/Domain_Name](http://stixproject.github.io/data-model/1.2/DNSRecordObj/DNSRecordObjectType/)|
|DNS Record|Address|[DNSRecordObjectType/IP_Address](http://stixproject.github.io/data-model/1.2/DNSRecordObj/DNSRecordObjectType/)|
|HTTP Session|Address|[HTTPRequestHeaderFieldsType](http://stixproject.github.io/data-model/1.2/HTTPSessionObj/HTTPRequestHeaderFieldsType/)|
|HTTP Session|Port|[HostFieldType/Port](http://stixproject.github.io/data-model/1.2/HTTPSessionObj/HostFieldType/)|
|HTTP Session|URI|[HostFieldType/Domain_Name](http://stixproject.github.io/data-model/1.2/HTTPSessionObj/HostFieldType/), others|
|Network Connection|HTTP Session|[Layer7ConnectionsType/HTTP_Session](http://stixproject.github.io/data-model/1.2/NetworkConnectionObj/Layer7ConnectionsType/)|
|Network Connection|DNS Query|[Layer7ConnectionsType/DNS_Query](http://stixproject.github.io/data-model/1.2/NetworkConnectionObj/Layer7ConnectionsType/)|
|Network Connection|Socket Address|[NetworkConnectionObjectType/Source_Socket_Address](http://stixproject.github.io/data-model/1.2/NetworkConnectionObj/NetworkConnectionObjectType/), [NetworkConnectionObjectType/Destination_Socket_Address](http://stixproject.github.io/data-model/1.2/NetworkConnectionObj/NetworkConnectionObjectType/)|
|Network Flow|Address|[NetflowV5FlowRecordType/Nexthop_IPv4_Addr](http://stixproject.github.io/data-model/1.2/NetFlowObj/NetflowV5FlowRecordType/), many others|
|Network Flow|Socket Address|[NetworkLayerInfoType/Src_Socket_Address](http://stixproject.github.io/data-model/1.2/NetFlowObj/NetworkLayerInfoType/), [NetworkLayerInfoType/Dest_Socket_Address](http://stixproject.github.io/data-model/1.2/NetFlowObj/NetworkLayerInfoType/)|
|Network Packet|Address|[EthernetHeaderType/Destination_MAC_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/EthernetHeaderType/), many others|
|Network Packet|Port|[TCPHeaderType/Src_Port](http://stixproject.github.io/data-model/1.2/PacketObj/TCPHeaderType/), many others|
|Network Route Entry|Address|[NetworkRouteEntryObjectType/Destination_Address](http://stixproject.github.io/data-model/1.2/NetworkRouteEntryObj/NetworkRouteEntryObjectType/), many others|
|Network Route|Network Route Entry|[NetworkRouteEntriesType/Network_Route_Entry](http://stixproject.github.io/data-model/1.2/NetworkRouteObj/NetworkRouteEntriesType/)|
|Network Socket|Socket Address|[NetworkSocketObjectType/Local_Address](http://stixproject.github.io/data-model/1.2/NetworkSocketObj/NetworkSocketObjectType/), [NetworkSocketObjectType/Remote_Address](http://stixproject.github.io/data-model/1.2/NetworkSocketObj/NetworkSocketObjectType/)|
|Network Subnet|Network Route Entry|[RoutesType/Route](http://stixproject.github.io/data-model/1.2/NetworkSubnetObj/RoutesType/)|
|Process|Port|[PortListType/Port](http://stixproject.github.io/data-model/1.2/ProcessObj/PortListType/)|
|Process|Network Connection|[NetworkConnectionListType/Network_Connection](http://stixproject.github.io/data-model/1.2/ProcessObj/NetworkConnectionListType/)|
|Socket Address|Address|[SocketAddressType/IP_Address](http://stixproject.github.io/data-model/1.2/SocketAddressObj/SocketAddressObjectType/)|
|Socket Address|Hostname|[SocketAddressType/Hostname](http://stixproject.github.io/data-model/1.2/SocketAddressObj/SocketAddressObjectType/)|
|Socket Address|Port|[SocketAddressType/Port](http://stixproject.github.io/data-model/1.2/SocketAddressObj/SocketAddressObjectType/)|
|System|Address|[DHCPServerListType/DHCP_Server_Address](http://stixproject.github.io/data-model/1.2/SystemObj/DHCPServerListType/), others|
|URL History|URI|[URLHistoryEntryType/URL](http://stixproject.github.io/data-model/1.2/URLHistoryObj/URLHistoryEntryType/), others|
|Whois|URI|[WhoisObjectType/Domain_Name](http://stixproject.github.io/data-model/1.2/WhoisObj/WhoisObjectType/), others|
|Whois|Address|[WhoisObjectType/IP_Address](http://stixproject.github.io/data-model/1.2/WhoisObj/WhoisObjectType/), others|
|Windows Computer Account|Port|[KerberosServiceType/Port](http://stixproject.github.io/data-model/1.2/WinComputerAccountObj/KerberosServiceType/)|
|Windows Event|Windows Handle|[WindowsEventObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinEventObj/WindowsEventObjectType/)|
|Windows Filemapping|Windows Handle|[WindowsFilemappingObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinEventObj/WindowsEventObjectType/)|
|Windows Hook|Windows Handle|[WindowsHookObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinHookObj/WindowsHookObjectType/)|
|Windows Hook|Library|[WindowsHookObjectType/Hooking_Module](http://stixproject.github.io/data-model/1.2/WinHookObj/WindowsHookObjectType/)|
|Windows Mailslot|Windows Handle|[WindowsMailslotObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinMailslotObj/WindowsMailslotObjectType/)|
|Windows Mutex|Windows Handle|[WindowsMutexObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinMutexObj/WindowsMutexObjectType/)|
|Windows Pipe|Windows Handle|[WindowsPipeObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinPipeObj/WindowsPipeObjectType/)|
|Windows Prefetch|Windows Volume|[VolumeType/VolumeItem](http://stixproject.github.io/data-model/1.2/WinPrefetchObj/VolumeType/)
|Windows Prefetch|Device|[VolumeType/DeviceItem](http://stixproject.github.io/data-model/1.2/WinPrefetchObj/VolumeType/)
|Windows Process|Windows Handle|[WindowsProcessObjectType/Handle_List](http://stixproject.github.io/data-model/1.2/WinProcessObj/WindowsProcessObjectType/)|
|Windows Process|Memory|[MemorySectionListType/Memory_Section](http://stixproject.github.io/data-model/1.2/WinProcessObj/MemorySectionListType/)|
|Windows Process|Windows Thread|[WindowsProcessObjectType/Thread](http://stixproject.github.io/data-model/1.2/WinProcessObj/WindowsProcessObjectType/)|
|Windows Registry Key|Windows Handle|[WindowsRegistryKeyObjectType/Handle_List](http://stixproject.github.io/data-model/1.2/WinRegistryKeyObj/WindowsRegistryKeyObjectType/)|
|Windows Semaphore|Windows Handle|[WindowsSemaphoreObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinSemaphoreObj/WindowsSemaphoreObjectType/)|
|Windows System|Windows Handle|[WindowsSystemObjectType/Open_Handle_List](http://stixproject.github.io/data-model/1.2/WinSystemObj/WindowsSystemObjectType/)|
|Windows Task|Email Message|[TaskActionType/IEmailAction](http://stixproject.github.io/data-model/1.2/WinTaskObj/TaskActionType/)|
|Windows Thread|Windows Handle|[WindowsThreadObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinThreadObj/WindowsThreadObjectType/)|
|Windows Waitable Timer|Windows Handle|[WindowsWaitableTimerObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinWaitableTimerObj/WindowsWaitableTimerObjectType/)|

### Possible Refactoring

Given that explicit relationships between CybOX Objects are one of its key components, the most reasonable approach would be to remove *all* embedded Objects and allowing for relationship expression solely through Object Relationships. While this would be a significant departure from the current CybOX implementation, it would allow for the most consistent representation of relationships between CybOX Objects.

### Object-Relationship Driven Approach

There are several key components to this approach, in the way of CybOX changes:

* Removing all embedded CybOX Objects and their corresponding fields from their parent Objects.
* Defining new Object Relationships for expressing those relationships previously expressed with embedded Objects (for those that aren't capable of being expressed with the existing relationships vocabulary).
* Due to the above changes with respect to embedded Objects, refactoring any Objects that were significantly altered due to their use of embedded Objects. For example, the Socket Address Object would need to be rethought.

The upside of this approach is two-fold:

* It makes the expression of relationships between Objects much more consistent (one way of doing things)
* It reduces the dependencies between the CybOX Objects, making them easier to manage and update in the future

#### New Relationships

We propose the following notional (still a work in progress!) set of Object relationships to replace those expressed via embedded Objects. New relationships (i.e. those not existing in the current [ObjectRelationshipVocab](http://stixproject.github.io/data-model/1.2/cyboxVocabs/ObjectRelationshipVocab-1.1/)) are italicized.

|Parent Object|Embedded Object|Field(s)|Relationship|
|-------------|---------------|--------|------------|
|ARP Cache|Address|[ARPCacheEntryType/Address](http://stixproject.github.io/data-model/1.2/ARPCacheObj/ARPCacheEntryType/)|*Associated With*|
|Disk|Disk Partition|[PartitionListType/Partition](http://stixproject.github.io/data-model/1.2/DiskObj/PartitionListType/)|Contains|
|DNS Cache|DNS Record|[DNSCacheEntryType/DNS_Entry](http://stixproject.github.io/data-model/1.2/DNSCacheObj/DNSCacheEntryType/)|Contains|
|DNS Query|DNS Record|[DNSResourceRecordsType/Resource_Record](http://stixproject.github.io/data-model/1.2/DNSQueryObj/DNSResourceRecordsType/)|N/A - this depends on whether the DNS Query Object will be split up into a [Query/Response pairing](https://github.com/CybOXProject/schemas/issues/332).|
|DNS Record|URI|[DNSRecordObjectType/Domain_Name](http://stixproject.github.io/data-model/1.2/DNSRecordObj/DNSRecordObjectType/)|*Associated With*|
|DNS Record|Address|[DNSRecordObjectType/IP_Address](http://stixproject.github.io/data-model/1.2/DNSRecordObj/DNSRecordObjectType/)|*Associated With*|
|HTTP Session|Address|[HTTPRequestHeaderFieldsType](http://stixproject.github.io/data-model/1.2/HTTPSessionObj/HTTPRequestHeaderFieldsType/)|**TBD** [1]|
|HTTP Session|Port|[HostFieldType/Port](http://stixproject.github.io/data-model/1.2/HTTPSessionObj/HostFieldType/)|**TBD** [1]|
|HTTP Session|URI|[HostFieldType/Domain_Name](http://stixproject.github.io/data-model/1.2/HTTPSessionObj/HostFieldType/), others|**TBD** [1]|
|Network Connection|HTTP Session|[Layer7ConnectionsType/HTTP_Session](http://stixproject.github.io/data-model/1.2/NetworkConnectionObj/Layer7ConnectionsType/)|*Part Of*|
|Network Connection|DNS Query|[Layer7ConnectionsType/DNS_Query](http://stixproject.github.io/data-model/1.2/NetworkConnectionObj/Layer7ConnectionsType/)|*Part Of*|
|Network Connection|Socket Address|[NetworkConnectionObjectType/Source_Socket_Address](http://stixproject.github.io/data-model/1.2/NetworkConnectionObj/NetworkConnectionObjectType/), [NetworkConnectionObjectType/Destination_Socket_Address](http://stixproject.github.io/data-model/1.2/NetworkConnectionObj/NetworkConnectionObjectType/)|*Source Of*/*Destination Of*|
|Network Route Entry|Address|[NetworkRouteEntryObjectType/Destination_Address](http://stixproject.github.io/data-model/1.2/NetworkRouteEntryObj/NetworkRouteEntryObjectType/), many others|*Destination Of*/*Origin Of*/*Netmask Of*/*Gateway Of*|
|Network Route|Network Route Entry|[NetworkRouteEntriesType/Network_Route_Entry](http://stixproject.github.io/data-model/1.2/NetworkRouteObj/NetworkRouteEntriesType/)|Contains|
|Network Socket|Socket Address|[NetworkSocketObjectType/Local_Address](http://stixproject.github.io/data-model/1.2/NetworkSocketObj/NetworkSocketObjectType/), [NetworkSocketObjectType/Remote_Address](http://stixproject.github.io/data-model/1.2/NetworkSocketObj/NetworkSocketObjectType/)|*Bound To*, *Destination Of*|
|Network Subnet|Network Route Entry|[RoutesType/Route](http://stixproject.github.io/data-model/1.2/NetworkSubnetObj/RoutesType/)|Contains|
|Process|Port|[PortListType/Port](http://stixproject.github.io/data-model/1.2/ProcessObj/PortListType/)|**TBD** [1]|
|Process|Network Connection|[NetworkConnectionListType/Network_Connection](http://stixproject.github.io/data-model/1.2/ProcessObj/NetworkConnectionListType/)|*Initiated*|
|Socket Address|Address|[SocketAddressType/IP_Address](http://stixproject.github.io/data-model/1.2/SocketAddressObj/SocketAddressObjectType/)|**TBD** [2]|
|Socket Address|Hostname|[SocketAddressType/Hostname](http://stixproject.github.io/data-model/1.2/SocketAddressObj/SocketAddressObjectType/)|**TBD** [2]|
|Socket Address|Port|[SocketAddressType/Port](http://stixproject.github.io/data-model/1.2/SocketAddressObj/SocketAddressObjectType/)|**TBD** [2]|
|System|Address|[DHCPServerListType/DHCP_Server_Address](http://stixproject.github.io/data-model/1.2/SystemObj/DHCPServerListType/), others|**TBD** [1]|
|URL History|URI|[URLHistoryEntryType/URL](http://stixproject.github.io/data-model/1.2/URLHistoryObj/URLHistoryEntryType/), others|*Associated With*|
|Whois|URI|[WhoisObjectType/Domain_Name](http://stixproject.github.io/data-model/1.2/WhoisObj/WhoisObjectType/), others|*Associated With*|
|Whois|Address|[WhoisObjectType/IP_Address](http://stixproject.github.io/data-model/1.2/WhoisObj/WhoisObjectType/), others|*Associated With*|
|Windows Computer Account|Port|[KerberosServiceType/Port](http://stixproject.github.io/data-model/1.2/WinComputerAccountObj/KerberosServiceType/)|**TBD** [1]|
|Windows Event|Windows Handle|[WindowsEventObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinEventObj/WindowsEventObjectType/)|*Referenced By*|
|Windows Filemapping|Windows Handle|[WindowsFilemappingObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinEventObj/WindowsEventObjectType/)|*Referenced By*|
|Windows Hook|Windows Handle|[WindowsHookObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinHookObj/WindowsHookObjectType/)|*Referenced By*|
|Windows Hook|Library|[WindowsHookObjectType/Hooking_Module](http://stixproject.github.io/data-model/1.2/WinHookObj/WindowsHookObjectType/)|*Defined In*|
|Windows Mailslot|Windows Handle|[WindowsMailslotObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinMailslotObj/WindowsMailslotObjectType/)|*Referenced By*|
|Windows Mutex|Windows Handle|[WindowsMutexObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinMutexObj/WindowsMutexObjectType/)|*Referenced By*|
|Windows Pipe|Windows Handle|[WindowsPipeObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinPipeObj/WindowsPipeObjectType/)|*Referenced By*|
|Windows Prefetch|Windows Volume|[VolumeType/VolumeItem](http://stixproject.github.io/data-model/1.2/WinPrefetchObj/VolumeType/)|*Executed From*|
|Windows Prefetch|Device|[VolumeType/DeviceItem](http://stixproject.github.io/data-model/1.2/WinPrefetchObj/VolumeType/)|*Executed From*|
|Windows Process|Windows Handle|[WindowsProcessObjectType/Handle_List](http://stixproject.github.io/data-model/1.2/WinProcessObj/WindowsProcessObjectType/)|Used|
|Windows Process|Memory|[MemorySectionListType/Memory_Section](http://stixproject.github.io/data-model/1.2/WinProcessObj/MemorySectionListType/)|Used|
|Windows Process|Windows Thread|[WindowsProcessObjectType/Thread](http://stixproject.github.io/data-model/1.2/WinProcessObj/WindowsProcessObjectType/)|Created|
|Windows Registry Key|Windows Handle|[WindowsRegistryKeyObjectType/Handle_List](http://stixproject.github.io/data-model/1.2/WinRegistryKeyObj/WindowsRegistryKeyObjectType/)|*Referenced By*|
|Windows Semaphore|Windows Handle|[WindowsSemaphoreObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinSemaphoreObj/WindowsSemaphoreObjectType/)|*Referenced By*|
|Windows System|Windows Handle|[WindowsSystemObjectType/Open_Handle_List](http://stixproject.github.io/data-model/1.2/WinSystemObj/WindowsSystemObjectType/)|*Referenced By*|
|Windows Thread|Windows Handle|[WindowsThreadObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinThreadObj/WindowsThreadObjectType/)|*Referenced By*|
|Windows Waitable Timer|Windows Handle|[WindowsWaitableTimerObjectType/Handle](http://stixproject.github.io/data-model/1.2/WinWaitableTimerObj/WindowsWaitableTimerObjectType/)|*Referenced By*|

**[1]** This relationship is between a nested property of an Object and another Object - we need to determine how to best deal with such relationships, which could involve changes to the relationship structure.

**[2]** Given that the Socket Address is really a container for other Objects, it will need to be refactored to work with this approach.

#### Potential Downsides

There exist some downsides to this approach:

 * This would move the semantics that exist between certain Object relationships from the Objects themselves into Object Relationships, potentially leading to loss of accuracy in relationship expression. However, this is something that can likely be resolved through proper naming of Object Relationships and additional documentation.
 * This would place an additional burden on the CybOX content producer to understand how to construct relationships
 * This will substantially increase the size of the Object Relationship Vocabulary, also placing a burden on the content producer to understand which relationships are valid between which objects. However, this second issue is something that can likely be resolved through proper documentation. 