This page lists the accepted JSON representations of the Cytoscape Application Data Model. Using these models when Cytoscape objects are returned from automation functions or commands constitutes a best practice.


## **CyIdentifiable.java**
## ~~SUIDFactory.java~~
## ~~CyDisposable.java~~
## CyNode.java

### CyNode as SUID List

```json
[
   63,
   ...
]
```

### CyNode as Single Object
```json
{
  "data": {
    "id": 63,
    "SUID": 63,
    "shared name": "Node 1",
    "name": "Node 1",
    "selected": false,
    "int_column": 1
  }
}
```
## CyEdge.java

### CyEdge as SUID List

```json
[
   83,
   ...
]
```

### CyEdge as Single Object

```json
{
  "data": {
    "source": 62,
    "target": 63,
    "SUID": 83,
    "shared name": "Node 2 (interacts with) Node 1",
    "shared interaction": "interacts with",
    "name": "Node 2 (interacts with) Node 1",
    "selected": false,
    "interaction": "interacts with"
  }
}
```

## CyNetwork.java

### CyNetwork as SUID List

```json
[
   52,
   ...
]
```

### CyNetwork as named SUID List

```json
[
  {
    "name": "Network",
    "SUID": 52
  },
  ...
]
```

### CyNetwork as cytoscape.js

See [cytoscape.js](http://cytoscape.github.io/cytoscape.js/)

## ~~CyNetworkFactory.java~~
## ~~CyNetworkManager.java~~
## ~~CyNetworkTableManager.java~~

## CyTable.java

```json
[
  ...
  {
    "SUID": 54,
    "title": "Network default network",
    "public": true,
    "mutable": "PERMANENTLY_IMMUTABLE",
    "primaryKey": "SUID",
    "rows": [
      {
        "shared name": "Network",
        "name": "Network",
        "SUID": 52,
        "__Annotations": [
          ""
        ],
        "selected": true
      }
    ]
  },
  ...
]
```

## CyRow.java

```json
[
  ...
  {
    "SUID": 63,
    "shared name": "Node 1",
    "name": "Node 1",
    "selected": true,
    "int_column": 1
  },
  ...
]
```

## CyColumn.java

### As a List of CyColumns

```json
[
   {
      "name": "name",
      "type": "String",
      "immutable": true,
      "primaryKey": false
   },
   ...
]
```

### As a Single Column

```json
{
  "name": "name",
  "values": [
    "Node 2",
    "Node 1"
  ]
}
```

## ~~CyTableFactory.java~~
## ~~CyTableManager.java~~
## CyTableMetadata.java
## ~~CyTableUtil.java~~
## ~~SavePolicy.java~~

## VirtualColumnInfo.java