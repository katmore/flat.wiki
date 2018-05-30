# Flat XML Schema Extension
**An XML Namespace**

Namespace for describing object metadata. For the purposes of the specification, object metadata is defined as such properties as: data types, array indexes, encoding type, etc.

See https://github.com/katmore/flat/wiki/xmlns for flat xml specification details.

All examples in this specification assume this namespace has been declared with the tag "extxs"; ie: xmlns:extxs="https://github.com/katmore/flat/wiki/xmlns-extxs", that the http://www.w3.org/2001/XMLSchema-instance namespace has been tagged as "xsi", and that the http://www.w3.org/2001/XMLSchema namespace as been tagged as "xs".

### version 0.2
### Base64 Encoding
use attribute "extxs:encoding" with value "base64"
 * example usage, considering the value "hello"
      ```xml
      <mynode extxs:encoding="base64">aGVsbG8=</mynode>`
      ```

### Null Object Value
A 'nil' value may be described with the attribute "xsi:nil" (without requiring an xsi:type attribute).

For Example:
```xml
<mynode xsi:nil="true" />
```

### Describing Data Types
The "xsi:type" attribute may  describe a node's data type.
This specification uses a subset of "xsi:type" attribute values:
   * "xs:DateTime"
   * "xs:hexBinary"
   * "xs:base64Binary"
   * "xs:anyURI"
   * "xs:string"
   * "xs:integer"
   * "xs:decimal"
   * "xs:boolean"

[See the w3.org documentation](http://www.w3.org/TR/xmlschema-2/#built-in-primitive-datatypes) for more information on the above data types.

Additionally, the "xsi:type" attribute value may be one of the following:
 * "extxs:Array"
 * "extxs:Object"
 * "extxs:NumericStringInt"
 * "extxs:NumericStringFloat"
 * "extxs:NumericString"
 * "extxs:Resource"
 * "extxs:UnknownType"
 * "extxs:EmptyString"
 * example xsi usage, considering a 'string' type with the value "My String": 
 
    ```xml
    <mynode xsi:type="xs:string">My String</mynode>
    ```


#### Array index, Hashmap key
 * "index": numerical integer value indicating a node's relationship to its parent as a reference.
   * example usage, considering a parent node "mylist" with 2 subset members:
      ```xml
      <mylist>
         <item extxs:index="0">Item 1</item>
         <item extxs:index="1">Item 2</item>
      </mylist>
      ```
 * "key": string value indicating a node's relationship to its parent as a reference.
   * example usage, considering a parent node "mything" with a member having key "my_first_thing" and another having key "my_second_thing" with corresponding values of "Thing 1" and "Thing 2":
      ```xml
      <mything>
         <part extxs:key="my_first_thing">Thing 1</part>
         <part extxs:key="my_second_thing">Thing 2</part>
      </mything>
      ```

#### Dump Node
Include the attribute "encoding" to describe encoding type. Acceptable values are "base64" and "none".
examples:
   * example dump using "base64" encoding:
      ```xml
      <extxs:dump extxs:encoding="base64">aGVsbG8=</dump>
      ```
   * example dump using "none" encoding:
      ```xml
      <extxs:dump extxs:encoding="none">hello</dump>
      ```