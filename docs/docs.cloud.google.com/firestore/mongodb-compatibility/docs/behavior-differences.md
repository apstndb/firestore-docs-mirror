---
name: documents/docs.cloud.google.com/firestore/mongodb-compatibility/docs/behavior-differences
uri: https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/behavior-differences
title: Behavior differences
description: Get to know the behavior differences between Firestore with MongoDB compatibility and MongoDB.
data_source: docs.cloud.google.com
---

# Behavior differences

This page describes behavioral differences between Firestore with MongoDB compatibility and MongoDB.

For a breakdown of supported features depending on MongoDB version, see:

- [Supported features: 8.0](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/supported-features-80)
- [Supported features: 7.0](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/supported-features-70)
- [Supported features: 6.0](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/supported-features-60)
- [Supported features: 5.0](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/supported-features-50)

## Connections and databases

- Each connection is limited to a single Firestore with MongoDB compatibility database.
- A database must be created before connecting to it.

## Naming

The following differences apply to naming parts of your data model.

### Collections

- Collection names matching `__.*__` are not supported.

### Fields

- Field names matching `__fs_.*__` , `__.{1,3}:.*__` , or `__esc.*__` are reserved and not supported as regular field names (certain `__fs_.*__` and `__esc.*__` names are used for [Firestore interoperability](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/supported-data-types-drivers#bson-type-compatibility) ).

## Documents

- The maximum document size is 16 MiB.
- The maximum nesting depth of fields is 20. Each Array and Object-typed field adds one level to the overall depth.
- In Eventarc events, documents larger than 10 MiB are not included in the event payload.

### `_id` field

- The top-level `_id` field must be an ObjectId, String, 64-bit integer, 32-bit integer, Double, Binary, Boolean, or Object. Other BSON types are not supported.

## Values

- The JavaScript, Symbol, DBPointer, and Undefined BSON types are not supported.

### Date

- Date values must fall in `[0001-01-01T00:00:00Z, 9999-12-31T23:59:59Z]` .

### Decimal128

- `NaN` , positive infinity, and negative infinity values are canonicalized on write.
- Decimal128 arithmetic is supported for `$abs` , `$add` , `$avg` , `$divide` , `$mod` (aggregation expression), `$multiply` , `$subtract` , and `$sum` . Other arithmetic and math operators ( `$ceil` , `$exp` , `$floor` , `$ln` , `$log` , `$log10` , `$pow` , `$round` , `$sqrt` , `$trunc` , and the `$mod` query filter) don't support Decimal128 values.

### Double

- `NaN` values are canonicalized on write.

### Regular expression

- Regular expression options must be valid ("i", "m", "s", "u", or "x") and provided in alphabetical order without repeats.

## Queries

- Natural sort order (queries without an explicit sort) does not match insertion order or order by `_id` ascending.

## Aggregations

- Aggregations are limited to 250 stages.
- The `$merge` and `$out` stages are not supported. See the [commands](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/behavior-differences#commands) section for a complete list of supported stages and operators.
- The `$facet` stage does not support `$rand` or `$sample` in the input stages because it's a volatile expression.

## Writes

- Documents with names beginning with a dollar sign ("\$") cannot be created using the upsert feature of `update` or `findAndModify` .
- Make sure your connection string includes `retryWrites=false` (or use the method appropriate to your driver) to make sure the driver does not attempt to use this feature. Retryable writes are not supported.

## Transactions

- Snapshot isolation and serializable transactions are supported.

- By default, transactions use optimistic concurrency controls with snapshot isolation.

## Read concern

- Firestore with MongoDB compatibility supports the `snapshot` , `majority` , and `linearizable` read concerns. The default is `snapshot` which refers to snapshot isolation.

  Use `linearizable` when the application requires strict consistency and must prevent write skew anomalies. For other workloads, `snapshot` can improve performance and reduce transaction contention.

## Write concern

- Only `w: 'majority'` and `w: 1` write concerns are supported.

## Read preference

- Only the `primary` , `primaryPreferred` , `primary_preferred` , `secondary_preferred` , and `nearest` read concerns are supported.

## Indexes

- Wildcard indexes are not supported.
- Firestore with MongoDB compatibility does not automatically create an index on `_id` , but it ensures values of `_id` are unique within a collection. To achieve similar sorting behavior, you need to explicitly create an ordered index on the `_id` field. However, be mindful of potential hotspot issues, especially if your `_id` values are monotonically increasing or decreasing (e.g., timestamps), as this can impact performance at scale.
- Indexes without multi-key enabled are not automatically changed to [multi-key indexes](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/index-overview#multi-key_indexes_for_array_values) based on write operations. You must enable multi-key when you create the index and the option cannot be changed.

## Errors

- Error codes and messages may differ between Firestore with MongoDB compatibility and MongoDB.

## Commands

The following behavior differences apply to specific commands.

- Commands not listed in the following tables are unsupported.
- `comment` is accepted by most commands but is ignored.
- `maxTimeMS` is accepted by most commands but may be ignored.

### Queries

and writes

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Command</strong></th>
<th><strong>Unsupported Fields</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><code>find</code></p></td>
<td><ul>
<li><code>max</code></li>
</ul>
<ul>
<li><code>min</code></li>
</ul>
<ul>
<li><code>returnKey</code></li>
</ul>
<ul>
<li><code>showRecordId</code></li>
</ul>
<ul>
<li><code>tailable</code></li>
</ul>
<ul>
<li><code>oplogReplay</code></li>
</ul>
<ul>
<li><code>noCursorTimeout</code></li>
</ul>
<ul>
<li><code>awaitData</code></li>
</ul>
<ul>
<li><code>allowPartialResults</code></li>
</ul>
<ul>
<li><code>collation</code></li>
</ul>
<ul>
<li><code>allowDiskUsage</code></li>
</ul>
<ul>
<li><code>let</code></li>
</ul></td>
</tr>
<tr class="even">
<td><p><code>aggregate</code></p></td>
<td><ul>
<li><code>collation</code></li>
</ul>
<ul>
<li><code>let</code></li>
</ul></td>
</tr>
<tr class="odd">
<td><p><code>insert</code></p></td>
<td><p>(none)</p></td>
</tr>
<tr class="even">
<td><p><code>update</code></p></td>
<td>Within an update statement:<br />
<br />

<ul>
<li><code>collation</code></li>
</ul></td>
</tr>
<tr class="odd">
<td><p><code>delete</code></p></td>
<td>Within a delete statement:<br />
<br />

<ul>
<li><code>collation</code></li>
</ul></td>
</tr>
<tr class="even">
<td><p><code>findAndModify</code></p></td>
<td><ul>
<li><code>collation</code></li>
</ul>
<ul>
<li><code>let</code></li>
</ul></td>
</tr>
<tr class="odd">
<td><p><code>count</code></p></td>
<td><ul>
<li><code>collation</code></li>
</ul></td>
</tr>
<tr class="even">
<td><p><code>distinct</code></p></td>
<td><ul>
<li><code>collation</code></li>
</ul></td>
</tr>
<tr class="odd">
<td><p><code>getMore</code></p></td>
<td><ul>
<li><code>comment</code></li>
</ul></td>
</tr>
<tr class="even">
<td><p><code>killCursors</code></p></td>
<td><p>(none)</p></td>
</tr>
<tr class="odd">
<td><p><code>explain</code></p></td>
<td><p>(none)</p></td>
</tr>
</tbody>
</table>

### Transactions

and sessions

| **Command**         | **Unsupported Fields** |
|---------------------|------------------------|
| `commitTransaction` | (none)                 |
| `abortTransaction`  | (none)                 |
| `endSessions`       | (none)                 |

### Administration

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Command</strong></th>
<th><strong>Unsupported Fields</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><code>listDatabases</code></p></td>
<td><ul>
<li><code>authorizedDatabases</code></li>
</ul></td>
<td><code>filter</code> must be empty if provided.</td>
</tr>
<tr class="even">
<td><p><code>listCollections</code></p></td>
<td><p>(none)</p></td>
<td><code>authorizedCollections</code> must be false if provided.</td>
</tr>
<tr class="odd">
<td><p><code>listIndexes</code></p></td>
<td><p>(none)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p><code>createIndexes</code></p></td>
<td><p>(none)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><code>dropIndexes</code></p></td>
<td><p>(none)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p><code>createCollection</code></p></td>
<td><ul>
<li><code>timeseries</code></li>
</ul>
<ul>
<li><code>expireAfterSeconds</code></li>
</ul>
<ul>
<li><code>clusteredIndex</code></li>
</ul>
<ul>
<li><code>changeStreamPreAndPostImages</code></li>
</ul>
<ul>
<li><code>size</code></li>
</ul>
<ul>
<li><code>max</code></li>
</ul>
<ul>
<li><code>storageEngine</code></li>
</ul>
<ul>
<li><code>validator</code></li>
</ul>
<ul>
<li><code>validationLevel</code></li>
</ul>
<ul>
<li><code>validationAction</code></li>
</ul>
<ul>
<li><code>indexOptionDefaults</code></li>
</ul>
<ul>
<li><code>viewOn</code></li>
</ul>
<ul>
<li><code>pipeline</code></li>
</ul>
<ul>
<li><code>collation</code></li>
</ul>
<ul>
<li><code>encryptedFields</code></li>
</ul></td>
<td>This command is a no-op.<br />
<br />
<code>capped</code> must be false if provided.</td>
</tr>
<tr class="odd">
<td><p><code>drop</code></p></td>
<td><p>(none)</p></td>
<td></td>
</tr>
</tbody>
</table>

### Drop collection limitations

The following limitations apply when you drop a collection:

- **Size limit:** Dropping large collections may result in connection timeouts. Increase the connection deadline if you see timeouts. You can use [bulk delete](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/bulk-delete) as an alternative.
- **Events:** Drop collection events are not generated for Eventarc when using the `drop` command.

## What's next

- Run the [Quickstart: Create a database and connect to it](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/create-and-query-database) .
- For a full list of supported features, see [Supported MongoDB data types, drivers, and features](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/supported-data-types-drivers) .
