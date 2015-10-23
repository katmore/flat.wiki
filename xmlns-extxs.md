#Flat XML Schema Extension
**An XML Namespace**

Namespace for describing object metadata. For the purposes of the specification, object metadata is defined as such properties as: data types, array indexes, encoding type, etc.

See https://github.com/katmore/flat/wiki/xmlns for flat xml specification details.

All examples in this specification assume this namespace has been declared with the tag "extxs"; ie: xmlns:extxs="https://github.com/katmore/flat/wiki/xmlns-extxs".

### version 0.2
##### Base64 Encoding
* Attribute value:
 * the encoded attribute value should be prefixed with "data:application/octet-stream;base64,".
 * example usage, considering the value "hello"
   * `<mynode myattr="data:application/octet-stream;base64,aGVsbG8=" />`
* Node value:
 * example usage, considering the value "hello"
   * `<mynode extxs:encoding="base64">aGVsbG8=</mynode>`
 * data: nodes with the name "data" must use flat's xsi methodology to describe values.
   * `<data xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
    `xmlns:xs="http://www.w3.org/2001/XMLSchema"`
    `xsi:type="xs:string">My String</data>`
##### Null Object Value
* The "xsi:type" attribute ([see xsi documentation](http://www.w3.org/TR/xmlschema-1/#xsi_type)) may optionally describe a node's data type:
 * The "xsi:type" attribute value may be one of the following [primitive datatypes](http://www.w3.org/TR/xmlschema-2/#built-in-primitive-datatypes):
   * "xs:DateTime"
    * "xs:hexBinary"
    * "xs:base64Binary"
    * "xs:anyURI"
    * "xs:string"
    * "xs:integer"
    * "xs:decimal"
    * "xs:boolean"
 * Additionally, the "xsi:type" attribute value may be one of the following [special flat xs extension datatypes](extxs):
    * "extxs:Array"
    * "extxs:Object"
    * "extxs:NumericStringInt"
    * "extxs:NumericStringFloat"
    * "extxs:NumericString"
    * "extxs:Resource"
    * "extxs:UnknownType"
 * A 'nil' value may be described with the attribute "xsi:nil" (without requiring an xsi:type attribute).
   * xsi:nil="true"
 * example xsi usage, considering a 'string' type with the value "My String": 
   * `<mynode xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
    `xmlns:xs="http://www.w3.org/2001/XMLSchema"`
    `xsi:type="xs:string">My String</mynode>`
 * example xsi usage, considering a 'nil' value:
   * `<mynode xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
    `xmlns:xs="http://www.w3.org/2001/XMLSchema"`
    `xsi:nil="true" />`

#### Array index, Hashmap key
 * "index": numerical integer value indicating a node's relationship to its parent as a reference.
   * example usage, considering a parent node "mylist" with 2 subset members:
`<mylist>
   <item extxs:index="0">Item 1</item>
   <item extxs:index="1">Item 2</item>
</mylist>`
 * "key": string value indicating a node's relationship to its parent as a reference.
   * example usage, considering a parent node "mything" with a member having key "my_first_thing" and another having key "my_second_thing" with corresponding values of "Thing 1" and "Thing 2":
`
<mything>
   <part extns:key="my_first_thing">Thing 1</part>
   <part extns:key="my_second_thing">Thing 2</part>
</mything>
`

#### Dump Node
Include the attribute "encoding" to describe encoding type. Acceptable values are "base64" and "none".
examples:
   * `<extxs:dump extxs:encoding="base64">aGVsbG8=</dump>`
   * `<extxs:dump extxs:encoding="none">hello</dump>`