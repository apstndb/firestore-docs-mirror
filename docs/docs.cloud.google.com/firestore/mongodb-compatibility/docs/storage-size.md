---
name: documents/docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size
uri: https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size
title: Storage size calculations
description: Understand how storage size is calculated for documents, fields, and index entries in Firestore with MongoDB compatibility.
data_source: docs.cloud.google.com
---

# Storage size calculations

This page describes the storage size of documents, fields, and index entries in Firestore with MongoDB compatibility.

You can learn about the costs of this storage at the [Pricing](https://docs.cloud.google.com/firestore/enterprise/pricing) page.

## String size

String sizes are calculated as the number of [UTF-8 encoded](https://en.wikipedia.org/wiki/UTF-8) bytes + 1.

The following are stored as strings:

- Collection name
- Field names
- String field values (including `_id` )

For example:

- The collection name `tasks` uses 5 bytes + 1 byte, for a total of 6 bytes.
- The field name `description` uses 11 bytes + 1 byte, for a total of 12 bytes.

## Field value size

The following table shows the size of field values by type.

| Type                  | Size                                                                                                    |
|-----------------------|---------------------------------------------------------------------------------------------------------|
| Array                 | The sum of the sizes of its values                                                                      |
| Boolean               | 1 byte                                                                                                  |
| Binary data           | Byte length + 1 for a non-generic (non-0) subtype                                                       |
| Date                  | 8 bytes                                                                                                 |
| Double                | 8 bytes                                                                                                 |
| Double128             | 16 bytes                                                                                                |
| 32-bit integer        | 4 bytes                                                                                                 |
| 64-bit integer (long) | 8 bytes                                                                                                 |
| Object                | The sum of the string sizes of each field name and the sizes of each field falue in the embedded object |
| Min Key               | 1 byte                                                                                                  |
| Max Key               | 1 byte                                                                                                  |
| Null                  | 1 byte                                                                                                  |
| Regular expression    | (Pattern length + 1) + (Options length + 1)                                                             |
| Timestamp             | 8 bytes                                                                                                 |
| String                | Number of UTF-8 encoded bytes + 1                                                                       |

For example, a boolean field named `done` would use 6 bytes:

- 5 bytes for the `done` field name
- 1 byte for the boolean value

## Document size

The size of a document is the sum of:

- The [string size](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#string-size) of the collection name
- The sum of the [string size](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#string-size) of each field name (except `_id` )
- The sum of the size of each [field value](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#field-size) (including `_id` )
- 48 additional bytes

This example is for a document in collection `tasks` :

```json
{
  "_id": "my_task_id",
  "type": "Personal",
  "done": false,
  "priority": 1,
  "description": "Learn Cloud Firestore"
}
```

The total size of the fields is 78 bytes:

| Field name and value                     | Field size in bytes                                              |
|------------------------------------------|------------------------------------------------------------------|
| `"_id": "my_task_id"`                    | 11 for the field's string value                                  |
| `"type": "Personal"`                     | 14 5 for the field name + 9 for the field's string value         |
| `"done": false`                          | 6 5 for the field name + 1 for the field's boolean value         |
| `"priority": 1`                          | 17 9 for the field name + 4 for the field's 32-bit integer value |
| `"description": "Learn Cloud Firestore"` | 34 12 for the field name + 22 for the field's string value       |

So the document size is 6 + 78 + 48 = 132 bytes:

- 6 for the collection name
- 78 bytes for the fields
- 48 additional bytes

## Index entry size

The size of an index entry in an index is the sum of:

- The [string size](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#string-size) of the collection name
- The size of the `_id` field value
- The sum of the indexed [field values](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#field-size)
- 48 additional bytes

Consider a document in the `tasks` collection:

```json
{
  "_id": "my_task_id",
  "type": "Personal",
  "done": false,
  "priority": 1,
  "description": "Learn Cloud Firestore"
}
```

For an index on the `done` and `priority` fields (both ascending), the total size of the index entry in this index is 70 bytes:

- 6 bytes for the collection name `tasks`
- 11 bytes for the `_id` field value
- 1 byte for the boolean field value
- 4 bytes for the 32-bit integer field value
- 48 additional bytes

For sparse indexes, if a document doesn't include any of the fields, then no index entry is created. If a document contains at least one of the indexed fields, an index entry is created with absent indexed fields set to `NULL` .

## Change stream event entry size

The size of a change stream event is the total of:

- The sum of the [string size](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#string-size) of the collection name (x2).
- For insert and update events for a document:
  - The sum of the [string size](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#string-size) of each field name in the `fullDocument` or the `updateDescription` (except `_id` ).
  - The sum of the size of each [field value](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#field-size) in the `fullDocument` or the `updateDescription` . (including `_id` ).
- If applicable to multi-document transactions, an additional 24 bytes for the `lsid` and `txnNumber` .
- 92 additional bytes

Consider an example for an insert event for a document in the tasks collection:

```javascript
{
  "_id": { <Resume Token> },
  "operationType": "insert",
  "clusterTime": <Timestamp>,
  "wallTime": <ISODate>,
  "ns": {
     "db": "db",
     "coll": "tasks"
  },
  "documentKey": {
     "_id": "my_task_id"
  },
  "fullDocument": {
     "_id": "my_task_id",
     "description": "Learn Cloud Firestore"
  },
}
```

The total size of the change stream event is 149 bytes:

- 92 bytes for general metadata
- 12 bytes based on the collection name `tasks` (6 bytes) \* 2
- 11 bytes for the `_id` field value
- 12 bytes for the `description` field name
- 22 bytes for the `description` field value

## Text search index entry size

The size of a text search index entry for each indexed string value is the sum of:

- The [string size](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#string-size) of the collection name
- The size of the `_id` field value
- Two times the [string size](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#string-size) of the indexed field value
- 48 additional bytes for general metadata

Consider a document in the `tasks` collection:

```json
{
  "_id": "my_task_id",
  "type": "Personal",
  "done": false,
  "priority": 1,
  "description": "Learn Cloud Firestore"
}
```

For a text search index on the `description` field, the total size of the entry is 109 bytes:

- 6 bytes for the collection name `tasks`
- 11 bytes for the `_id` field value
- 44 bytes for the `description` field value (22 bytes × 2)
- 48 additional bytes for general metadata

## Geospatial index entry size

The size of a geospatial index entry for each indexed geo point value is the sum of:

- The [string size](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#string-size) of the collection name
- The size of the `_id` field value
- The [string size](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/storage-size#string-size) of the indexed field name (for nested fields, the sum of the string sizes of each segment in the field path)
- 128 bytes for the indexed geo point
- 48 additional bytes for general metadata

Consider a document in the `places` collection:

```json
{
  "_id": "my_place",
  "type": "Restaurant",
  "visited": false,
  "priority": 1,
  "location": {
    "type": "Point",
    "coordinates": [-122.084, 37.4221]
  }
}
```

For a geospatial index on the `location` field, the total size of the entry is 201 bytes:

- 7 bytes for the collection name `places`
- 9 bytes for the `_id` field value
- 9 bytes for the `location` field name
- 128 bytes for the `location` field value
- 48 additional bytes for general metadata

## What's next

Learn about [pricing](https://docs.cloud.google.com/firestore/enterprise/pricing) .
