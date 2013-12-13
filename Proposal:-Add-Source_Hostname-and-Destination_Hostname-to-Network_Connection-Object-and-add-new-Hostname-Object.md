**Status**: Open  
**Comment Period Closes**: TBD  
**Affects Backwards Compatibility**: No  
**Relevant Issue**: https://github.com/CybOXProject/schemas/issues/28

#### Background Information
This proposal concerns the ability to characterize either end of a network connection using a Hostname rather than or in addition to an address. CybOX currently lacks any such capability.


#### Proposal
Create a new `Hostname` Object with a `Hostname_Value` element for capturing the hostname, a `Naming_System` element for specifying the relevant naming system (DNS, NIS, NetBIOS, etc.), and an `is_domain_name` attribute for specifying if the hostname in the `Hostname_Value` field is also a domain name.

Add two new optional elements to `NetworkConnectionObjectType`, one called `Source_Hostname` of the new `HostnameObjectType` to specify the Hostname of the initiating host of the network connection and one called `Destination_Hostname` of the new `HostnameObjectType` to specify the Hostname of the target host of the network connection.

The new `HostnameObjectType` makes the additions to `NetworkConnectionObjectType` well-structured and may be useful in other constructs in addition to providing an ability to specify an atomic Hostname on its own.

The addition of the new `Source_Hostname` and `Destination_Hostname` elements in addition to `Source_Socket_Address` and `Destination_Socket_Address` will enable flexibility to specify either end of a network connection by specifying the host using Hostname (including Domain names that are also host names), by address or by combination of Hostname and address.




An example of a simple network connection using the current address capability could look like the following:
```xml
<cybox:Observable>
	<cybox:Object>
            <cybox:Properties xsi:type="NetworkConnectionObj:NetworkConnectionObjectType">
                <NetworkConnectionObj:Destination_Socket_Address>
                    <SocketAddressObj:IP_Address category="ipv4-addr">
                        <AddressObj:Address_Value>198.49.123.10</AddressObj:Address_Value>
                    </SocketAddressObj:IP_Address>
                    <SocketAddressObj:Port>
                        <PortObj:Port_Value>80</PortObj:Port_Value>
                    </SocketAddressObj:Port>
                </NetworkConnectionObj:Destination_Socket_Address>
            </cybox:Properties>
        </cybox:Object>
</cybox:Observable>
```

An example of a simple network connection using just the proposed added hostname capability could look like the following:
```xml
<cybox:Observable>
	<cybox:Object>
            <cybox:Properties xsi:type="NetworkConnectionObj:NetworkConnectionObjectType">
                <NetworkConnectionObj:Destination_Hostname is_domain_name="True">
			<HostnameObj:Hostname_Value>foo.acme.com</HostnameObj:Hostname_Value>
			<HostnameObj:Naming_System>DNS</HostnameObj:Naming_System>
		</NetworkConnectionObj:Destination_Hostname>
            </cybox:Properties>
        </cybox:Object>
</cybox:Observable>
```

An example of a more detailed network connection specifying both address and hostname for both ends of the connection could look like the following:
```xml
<cybox:Observable>
	<cybox:Object>
            <cybox:Properties xsi:type="NetworkConnectionObj:NetworkConnectionObjectType">
                <NetworkConnectionObj:Layer3_Protocol datatype="string">IPv4</NetworkConnectionObj:Layer3_Protocol>
                <NetworkConnectionObj:Layer4_Protocol datatype="string">TCP</NetworkConnectionObj:Layer4_Protocol>

                <NetworkConnectionObj:Source_Socket_Address>
                    <SocketAddressObj:IP_Address category="ipv4-addr">
                        <AddressObj:Address_Value>192.168.1.15</AddressObj:Address_Value>
                    </SocketAddressObj:IP_Address>
                    <SocketAddressObj:Port>
                        <PortObj:Port_Value>5525</PortObj:Port_Value>
                    </SocketAddressObj:Port>
                </NetworkConnectionObj:Source_Socket_Address>
                <NetworkConnectionObj:Source_Hostname is_domain_name="True">
			<HostnameObj:Hostname_Value>jsmithlaptop.acme.com</HostnameObj:Hostname_Value>
			<HostnameObj:Naming_System>DNS</HostnameObj:Naming_System>
		</NetworkConnectionObj:Source_Hostname>

                <NetworkConnectionObj:Destination_Socket_Address>
                    <SocketAddressObj:IP_Address category="ipv4-addr">
                        <AddressObj:Address_Value>198.49.123.10</AddressObj:Address_Value>
                    </SocketAddressObj:IP_Address>
                    <SocketAddressObj:Port>
                        <PortObj:Port_Value>80</PortObj:Port_Value>
                    </SocketAddressObj:Port>
                </NetworkConnectionObj:Destination_Socket_Address>
                <NetworkConnectionObj:Destination_Hostname is_domain_name="True">
			<HostnameObj:Hostname_Value>apollo35.malicious.org</HostnameObj:Hostname_Value>
			<HostnameObj:Naming_System>DNS</HostnameObj:Naming_System>
		</NetworkConnectionObj:Destination_Hostname>
            </cybox:Properties>
        </cybox:Object>
    </cybox:Observable>
```



#### Impact
There is no expected compatibility impact. These changes record additional information beyond what was possible to represent in previous versions of CybOX. Because the fields are optional, both producers and consumers who are not interested in the information contained in this field may ignore it.


#### Requested Feedback
1. Is there value in adding a new Hostname Object?
2. Is the set of fields outlined for the Hostname Object adequate?
3. Is there value in adding the capability to specify hostnames for either end of a network connection?
4. Are the proposed additional fields for NetworkConnectionObjectType adequate for this purpose?
