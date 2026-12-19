---
name: documents/docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types
uri: https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types
title: Index
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

Cloud Firestore indexes enable simple and complex queries against documents in a database.

In Standard edition databases, single-field indexes are managed using the [`google.firestore.admin.v1.Field`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.collectionGroups.fields#Field) resource, and composite indexes are managed using the [`google.firestore.admin.v1.Index`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Index) resource.

In Enterprise edition databases, both single-field and composite indexes are managed using the [`google.firestore.admin.v1.Index`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Index) resource.

**JSON representation**

```
{
  "name": string,
  "queryScope": enum (QueryScope),
  "apiScope": enum (ApiScope),
  "fields": [
    {
      object (IndexField)
    }
  ],
  "state": enum (State),
  "density": enum (Density),
  "multikey": boolean,
  "shardCount": integer,
  "unique": boolean,
  "searchIndexOptions": {
    object (SearchIndexOptions)
  }
}
```

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>name</code></td>
<td><p><code>string</code></p>
<p>A server-defined name for this index. Output only.</p>
<p>When used in the <a href="https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Index"><code>google.firestore.admin.v1.Index</code></a> resource, the value is of the form: <code>projects/{projectId}/databases/{databaseId}/collectionGroups/{collectionId}/indexes/{index_id}</code></p>
<p>When used in the <a href="https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.collectionGroups.fields#Field"><code>google.firestore.admin.v1.Field</code></a> resource, the value is empty.</p></td>
</tr>
<tr class="even">
<td><code>queryScope</code></td>
<td><p><code>enum ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/QueryScope"><code>QueryScope</code></a><code> )</code></p>
<p>Indexes with a collection query scope specified allow queries against a collection that is the child of a specific document, specified at query time, and that has the same collection ID.</p>
<p>Indexes with a collection group query scope specified allow queries against all collections descended from a specific document, specified at query time, and that have the same collection ID as this index.</p></td>
</tr>
<tr class="odd">
<td><code>apiScope</code></td>
<td><p><code>enum ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/ApiScope"><code>ApiScope</code></a><code> )</code></p>
<p>The API scope supported by this index.</p></td>
</tr>
<tr class="even">
<td><code>fields[]</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Index#IndexField"><code>IndexField</code></a><code> )</code></p>
<p>The fields supported by this index.</p>
<p>At most 100 fields may be specified.</p>
<p>In Standard edition databases only:</p>
<ul>
<li>At least 2 fields must be specified.</li>
<li>The last field entry is always for the field path <code>__name__</code> . If, on creation, <code>__name__</code> was not specified as the last field, it will be added automatically with the same direction as that of the last field defined. If the final field in the index is not directional, the <code>__name__</code> will be ordered ASCENDING (unless explicitly specified).</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>state</code></td>
<td><p><code>enum ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/State"><code>State</code></a><code> )</code></p>
<p>Output only. The serving state of the index.</p></td>
</tr>
<tr class="even">
<td><code>density</code></td>
<td><p><code>enum ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Density"><code>Density</code></a><code> )</code></p>
<p>Immutable. The density configuration of the index.</p></td>
</tr>
<tr class="odd">
<td><code>multikey</code></td>
<td><p><code>boolean</code></p>
<p>Optional. Whether the index is multikey. By default, the index is not multikey. For non-multikey indexes, none of the paths in the index definition reach or traverse an array, except via an explicit array index. For multikey indexes, at most one of the paths in the index definition reach or traverse an array, except via an explicit array index. Violations will result in errors.</p>
<p>Note this field only applies to index with MONGODB_COMPATIBLE_API ApiScope.</p></td>
</tr>
<tr class="even">
<td><code>shardCount</code></td>
<td><p><code>integer</code></p>
<p>Optional. The number of physical shards for the index.</p>
<p>In Cloud Firestore, data and index entries are stored in contiguous, ordered key ranges called splits. While document keys within a collection are hashed to distribute write traffic across splits, secondary index entries are ordered lexicographically by their indexed field values.</p>
<p>When an index contains fields with sequential or monotonically increasing or decreasing values (such as timestamps or auto-incrementing IDs), every incoming index write targets the boundary of the index keyspace on a single split. Because sequential writes continuously advance to the newest split at the edge of the range, automatic load-based splitting cannot divide the write traffic across storage servers. Under high write rates, this concentration creates an append hotspot on that single split, resulting in elevated write latency, contention errors, and transaction aborts.</p>
<p>Sharded indexes solve this write bottleneck by hash partitioning the secondary index keyspace. When <code>shardCount</code> is configured to N, Firestore automatically prepends a virtual computed shard field (with values from 0 to N-1) as the leading field of the index. This splits a single sequential key range into N independent key ranges, uniformly scattering adjacent writes across distinct splits and storage servers to enable linear write scaling.</p>
<p>Query trade-offs:</p>
<p>Hash partitioning trades query performance for write throughput. Because matching index entries are scattered across all shards, queries executing against a sharded index cannot read from a single contiguous range. The query engine must fan out parallel seeks across all N shards and merge the ordered results. Even index point lookups and queries with <code>LIMIT 1</code> must seek across all N shards.</p>
<p>Sizing and best practices:</p>
<ul>
<li>Indexes cannot be updated in-place. <code>shardCount</code> is immutable once an index is created; to "reshard" an index, create a new index with the desired <code>shardCount</code> and delete the original index.</li>
<li>Use sharded indexes only for indexes experiencing write bottlenecks (typically exceeding 500-1,000 writes/sec) on sequential or timestamp fields.</li>
<li>Do not shard indexes on uniformly distributed fields (such as UUIDs or hash tokens), where writes naturally spread across splits without sharding. Sharding uniform indexes adds query overhead without improving write throughput.</li>
<li>Do not shard read-heavy or low-write collections.</li>
<li>Size <code>shardCount</code> based on expected peak write throughput. Because a single split sustains roughly 500-1,000 writes/sec on sequential keys, estimate <code>shardCount ≈ ceil(peak_write_qps / 500)</code> .</li>
<li>e.g., 4 for up to ~2,000-4,000 writes/sec, 16 for up to ~10,000+ writes/sec.</li>
<li>Setting an excessively high shard count produces diminishing write returns while needlessly increasing read latency and seek costs.</li>
</ul>
<p>If &lt;= 1, the index is unsharded (1 physical shard).</p></td>
</tr>
<tr class="odd">
<td><code>unique</code></td>
<td><p><code>boolean</code></p>
<p>Optional. Whether it is an unique index. Unique index ensures all values for the indexed field(s) are unique across documents.</p></td>
</tr>
<tr class="even">
<td><code>searchIndexOptions</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Index#SearchIndexOptions"><code>SearchIndexOptions</code></a><code> )</code></p>
<p>Optional. Options for search indexes that are at the index definition level. This field is only currently supported for indexes with MONGODB_COMPATIBLE_API ApiScope.</p></td>
</tr>
</tbody>
</table>

## IndexField

A field in an index. The fieldPath describes which field is indexed, the value_mode describes how the field value is indexed.

**JSON representation**

```
{
  "fieldPath": string,

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "order": enum (Order),
  "arrayConfig": enum (ArrayConfig),
  "vectorConfig": {
    object (VectorConfig)
  },
  "searchConfig": {
    object (SearchConfig)
  }
  // End of mutually exclusive fields.
}
```

| Fields                                                                                                                                     |                                                                                                                                                                                                                       |
|--------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `fieldPath`                                                                                                                                | `string` Can be **name** . For single field indexes, this must match the name of the field or may be omitted.                                                                                                         |
| How the field value is indexed. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response: |                                                                                                                                                                                                                       |
| `order`                                                                                                                                    | `enum ( `[`Order`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Order)` )` Indicates that this field supports ordering by the specified order or comparing using =, !=, \<, \<=, \>, \>=. |
| `arrayConfig`                                                                                                                              | `enum ( `[`ArrayConfig`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/ArrayConfig)` )` Indicates that this field supports operations on `arrayValue` s.                                   |
| `vectorConfig`                                                                                                                             | `object ( `[`VectorConfig`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Index#VectorConfig)` )` Indicates that this field supports nearest neighbor and distance operations on vector.   |
| `searchConfig`                                                                                                                             | `object ( `[`SearchConfig`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Index#SearchConfig)` )` Indicates that this field supports search operations.                                    |
| End of mutually exclusive fields.                                                                                                          |                                                                                                                                                                                                                       |

## VectorConfig

The index configuration to support vector search operations

**JSON representation**

```
{
  "dimension": integer,

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "flat": {
    object (FlatIndex)
  }
  // End of mutually exclusive fields.
}
```

| Fields                                                                                                                             |                                                                                                                                                                                                     |
|------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `dimension`                                                                                                                        | `integer` Required. The vector dimension this configuration applies to. The resulting index will only include vectors of this dimension, and can be used for vector search with the same dimension. |
| The type of index used. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response: |                                                                                                                                                                                                     |
| `flat`                                                                                                                             | `object ( `[`FlatIndex`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Index#FlatIndex)` )` Indicates the vector index is a flat index.                                  |
| End of mutually exclusive fields.                                                                                                  |                                                                                                                                                                                                     |

## FlatIndex

This type has no fields.

An index that stores vectors in a flat data structure, and supports exhaustive search.

## SearchConfig

The configuration for how to index a field for search.

**JSON representation**

```
{
  "textSpec": {
    object (SearchTextSpec)
  },
  "geoSpec": {
    object (SearchGeoSpec)
  }
}
```

| Fields     |                                                                                                                                                                                                            |
|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `textSpec` | `object ( `[`SearchTextSpec`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Index#SearchTextSpec)` )` Optional. The specification for building a text search index for a field. |
| `geoSpec`  | `object ( `[`SearchGeoSpec`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Index#SearchGeoSpec)` )` Optional. The specification for building a geo search index for a field.    |

## SearchTextSpec

The specification for how to build a text search index for a field.

**JSON representation**

```
{
  "indexSpecs": [
    {
      object (SearchTextIndexSpec)
    }
  ]
}
```

| Fields         |                                                                                                                                                                                                                                                                      |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `indexSpecs[]` | `object ( `[`SearchTextIndexSpec`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Index#SearchTextIndexSpec)` )` Required. Specifications for how the field should be indexed. Repeated so that the field can be indexed in multiple ways. |

## SearchTextIndexSpec

Specification of how the field should be indexed for search text indexes.

**JSON representation**

```
{
  "indexType": enum (TextIndexType),
  "matchType": enum (TextMatchType)
}
```

| Fields      |                                                                                                                                                                     |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `indexType` | `enum ( `[`TextIndexType`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/TextIndexType)` )` Required. How to index the text field value. |
| `matchType` | `enum ( `[`TextMatchType`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/TextMatchType)` )` Required. How to match the text field value. |

## SearchGeoSpec

The specification for how to build a geo search index for a field.

**JSON representation**

```
{
  "geoJsonIndexingDisabled": boolean
}
```

| Fields                    |                                                                                                                                                                             |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `geoJsonIndexingDisabled` | `boolean` Optional. Disables geoJSON indexing for the field. By default, geoJSON points are indexed. Firestore GeoPoints are indexed regardless of the value of this field. |

## SearchIndexOptions

Options for search indexes at the definition level.

**JSON representation**

```
{
  "textLanguage": string,
  "textLanguageOverrideFieldPath": string
}
```

| Fields                          |                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `textLanguage`                  | `string` Optional. The language to use for text search indexes. Used as the default language if not overridden at the document level by specifying the `text_language_override_field` . The language is specified as a BCP 47 language code. For indexes with MONGODB_COMPATIBLE_API ApiScope: If unspecified, the default language is English. For indexes with `ANY_API` ApiScope: If unspecified, the default behavior is autodetect. |
| `textLanguageOverrideFieldPath` | `string` Optional. The field in the document that specifies which language to use for that specific document. For indexes with MONGODB_COMPATIBLE_API ApiScope: if unspecified, the language is taken from the "language" field if it exists or from `textLanguage` if it does not.                                                                                                                                                      |
