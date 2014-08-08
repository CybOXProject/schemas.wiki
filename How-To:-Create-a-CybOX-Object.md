# Overview
The "How To: Create a Cybox Object" wiki is intended to explore the process of creating a CybOX Object for the characterization of cyber observable data outside the scope of the current [CybOX Object set](https://github.com/CybOXProject/schemas/wiki/Defined-Objects). It should be noted that the concept of a CybOX Object referred to here is more specifically a set of schema-defined properties that can be used to characterize a given object in the cyber domain.

Though it is assumed that by undertaking the task of creating a CybOX Object the reader has some proficiency in both the CybOX Language and XML Schema, this wiki will touch on background concepts and conventions including [XML Schema authoring](#xml-considerations), [CybOX Language design patterns](#cybox-language-design-patterns) and instructions for [implementation](#implementation) of CybOX Objects in instance data.

Please look to the [Further Reading](#further-reading) section for CybOX Language and XML Schema authoring resources.

Jump straight to the [Object Creation](#object-creation) section if you are already familiar with XML Schema and CybOX Language design patterns and concepts.

# Background Concepts
Before creating a CybOX Object an author will need to have familiarity with XML Schema and the CybOX Language. This section introduces some of the concepts an author will need to be aware of when creating a CybOX Object.

## CybOX XML Schema Data Types
The [CybOX Common schema](https://github.com/CybOXProject/schemas/blob/master/cybox_common.xsd) defines several constructs that can and should be leveraged when creating CybOX Objects (e.g., a file on disk or network packet) as a whole or individual Object Properties (e.g., a filename or TCP Header checksum).

### Object Base Data Type: ObjectPropertiesType
The `ObjectPropertiesType` is an abstract type defined in the [CybOX Common schema](https://github.com/CybOXProject/schemas/blob/master/cybox_common.xsd) which serves as the base type for all CybOX Objects (e.g., `AddressObjectType`, `FileObjectType`, etc.). Extension of `ObjectPropertiesType` can be done either [directly](#direct-extension-of-objectpropertiestype) or [indirectly](#indirect-extension-of-objectpropertiestype).

By extending from `ObjectPropertiesType` a CybOX Object can be plugged into any field that is of type `ObjectPropertiesType`. This includes the `Properties` field, which is a field found on the CybOX Core schema `ObjectType`.

#### Direct Extension of ObjectPropertiesType
Many CybOX Objects directly extend the `ObjectPropertiesType` which serves as the root base type for all CybOX Objects. The following XML snippet shows how the `FileObjectType` directly extends from the base `ObjectPropertiesType`.

```xml
<xs:complexType name="FileObjectType">
    <xs:complexContent>
        <xs:extension base="cyboxCommon:ObjectPropertiesType">
            <!-- SNIP -->
        </xs:extension>
    </xs:complexContent>
</xs:complexType>
```

#### Indirect Extension of ObjectPropertiesType
The CybOX Language is designed to promote [Object reuse](#cybox-object-reuse) so as to facilitate consistent methods for the characterization of cyber observable information. One method of CybOX Object reuse is Object extension wherein a CybOX Object type extends not from `ObjectPropertiesType` directly, but instead from another CybOX Object. 

Through this form of extension, a CybOX Object is able to inherit properties and fields from a parent CybOX Object without having to redefine or re-implement the parent Object's structure under a new [XML namespace](#namespaces)

The following example shows how the `PDFFileObjectType` extends from `FileObjectType`.

```xml
<xs:complexType name="PDFFileObjectType">
    <xs:complexContent>
        <xs:extension base="FileObj:FileObjectType">
            <!-- SNIP -->
        </xs:extension>
    </xs:complexContent>
</xs:complextType>
```

**Note:** Each CybOX Object MUST extend from `ObjectPropertiesType`, either directly or indirectly. The example above, the `PDFFileObjectType` extended from the `FileObjectType`. Because `FileObjectType` extends from `ObjectPropertiesType`, the `PDFFileObjectType` also extends from `ObjectPropertiesType`.


### Object Property Data Types: ObjectPropertyType
The CybOX Language defines data types to be used for each Object property (e.g., a filename or a TCP header checksum). The following data types are defined within the [CybOX Common schema](https://github.com/CybOXProject/schemas/blob/master/cybox_common.xsd) to be used for capturing field data.

#### BaseObjectPropertyType
The `BaseObjectPropertyType` is a type representing a common typing foundation for the specification of a single Object Property. Properties that use this type can express multiple values by providing them using a delimiter-separated list. The default delimiter is `##comma##` and as such, use of the delimiter string in values is prohibited. Note that whitespace is preserved and so, when specifying a list of values, do not include a space following the delimiter in a list unless the first character of the next list item should, in fact, be a space.

#### IntegerObjectPropertyType
The `IntegerObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `Int`. This type will be assigned to any property of a CybOX object that should contain content of type `Integer` and enables the use of relevant metadata for the property.

#### StringObjectPropertyType
The `StringObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `String`. This type will be assigned to any property of a CybOX object that should contain content of type `String` and enables the use of relevant metadata for the property.

#### NameObjectPropertyType
The `NameObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `Name`. This type will be assigned to any property of a CybOX object that should contain content of type `Name` and enables the use of relevant metadata for the property.

#### DateObjectPropertyType
The `DateObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `Date`. This type will be assigned to any property of a CybOX object that should contain content of type `Date` and enables the use of relevant metadata for the property.

#### DateTimeObjectPropertyType
The `DateTimeObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `DateTime`. This type will be assigned to any property of a CybOX object that should contain content of type `DateTime` and enables the use of relevant metadata for the property.

#### FloatObjectPropertyType
The `FloatObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `Float`. This type will be assigned to any property of a CybOX object that should contain content of type `Float` and enables the use of relevant metadata for the property.

#### DoubleObjectPropertyType
The `DoubleObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `Double`. This type will be assigned to any property of a CybOX object that should contain content of type `Double` and enables the use of relevant metadata for the property.

#### UnsignedLongObjectPropertyType
The `UnsignedLongObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `UnsignedLong`. This type will be assigned to any property of a CybOX object that should contain content of type `UnsignedLong` and enables the use of relevant metadata for the property.

#### UnsignedIntegerObjectPropertyType
The `UnsignedIntegerObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `UnsignedInt`. This type will be assigned to any property of a CybOX object that should contain content of type `UnsignedInteger` and enables the use of relevant metadata for the property.

#### PositiveIntegerObjectPropertyType
The `PositiveIntegerObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `PositveInteger`. This type will be assigned to any property of a CybOX object that should contain content of type `PositiveInteger` and enables the use of relevant metadata for the property.

#### HexBinaryObjectPropertyType
The `HexBinaryObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `HexBinary`. This type will be assigned to any property of a CybOX object that should contain content of type `HexBinary` and enables the use of relevant metadata for the property.

#### LongObjectPropertyType
The `LongObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `Long`. This type will be assigned to any property of a CybOX object that should contain content of type `Long` and enables the use of relevant metadata for the property.

#### NonNegativeIntegerObjectPropertyType
The `NonNegativeIntegerObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `nonNegativeInteger`. This type will be assigned to any property of a CybOX object that should contain content of type `nonNegativeInteger` and enables the use of relevant metadata for the property.

#### AnyURIObjectPropertyType
The `AnyURIObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `anyURI`. This type will be assigned to any property of a CybOX object that should contain content of type `anyURI` and enables the use of relevant metadata for the property.

#### DurationObjectPropertyType
The `DurationObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `duration`. This type will be assigned to any property of a CybOX object that should contain content of type `Duration` and enables the use of relevant metadata for the property.

#### TimeObjectPropertyType
The `TimeObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `time`. This type will be assigned to any property of a CybOX object that should contain content of type `Time` and enables the use of relevant metadata for the property.

#### Base64BinaryObjectPropertyType
The `Base64BinaryObjectPropertyType` is a type (extended from `BaseObjectPropertyType`) representing the specification of a single Object property whose core value is of type `base64Binary`. This type will be assigned to any property of a CybOX object that should contain content of type `Base64Binary` and enables the use of relevant metadata for the property.

## CybOX Object Property Requirements
Generally speaking, CybOX Object Properties (fields) are optional by design. Defining an Object property as optional is accomplished via setting `minOccurs="0"` on the field definition.

### Example
The follow example demonstrates optional Object properties via setting `minOccurs="0"` on the `Domain_Name` field found in the `WhoisObjectType`.

```xml
<xs:complexType name="WhoisObjectType">
    <xs:complexContent>
        <xs:extension base="cyboxCommon:ObjectPropertiesType">
            <xs:sequence>
                <!-- SNIP -->
                <!-- Note that setting minOccurs="0" renders this field as optional -->
                <xs:element name="Domain_Name" type="URIObj:URIObjectType" minOccurs="0">
                    <xs:annotation>
                        <xs:documentation>The Domain_Name field specifies the corresponding domain name for this whois entry</xs:documentation>
                    </xs:annotation>
                </xs:element>
                <!-- SNIP -->
            </xs:sequence>
        </xs:extension>
    </xs:complexContent>
<xs:complexType>   
```

### Why Optional?
Defining fields as optional is done to better support [CybOX patterning](#cybox-patterning), wherein pattern authors may write patterns against a particular field or set of fields. Requiring the presence of Object properties forces pattern authors to include those fields in their patterns. Forcing the inclusion of fields may yield undesired behaviors and results from pattern evaluation tools.

## CybOX Naming Conventions
The CybOX XML Schema follows naming conventions for CybOX Object schemas, data types, controlled vocabularies, object names, namespace aliases, elements, and attributes.

### CybOX Object Schema Names
Underscore-separated, first letter of terms capitalized (unless an acronym is being used, in which case all letters of the acronym are capitalized) and ending with `_Object.xsd`.

**Examples:**  
* `Account_Object.xsd`
* `DNS_Cache_Object.xsd` (DNS acronym capitalized)

### CybOX Object Namespaces
```
Example:
[ Object Authoring Identity ] # [ObjectName]-[Version]
http://cybox.mitre.org/objects#AddressObject-2
```
Broken into three parts:
* **Object Authoring Identity:** The namespace for the authoring person/organization/party
* **ObjectName:** The name of the CybOX Object
* **Version:** The major version of the Object schema (e.g., `2` if the version of the schema is `2.1`)

**Examples:**
* `http://cybox.mitre.org/objects#AddressObject-2` : Address Object v2.1 schema namespace
* `http://cybox.mitre.org/objects#PacketObject-2` : Network Packet Object v2.1 Object schema namespace

### CybOX Object Namespace Aliases
Camel-cased and ending with `Obj`. If the Object namespace includes an acronym, each letter of the acronym is capitalized.

**Examples:**  
* `AccountObj`
* `UnixProcessObj`
* `PDFFileObj` (PDF is capitalized)

### CybOX Data Types
The CybOX Language defines naming conventions for various data types and date type classifications.

#### Complex Types
Camel-cased and ending with `ObjectType` if the `complexType` defines the root-level, `ObjectPropertiesType` implementation for the schema.

**Examples:** 
* `AddressObjectType`
* `AccountObjectType`
* `FileObjectType`

Camel-cased and ending with `Type` if the `complexType` defines a non-ObjectPropertiesType, non-controlled-vocabulary data type.

**Examples:**  
* `StructuredAuthenticationMechanismType`
* `FilePathType`

**Note:** Controlled vocabulary implementations are an exception to these `complexType` conventions. See the [Controlled Vocabulary](#controlled-vocabularies) section for more details regarding naming conventions for controlled vocabularies.

#### Simple Types
Camel-cased and ending with `TypeEnum`.

All global `simpleType` definitions are used in CybOX to define non-controlled-vocabulary enumerations. 

**Examples:**  
* `SourceTypeEnum`
* `ToolReferenceTypeEnum`

#### Controlled Vocabularies
Controlled vocabularies sit at the intersection of `complexType` and `simpleType` naming conventions, with additional conventions of their own sprinkled on top.

A controlled vocabulary is made up of two components: A `simpleType` enumeration of vocabulary terms and a corresponding `complexType` implementation of the `ControlledVocabularyStringType` which leverages the `simpleType` enumeration of vocabulary terms.

The `simpleType` enumeration and the `complexType` implementation names will share a prefix and a version but will deviate otherwise:  
* `[CamelCasedPrefix]TypeEnum-x.y.z` for the `simpleType` enumeration of terms.
* `[CamelCasedPrefix]TypeVocab-x.y.z` for the `complexType` vocabulary implementation

In both cases, the `x.y.z` portion of the type name reflect the `major.minor.update` version of the controlled vocabulary. The `update` part of the version string can be omitted if there have been no update revisions of the controlled vocabulary.

**Example:**
The following demonstrates the naming conventions for the controlled vocabulary for CybOX Object relationship types:  
* `ObjectRelationshipTypeEnum-1.1` (the `simpleType` enumeration of Object relationship terms)
* `ObjectRelationshipTypeVocab-1.1` (the `complexType` vocabulary implementation)


#### XML Elements
Underscore-separated with first letter of each term capitalized (unless the term is an acronym in which case each letter is capitalized).

**Examples:**  
* `File_Path`
* `Number_Of_Objects`
* `PDF_File`

#### XML Attributes
Underscore separated with each term being lowercase.

**Examples:**  
* `vocab_reference`
* `is_case_sensitive`

## CybOX Language Design Patterns
The CybOX Language follows XML Schema design patterns described below.

### Container Elements
In XML Schema, authors can define flat lists of elements by setting the `maxOccurs` attribute on an element definition to either `unbounded` or to a value greater than `1`. Instances of a schema with flat listing such as this will contain several elements all with the same name.

The following examples demonstrate a flat listing of `book` elements contained within a `library` element.

**XML Schema**
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"> 
    <xs:element name="library" type="LibraryType"/>
    
    <xs:complexType name="LibraryType">
        <xs:sequence>
         <xs:element name=”name” type=”xs:string”/>
            <xs:element name=”address” type=”xs:string”/>
            <xs:element name="book" maxOccurs="unbounded" type=”xs:string”/>
        </xs:sequence>
    </xs:complexType>
</xs:schema>
```

**XML Instance**
```xml
<library>
    <name>The Foo Library</name>
    <address>101 Binary Lane Somerville, MA 02144</address>
    <book>The Fellowship of the Ring</book>
    <book>The Two Towers</book>
    <book>The Return of the King</book>
</library>
```

The CybOX XML schemas utilize a “container element" pattern, where lists of elements are collected under a parent container element. Using the example above, to align with CybOX design patterns we would encapsulate the `book` element instances within a `books` container element. This would require the creation of a collection data type called `BooksType`.

**XML Schema**
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"> 
    <!-- root element -->
    <xs:element name="library" type="LibraryType"/>
    
    <!-- book container -->
    <xs:complexType name="BooksType">
        <xs:sequence>
            <xs:element name="book" type="xs:string" maxOccurs="unbounded"/>
        </xs:sequence>
    </xs:complexType>
    
    <!-- LibraryType data type -->
    <xs:complexType name="LibraryType">
        <xs:sequence>
            <xs:element name="name" type="xs:string"/>
            <xs:element name="address" type="xs:string"/>
            <xs:element name="books" type="BooksType"/>
        </xs:sequence>
    </xs:complexType>
</xs:schema>
```

**XML Instance**
```xml
<library>
    <name>The Foo Library</name>
    <address>101 Binary Lane Somerville, MA 02144</address>
    <books>
        <book>The Fellowship of the Ring</book>
        <book>The Two Towers</book>
        <book>The Return of the King</book>
    </books>
</library>
```

### Global Data Types
XML Schema allows data types to be defined from within element definitions (i.e, inline). In CybOX, we define all of our data types at the global level (i.e., outside of element definitions) so as to better enable reuse of data types.

#### XML Schema (anonymous inline type definition)
The following XML Schema example demonstrates a `library` with a `books` element containing an inline `complexType` definition. Notice that the inline `complexType` has no `name` attribute, meaning it is anonymous and cannot be referenced from outside its parent `element`.
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"> 
    <!-- root element -->
    <xs:element name="library" type="LibraryType"/>
    
    <!-- LibraryType data type -->
    <xs:complexType name="LibraryType">
        <xs:sequence>
            <xs:element name="name" type="xs:string"/>
            <xs:element name="address" type="xs:string"/>
            <xs:element name="books">
                <!-- inline complexType -->
                <xs:complexType>
                    <xs:sequence>
                        <xs:element name="book" type="xs:string" maxOccurs="unbounded"/>
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
        </xs:sequence>
    </xs:complexType>
</xs:schema>
```

#### CybOX Schema (global type definition)
The following example takes the schematic structure above, but aligns itself with the CybOX XML "global type definition" pattern.
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"> 
    <!-- root element -->
    <xs:element name="library" type="LibraryType"/>
    
    <!-- book container -->
    <xs:complexType name="BooksType">
        <xs:sequence>
            <xs:element name="book" type="xs:string" maxOccurs="unbounded"/>
        </xs:sequence>
    </xs:complexType>
    
    <!-- LibraryType data type -->
    <xs:complexType name="LibraryType">
        <xs:sequence>
            <xs:element name="name" type="xs:string"/>
            <xs:element name="address" type="xs:string"/>
            <xs:element name="books" type="BooksType"/>
        </xs:sequence>
    </xs:complexType>
</xs:schema>
```

### CybOX Object Reuse
The CybOX XML Language is designed to facilitate Object reuse, so as to enforce consistent methods for characterizing cyber observable information. This is enabled via the definition of [global data types](#global-data-types) and unique [CybOX Object namespaces](#namespaces).

#### Example
The following example demonstrates Object reuse through the `WhoisObjectType`, which utilizes the `AddressObjectType` for the characterization of IP address information.

```xml
<xs:complexType name="WhoisObjectType">
    <xs:complexContent>
        <xs:extension base="cyboxCommon:ObjectPropertiesType">
            <xs:sequence>
                <!-- SNIP -->
                <xs:element name="IP_Address" type="AddressObj:AddressObjectType" minOccurs="0">
                    <xs:annotation>
                        <xs:documentation>The IP_Address field specifies the corresponding ip address for this whois entry. The usually corresponds to a nameserver lookup.</xs:documentation>
                    </xs:annotation>
                </xs:element>
                <!-- SNIP -->
            </xs:sequence>
        </xs:extension>
    </xs:complexContent>
</xs:complexType>
```

Another form of Object reuse is demonstrated through the extension of CybOX Object definitions as described in the [Indirect Extension of ObjectPropertiesType](#indirect-extension-of-objectpropertiestype) section. As detailed in that section, by extending existing CybOX Objects the CybOX Language enforces consistent methods for the representation of cyber oberservable information.

## CybOX Patterning
CybOX patterns are a generalization of CybOX content. They allow users and developers to characterize a set, a range, or other generalized characteristics of a cyber observable and its properties. For instance, one could use CybOX patterns to describe a URL that matches one of a set of possible URL values.

### Example
The following XML snippet expresses a pattern on a file where a regular expression is applied to the `File_Name` field:
```xml
<cybox:Object id="example:Object-dae8802e-b0df-4989-9ac3-d816b153842b">
    <cybox:Properties xsi:type="FileObj:FileObjectType">
        <FileObj:File_Name pattern_type="Regex">bad_file[0-9]{2,5}\.exe</FileObj:File_Name>
    </cybox:Properties>
</cybox:Object>
```

## CybOX Object Versioning
The [CybOX Language Versioning Policy](http://cybox.mitre.org/language/versioning_policy.html) details the current methodology for determining whether a new revision will require a major version change, minor version change, or a version update, and how version information is represented and conveyed in the CybOX Language.

## XML Considerations
The CybOX Language is currently defined in XML Schema and as such, it is necessary to understand XML Schema when creating a CybOX Object. This is not intended to be a tutorial on XML Schema but only an introduction of XML Schema design considerations that may come up when working to define a CybOX Object.

### Complex vs. Simple Types
When creating a data type in XML Schema, an author can define it as a `simpleType` or a `complexType`. 

A `simpleType` is an XML structure which can contain only textual data, whether that textual data is a string, hexbinary, a date, an integer, or something else entirely. A `simpleType` can specify a restriction on allowed values (e.g., via an enumeration of acceptable values or a bounded range). An important aspect of the `simpleType` is that instances cannot have nested child elements or attributes.

**Example `simpleType` instance:**
```xml
<foo:bar>hello world!</foo:bar>
```

A `complexType` structure can contain textual data (just as with a `simpleType`) or nested structures and also make use of attributes.

**Example `complexType` instance:**
```xml
<foo:exampleComplexTypeInstance id="1">
   <foo:bar>hello world!</foo:bar>
</foo:exampleComplexTypeInstance>
```

**Note:** Almost all CybOX Object fields are `complexTypes` because of the need for attributes that support patterning or other capabilities and use cases.

### Namespaces
XML namespaces provide a method of avoiding naming conflicts for elements and attributes. Each CybOX XML Schema defines a separate namespace, allowing for mixing of data types and fields between and within schemas. When creating a CybOX Object, an author will need to define their own namespace for their schema types and fields to exist within.

### XSI Typing
XML Schema Instance (XSI) Typing refers to a mechanism by which XML instance data explicitly asserts its implementation type.

The CybOX Language makes use of XSI Typing when leveraging CybOX Objects, Controlled Vocabularies, and other extension points where authors can override default CybOX constructs or plug in new constructs not defined by the CybOX Language itself.

When writing content that leverages CybOX Objects, authors will leverage the `xsi:type` attribute to declare the type of CybOX Object being used.

**Example CybOX Object instance:**
```xml
<cybox:Object>
  <cybox:Properties xsi:type="AddressObj:AddressObjectType" category="ipv4-addr">
    <AddressObj:Address_Value>192.168.0.5</AddressObj:Address_Value>
  </cybox:Properties>
</cybox:Object>
```

The example above uses `xsi:type="AddressObj:AddressObjectType"` to declare this object as being of type, `AddressObjectType`.

### Elements vs. Attributes
The question of whether to use attributes or elements for data fields is often debatable and difficult to answer in a generic sense. The IBM developerWorks article, ["Principles of XML design: When to use elements versus attributes"](http://www.ibm.com/developerworks/library/x-eleatt/) does a fantastic job of describing the considerations one must make when modeling data in XML Schema with respect to XML elements and attributes.

Thankfully, when it comes to CybOX the answer to “element vs. attribute” debate is a bit more clear. CybOX provides [data types](#cybox-xml-schema-data-types) which can be leveraged when defining properties for a CybOX Object. These data types provide attributes for CybOX patterning as well as other use cases which may want to be leveraged when defining properties for a CybOX Object. If Object field data lends itself to [patterning capabilities](#cybox-patterning) then it should be defined using an XML element whose type is one of the [CybOX Object Property Types](#cybox-xml-schema-data-types).

**Note:** There is no `BooleanObjectPropertyType` so typically attributes are used for recording boolean data. CybOX leverages elements for almost all data fields with the exception of `boolean` data, so a good rule of thumb is to first assume that a field in CybOX should defined as an element and only after careful consideration should it be defined as an attribute instead.

# Object Creation
Once the background XML Schema and CybOX Language design concepts and capabilities are understood, an author can proceed in their creation of a CybOX Object. The following steps should be considered when designing a CybOX Object.  

1. Decide what it is you want to represent in CybOX
1. Determine what fields/attributes can be used to characterize that CybOX Object
1. Map those field data types to existing CybOX Object Property Types
1. Review existing CybOX Objects to see if the capabilities defined in steps 1-3 are already supported by an existing CybOX Object
  1. Identify capability gaps if an existing CybOX object supports a subset of desired capabilities
1. Define namespace
1. Create Schema

## Walkthrough: Creating a Simple IP Address Object
This walkthrough demonstrates the creation of a CybOX Object for the characterization of IP address information. 

**Note:** CybOX already provides an `AddressObjectType` which can be used to characterize IP address, CIDR block, Email address, and other cyber address information. This walkthrough will demonstrate the creation of a CybOX Object which is a subset of the `AddressObject`. This walkthrough largely pretends that the `AddressObject` schema and its data types does not exist.

### Decide What to Represent
For this walkthrough, we want to characterize IP Address information

### Determine Important Fields and Attributes
An IP address by itself is conceptually fairly simple. We will want to provide the following fields:
* Address value (e.g., `10.0.0.1`)
* Address category (e.g., `ipv4` or `ipv6`)
* Source or destination flags (e.g., `is_source` or `is_destination`)

### Map Fields to CybOX Data Types
The following represents a notional mapping of fields to CybOX data types
* **Address value:** `StringObjectPropertyType`
  * An IPv4 address is typically represented in a dotted-decimal format which lends itself to `String` data. 
  * An IPv6 address is typically represented in a notation specified in [RFC 5952](http://tools.ietf.org/html/rfc5952) which lends itself to `String` data.
  * Pattern authors may want to express ranges, lists, or regular expressions for IP addresses. As such, this field lends itself to [CybOX patterning](#cybox-patterning).
* **Address category:** `xs:string XML attribute`
  * Address categories in this case will either be `ipv4` or `ipv6`, which typically does not lend itself to [CybOX Patterning](#cybox-patterning) capabilities as authors would likely not define regular expressions for category types, ranges of categories, boundaries on categories (e.g., `GreaterThan`) or lists of categories. As such, we will record this data within an XML attribute
* **Source and Destination flags:** `xs:boolean XML attributes`
  * Like the `Address category` field mentioned above, this field does not lend itself to CybOX Patterning, as the flags will only contain `boolean` data. 

### Review Existing CybOX Objects
At this point, a CybOX Object author should review the [existing set of CybOX Objects](https://github.com/CybOXProject/schemas/wiki/Defined-Objects) to determine if the desired capabilities already exist in one or more CybOX Objects, a subset of capabilities exist in one or more CybOX Objects, or if it is not possible to represent the current cyber observable data using existing CybOX Objects.

#### Desired Capabilities Already Exist
Work smart, not hard! That is to say, a CybOX author shouldn't redefine existing capabilities if they don't have to. 

Using existing CybOX Objects for the characterization of cyber observable information is strongly encouraged over implementing a third-party Object type! Using existing CybOX Objects reinforces the practice of consistent representation of cyber observable information, and thereby promotes interoperability among CybOX consumers.

This walkthrough is actually a bit of an example of what **not** to do! Though we're ignoring it for the sake of demonstration, the CybOX Language already provides an Object for representation of cyber address information, including IP addresses: `AddressObjectType`. A review of the existing set of CybOX Objects would have revealed the `AddressObjectType`, allowing the CybOX author to leverage it rather than create an entirely new CybOX Object for the representation of IP address information.

#### A Subset of Desired Capabilities Exist
If a CybOX Object exists that supports a subset of the desired capabilities it is encouraged that CybOX Object authors identify the capability gaps with that existing CybOX Object and extend it to fill in the gaps rather than creating an entirely new CybOX Object which redefines its existing structure, fields, and capabilities. Duplicating fields and capabilities across CybOX Objects and XML namespaces can introduce inconsistent methods for representing cyber observable information and could potentially fragment the state of the practice with respect to CybOX content authoring and consumption.

An example where the CybOX XML Schema demonstrates Object extension is the `WindowsFileObjectType` schema definition. Many of the fields that could be used to characterize Windows File observable information were already defined in the `FileObjectType` schema definition. Rather than redefining the existing fields and the structure of `FileObjectType`, the `WindowsFileObjectType` was designed to extend the `FileObjectType`, thereby inheriting fields from `FileObjectType` such as `File_Name` and `Size_In_Bytes`. The `WindowsFileObjectType` then defines its own fields which are specific to the characterization of Windows file observables.

```xml
<xs:complexType name="WindowsFileObjectType">
    <xs:annotation>
        <xs:documentation>The WindowsFileObjectType type is intended to characterize Windows files.</xs:documentation>
    </xs:annotation>
    <xs:complexContent>
        <xs:extension base="FileObj:FileObjectType">
            <!-- INHERITS PROPERTIES FROM FILEOBJECTTYPE -->
        </xs:extension>
    </xs:complexContent>
</xs:complexType>
```

#### No Existing Object Supports Desired Capabilities
Though the CybOX Language defines many Objects for the representation of cyber observable information, CybOX content authors may wish to characterize cyber observable information that is not currently possible given the set of existing Object types. If there are no existing CybOX Objects which support capabilities desired by a CybOX author, the creation of an entirely new CybOX Object may be required. As mentioned in the [ObjectPropertiesType](#object-base-data-type-objectpropertiestype) section, this is accomplished by defining a CybOX Object that extends `ObjectPropertiesType` as its base.

Because this walkthrough ignores the existence of the `AddressObject`, we will need to create a brand new CybOX Object which extends the base `ObjectPropertiesType`.

### Define Namespace
Like other CybOX Objects, this Object will reside within its own XML namespace. If this Object is being designed to be used internally by an organization, the namespace will likely reflect that organizations identity. For example, the core set of CybOX Objects refer to `mitre.org` in their namespaces (e.g., `http://cybox.mitre.org/objects#AddressObject-2` for the CybOX v2.1 `AddressObject` namespace).

For this example, we will define this Object schema within the `http://example.com/objects#IPAddressObject-1` namespace as this will be version `1.0` of the schema. Please refer to the [CybOX Object Namespaces](#cybox-object-namespaces) for more information regarding this format.

### Create Schema
Now that the fields for this Object have been identified and mapped to CybOX and XML data types and the namespace for this Object has been created, the Object is ready to be defined in XML Schema.

```xml
<xs:schema elementFormDefault="qualified"
  xmlns:xs="http://www.w3.org/2001/XMLSchema" 
  xmlns:cyboxCommon="http://cybox.mitre.org/common-2"
  xmlns:IPAddressObj="http://example.com/objects#IPAddressObject-1" 
  targetNamespace="http://example.com/objects#IPAddressObject-1"
  version="1.0">
 
  <!-- Import CybOX Common schema so that we can use its data types -->
  <xs:import namespace="http://cybox.mitre.org/common-2" schemaLocation="http://cybox.mitre.org/XMLSchema/common/2.1/cybox_common.xsd"/>
</xs:schema>
```

The XML snippet above defines our root `xs:schema` element and sets up all the necessary namespace definitions and schema imports. The `elementFormDefault="qualified"` line states that any elements used by an XML instance document which were defined in this schema must be namespace qualified.

Now we can create our `IPAddressObjectType` implementation of `ObjectPropertiesType`.

```xml

<xs:schema elementFormDefault="qualified"
    xmlns:xs="http://www.w3.org/2001/XMLSchema" 
    xmlns:cyboxCommon="http://cybox.mitre.org/common-2" 
    xmlns:IPAddressObj="http://example.com/objects#IPAddressObject-1" 
    targetNamespace="http://example.com/objects#IPAddressObject-1"
    version="1.0">
    
    <xs:import namespace="http://cybox.mitre.org/common-2" schemaLocation="http://cybox.mitre.org/XMLSchema/common/2.1/cybox_common.xsd"/>
    
    <xs:element name="IP_Address" type="IPAddressObj:IPAddressObjectType"/>
    
    <xs:complexType name="IPAddressObjectType">
        <xs:complexContent >
            <xs:extension base="cyboxCommon:ObjectPropertiesType"/>
        </xs:complexContent>
    </xs:complexType>
</xs:schema>
```

The above XML snippet introduces two new global XML structures: an `IP_Address` element and an `IPAddressObjectType` implementation of `ObjectPropertiesType`. By extending `ObjectPropertiesType`, we inherit fields like `Custom_Properties` and `object_reference` and enable it to be inserted into the CybOX `Object` data model via the `Properties` field, which is of type `ObjectPropertiesType`.

Now that the basic structure for `IPAddressObjectType` has been put in place, we can start adding the fields we [defined above](#map-fields-to-cybox-data-types).

```xml
<xs:schema elementFormDefault="qualified"
    xmlns:xs="http://www.w3.org/2001/XMLSchema" 
    xmlns:cyboxCommon="http://cybox.mitre.org/common-2" 
    xmlns:IPAddressObj="http://example.com/objects#IPAddressObject-1" 
    targetNamespace="http://example.com/objects#IPAddressObject-1"
    version="1.0">
    
    <xs:import namespace="http://cybox.mitre.org/common-2" schemaLocation="http://cybox.mitre.org/XMLSchema/common/2.1/cybox_common.xsd"/>
    
    <xs:element name="IP_Address" type="IPAddressObj:IPAddressObjectType"/>
    
    <xs:complexType name="IPAddressObjectType">
        <xs:complexContent >
            <xs:extension base="cyboxCommon:ObjectPropertiesType">
                <xs:sequence>
                    <!-- Add IP_Address_Value StringObjectProperty type field-->
                    <xs:element name="IP_Address_Value" type="cyboxCommon:StringObjectPropertyType" minOccurs="0"/>
                </xs:sequence>
                <!-- Add category attribute for declaring IPv4 or IPv6 -->
                <xs:attribute name="category" type="xs:string" use="optional"/>
                
                <!-- Add is_source attribute for declaring if IP address is a source address -->
                <xs:attribute name="is_source" type="xs:boolean" use="optional"/>
                
                <!-- Add is_destination attribute for declaring if IP address is a destination address -->
                <xs:attribute name="is_destination" type="xs:boolean" use="optional"/>
            </xs:extension>
        </xs:complexContent>
    </xs:complexType>
</xs:schema>
```

At this point, we have defined the `IPAddressObjectType` and given it the following fields: `IP_Address_Value`, `category`, `is_source`, and `is_address`. All of these field names and types align with the [CybOX Language design patterns](#cybox-language-design-patterns), [data type](#cybox-xml-schema-data-types) usages, and [naming conventions](#cybox-naming-conventions). 

We can take this another step further, however. The `category` attribute is currently defined as being of type `xs:string`, meaning content authors can insert anything they wish into that field as a value. In reality, we only want that field to convey whether the described IP address is an IPv4 or IPv6 address. To restrict the set of allowable field values, we can establish an enumeration of `category` values.

```xml
<xs:simpleType name="CategoryTypeEnum">
  <xs:restriction base="xs:string">
    <xs:enumeration value="ipv4"/>
    <xs:enumeration value="ipv6"/>
  </xs:restriction>
</xs:simpleType>
```

The above XML snippet defines an enumeration of `category` values. Now we set the `category` attribute type to `CategoryTypeEnum` to restrict the set of allowable values to this enumeration.

```xml
<xs:attribute name="category" type="IPAddressObj:CategoryTypeEnum" use="optional"/>
```

The entire schema looks like this:
```xml
<xs:schema elementFormDefault="qualified"
    xmlns:xs="http://www.w3.org/2001/XMLSchema" 
    xmlns:cyboxCommon="http://cybox.mitre.org/common-2" 
    xmlns:IPAddressObj="http://example.com/objects#IPAddressObject-1" 
    targetNamespace="http://example.com/objects#IPAddressObject-1"
    version="1.0">
    
    <xs:import namespace="http://cybox.mitre.org/common-2" schemaLocation="http://cybox.mitre.org/XMLSchema/common/2.1/cybox_common.xsd"/>
    
    <xs:element name="IP_Address" type="IPAddressObj:IPAddressObjectType"/>
    
    <xs:complexType name="IPAddressObjectType">
        <xs:complexContent >
            <xs:extension base="cyboxCommon:ObjectPropertiesType">
                <xs:sequence>
                    <xs:element name="IP_Address_Value" type="cyboxCommon:StringObjectPropertyType" minOccurs="0"/>
                </xs:sequence>
                <xs:attribute name="category" type="IPAddressObj:CategoryTypeEnum" use="optional"/>
                <xs:attribute name="is_source" type="xs:boolean" use="optional"/>
                <xs:attribute name="is_destination" type="xs:boolean" use="optional"/>
            </xs:extension>
        </xs:complexContent>
    </xs:complexType>
    
    <xs:simpleType name="CategoryTypeEnum">
        <xs:restriction base="xs:string">
            <xs:enumeration value="ipv4"/>
            <xs:enumeration value="ipv6"/>
        </xs:restriction>
    </xs:simpleType>
</xs:schema>
```

#### Documentation
The CybOX Schema types and elements are thoroughly documented, so it is strongly suggested that when creating a CybOX Object, authors document their CybOX Objects, types, and fields. The following XML Schema shows the `IPAddressObject` schema we defined above in a fully-documented state:

```xml
<xs:schema elementFormDefault="qualified"
    xmlns:xs="http://www.w3.org/2001/XMLSchema" 
    xmlns:cyboxCommon="http://cybox.mitre.org/common-2" 
    xmlns:IPAddressObj="http://example.com/objects#IPAddressObject-1" 
    targetNamespace="http://example.com/objects#IPAddressObject-1"
    version="1.0">
    
    <xs:import namespace="http://cybox.mitre.org/common-2" schemaLocation="http://cybox.mitre.org/XMLSchema/common/2.1/cybox_common.xsd"/>
    
    <xs:element name="IP_Address" type="IPAddressObj:IPAddressObjectType">
        <xs:annotation>
            <xs:documentation>An element instance of IPAddressObjectType.  Used for the characterization of IP address information.</xs:documentation>
        </xs:annotation>
    </xs:element>
    
    <xs:complexType name="IPAddressObjectType">
        <xs:annotation>
            <xs:documentation>The IPAddressObjectType characterizes IP address information.</xs:documentation>
        </xs:annotation>
        <xs:complexContent >
            <xs:extension base="cyboxCommon:ObjectPropertiesType">
                <xs:sequence>
                    <xs:element name="IP_Address_Value" type="cyboxCommon:StringObjectPropertyType" minOccurs="0">
                        <xs:annotation>
                            <xs:documentation>The IP_Address_Value field is used for recording an IP Address value (e.g., 10.0.0.1).</xs:documentation>
                        </xs:annotation>
                    </xs:element>
                </xs:sequence>
                <xs:attribute name="category" type="IPAddressObj:CategoryTypeEnum" use="optional">
                    <xs:annotation>
                        <xs:documentation>The category field is used for recording the IP address category. Permitted values are defined by the CategoryTypeEnum.</xs:documentation>
                    </xs:annotation>
                </xs:attribute>
                <xs:attribute name="is_source" type="xs:boolean" use="optional">
                    <xs:annotation>
                        <xs:documentation>The is_source field can be set to 'true' if the IP address is a source address.</xs:documentation>
                    </xs:annotation>
                </xs:attribute>
                <xs:attribute name="is_destination" type="xs:boolean" use="optional">
                    <xs:annotation>
                        <xs:documentation>The is_destination field can be set to 'true' if the IP address is a destination address.</xs:documentation>
                    </xs:annotation>
                </xs:attribute>
            </xs:extension>
        </xs:complexContent>
    </xs:complexType>
    
    <xs:simpleType name="CategoryTypeEnum">
        <xs:annotation>
            <xs:documentation>The CategoryTypeEnum defines categories (e.g., IPv4/IPv6) of IP Addresses.</xs:documentation>
        </xs:annotation>
        <xs:restriction base="xs:string">
            <xs:enumeration value="ipv4">
                <xs:annotation>
                    <xs:documentation>An IPv4 IP address.</xs:documentation>
                </xs:annotation>
            </xs:enumeration>
            <xs:enumeration value="ipv6">
                <xs:annotation>
                    <xs:documentation>An IPv6 IP address.</xs:documentation>
                </xs:annotation>
            </xs:enumeration>
        </xs:restriction>
    </xs:simpleType>
</xs:schema>
```

# Implementation
Inserting a custom object into an instance XML document is done through the same process as one would follow when inserting a core CybOX Object. The following steps define how to write a simple CybOX XML instance document that leverages the [IP Address Object](#walkthrough-creating-a-simple-ip-address-object) detailed in the previous section.

The first step is setting up a base CybOX Observables document.
```xml
<cybox:Observables
    xmlns:cybox="http://cybox.mitre.org/cybox-2"
    xmlns:cyboxCommon="http://cybox.mitre.org/common-2"
    xmlns:IPAddressObj="http://example.com/objects#IPAddressObject-1"
    xmlns:example="http://example.com"
    cybox_major_version="2" cybox_minor_version="1" cybox_update_version="0">
    <cybox:Observable id="example:Observable-6dde4f72-cca0-44f0-8206-f381accf6b87">
        <!-- Fill in Object -->
    </cybox:Observable>
</cybox:Observables>
```

The XML snippet above defines a base CybOX `Observables` document and establishes namespace aliases for our `IPAddressObject` namespace, CybOX Core, CybOX Common, and `http://example.com` namespaces. The `http://example.com` namespace exists for the  `id` attributes, which are of type [QName](http://en.wikipedia.org/wiki/QName) and must reference a defined namespace.

**Note:** Adding the namespace alias for the `IPAddressObject` CybOX Object allows us to insert the Object using an [XSI type](#xsi-typing) declaration on a field.

Now that the base Observables document has been created, we can define an IP Address Object instance.

```xml
<cybox:Object>
    <cybox:Description>An IP Address</cybox:Description>
    <cybox:Properties xsi:type="IPAddressObj:IPAddressObjectType" is_source="true">
        <IPAddressObj:IP_Address_Value>10.0.0.1</IPAddressObj:IP_Address_Value>  
    </cybox:Properties>
</cybox:Object>
```

The above XML snippet defines a CybOX `Object` instance whose `Properties` element is an instance of the `IPAddressObjectType` defined in the [Object Creation](#object-creation) section. The `Properties` implementation is explicitly declared via the `xsi:type` attribute, which is explained in the [XSI Typing](#xsi-typing) section.

The full XML instance document is detailed below.
```xml
<cybox:Observables 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:cybox="http://cybox.mitre.org/cybox-2"
    xmlns:IPAddressObj="http://example.com/objects#IPAddressObject-1"
    xmlns:example="http://example.com/"
    xsi:schemaLocation="
    http://cybox.mitre.org/cybox-2 http://cybox.mitre.org/XMLSchema/core/2.1/cybox_core.xsd
    http://example.com/objects#IPAddressObject-1 http://example.com/some/path/to/IPAddressObject.xsd"
    
    cybox_major_version="2" cybox_minor_version="1" cybox_update_version="0">
    <cybox:Observable id="example:Observable-6dde4f72-cca0-44f0-8206-f381accf6b89">
        <cybox:Object>
            <cybox:Description>An IP Address</cybox:Description>
            <cybox:Properties xsi:type="IPAddressObj:IPAddressObjectType" category="ipv4" is_source="true">
                <IPAddressObj:IP_Address_Value>10.0.0.1</IPAddressObj:IP_Address_Value>
            </cybox:Properties>
        </cybox:Object>
    </cybox:Observable>
</cybox:Observables>
```

# Publishing
Have you written a CybOX Object and want to have it included in the CybOX Language? Email [cybox@mitre.org](mailto:cybox@mitre.org) and let us know about it!

# Further Reading
* CybOX Language Website: http://cybox.mitre.org
* Getting Started With CybOX: https://github.com/CybOXProject/schemas/wiki/Getting-Started
* CybOX Authoring Suggested Practices: https://github.com/CybOXProject/schemas/wiki/Suggested-Practices
* STIX Documentation Website: http://stixproject.github.io
* Principles of XML Design: When to Use Elements vs. Attributes: http://www.ibm.com/developerworks/library/x-eleatt/
* Principles of XML Design: Considering Container Elements: http://www.ibm.com/developerworks/xml/library/x-contain/index.html


# Feedback
Let us know if there are ways we can improve this documentation! If there is anything we didn't explain well (or completely left out on accident) tell us by submitting an issue to the [CybOXProject/schema repository issue tracker](https://github.com/CybOXProject/schemas/issues) or send us an email at [cybox@mitre.org](mailto:cybox@mitre.org)