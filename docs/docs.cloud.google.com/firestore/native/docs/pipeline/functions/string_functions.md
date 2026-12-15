---
name: documents/docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions
uri: https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions
title: String Functions Reference
description: Explains how to use string functions like STARTS_WITH, ENDS_WITH, and LIKE in Firestore Pipeline operations.
data_source: docs.cloud.google.com
---

# String Functions Reference

## **String Functions**

|                                                                                                                                    |                                                                                                                |
|------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Name                                                                                                                               | Description                                                                                                    |
| [`BYTE_LENGTH`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#byte_length)               | Returns the number of `BYTES` in a `STRING` or `BYTES` value                                                   |
| [`CHAR_LENGTH`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#char_length)               | Returns the number of unicode characters in a `STRING` value                                                   |
| [`STARTS_WITH`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#starts_with)               | Returns `TRUE` if a `STRING` begins with a given prefix                                                        |
| [`ENDS_WITH`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#ends_with)                   | Returns `TRUE` if a `STRING` ends with a given postfix                                                         |
| [`LIKE`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#like)                             | Returns `TRUE` if a `STRING` matches a pattern                                                                 |
| [`REGEX_CONTAINS`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#regex_contains)         | Returns `TRUE` if a value is a partial or full match for a regular expression                                  |
| [`REGEX_FIND`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#regex_find)                 | Returns the first substring that matches a regular expression, or `NULL` if there is no match.                 |
| [`REGEX_FIND_ALL`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#regex_find_all)         | Returns an array of all substrings that match a regular expression, or an empty array if there are no matches. |
| [`REGEX_MATCH`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#regex_match)               | Returns `TRUE` if any part of a value matches a regular expression                                             |
| [`STRING_CONCAT`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#string_concat)           | Concatenates multiple `STRING` into a `STRING`                                                                 |
| [`STRING_CONTAINS`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#string_contains)       | Returns `TRUE` if a value contains a `STRING`                                                                  |
| [`STRING_INDEX_OF`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#string_index_of)       | Returns the 0-based index of the first occurrence of a `STRING` or `BYTES` value.                              |
| [`TO_UPPER`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#to_upper)                     | Converts a `STRING` or `BYTES` value to uppercase.                                                             |
| [`TO_LOWER`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#to_lower)                     | Converts a `STRING` or `BYTES` value to lowercase.                                                             |
| [`SUBSTRING`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#substring)                   | Gets a substring of a `STRING` or `BYTES` value.                                                               |
| [`STRING_REVERSE`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#string_reverse)         | Reverses a `STRING` or `BYTES` value.                                                                          |
| [`STRING_REPEAT`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#string_repeat)           | Repeats a `STRING` or `BYTES` value a specified number of times.                                               |
| [`STRING_REPLACE_ALL`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#string_replace_all) | Replaces all occurrences of a `STRING` or `BYTES` value.                                                       |
| [`STRING_REPLACE_ONE`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#string_replace_one) | Replaces the first occurrence of a `STRING` or `BYTES` value.                                                  |
| [`TRIM`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#trim)                             | Trims leading and trailing characters from a `STRING` or `BYTES` value.                                        |
| [`LTRIM`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#ltrim)                           | Trims leading characters from a `STRING` or `BYTES` value.                                                     |
| [`RTRIM`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#rtrim)                           | Trims trailing characters from a `STRING` or `BYTES` value.                                                    |
| [`SPLIT`](https://docs.cloud.google.com/firestore/native/docs/pipeline/functions/string_functions#split)                           | Splits a `STRING` or `BYTES` value into an array.                                                              |

### BYTE_LENGTH

**Syntax:**

```
byte_length[T <: STRING | BYTES](value: T) -> INT64
```

**Description:**

Returns the number of `BYTES` in a `STRING` or `BYTES` value.

**Examples:**

| value    | `byte_length(value)` |
|----------|----------------------|
| "abc"    | 3                    |
| "xyzabc" | 6                    |
| b"abc"   | 3                    |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("books")
  .select(
    field("title").byteLength().as("titleByteLength")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("books")
  .select(
    field("title").byteLength().as("titleByteLength")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("books")
  .select([
    Field("title").byteLength().as("titleByteLength")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("books")
    .select(
        field("title").byteLength().alias("titleByteLength")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("books")
    .select(
        field("title").byteLength().alias("titleByteLength")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("books")
    .select(Field.of("title").byte_length().as_("titleByteLength"))
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("books")
        .select(byteLength(field("title")).as("titleByteLength"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("books").
    Select(firestore.Fields(
        firestore.ByteLength(firestore.FieldOf("title")).As("titleByteLength"),
    )).
    Execute(ctx)
```

### CHAR_LENGTH

**Syntax:**

```
char_length(value: STRING) -> INT64
```

**Description:**

Returns the number of unicode code points in `STRING` value.

**Examples:**

| value   | `char_length(value)` |
|---------|----------------------|
| "abc"   | 3                    |
| "hello" | 5                    |
| "world" | 5                    |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("books")
  .select(
    field("title").charLength().as("titleCharLength")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("books")
  .select(
    field("title").charLength().as("titleCharLength")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("books")
  .select([
    Field("title").charLength().as("titleCharLength")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("books")
    .select(
        field("title").charLength().alias("titleCharLength")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("books")
    .select(
        field("title").charLength().alias("titleCharLength")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("books")
    .select(Field.of("title").char_length().as_("titleCharLength"))
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("books")
        .select(charLength(field("title")).as("titleCharLength"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("books").
    Select(firestore.Fields(
        firestore.CharLength(firestore.FieldOf("title")).As("titleCharLength"),
    )).
    Execute(ctx)
```

### STARTS_WITH

**Syntax:**

```
starts_with(value: STRING, prefix: STRING) -> BOOLEAN
```

**Description:**

Returns `TRUE` if `value` begins with `prefix` .

**Examples:**

| value | prefix | `starts_with(value, prefix)` |
|-------|--------|------------------------------|
| "abc" | "a"    | true                         |
| "abc" | "b"    | false                        |
| "abc" | ""     | true                         |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("books")
  .select(
    field("title").startsWith("The")
      .as("needsSpecialAlphabeticalSort")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("books")
  .select(
    field("title").startsWith("The")
      .as("needsSpecialAlphabeticalSort")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("books")
  .select([
    Field("title").startsWith("The")
      .as("needsSpecialAlphabeticalSort")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("books")
    .select(
        field("title").startsWith("The")
            .alias("needsSpecialAlphabeticalSort")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("books")
    .select(
        field("title").startsWith("The")
            .alias("needsSpecialAlphabeticalSort")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("books")
    .select(
        Field.of("title").starts_with("The").as_("needsSpecialAlphabeticalSort")
    )
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("books")
        .select(startsWith(field("title"), "The").as("needsSpecialAlphabeticalSort"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("books").
    Select(firestore.Fields(
        firestore.StartsWith(firestore.FieldOf("title"), "The").As("needsSpecialAlphabeticalSort"),
    )).
    Execute(ctx)
```

### ENDS_WITH

**Syntax:**

```
ends_with(value: STRING, postfix: STRING) -> BOOLEAN
```

**Description:**

Returns `TRUE` if `value` ends with `postfix` .

**Examples:**

| value | postfix | `ends_with(value, postfix)` |
|-------|---------|-----------------------------|
| "abc" | "c"     | true                        |
| "abc" | "b"     | false                       |
| "abc" | ""      | true                        |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("inventory/devices/laptops")
  .select(
    field("name").endsWith("16 inch")
      .as("16InLaptops")
  )
  .execute();
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("inventory/devices/laptops")
  .select([
    Field("name").endsWith("16 inch")
      .as("16InLaptops")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("inventory/devices/laptops")
    .select(
        field("name").endsWith("16 inch")
            .alias("16InLaptops")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("inventory/devices/laptops")
    .select(
        field("name").endsWith("16 inch")
            .alias("16InLaptops")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("inventory/devices/laptops")
    .select(Field.of("name").ends_with("16 inch").as_("16InLaptops"))
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("inventory/devices/laptops")
        .select(endsWith(field("name"), "16 inch").as("16InLaptops"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("inventory/devices/laptops").
    Select(firestore.Fields(
        firestore.EndsWith(firestore.FieldOf("name"), "16 inch").As("`Laptops16in`"),
    )).
    Execute(ctx)
```

### LIKE

**Syntax:**

```
like(value: STRING, pattern: STRING) -> BOOLEAN
```

**Description:**

Returns `TRUE` if `value` matches `pattern` .

**Examples:**

| value       | pattern     | `like(value, pattern)` |
|-------------|-------------|------------------------|
| "Firestore" | "Fire%"     | true                   |
| "Firestore" | "%store"    | true                   |
| "Datastore" | "Data_tore" | true                   |
| "100%"      | "100\\%"    | true                   |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("books")
  .select(
    field("genre").like("%Fiction")
      .as("anyFiction")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("books")
  .select(
    field("genre").like("%Fiction")
      .as("anyFiction")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("books")
  .select([
    Field("genre").like("%Fiction")
      .as("anyFiction")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("books")
    .select(
        field("genre").like("%Fiction")
            .alias("anyFiction")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("books")
    .select(
        field("genre").like("%Fiction")
            .alias("anyFiction")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("books")
    .select(Field.of("genre").like("%Fiction").as_("anyFiction"))
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("books")
        .select(like(field("genre"), "%Fiction").as("anyFiction"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("books").
    Select(firestore.Fields(
        firestore.Like(firestore.FieldOf("genre"), "%Fiction").As("anyFiction"),
    )).
    Execute(ctx)
```

### REGEX_CONTAINS

**Syntax:**

```
regex_contains(value: STRING, regexp: STRING | REGEX) -> BOOLEAN
```

**Description:**

Returns `TRUE` if some part of `value` matches `regexp` . If `regexp` is not a valid regular expression, this function returns an `error` .

The `regexp` argument can also be a `REGEX` value created using `regex("pattern", "options")` . This format lets you provide regular expression options along with the pattern. The supported options are:

- `i` : Case-insensitive matching.
- `m` : Multi-line mode ( `^` and `$` match the start or end of lines).
- `s` : Dotall mode ( `.` matches newlines).

If `regexp` is a `STRING` , no options are applied besides those embedded in the pattern itself (e.g., `(?i)` ).

Regular expressions follow the syntax of the [re2](https://github.com/google/re2/wiki/Syntax) library.

**Examples:**

| value       | regexp               | `regex_contains(value, regexp)` |
|-------------|----------------------|---------------------------------|
| "Firestore" | "Fire"               | true                            |
| "Firestore" | "store\$"            | true                            |
| "Firestore" | "data"               | false                           |
| "Firestore" | `regex("fire", "i")` | true                            |
| "Firestore" | `regex("FIRE", "")`  | false                           |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("documents")
  .select(
    field("title").regexContains("Firestore (Enterprise|Standard)")
      .as("isFirestoreRelated")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("documents")
  .select(
    field("title").regexContains("Firestore (Enterprise|Standard)")
      .as("isFirestoreRelated")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("documents")
  .select([
    Field("title").regexContains("Firestore (Enterprise|Standard)")
      .as("isFirestoreRelated")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("documents")
    .select(
        field("title").regexContains("Firestore (Enterprise|Standard)")
            .alias("isFirestoreRelated")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("documents")
    .select(
        field("title").regexContains("Firestore (Enterprise|Standard)")
            .alias("isFirestoreRelated")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("documents")
    .select(
        Field.of("title")
        .regex_contains("Firestore (Enterprise|Standard)")
        .as_("isFirestoreRelated")
    )
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("documents")
        .select(
            regexContains(field("title"), "Firestore (Enterprise|Standard)")
                .as("isFirestoreRelated"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("documents").
    Select(firestore.Fields(
        firestore.RegexContains(firestore.FieldOf("title"), "Firestore (Enterprise|Standard)").As("isFirestoreRelated"),
    )).
    Execute(ctx)
```

### REGEX_FIND

**Syntax:**

```
regex_find(value: STRING, regexp: STRING | REGEX) -> STRING
```

**Description:**

Returns the first substring in `value` that matches `regexp` , or `NULL` if there is no match. If `regexp` is not a valid regular expression, this function returns an `error` .

The `regexp` argument can also be a `REGEX` value created using `regex("pattern", "options")` . This format lets you provide regular expression options along with the pattern. The supported options are:

- `i` : Case-insensitive matching.
- `m` : Multi-line mode ( `^` and `$` match the start or end of lines).
- `s` : Dotall mode ( `.` matches newlines).

If `regexp` is a `STRING` , no options are applied besides those embedded in the pattern itself (e.g., `(?i)` ).

Regular expressions follow the syntax of the [re2](https://github.com/google/re2/wiki/Syntax) library.

**Examples:**

| value            | regexp                  | `regex_find(value, regexp)` |
|------------------|-------------------------|-----------------------------|
| "Sometext MATCH" | "SomeText"              | "Sometext"                  |
| "Sometext MATCH" | `regex("match", "i")`   | "MATCH"                     |
| "Sometext MATCH" | `regex("(match)", "i")` | "MATCH"                     |
| "Sometext match" | `regex("MATCH", "")`    | null                        |

### REGEX_FIND_ALL

**Syntax:**

```
regex_find_all(value: STRING, regexp: STRING | REGEX) -> ARRAY<STRING>
```

**Description:**

Returns an array of all substrings in `value` that match `regexp` , or an empty array if there are no matches. If `regexp` is not a valid regular expression, this function returns an `error` .

The `regexp` argument can also be a `REGEX` value created using `regex("pattern", "options")` . This format lets you provide regular expression options along with the pattern. The supported options are:

- `i` : Case-insensitive matching.
- `m` : Multi-line mode ( `^` and `$` match the start or end of lines).
- `s` : Dotall mode ( `.` matches newlines).

If `regexp` is a `STRING` , no options are applied besides those embedded in the pattern itself (e.g., `(?i)` ).

Regular expressions follow the syntax of the [re2](https://github.com/google/re2/wiki/Syntax) library.

**Examples:**

| value               | regexp              | `regex_find_all(value, regexp)` |
|---------------------|---------------------|---------------------------------|
| "one two three two" | "one"               | \["one"\]                       |
| "one TWO three Two" | `regex("two", "i")` | \["TWO", "Two"\]                |
| "one two three two" | `regex("TWO", "")`  | \[\]                            |

### REGEX_MATCH

**Syntax:**

```
regex_match(value: STRING, regexp: STRING | REGEX) -> BOOLEAN
```

**Description:**

Returns `TRUE` if `value` fully matches `regexp` . If `regexp` is not a valid regular expression, this function returns an `error` .

The `regexp` argument can also be a `REGEX` value created using `regex("pattern", "options")` . This format lets you provide regular expression options along with the pattern. The supported options are:

- `i` : Case-insensitive matching.
- `m` : Multi-line mode ( `^` and `$` match the start or end of lines).
- `s` : Dotall mode ( `.` matches newlines).

If `regexp` is a `STRING` , no options are applied besides those embedded in the pattern itself (e.g., `(?i)` ).

Regular expressions follow the syntax of the [re2](https://github.com/google/re2/wiki/Syntax) library.

**Examples:**

| value       | regexp                    | `regex_match(value, regexp)` |
|-------------|---------------------------|------------------------------|
| "Firestore" | "F.\*store"               | true                         |
| "Firestore" | "Fire"                    | false                        |
| "Firestore" | "^F.\*e\$"                | true                         |
| "FiReStOrE" | `regex("firestore", "i")` | true                         |
| "Firestore" | `regex("firestore", "")`  | false                        |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("documents")
  .select(
    field("title").regexMatch("Firestore (Enterprise|Standard)")
      .as("isFirestoreExactly")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("documents")
  .select(
    field("title").regexMatch("Firestore (Enterprise|Standard)")
      .as("isFirestoreExactly")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("documents")
  .select([
    Field("title").regexMatch("Firestore (Enterprise|Standard)")
      .as("isFirestoreExactly")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("documents")
    .select(
        field("title").regexMatch("Firestore (Enterprise|Standard)")
            .alias("isFirestoreExactly")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("documents")
    .select(
        field("title").regexMatch("Firestore (Enterprise|Standard)")
            .alias("isFirestoreExactly")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("documents")
    .select(
        Field.of("title")
        .regex_match("Firestore (Enterprise|Standard)")
        .as_("isFirestoreExactly")
    )
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("documents")
        .select(
            regexMatch(field("title"), "Firestore (Enterprise|Standard)")
                .as("isFirestoreExactly"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("documents").
    Select(firestore.Fields(
        firestore.RegexMatch(firestore.FieldOf("title"), "Firestore (Enterprise|Standard)").As("isFirestoreExactly"),
    )).
    Execute(ctx)
```

### STRING_CONCAT

**Syntax:**

```
string_concat(values: STRING...) -> STRING
```

**Description:**

Concatenates two or more `STRING` values into a single result.

**Examples:**

| arguments        | `string_concat(values...)` |
|------------------|----------------------------|
| `()`             | error                      |
| `("a")`          | "a"                        |
| `("abc", "def")` | "abcdef"                   |
| `("a", "", "c")` | "ac"                       |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("books")
  .select(
    field("title").stringConcat(" by ", field("author"))
      .as("fullyQualifiedTitle")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("books")
  .select(
    field("title").stringConcat(" by ", field("author"))
      .as("fullyQualifiedTitle")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("books")
  .select([
    Field("title").concat([" by ", Field("author")])
      .as("fullyQualifiedTitle")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("books")
    .select(
        field("title").concat(" by ", field("author"))
            .alias("fullyQualifiedTitle")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("books")
    .select(
        field("title").concat(" by ", field("author"))
            .alias("fullyQualifiedTitle")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("books")
    .select(
        Field.of("title")
        .concat(" by ", Field.of("author"))
        .as_("fullyQualifiedTitle")
    )
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("books")
        .select(stringConcat(field("title"), " by ", field("author")).as("fullyQualifiedTitle"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("books").
    Select(firestore.Fields(
        firestore.StringConcat(firestore.FieldOf("title"), " by ", firestore.FieldOf("author")).As("fullyQualifiedTitle"),
    )).
    Execute(ctx)
```

### STRING_CONTAINS

**Syntax:**

```
string_contains(value: STRING, substring: STRING) -> BOOLEAN
```

**Description:**

Checks if `value` contains the literal String `substring` .

**Examples:**

| value | substring | `string_contains(value, substring)` |
|-------|-----------|-------------------------------------|
| "abc" | "b"       | true                                |
| "abc" | "d"       | false                               |
| "abc" | ""        | true                                |
| "a.c" | "."       | true                                |
| "☃☃☃" | "☃"       | true                                |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("articles")
  .select(
    field("body").stringContains("Firestore")
      .as("isFirestoreRelated")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("articles")
  .select(
    field("body").stringContains("Firestore")
      .as("isFirestoreRelated")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("articles")
  .select([
    Field("body").stringContains("Firestore")
      .as("isFirestoreRelated")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("articles")
    .select(
        field("body").stringContains("Firestore")
            .alias("isFirestoreRelated")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("articles")
    .select(
        field("body").stringContains("Firestore")
            .alias("isFirestoreRelated")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("articles")
    .select(Field.of("body").string_contains("Firestore").as_("isFirestoreRelated"))
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("articles")
        .select(stringContains(field("body"), "Firestore").as("isFirestoreRelated"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("articles").
    Select(firestore.Fields(
        firestore.StringContains(firestore.FieldOf("body"), "Firestore").As("isFirestoreRelated"),
    )).
    Execute(ctx)
```

### STRING_INDEX_OF

**Syntax:**

```
string_index_of[T <: STRING | BYTES](value: T, search: T) -> INT64
```

**Description:**

Returns the 0-based index of the first occurrence of `search` in `value` .

- Returns `-1` if `search` is not found.
- If `value` is a `STRING` value, the result is measured in unicode code points. If it is a `BYTES` value, it is measured in bytes.
- If `search` is an empty `STRING` or `BYTES` value, the result is `0` .

**Examples:**

| value         | search | `string_index_of(value, search)` |
|---------------|--------|----------------------------------|
| "hello world" | "o"    | 4                                |
| "hello world" | "l"    | 2                                |
| "hello world" | "z"    | -1                               |
| "banana"      | "ana"  | 1                                |
| "abc"         | ""     | 0                                |
| b"abc"        | b"b"   | 1                                |
| "é"           | "é"    | 0                                |
| b"é"          | b"é"   | 0                                |

### TO_UPPER

**Syntax:**

```
to_upper[T <: STRING | BYTES](value: T) -> T
```

**Description:**

Converts a `STRING` or `BYTES` value to uppercase.

If a byte or char does not correspond to a UTF-8 lowercase alphabetic character, it is passed through unchanged.

**Examples:**

| value  | `to_upper(value)` |
|--------|-------------------|
| "abc"  | "ABC"             |
| "AbC"  | "ABC"             |
| b"abc" | b"ABC"            |
| b"a1c" | b"A1C"            |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("authors")
  .select(
    field("name").toUpper()
      .as("uppercaseName")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("authors")
  .select(
    field("name").toUpper()
      .as("uppercaseName")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("authors")
  .select([
    Field("name").toUpper()
      .as("uppercaseName")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("authors")
    .select(
        field("name").toUpper()
            .alias("uppercaseName")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("authors")
    .select(
        field("name").toUpper()
            .alias("uppercaseName")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("authors")
    .select(Field.of("name").to_upper().as_("uppercaseName"))
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("authors")
        .select(toUpper(field("name")).as("uppercaseName"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("authors").
    Select(firestore.Fields(
        firestore.ToUpper(firestore.FieldOf("name")).As("uppercaseName"),
    )).
    Execute(ctx)
```

### TO_LOWER

**Syntax:**

```
to_lower[T <: STRING | BYTES](value: T) -> T
```

**Description:**

Converts a `STRING` or `BYTES` value to lowercase.

If a byte or char does not correspond to a UTF-8 uppercase alphabetic character, it is passed through unchanged.

**Examples:**

| value  | `to_lower(value)` |
|--------|-------------------|
| "ABC"  | "abc"             |
| "AbC"  | "abc"             |
| "A1C"  | "a1c"             |
| b"ABC" | b"abc"            |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("authors")
  .select(
    field("genre").toLower().equal("fantasy")
      .as("isFantasy")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("authors")
  .select(
    field("genre").toLower().equal("fantasy")
      .as("isFantasy")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("authors")
  .select([
    Field("genre").toLower().equal("fantasy")
      .as("isFantasy")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("authors")
    .select(
        field("genre").toLower().equal("fantasy")
            .alias("isFantasy")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("authors")
    .select(
        field("genre").toLower().equal("fantasy")
            .alias("isFantasy")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("authors")
    .select(Field.of("genre").to_lower().equal("fantasy").as_("isFantasy"))
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("authors")
        .select(equal(toLower(field("genre")), "fantasy").as("isFantasy"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("authors").
    Select(firestore.Fields(
        firestore.Equal(firestore.ToLower(firestore.FieldOf("genre")), "fantasy").As("isFantasy"),
    )).
    Execute(ctx)
```

### SUBSTRING

**Syntax:**

```
substring[T <: STRING | BYTES](input: T, position: INT64) -> T
substring[T <: STRING | BYTES](input: T, position: INT64, length: INT64) -> T
```

**Description:**

Returns a substring of `input` starting at `position` (zero-based index) and including up to `length` entries. If no `length` is provided, returns the substring from `position` to the end of the `input` .

- If `input` is a `STRING` value, `position` and `length` are measured in unicode code points. If it is a `BYTES` value, they are measured in bytes.

- If `position` is greater than the length of the `input` , an empty substring is returned. If `position` plus `length` is greater than the length of `input` , the substring is truncated to the end of `input` .

- If `position` is negative, the position is taken from the end of the input. If the negative `position` is greater than the size of the input, the position is set to zero. `length` must be non-negative.

**Examples:**

When `length` is not provided:

| input  | position | `substring(input, position)` |
|--------|----------|------------------------------|
| "abc"  | 0        | "abc"                        |
| "abc"  | 1        | "bc"                         |
| "abc"  | 3        | ""                           |
| "abc"  | -1       | "c"                          |
| b"abc" | 1        | b"bc"                        |

When `length` is provided:

| input  | position | length | `substring(input, position, length)` |
|--------|----------|--------|--------------------------------------|
| "abc"  | 0        | 1      | "a"                                  |
| "abc"  | 1        | 2      | "bc"                                 |
| "abc"  | -1       | 1      | "c"                                  |
| b"abc" | 0        | 1      | b"a"                                 |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("books")
  .where(field("title").startsWith("The "))
  .select(
    field("title").substring(4)
      .as("titleWithoutLeadingThe")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("books")
  .where(field("title").startsWith("The "))
  .select(
    field("title").substring(4)
      .as("titleWithoutLeadingThe")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("books")
  .where(Field("title").startsWith("The "))
  .select([
    Field("title").substring(position: 4)
      .as("titleWithoutLeadingThe")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("books")
    .where(field("title").startsWith("The "))
    .select(
        field("title")
          .substring(constant(4),
            field("title").charLength().subtract(4))
            .alias("titleWithoutLeadingThe")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("books")
    .where(field("title").startsWith("The "))
    .select(
        field("title").substring(
          constant(4),
            field("title").charLength().subtract(4))
            .alias("titleWithoutLeadingThe")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("books")
    .where(Field.of("title").starts_with("The "))
    .select(Field.of("title").substring(4).as_("titleWithoutLeadingThe"))
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("books")
        .where(startsWith(field("title"), "The "))
        .select(
            substring(field("title"), constant(4), field("title").charLength())
                .as("titleWithoutLeadingThe"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("books").
    Where(firestore.StartsWith(firestore.FieldOf("title"), "The ")).
    Select(firestore.Fields(
        firestore.Substring(firestore.FieldOf("title"), firestore.ConstantOf(4), firestore.FieldOf("title").CharLength()).As("titleWithoutLeadingThe"),
    )).
    Execute(ctx)
```

### STRING_REVERSE

**Syntax:**

```
string_reverse[T <: STRING | BYTES](input: T) -> T
```

**Description:**

Returns the supplied input in reverse order.

Characters are delineated by Unicode code points when the input is a `STRING` , and bytes when the input is a `BYTES` value.

**Examples:**

| input   | `string_reverse(input)` |
|---------|-------------------------|
| "abc"   | "cba"                   |
| "a🌹b"  | "b🌹a"                  |
| "hello" | "olleh"                 |
| b"abc"  | b"cba"                  |

##### Node.js

```javascript
const result = await db.pipeline()
  .collection("books")
  .select(
    field("name").reverse().as("reversedName")
  )
  .execute();
```

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("books")
  .select(
    field("name").reverse().as("reversedName")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("books")
  .select([
    Field("name").reverse().as("reversedName")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("books")
    .select(
        field("name").reverse().alias("reversedName")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("books")
    .select(
        field("name").reverse().alias("reversedName")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("books")
    .select(Field.of("name").string_reverse().as_("reversedName"))
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("books")
        .select(reverse(field("name")).as("reversedName"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("books").
    Select(firestore.Fields(
        firestore.Reverse(firestore.FieldOf("name")).As("reversedName"),
    )).
    Execute(ctx)
```

### STRING_REPEAT

**Syntax:**

```
string_repeat[T <: STRING | BYTES](input: T, repetitions: INT64) -> T
```

**Description:**

Returns the `input` repeated `repetitions` times.

- `repetitions` must be a non-negative integer.
- If `repetitions` is `0` , returns an empty value of the same type as `input` .
- If the result exceeds the maximum allowed size (1 MB), an error is returned.

**Examples:**

| input | repetitions | `string_repeat(input, repetitions)` |
|-------|-------------|-------------------------------------|
| "foo" | 3           | "foofoofoo"                         |
| "foo" | 0           | ""                                  |
| "a "  | 3           | "a a a "                            |
| b"ab" | 2           | b"abab"                             |
| "é🦆" | 2           | "é🦆é🦆"                            |

### STRING_REPLACE_ALL

**Syntax:**

```
string_replace_all[T <: STRING | BYTES](input: T, find: T, replacement: T) -> T
```

**Description:**

Replaces all non-overlapping occurrences of `find` in `input` with `replacement` .

- Matches are case-sensitive.
- If `find` is empty, no replacements are made.

**Examples:**

| input       | find  | replacement | `string_replace_all(input, find, replacement)` |
|-------------|-------|-------------|------------------------------------------------|
| "foobarfoo" | "foo" | "baz"       | "bazbarbaz"                                    |
| "ababab"    | "aba" | "c"         | "cbab"                                         |
| "foobar"    | "o"   | ""          | "fbar"                                         |
| "é🦆🌎🦆"   | "🦆"  | "a"         | "éa🌎a"                                        |
| b"abc"      | b"b"  | b"d"        | b"adc"                                         |

### STRING_REPLACE_ONE

**Syntax:**

```
string_replace_one[T <: STRING | BYTES](input: T, find: T, replacement: T) -> T
```

**Description:**

Replaces the first occurrence of `find` in `input` with `replacement` .

- Matches are case-sensitive.
- If `find` is empty, no replacements are made.

**Examples:**

| input       | find  | replacement | `string_replace_one(input, find, replacement)` |
|-------------|-------|-------------|------------------------------------------------|
| "foobarfoo" | "foo" | "baz"       | "bazbarfoo"                                    |
| "é"         | "é"   | "a"         | "a"                                            |
| b"foobar"   | b"o"  | b"z"        | b"fzoobar"                                     |

### TRIM

**Syntax:**

```
trim[T <: STRING | BYTES](input: T, values_to_trim: T) -> T
trim[T <: STRING | BYTES](input: T) -> T
```

**Description:**

Trims a specified set of `BYTES` or `CHARS` from the beginning and end of the supplied `input` .

- If no `values_to_trim` are provided, trims whitespace characters.

**Examples:**

When `values_to_trim` is not provided:

| input                | `trim(input)` |
|----------------------|---------------|
| " foo "              | "foo"         |
| b" foo "             | b"foo"        |
| "foo"                | "foo"         |
| ""                   | ""            |
| " "                  | ""            |
| "\t foo \n"          | "foo"         |
| b"\t foo \n"         | b"foo"        |
| "\r\f\v foo \r\f\v"  | "foo"         |
| b"\r\f\v foo \r\f\v" | b"foo"        |

When `values_to_trim` is provided:

| input          | values_to_trim | `trim(input, values_to_trim)` |
|----------------|----------------|-------------------------------|
| "abcbfooaacb"  | "abc"          | "foo"                         |
| "abcdaabadbac" | "abc"          | "daabad"                      |
| b"C1C2C3"      | b"C1"          | b"C2C3"                       |
| b"C1C2"        | "foo"          | error                         |
| "foo"          | b"C1"          | error                         |

### Web

```javascript
const result = await execute(db.pipeline()
  .collection("books")
  .select(
    field("name").trim().as("whitespaceTrimmedName")
  )
);
```

##### Swift

```swift
let result = try await db.pipeline()
  .collection("books")
  .select([
    Field("name").trim(" \n\t").as("whitespaceTrimmedName")
  ])
  .execute()
```

##### Kotlin Android

```kotlin
val result = db.pipeline()
    .collection("books")
    .select(
        field("name").trim().alias("whitespaceTrimmedName")
    )
    .execute()
```

##### Java Android

```java
Task<Pipeline.Snapshot> result = db.pipeline()
    .collection("books")
    .select(
        field("name").trim().alias("whitespaceTrimmedName")
    )
    .execute();
```

##### Python

```python
from google.cloud.firestore_v1.pipeline_expressions import Field

result = (
    client.pipeline()
    .collection("books")
    .select(Field.of("name").trim().as_("whitespaceTrimmedName"))
    .execute()
)
```

##### Java

```java
Pipeline.Snapshot result =
    firestore
        .pipeline()
        .collection("books")
        .select(trim(field("name")).as("whitespaceTrimmedName"))
        .execute()
        .get();
```

##### Go

```go
snapshot := client.Pipeline().
    Collection("books").
    Select(firestore.Fields(
        firestore.Trim(firestore.FieldOf("name")).As("whitespaceTrimmedName"),
    )).
    Execute(ctx)
```

### LTRIM

**Syntax:**

```
ltrim[T <: STRING | BYTES](value: T, to_trim: T) -> T
ltrim[T <: STRING | BYTES](value: T) -> T
```

**Description:**

Trims a specified set of `BYTES` or `CHARS` from the beginning of the supplied `value` .

- If `to_trim` is not provided, trims leading whitespace characters.

**Examples:**

When `to_trim` is not provided:

| value   | `ltrim(value)` |
|---------|----------------|
| " foo " | "foo "         |
| "foo"   | "foo"          |

When `to_trim` is provided:

| value     | to_trim | `ltrim(value, to_trim)` |
|-----------|---------|-------------------------|
| "aaabc"   | "a"     | "bc"                    |
| "abacaba" | "ba"    | "caba"                  |
| "é"       | "é"     | ""                      |

### RTRIM

**Syntax:**

```
rtrim[T <: STRING | BYTES](value: T, to_trim: T) -> T
rtrim[T <: STRING | BYTES](value: T) -> T
```

**Description:**

Trims a specified set of `BYTES` or `CHARS` from the end of the supplied `value` .

- If `to_trim` is not provided, trims trailing whitespace characters.

**Examples:**

When `to_trim` is not provided:

| value   | `rtrim(value)` |
|---------|----------------|
| " foo " | " foo"         |
| "foo"   | "foo"          |

When `to_trim` is provided:

| value     | to_trim | `rtrim(value, to_trim)` |
|-----------|---------|-------------------------|
| "abccc"   | "c"     | "ab"                    |
| "abacaba" | "ba"    | "abac"                  |
| "é"       | "é"     | ""                      |

### SPLIT

**Syntax:**

```
split(input: STRING) -> ARRAY<STRING>
split[T <: STRING | BYTES](input: T, delimiter: T) -> ARRAY<T>
```

**Description:**

Splits a `STRING` or `BYTES` value, using a delimiter.

- For `STRING` the default delimiter is the comma `,` . The delimiter is treated as a single string.

- For `BYTES` , you must specify a delimiter.

- Splitting on an empty delimiter produces an array of Unicode codepoints for `STRING` values, and an array of `BYTES` for `BYTES` values.

- Splitting an empty `STRING` returns an `ARRAY` with a single empty `STRING` .

**Examples:**

When `delimiter` is not provided:

| input         | `split(input)`          |
|---------------|-------------------------|
| "foo,bar,foo" | \["foo", "bar", "foo"\] |
| "foo"         | \["foo"\]               |
| ",foo,"       | \["", "foo", ""\]       |
| ""            | \[""\]                  |
| b"C120C2C4"   | error                   |

When `delimiter` is provided:

| input         | delimiter | `split(input, delimiter)` |
|---------------|-----------|---------------------------|
| "foo bar foo" | " "       | \["foo", "bar", "foo"\]   |
| "foo bar foo" | "z"       | \["foo bar foo"\]         |
| "abc"         | ""        | \["a", "b", "c"\]         |
| b"C1,C2,C4"   | b","      | \[b"C1", b"C2", b"C4"\]   |
| b"ABC"        | b""       | \[b"A", b"B", b"C"\]      |
| "foo"         | b"C1"     | error                     |

## What's next

- See the [Pipeline Queries overview](https://docs.cloud.google.com/firestore/docs/pipeline/overview)
