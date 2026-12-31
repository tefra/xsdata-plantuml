# xsdata-plantuml: class diagrams of your XML schemas

[![Tests](https://github.com/tefra/xsdata-plantuml/workflows/tests/badge.svg)](https://github.com/tefra/xsdata-plantuml/actions)
[![Coverage](https://codecov.io/gh/tefra/xsdata-plantuml/branch/main/graph/badge.svg)](https://codecov.io/gh/tefra/xsdata-plantuml)
[![PyPI](https://img.shields.io/pypi/v/xsdata-plantuml.svg)](https://pypi.org/project/xsdata-plantuml/)
[![Python versions](https://img.shields.io/pypi/pyversions/xsdata-plantuml.svg)](https://pypi.org/project/xsdata-plantuml/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/tefra/xsdata-plantuml/blob/main/LICENSE)

Generate [PlantUML](https://plantuml.com/class-diagram) class diagrams from XML schemas,
WSDL and DTD files, or from your XML and JSON documents.

![Class diagram of a purchase order](https://github.com/tefra/xsdata-plantuml/raw/main/samples/order.svg)

## Getting started

This is a plugin for [xsdata](https://github.com/tefra/xsdata). Install it and generate
the diagram of a schema, from a file or a URL:

```console
$ pip install xsdata-plantuml
$ xsdata generate https://raw.githubusercontent.com/tefra/xsdata-plantuml/main/samples/order.xsd --output plantuml --package samples
```

It writes `samples/order.pu`. Open it with any PlantUML tool to get the diagram above:

```
@startuml
set separator none

class Items {
    +item : item[]
}
Items +-- item
class item {
    +productName : string
    +quantity : positiveInteger
    +USPrice : decimal
    +comment : comment
    +shipDate : date
    +partNum : string
}
class PurchaseOrderType {
    +shipTo : USAddress
    +billTo : USAddress
    +comment : comment
    +items : Items
    +orderDate : date
}
class USAddress {
    +name : string
    +street : string
    +city : string
    +state : string
    +zip : decimal
    +country : NMTOKEN
}
class comment {
    +value : string
}
class purchaseOrder {
}
PurchaseOrderType <|-- purchaseOrder

@enduml
```

DTD files also need lxml: `pip install lxml`.

## Next steps

- [All the ways to generate](https://xsdata.readthedocs.io/en/latest/codegen/intro/),
  also from a whole folder of schemas
- Generate Python [dataclasses](https://github.com/tefra/xsdata),
  [pydantic models](https://github.com/tefra/xsdata-pydantic) or
  [attrs classes](https://github.com/tefra/xsdata-attrs) from the same schemas
