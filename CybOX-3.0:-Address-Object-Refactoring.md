### Issue Description

The existing [Address Object](http://stixproject.github.io/data-model/1.2/AddressObj/AddressObjectType/) in CybOX is very abstract, and supports the capture of a wide variety of network addresses (IPv4, IPv6, MAC, ATM, Email, etc.). This can cause ambiguity in address expression, such as an email address with an "address_type" value of "ipv4". Likewise, it means that fields in other CybOX Objects that make use of this Object are not constrained to a particular type of address, leading to issues of semantic accuracy (see below).

### Existing Address Object Usage
The existing Address Object is currently used in the following places, thus notionally allowing any type of address supported by the Object to be used. Ideally, these fields should be restricted to a specific type or types of address in order to be semantically accurate, as noted below.

|Object|Field|Necessary Restriction|
|------|-----|--------|
|ARP Cache|[IP_Address](http://stixproject.github.io/data-model/1.2/ARPCacheObj/ARPCacheEntryType/)|Should be restricted to an IPv4/IPv6 address.|
|DNS Record|[IP_Address](http://stixproject.github.io/data-model/1.2/DNSRecordObj/DNSRecordObjectType/)|Should be restricted to an IPv4/IPv6 address.|
|Email Message|[From](http://stixproject.github.io/data-model/1.2/EmailMessageObj/EmailHeaderType/)|Should be restricted to an email address.|
|Email Message|[Sender](http://stixproject.github.io/data-model/1.2/EmailMessageObj/EmailHeaderType/)|Should be restricted to an email address.|
|Email Message|[Reply_To](http://stixproject.github.io/data-model/1.2/EmailMessageObj/EmailHeaderType/)|Should be restricted to an email address.|
|Email Message|[X_Originating_IP](http://stixproject.github.io/data-model/1.2/EmailMessageObj/EmailHeaderType/)|Should be restricted to an IPv4/IPv6 address.|
|Email Message|[Recipient](http://stixproject.github.io/data-model/1.2/EmailMessageObj/EmailRecipientsType/)|Should be restricted to an email address.|
|HTTP Session|[From](http://stixproject.github.io/data-model/1.2/HTTPSessionObj/HTTPRequestHeaderFieldsType/)|Should be restricted to an IPv4/IPv6 address.|
|Network Flow|[Nexthop_IPv4_Addr](http://stixproject.github.io/data-model/1.2/NetFlowObj/NetflowV5FlowRecordType/)|Should be restricted to an IPv4 address.|
|Network Flow|[Router_Next_Hop_IP](http://stixproject.github.io/data-model/1.2/NetFlowObj/SiLKRecordType/)|Should be restricted to an IPv4/IPv6 address.|
|Network Flow|[Vlan_ID_MAC_Addr](http://stixproject.github.io/data-model/1.2/NetFlowObj/YAFFlowType/)|Should be restricted to a MAC address.|
|Network Flow|[Reverse_Vlan_ID_MAC_Addr](http://stixproject.github.io/data-model/1.2/NetFlowObj/YAFReverseFlowType/)|Should be restricted to a MAC address.|
|Network Packet|[Destination_MAC_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/EthernetHeaderType/)|Should be restricted to a MAC address.|
|Network Packet|[Source_MAC_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/EthernetHeaderType/)|Should be restricted to a MAC address.|
|Network Packet|[Sender_Hardware_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/ARPType/)|Should be restricted to a MAC address.|
|Network Packet|[Sender_Protocol_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/ARPType/)|Should be restricted to an IPv4/IPv6 address.|
|Network Packet|[Recip_Hardware_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/ARPType/)|Should be restricted to a MAC address.|
|Network Packet|[Recip_Protocol_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/ARPType/)|Should be restricted to an IPv4/IPv6 address.|
|Network Packet|[Target_IPv6_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/NeighborSolicitationType/)|Should be restricted to an IPv6 address.|
|Network Packet|[Target_IPv6_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/NeighborAdvertisementType/)|Should be restricted to an IPv6 address.|
|Network Packet|[Target_IPv6_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/RedirectType/)|Should be restricted to an IPv6 address.|
|Network Packet|[Dest_IPv6_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/RedirectType/)|Should be restricted to an IPv6 address.|
|Network Packet|[Link_Layer_MAC_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/NDPLinkAddrType/)|Should be restricted to a MAC address.|
|Network Packet|[Src_IPv4_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/IPv4HeaderType/)|Should be restricted to an IPv4 address.|
|Network Packet|[Dest_IPv4_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/IPv4HeaderType/)|Should be restricted to an IPv4 address.|
|Network Packet|[Src_IPv6_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/IPv6HeaderType/)|Should be restricted to an IPv6 address.|
|Network Packet|[Dest_IPv6_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/IPv6HeaderType/)|Should be restricted to an IPv6 address.|
|Network Packet|[IP_Address](http://stixproject.github.io/data-model/1.2/PacketObj/ICMPv4RedirectMessageType/)|Should be restricted to an IPv4 address.|
|Network Packet|[Address_Mask](http://stixproject.github.io/data-model/1.2/PacketObj/ICMPv4AddressMaskRequestType/)|Should be restricted to an IPv4 address.|
|Network Packet|[Address_Mask](http://stixproject.github.io/data-model/1.2/PacketObj/ICMPv4AddressMaskReplyType/)|Should be restricted to an IPv4 address.|
|Network Packet|[IPv6_Addr](http://stixproject.github.io/data-model/1.2/PacketObj/PrefixType/)|Should be restricted to an IPv6 address.|
|Network Route Entry|[Destination_Address](http://stixproject.github.io/data-model/1.2/NetworkRouteEntryObj/NetworkRouteEntryObjectType/)|Should be restricted to an IPv4/IPv6 address.|
|Network Route Entry|[Origin](http://stixproject.github.io/data-model/1.2/NetworkRouteEntryObj/NetworkRouteEntryObjectType/)|Should be restricted to an IPv4/IPv6 address.|
|Network Route Entry|[Netmask](http://stixproject.github.io/data-model/1.2/NetworkRouteEntryObj/NetworkRouteEntryObjectType/)|Should be restricted to an IPv4/IPv6 address.|
|Network Route Entry|[Gateway_Address](http://stixproject.github.io/data-model/1.2/NetworkRouteEntryObj/NetworkRouteEntryObjectType/)|Should be restricted to an IPv4/IPv6 address.|
|Socket Address|[IP_Address](http://stixproject.github.io/data-model/1.2/SocketAddressObj/SocketAddressObjectType/)|Should be restricted to an IPv4/IPv6 address.|
|System|[IP_Gateway_Address](http://stixproject.github.io/data-model/1.2/SystemObj/IPGatewayListType/)|Should be restricted to an IPv4/IPv6 address.|
|System|[IP_Address](http://stixproject.github.io/data-model/1.2/SystemObj/IPInfoType/)|Should be restricted to an IPv4/IPv6 address.|
|System|[Subnet_Mask](http://stixproject.github.io/data-model/1.2/SystemObj/IPInfoType/)|Should be restricted to an IPv4/IPv6 address.|
|System|[DHCP_Server_Address](http://stixproject.github.io/data-model/1.2/SystemObj/DHCPServerListType/)|Should be restricted to an IPv4/IPv6 address.|
|WHOIS|[IP_Address](http://stixproject.github.io/data-model/1.2/WhoisObj/WhoisObjectType/)|Should be restricted to an IPv4/IPv6 address.|
|WHOIS|[Email_Address](http://stixproject.github.io/data-model/1.2/WhoisObj/WhoisContactType/)|Should be restricted to an email address.|
|WHOIS|[Email_Address](http://stixproject.github.io/data-model/1.2/WhoisObj/WhoisRegistrarInfoType/)|Should be restricted to an email address.|

### Refactoring - New Objects

Based on the requirements for characterizing network addresses derived from the existing CybOX Objects (as described above), it's clear that we require Objects that can characterize the following:

* IPv4 Addresses
* IPv6 Addresses
* IPv4 OR IPv6 Addresses
* MAC Addresses
* Email Addresses

Accordingly, we propose the deprecation of the existing Address Object and the creation of the following Objects. There are two options with regards to structuring the capture of IP Addresses:

* Option 1: defining separate IPv4 and IPv6 Address Objects, and a more general IP Address Object that makes use of them. 
    * The benefit to this approach is that IPv4 and IPv6 addresses are less verbose when captured by themselves (they use only a single field)
    * The overarching IP Address Object has a more complex structure and would have to be updated each time a new IP version is defined (though this is unlikely anytime soon!).
* Option 2: defining a base IP Address Object that is then extended by the specific IPv4 and IPv6 Address Objects. 
    * This is closer to the classical object-oriented modeling approach, and the primary benefit is that all IP Addresses would have the same structure, whether they're used to capture IPv4 and IPv6, or just a single type. 
    * The downside is that this structure is more verbose as it necessitates having a separate "version" field to specify the version of IP address being captured, and that this makes the logic for the IPv4 and IPv6 Objects more complicated because this field must be restricted to a specific value.

#### IP Address Object - Option 1
A general IP address object that supports capturing either IPv4 or IPv6 addresses and netmasks. This Object will import and use the IPv4 Address Object and IPv6 Address Object to represent a logical OR between an IPv4 address and IPv6 address.

*Notional Implementation*

**IPAddressObject**

|Field Name|Type|Description|
|----|----|-----------|
|ip_address|IPAddress|A single IPv4 or IPv6 address value.|

**IPAddress**

|Field Name|Type|Description|
|----|----|-----------|
|ipv4_address|IPv4AddressObject|A single IPv4 address value. This field OR the ipv6_address field may be used (not both).|
|ipv6_address|IPv6AddressObject|A single IPv6 address value. This field OR the ipv4_address field may be used (not both).|

##### Examples

```json
{
    "ip_address" : {"ipv6_address" : "FE80:0000:0000:0000:0202:B3FF:FE1E:8329/128"}
}
```

#### IPv4 Address Object - Option 1
Supports capturing ONLY IPv4 addresses and netmasks. 

*Notional Implementation*

**IPv4AddressObject**

|Field Name|Type|Description|Accepted Syntax|
|----|----|-----------|---------------|
|ipv4_address|string|A single IPv4 address value.|CIDR|

##### Examples

```json
{
    "ipv4_address" : "192.168.1.1/32"
}
```

#### IPv6 Address Object - Option 1
Supports capturing ONLY IPv6 addresses and netmasks. 

*Notional Implementation*

**IPv6AddressObject**

|Field Name|Type|Description|Accepted Syntax|
|----|----|-----------|---------------|
|ipv6_address|string|A single IPv6 address value.|CIDR|

##### Examples

```json
{
    "ipv6_address" : "FE80:0000:0000:0000:0202:B3FF:FE1E:8329/128"
}
```

#### IP Address Object - Option 2
A general IP address object that supports capturing either IPv4 or IPv6 addresses and netmasks. This Object defines a base IP Address type that is then extended by specific IP versions.

*Notional Implementation*

**IPAddressObject**

|Field Name|Type|Description|
|----|----|-----------|
|ip_address|string|A single IP Address value.|
|version|IPVersionEnum|The version of IP Address captured in the ip_address field.|

**IPVersionEnum**

|Value|Description|
|-----|-----------|
|ipv4|Internet Protocol (IP) version 4.|
|ipv6|Internet Protocol (IP) version 6.|

##### Examples

```json
{   
    "ip_address" : "FE80:0000:0000:0000:0202:B3FF:FE1E:8329/128",
    "version" : "ipv6"
}
```

#### IPv4 Address Object - Option 2
Supports capturing ONLY IPv4 addresses and netmasks. A restriction on the IP Address Object.

*Notional Implementation*

**IPv4AddressObject**

|Field Name|Type|Description|Accepted Syntax|
|----|----|-----------|---------------|
|ip_address|string|A single IPv4 address value.|CIDR|
|version|restricted to "ipv4"|n/a|n/a|

##### Examples

```json
{
    "ip_address" : "192.168.1.1/32",
    "version" : "ipv4"
}
```

#### IPv6 Address Object - Option 2
Supports capturing ONLY IPv6 addresses and netmasks. A restriction on the IP Address Object.

*Notional Implementation*

**IPv6AddressObject**

|Field Name|Type|Description|Accepted Syntax|
|----|----|-----------|---------------|
|ip_address|string|A single IPv6 address value.|CIDR|
|version|restricted to "ipv6"|n/a|n/a|

##### Examples

```json
{
    "ip_address" : "FE80:0000:0000:0000:0202:B3FF:FE1E:8329/128",
    "version" : "ipv6"
}
```

#### MAC Address Object
Supports capturing ONLY MAC addresses.

*Notional Implementation*

**MACAddressObject**

|Field Name|Type|Description|Accepted Syntax|
|----|----|-----------|---------------|
|mac_address|string|A single MAC address value.|MAC-48 (hyphen delimited)|

##### Examples

```json
{
    "mac_address" : "01-23-45-67-89-ab-cd-ef"
}
```

#### Email Address Object
Supports capturing ONLY email addresses.

*Notional Implementation*

**EmailAddressObject**

|Field Name|Type|Description|Accepted Syntax|
|----|----|-----------|---------------|
|email_address|string|A single email address value.|Full (local + domain)|

##### Examples

```json
{
    "email_address" : "bruce@batman.org"
}
```

#### Other Address Objects

Besides those mentioned above, the existing Address Object supports characterizing the following types of addresses:

* ASN
* ATM
* IPv4 Netmask
* IPv6 Netmask

Accordingly, the question stands as to whether we should create new Objects for these address types. This revolves primarily around netmasks; the AS Object already captures AS numbers, and the likelihood of ATM addresses being exchanged using CybOX seems very low (though let us know if we're wrong!). 

Given that a netmask is implicit in CIDR notation, this may not be necessary; it's also worth considering if netmasks are ever characterized and exchanged in a standalone capacity, or only as part of another Object (which is already the case in several CybOX Objects). 

### Impact

The direct impact of implementing this proposal is that the Address Object would be deprecated, several new Objects would be created, and accordingly each Object that currently uses the Address Object would need to updated to use the newly created Objects. Also, any existing use of the Address Object in Indicator sharing implementations (i.e. using STIX) would have to be updated to use one or more of the new address-related Objects.