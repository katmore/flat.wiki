## flat xmlns structure
### flat-xml-version 0.1

* xml version: 1.0
* character encoding must be UTF-8
* Top level node: "flat"
 * attributes:
  * flat-xml-version: value indicates to a lexer what specification version of xmlns was used creating the document.
  * meta: indicate meta-data regarding document, such as an object type that was mapped.
  * created: ISO 8601 formatted time of document creation.
  * crc32: crc32 polynomial expressed as a base16 number of a hypothetical object is represented by the document, similar in purpose to the ETAG HTTP header.
  * md5: md5 hash expressed as a base16 number of a hypothetical object is represented by the document, similar in purpose to the ETAG HTTP header.

* Base64 Encoding may be described for an attribute value:
 * the encoded attribute value should be prefixed with "data:application/octet-stream;base64,".
 * example usage considering the value "hello"
  * <mynode myattr="data:application/octet-stream;base64,aGVsbG8=" />

* Base64 Encoding may be described for an node value:
 * example usage considering the value "hello"
  * <mynode encoding="base64">aGVsbG8=</mynode>

* A subset of xsi methodology may optionally describe a node's data:
 * required attributes for xsi data description:
  * xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  * xmlns:xs="http://www.w3.org/2001/XMLSchema"
 * A subset of xsi types may be described with the attribute "xsi:type"
  * xsi:type="xs:DateTime"
  * xsi:type="xs:hexBinary"
  * xsi:type="xs:base64Binary"
  * xsi:type="xs:anyURI"
  * xsi:type="xs:string"
  * xsi:type="xs:integer"
  * xsi:type="xs:decimal"
  * xsi:type="xs:boolean"
 * A 'nil' value may be described with the attribute "xsi:null"
  * xsi:nil="true"
 * example xsi usage considering a 'string' type: 
  * <mynode xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xs="http://www.w3.org/2001/XMLSchema"
    xsi:type="xs:string">My String</mynode>
 * example xsi usage considering a 'nil' value:
  * <mynode xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xs="http://www.w3.org/2001/XMLSchema"
    xsi:nil="true" />

* Reserved node names:
 * dump: nodes with name "dump" must include the attribute "encoding" to describe encoding type.
  * <dump encoding="base64">aGVsbG8=</dump>
 * data: nodes with the name "data" must use flat's xsi methodology to describe it's data.
  * <data xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xs="http://www.w3.org/2001/XMLSchema"
    xsi:type="xs:string">My String</data>

* Reserved attribute names:
 * "index": numerical integer value indicating a node's subset member reference to it's parent node.
 * "key": string value indicating a node's subset member reference to it's parent node.