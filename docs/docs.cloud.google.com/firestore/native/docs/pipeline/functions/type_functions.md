---
name: documents/docs.cloud.google.com/firestore/native/docs/pipeline/functions/type_functions
uri: https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/type_functions
title: Type Functions Reference
description: Explains how to use type functions like TYPE and IS_TYPE in Firestore Pipeline operations.
data_source: docs.cloud.google.com
---

# Type Functions Reference

## **Type Functions**

|                                                                                                            |                                                         |
|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| Name                                                                                                       | Description                                             |
| [`TYPE`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/type_functions#type)       | Returns the type of the value as a `STRING` .           |
| [`IS_TYPE`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/type_functions#is_type) | Returns `true` if the value matches the specified type. |

### TYPE

**Syntax:**

```
type(input: ANY) -> STRING
```

**Description:**

Returns a string representation of the `input` type.

If given an absent value, returns `NULL` .

**Examples:**

| `input`                                | `type(input)`      |
|----------------------------------------|--------------------|
| NULL                                   | `"null"`           |
| true                                   | `"boolean"`        |
| 1                                      | `"int32"`          |
| -3L                                    | `"int64"`          |
| 3.14                                   | `"float64"`        |
| 2024-01-01T00:00:00Z UTC               | `"timestamp"`      |
| "foo"                                  | `"string"`         |
| b"foo"                                 | `"bytes"`          |
| \[1, 2\]                               | `"array"`          |
| {"a": 1}                               | `"map"`            |
| `path("c/d")`                          | `"reference"`      |
| `vector([1.0, 2.0])`                   | `"vector"`         |
| `object_id "a7f2c9d18b3e4509f67c12d8"` | `"object_id"`      |
| `1.2e9m`                               | `"decimal128"`     |
| `regex "/pattern/i"`                   | `"regex"`          |
| `bson_timestamp(1732754912, 500)`      | `"bson_timestamp"` |
| ABSENT                                 | `NULL`             |

**Client examples**

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("books")
  .select(field("title").notEqual("1984").as("not1984"))
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("books")
  .select(field("title").notEqual("1984").as("not1984"))
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("books")
  .select([Field("title").notEqual("1984").as("not1984")])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("books")
    .select(field("title").notEqual("1984").alias("not1984"))
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("books")
    .select(field("title").notEqual("1984").alias("not1984"))
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("books")
    .select(Field.of("title").not_equal("1984").as_("not1984"))
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("books")
        .select(notEqual(field("title"), "1984").as("not1984"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("books").
    Select(firestore.Fields(
        firestore.NotEqual(firestore.FieldOf("title"), "1984").As("not1984"),
    )).
    Execute(ctx)
```

### IS_TYPE

**Syntax:**

```
is_type(input: ANY, type: STRING) -> BOOLEAN
```

**Description:**

Returns `true` if the `input` matches the specified `type` , otherwise `false` . If given an absent `input` , returns `NULL` .

Supported `type` strings are:

- `"null"`
- `"boolean"`
- `"int32"`
- `"int64"`
- `"float64"`
- `"decimal128"`
- `"number"`
- `"timestamp"`
- `"string"`
- `"bytes"`
- `"array"`
- `"map"`
- `"reference"`
- `"vector"`
- `"geo_point"`
- `"max_key"`
- `"min_key"`
- `"object_id"`
- `"regex"`
- `"bson_timestamp"`

**Examples:**

| `input`              | `type`    | `is_type(input, type)` |
|----------------------|-----------|------------------------|
| NULL                 | "null"    | true                   |
| true                 | "boolean" | true                   |
| 3.14                 | "float64" | true                   |
| "foo"                | "string"  | true                   |
| b"foo"               | "string"  | false                  |
| \[1, 2\]             | "array"   | true                   |
| {"a": 1}             | "map"     | true                   |
| `vector([1.0, 2.0])` | "vector"  | true                   |
| ABSENT               | "string"  | NULL                   |
| "bar"                | "other"   | ERROR                  |

## What's next

- See the [Pipeline Queries overview](https://docs.cloud.google.com/firestore/docs/pipeline/overview)
