### Issue Description

One of the biggest existing issues with CybOX that leads to multiple ways of producing semantically identical content is with regards to the inconsistent design around how CybOX Objects are related. What this boils down to that there are two different ways that CybOX Objects can be related - directly inside of another Object, or via an explicit Object Relationship. 

To help illustrate, here are examples of existing implementations of each approach:

* Direct embedding: For characterizing the partitions that exist on a disk, the [Disk Object](http://cybox.mitre.org/language/version2.1/xsddocs/objects/Disk_Object.html) imports and uses the [Disk Partition Object](http://cybox.mitre.org/language/version2.1/xsddocs/objects/Disk_Partition_Object.html) in its `Partition_List` field.
* Object relationships: Using the [Process Object](http://cybox.mitre.org/language/version2.1/xsddocs/objects/Process_Object.html) to characterize processes that were spawned by or parents of an existing process, one must an Object Relationship with values of `Child_Of` and `Parent_Of`, respectively. There is no field with an embedded Object for this purpose.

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

User B is more familiar with CybOX Object Relationships, and seeing that the `Partition_List` field is optional, choose to use an Object Relationship (with a "Contains" value), which is completely valid per the CybOX schema.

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

Given that Object Relationships can be defined for ANY Object, this issue is really scoped around the CybOX Objects that embed other Objects. Accordingly, the diagram below helps illustrate this (as of CybOX v2.1) - each dashed arrow (- -  - >) represents an Object that embeds another in one of its fields.

![Embedded CybOX Objects](http://cyboxproject.github.io/cybox3.0/cybox_object_imports.png)

The table below provides more detail about each embedded object:

|Parent Object|Embedded Object|Field(s)|
|-------------|---------------|--------|
|ARP Cache|Address|[ARPCacheEntryType/Address](http://stixproject.github.io/data-model/1.2/ARPCacheObj/ARPCacheEntryType/)|
|Disk|Disk Partition|[PartitionListType/Partition](http://stixproject.github.io/data-model/1.2/DiskObj/PartitionListType/)|
|DNS Cache|DNS Record|[DNSCacheEntryType/DNS_Entry](http://stixproject.github.io/data-model/1.2/DNSCacheObj/DNSCacheEntryType/)
|DNS Query|DNS Record|[DNSResourceRecordsType/Resource_Record](http://stixproject.github.io/data-model/1.2/DNSQueryObj/DNSResourceRecordsType/)
|DNS Record|URI|[DNSRecordObjectType/Domain_Name](http://stixproject.github.io/data-model/1.2/DNSRecordObj/DNSRecordObjectType/)
|DNS Record|Address|[DNSRecordObjectType/IP_Address](http://stixproject.github.io/data-model/1.2/DNSRecordObj/DNSRecordObjectType/)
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

Given that explicit relationships between CybOX are one of its key components, there are two possible solutions to making their representation and expression more consistent:

1. Removing *all* embedded Objects and allowing for relationship expression solely through Object Relationships.
2. A hybrid approach, where a few select Objects are still related by being embedded, while the vast majority are related through explicit Object Relationships.

Our current preference is option 2, the hybrid approach, as we feel that option 1 would make certain common relationships excessively verbose without much benefit in the way of added consistency, and would also make certain objects empty when defined. For instance, imagine needing to relate an IP Address as part of a Socket Address:

```json
{ 
  "objects":[{"id":"object-1", 
              "type":"IPAddress", 
              "value":"192.168.0.1"},
             {"id":"object-2", 
              "type":"SocketAddress"}],
  "relationships":[{"id":"relationship-1", 
                    "source":"object-2", 
                    "target":"object-1", 
                    "value":"hasAddress"}]
}

```

#### Hybrid Approach
The goal of the hybrid approach is to relate CybOX Objects exclusively using Object Relationships, with the exception of a few commonly used/related Objects which will remain embedded. Based on the existing set of embedded Objects, the following rationale would be reasonable:

* Any "atomic" Objects that are currently embedded will remain embedded. These are exclusively networking-related and include the following:
   * Address
   * URI
   * Port
   * Socket Address
   * Hostname
   * Domain Name
* All other Objects (with **some exceptions** - see below) that are currently embedded would be related through newly defined Object Relationships, and their existing usage and corresponding fields would be deprecated.
    * Exceptions/corner cases would include places where the semantics of a relationship would be lost or degraded if defined solely through an Object Relationship. For instance, the Windows Task Object may have multiple task "items", each of which may generate an Email Message. It would be difficult to accurately relate multiple such Email Messages to their corresponding task item(s) without vastly complicating the Object Relationship structure.
* Any new Objects defined in the future will follow this above pattern.

Accordingly, this would result in the following set of embedded Objects:

![Refactored Embedded Objects](http://cyboxproject.github.io/cybox3.0/cybox_object_imports_refactored.png)

#### New Relationships

We propose the following notional set of Object relationships to replace those expressed via embedded Objects. New relationships (i.e. those not existing in the current [ObjectRelationshipVocab](http://stixproject.github.io/data-model/1.2/cyboxVocabs/ObjectRelationshipVocab-1.1/)) are italicized.

|Parent Object|Embedded Object|Field(s)|Relationship|
|-------------|---------------|--------|------------|
|Disk|Disk Partition|[PartitionListType/Partition](http://stixproject.github.io/data-model/1.2/DiskObj/PartitionListType/)|Contains|
|DNS Cache|DNS Record|[DNSCacheEntryType/DNS_Entry](http://stixproject.github.io/data-model/1.2/DNSCacheObj/DNSCacheEntryType/)|Contains|
|DNS Query|DNS Record|[DNSResourceRecordsType/Resource_Record](http://stixproject.github.io/data-model/1.2/DNSQueryObj/DNSResourceRecordsType/)|N/A - this depends on whether the DNS Query Object will be split up into a [Query/Response pairing](https://github.com/CybOXProject/schemas/issues/332).|
|Network Connection|HTTP Session|[Layer7ConnectionsType/HTTP_Session](http://stixproject.github.io/data-model/1.2/NetworkConnectionObj/Layer7ConnectionsType/)|*Part Of*|
|Network Connection|DNS Query|[Layer7ConnectionsType/DNS_Query](http://stixproject.github.io/data-model/1.2/NetworkConnectionObj/Layer7ConnectionsType/)|*Part Of*|
|Network Route|Network Route Entry|[NetworkRouteEntriesType/Network_Route_Entry](http://stixproject.github.io/data-model/1.2/NetworkRouteObj/NetworkRouteEntriesType/)|Contains|
|Network Subnet|Network Route Entry|[RoutesType/Route](http://stixproject.github.io/data-model/1.2/NetworkSubnetObj/RoutesType/)|Contains|
|Process|Network Connection|[NetworkConnectionListType/Network_Connection](http://stixproject.github.io/data-model/1.2/ProcessObj/NetworkConnectionListType/)|*Initiated*|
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

#### Potential Downsides

The upside of this approach is two-fold:

* It makes the expression of relationships between Objects much more consistent (one way of doing things)
* It reduces the dependencies in the CybOX Objects, making them easier to manage and update in the future

However, there are downsides as well - the biggest of which is that this could substantially increase the size of the Object Relationship Vocabulary. This would therefore place an additional burden on the CybOX content producer to understand how to construct relationships between Objects and also the appropriate vocabulary terms that may be used between specific types of Objects. However, this second issue is something that can likely be resolved through proper documentation. 