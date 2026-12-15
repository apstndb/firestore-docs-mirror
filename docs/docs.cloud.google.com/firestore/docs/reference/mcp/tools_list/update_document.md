---
name: documents/docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/update_document
uri: https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/update_document
title: 'MCP Tools Reference: firestore.googleapis.com'
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

## Tool: `update_document`

Update a document from a Firestore database.

The following code sample shows how to use `curl` to call the `update_document` MCP tool.

**Curl Request**

```bash
curl --location 'https://firestore.googleapis.com/mcp' \
--header 'content-type: application/json' \
--header 'accept: application/json, text/event-stream' \
--data '{
  "method": "tools/call",
  "params": {
    "name": "update_document",
    "arguments": {
      // Provide these details according to the MCP tool specification.
    }
  },
  "jsonrpc": "2.0",
  "id": 1
}'
```

## Input Schema

The request for `Firestore.UpdateDocument` .

### UpdateDocumentRequest

**JSON representation**

```
{
  "document": {
    object (Document)
  },
  "updateMask": {
    object (DocumentMask)
  },
  "mask": {
    object (DocumentMask)
  },
  "currentDocument": {
    object (Precondition)
  }
}
```

| Fields            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `document`        | `object ( `[`Document`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Document)` )` Required. The updated document. Creates the document if it does not already exist.                                                                                                                                                                                                                                        |
| `updateMask`      | `object ( `[`DocumentMask`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Input.Schema.DocumentMask)` )` The fields to update. None of the field paths in the mask may contain a reserved name. If the document exists on the server and has fields not referenced in the mask, they are left unchanged. Fields referenced in the mask, but not present in the input document, are deleted from the document on the server. |
| `mask`            | `object ( `[`DocumentMask`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Input.Schema.DocumentMask)` )` The fields to return. If not set, returns all fields. If the document has a field that is not present in this mask, that field will not be returned in the response.                                                                                                                                               |
| `currentDocument` | `object ( `[`Precondition`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/update_document#Input.Schema.Precondition)` )` An optional precondition on the document. The request will fail if this is set and not met by the target document.                                                                                                                                                                                              |

### Document

**JSON representation**

```
{
  "name": string,
  "fields": {
    string: {
      object (Value)
    },
    ...
  },
  "createTime": string,
  "updateTime": string
}
```

| Fields       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`       | `string` The resource name of the document, for example `projects/{project_id}/databases/{database_id}/documents/{document_path}` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `fields`     | `map (key: string, value: object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` ))` The document's fields. The map keys represent field names. Field names matching the regular expression `__.*__` are reserved. Reserved field names are forbidden except in certain documented contexts. The field names, represented as UTF-8, must not exceed 1,500 bytes and cannot be empty. Field paths may be used in other contexts to refer to structured fields defined here. For `map_value` , the field path is represented by a dot-delimited ( `.` ) string of segments. Each segment is either a simple field name (defined below) or a quoted field name. For example, the structured field `"foo" : { map_value: { "x&y" : { string_value: "hello" }}}` would be represented by the field path `` foo.`x&y` `` . A simple field name contains only characters `a` to `z` , `A` to `Z` , `0` to `9` , or `_` , and must not start with `0` to `9` . For example, `foo_bar_17` . A quoted field name starts and ends with `` ` `` and may contain any character. Some characters, including `` ` `` , must be escaped using a `\` . For example, `` `x&y` `` represents `x&y` and `` `bak\`tik` `` represents `` bak`tik `` . An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |
| `createTime` | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. The time at which the document was created. This value increases monotonically when a document is deleted then recreated. It can also be compared to values from other documents and the `read_time` of a query. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `updateTime` | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. The time at which the document was last changed. This value is initially set to the `create_time` then increases monotonically with each change to the document. It can also be compared to values from other documents and the `read_time` of a query. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

### FieldsEntry

**JSON representation**

```
{
  "key": string,
  "value": {
    object (Value)
  }
}
```

| Fields  |                                                                                                                                  |
|---------|----------------------------------------------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                                                         |
| `value` | `object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` )` |

### Value

**JSON representation**

```
{

  // Union field value_type can be only one of the following:
  "nullValue": null,
  "booleanValue": boolean,
  "integerValue": string,
  "doubleValue": number,
  "timestampValue": string,
  "stringValue": string,
  "bytesValue": string,
  "referenceValue": string,
  "geoPointValue": {
    object (LatLng)
  },
  "arrayValue": {
    object (ArrayValue)
  },
  "mapValue": {
    object (MapValue)
  },
  "fieldReferenceValue": string,
  "variableReferenceValue": string,
  "functionValue": {
    object (Function)
  },
  "pipelineValue": {
    object (Pipeline)
  }
  // End of list of possible types for union field value_type.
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
<td>Union field <code>value_type</code> . Must have a value set. <code>value_type</code> can be only one of the following:</td>
<td></td>
</tr>
<tr class="even">
<td><code>nullValue</code></td>
<td><p><code>null</code></p>
<p>A null value.</p></td>
</tr>
<tr class="odd">
<td><code>booleanValue</code></td>
<td><p><code>boolean</code></p>
<p>A boolean value.</p></td>
</tr>
<tr class="even">
<td><code>integerValue</code></td>
<td><p><code>string ( </code><a href="https://developers.google.com/discovery/v1/type-format"><code>int64</code></a><code> format)</code></p>
<p>An integer value.</p></td>
</tr>
<tr class="odd">
<td><code>doubleValue</code></td>
<td><p><code>number</code></p>
<p>A double value.</p></td>
</tr>
<tr class="even">
<td><code>timestampValue</code></td>
<td><p><code>string ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a><code> format)</code></p>
<p>A timestamp value.</p>
<p>Precise only to microseconds. When stored, any additional precision is rounded down.</p>
<p>Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: <code>"2014-10-02T15:01:23Z"</code> , <code>"2014-10-02T15:01:23.045123456Z"</code> or <code>"2014-10-02T15:01:23+05:30"</code> .</p></td>
</tr>
<tr class="odd">
<td><code>stringValue</code></td>
<td><p><code>string</code></p>
<p>A string value.</p>
<p>In Standard edition databases:</p>
<ul>
<li>The string, represented as UTF-8, must not exceed 1 MiB - 89 bytes.</li>
<li>Only the first 1,500 bytes of the UTF-8 representation are considered by queries.</li>
</ul>
<p>In Enterprise edition databases, there is no limit on the size of the value. However, it is still subject to document and index entry size limits.</p></td>
</tr>
<tr class="even">
<td><code>bytesValue</code></td>
<td><p><code>string ( </code><a href="https://developers.google.com/discovery/v1/type-format"><code>bytes</code></a><code> format)</code></p>
<p>A bytes value.</p>
<p>In Standard edition databases:</p>
<ul>
<li>The value must not exceed 1 MiB - 89 bytes.</li>
<li>Only the first 1,500 bytes are considered by queries.</li>
</ul>
<p>In Enterprise edition databases, there is no limit on the size of the value. However, it is still subject to document and index entry size limits.</p>
<p>A base64-encoded string.</p></td>
</tr>
<tr class="odd">
<td><code>referenceValue</code></td>
<td><p><code>string</code></p>
<p>A reference to a document. For example: <code>projects/{project_id}/databases/{database_id}/documents/{document_path}</code> .</p></td>
</tr>
<tr class="even">
<td><code>geoPointValue</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.LatLng"><code>LatLng</code></a><code> )</code></p>
<p>A geo point value representing a point on the surface of Earth.</p></td>
</tr>
<tr class="odd">
<td><code>arrayValue</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.ArrayValue"><code>ArrayValue</code></a><code> )</code></p>
<p>An array value.</p>
<p>In Standard edition databases, an array value cannot directly contain another array value, though it can contain a map which contains another array.</p>
<p>In Enterprise edition databases, an array value can contain another array value.</p></td>
</tr>
<tr class="even">
<td><code>mapValue</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.MapValue"><code>MapValue</code></a><code> )</code></p>
<p>A map value.</p></td>
</tr>
<tr class="odd">
<td><code>fieldReferenceValue</code></td>
<td><p><code>string</code></p>
<p>Value which references a field.</p>
<p>This is considered relative (vs absolute) since it only refers to a field and not a field within a particular document.</p>
<p><strong>Requires:</strong></p>
<ul>
<li><p>Must follow [field reference][FieldReference.field_path] limitations.</p></li>
<li><p>Not allowed to be used when writing documents.</p></li>
</ul></td>
</tr>
<tr class="even">
<td><code>variableReferenceValue</code></td>
<td><p><code>string</code></p>
<p>Pointer to a variable defined elsewhere in a pipeline.</p>
<p>Unlike <code>field_reference_value</code> which references a field within a document, this refers to a variable, defined in a separate namespace than the fields of a document.</p></td>
</tr>
<tr class="odd">
<td><code>functionValue</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Function"><code>Function</code></a><code> )</code></p>
<p>A value that represents an unevaluated expression.</p>
<p><strong>Requires:</strong></p>
<ul>
<li>Not allowed to be used when writing documents.</li>
</ul></td>
</tr>
<tr class="even">
<td><code>pipelineValue</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Pipeline"><code>Pipeline</code></a><code> )</code></p>
<p>A value that represents an unevaluated pipeline.</p>
<p><strong>Requires:</strong></p>
<ul>
<li>Not allowed to be used when writing documents.</li>
</ul></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
</tbody>
</table>

### Timestamp

**JSON representation**

```
{
  "seconds": string,
  "nanos": integer
}
```

| Fields    |                                                                                                                                                                                                                                                                                                                      |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `seconds` | `string ( `[`int64`](https://developers.google.com/discovery/v1/type-format)` format)` Represents seconds of UTC time since Unix epoch 1970-01-01T00:00:00Z. Must be between -62135596800 and 253402300799 inclusive (which corresponds to 0001-01-01T00:00:00Z to 9999-12-31T23:59:59Z).                            |
| `nanos`   | `integer` Non-negative fractions of a second at nanosecond resolution. This field is the nanosecond portion of the duration, not an alternative to seconds. Negative second values with fractions must still have non-negative nanos values that count forward in time. Must be between 0 and 999,999,999 inclusive. |

### LatLng

**JSON representation**

```
{
  "latitude": number,
  "longitude": number
}
```

| Fields      |                                                                                |
|-------------|--------------------------------------------------------------------------------|
| `latitude`  | `number` The latitude in degrees. It must be in the range \[-90.0, +90.0\].    |
| `longitude` | `number` The longitude in degrees. It must be in the range \[-180.0, +180.0\]. |

### ArrayValue

**JSON representation**

```
{
  "values": [
    {
      object (Value)
    }
  ]
}
```

| Fields     |                                                                                                                                                       |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `values[]` | `object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` )` Values in the array. |

### MapValue

**JSON representation**

```
{
  "fields": {
    string: {
      object (Value)
    },
    ...
  }
}
```

| Fields   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `fields` | `map (key: string, value: object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` ))` The map's fields. The map keys represent field names. Field names matching the regular expression `__.*__` are reserved. Reserved field names are forbidden except in certain documented contexts. The map keys, represented as UTF-8, must not exceed 1,500 bytes and cannot be empty. An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |

### FieldsEntry

**JSON representation**

```
{
  "key": string,
  "value": {
    object (Value)
  }
}
```

| Fields  |                                                                                                                                  |
|---------|----------------------------------------------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                                                         |
| `value` | `object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` )` |

### Function

**JSON representation**

```
{
  "name": string,
  "args": [
    {
      object (Value)
    }
  ],
  "options": {
    string: {
      object (Value)
    },
    ...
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
<p>Required. The name of the function to evaluate.</p>
<p><strong>Requires:</strong></p>
<ul>
<li>must be in snake case (lower case with underscore separator).</li>
</ul></td>
</tr>
<tr class="even">
<td><code>args[]</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value"><code>Value</code></a><code> )</code></p>
<p>Optional. Ordered list of arguments the given function expects.</p></td>
</tr>
<tr class="odd">
<td><code>options</code></td>
<td><p><code>map (key: string, value: object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value"><code>Value</code></a><code> ))</code></p>
<p>Optional. Optional named arguments that certain functions may support.</p>
<p>An object containing a list of <code>"key": value</code> pairs. Example: <code>{ "name": "wrench", "mass": "1.3kg", "count": "3" }</code> .</p></td>
</tr>
</tbody>
</table>

### OptionsEntry

**JSON representation**

```
{
  "key": string,
  "value": {
    object (Value)
  }
}
```

| Fields  |                                                                                                                                  |
|---------|----------------------------------------------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                                                         |
| `value` | `object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` )` |

### Pipeline

**JSON representation**

```
{
  "stages": [
    {
      object (Stage)
    }
  ]
}
```

| Fields     |                                                                                                                                                                                |
|------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `stages[]` | `object ( `[`Stage`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Stage)` )` Required. Ordered list of stages to evaluate. |

### Stage

**JSON representation**

```
{
  "name": string,
  "args": [
    {
      object (Value)
    }
  ],
  "options": {
    string: {
      object (Value)
    },
    ...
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
<p>Required. The name of the stage to evaluate.</p>
<p><strong>Requires:</strong></p>
<ul>
<li>must be in snake case (lower case with underscore separator).</li>
</ul></td>
</tr>
<tr class="even">
<td><code>args[]</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value"><code>Value</code></a><code> )</code></p>
<p>Optional. Ordered list of arguments the given stage expects.</p></td>
</tr>
<tr class="odd">
<td><code>options</code></td>
<td><p><code>map (key: string, value: object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value"><code>Value</code></a><code> ))</code></p>
<p>Optional. Optional named arguments that certain functions may support.</p>
<p>An object containing a list of <code>"key": value</code> pairs. Example: <code>{ "name": "wrench", "mass": "1.3kg", "count": "3" }</code> .</p></td>
</tr>
</tbody>
</table>

### OptionsEntry

**JSON representation**

```
{
  "key": string,
  "value": {
    object (Value)
  }
}
```

| Fields  |                                                                                                                                  |
|---------|----------------------------------------------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                                                         |
| `value` | `object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` )` |

### DocumentMask

**JSON representation**

```
{
  "fieldPaths": [
    string
  ]
}
```

| Fields         |                                                                                                        |
|----------------|--------------------------------------------------------------------------------------------------------|
| `fieldPaths[]` | `string` The list of field paths in the mask. See `Document.fields` for a field path syntax reference. |

### Precondition

**JSON representation**

```
{

  // Union field condition_type can be only one of the following:
  "exists": boolean,
  "updateTime": string
  // End of list of possible types for union field condition_type.
}
```

| Fields                                                                                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|-------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Union field `condition_type` . The type of precondition. `condition_type` can be only one of the following: |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `exists`                                                                                                    | `boolean` When set to `true` , the target document must exist. When set to `false` , the target document must not exist.                                                                                                                                                                                                                                                                                                                                                                       |
| `updateTime`                                                                                                | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` When set, the target document must exist and have been last updated at that time. Timestamp must be microsecond aligned. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
|                                                                                                             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

### NullValue

Represents a JSON `null` .

`NullValue` is a sentinel, using an enum with only one value to represent the null value for the `Value` type union.

A field of type `NullValue` with any value other than `0` is considered invalid. Most ProtoJSON serializers will emit a `Value` with a `null_value` set as a JSON `null` regardless of the integer value, and so will round trip to a `0` value.

| Enums        |             |
|--------------|-------------|
| `NULL_VALUE` | Null value. |

## Output Schema

A Firestore document.

Must not exceed 1 MiB - 4 bytes.

### Document

**JSON representation**

```
{
  "name": string,
  "fields": {
    string: {
      object (Value)
    },
    ...
  },
  "createTime": string,
  "updateTime": string
}
```

| Fields       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`       | `string` The resource name of the document, for example `projects/{project_id}/databases/{database_id}/documents/{document_path}` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `fields`     | `map (key: string, value: object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` ))` The document's fields. The map keys represent field names. Field names matching the regular expression `__.*__` are reserved. Reserved field names are forbidden except in certain documented contexts. The field names, represented as UTF-8, must not exceed 1,500 bytes and cannot be empty. Field paths may be used in other contexts to refer to structured fields defined here. For `map_value` , the field path is represented by a dot-delimited ( `.` ) string of segments. Each segment is either a simple field name (defined below) or a quoted field name. For example, the structured field `"foo" : { map_value: { "x&y" : { string_value: "hello" }}}` would be represented by the field path `` foo.`x&y` `` . A simple field name contains only characters `a` to `z` , `A` to `Z` , `0` to `9` , or `_` , and must not start with `0` to `9` . For example, `foo_bar_17` . A quoted field name starts and ends with `` ` `` and may contain any character. Some characters, including `` ` `` , must be escaped using a `\` . For example, `` `x&y` `` represents `x&y` and `` `bak\`tik` `` represents `` bak`tik `` . An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |
| `createTime` | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. The time at which the document was created. This value increases monotonically when a document is deleted then recreated. It can also be compared to values from other documents and the `read_time` of a query. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `updateTime` | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. The time at which the document was last changed. This value is initially set to the `create_time` then increases monotonically with each change to the document. It can also be compared to values from other documents and the `read_time` of a query. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

### FieldsEntry

**JSON representation**

```
{
  "key": string,
  "value": {
    object (Value)
  }
}
```

| Fields  |                                                                                                                                  |
|---------|----------------------------------------------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                                                         |
| `value` | `object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` )` |

### Value

**JSON representation**

```
{

  // Union field value_type can be only one of the following:
  "nullValue": null,
  "booleanValue": boolean,
  "integerValue": string,
  "doubleValue": number,
  "timestampValue": string,
  "stringValue": string,
  "bytesValue": string,
  "referenceValue": string,
  "geoPointValue": {
    object (LatLng)
  },
  "arrayValue": {
    object (ArrayValue)
  },
  "mapValue": {
    object (MapValue)
  },
  "fieldReferenceValue": string,
  "variableReferenceValue": string,
  "functionValue": {
    object (Function)
  },
  "pipelineValue": {
    object (Pipeline)
  }
  // End of list of possible types for union field value_type.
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
<td>Union field <code>value_type</code> . Must have a value set. <code>value_type</code> can be only one of the following:</td>
<td></td>
</tr>
<tr class="even">
<td><code>nullValue</code></td>
<td><p><code>null</code></p>
<p>A null value.</p></td>
</tr>
<tr class="odd">
<td><code>booleanValue</code></td>
<td><p><code>boolean</code></p>
<p>A boolean value.</p></td>
</tr>
<tr class="even">
<td><code>integerValue</code></td>
<td><p><code>string ( </code><a href="https://developers.google.com/discovery/v1/type-format"><code>int64</code></a><code> format)</code></p>
<p>An integer value.</p></td>
</tr>
<tr class="odd">
<td><code>doubleValue</code></td>
<td><p><code>number</code></p>
<p>A double value.</p></td>
</tr>
<tr class="even">
<td><code>timestampValue</code></td>
<td><p><code>string ( </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a><code> format)</code></p>
<p>A timestamp value.</p>
<p>Precise only to microseconds. When stored, any additional precision is rounded down.</p>
<p>Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: <code>"2014-10-02T15:01:23Z"</code> , <code>"2014-10-02T15:01:23.045123456Z"</code> or <code>"2014-10-02T15:01:23+05:30"</code> .</p></td>
</tr>
<tr class="odd">
<td><code>stringValue</code></td>
<td><p><code>string</code></p>
<p>A string value.</p>
<p>In Standard edition databases:</p>
<ul>
<li>The string, represented as UTF-8, must not exceed 1 MiB - 89 bytes.</li>
<li>Only the first 1,500 bytes of the UTF-8 representation are considered by queries.</li>
</ul>
<p>In Enterprise edition databases, there is no limit on the size of the value. However, it is still subject to document and index entry size limits.</p></td>
</tr>
<tr class="even">
<td><code>bytesValue</code></td>
<td><p><code>string ( </code><a href="https://developers.google.com/discovery/v1/type-format"><code>bytes</code></a><code> format)</code></p>
<p>A bytes value.</p>
<p>In Standard edition databases:</p>
<ul>
<li>The value must not exceed 1 MiB - 89 bytes.</li>
<li>Only the first 1,500 bytes are considered by queries.</li>
</ul>
<p>In Enterprise edition databases, there is no limit on the size of the value. However, it is still subject to document and index entry size limits.</p>
<p>A base64-encoded string.</p></td>
</tr>
<tr class="odd">
<td><code>referenceValue</code></td>
<td><p><code>string</code></p>
<p>A reference to a document. For example: <code>projects/{project_id}/databases/{database_id}/documents/{document_path}</code> .</p></td>
</tr>
<tr class="even">
<td><code>geoPointValue</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.LatLng"><code>LatLng</code></a><code> )</code></p>
<p>A geo point value representing a point on the surface of Earth.</p></td>
</tr>
<tr class="odd">
<td><code>arrayValue</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.ArrayValue"><code>ArrayValue</code></a><code> )</code></p>
<p>An array value.</p>
<p>In Standard edition databases, an array value cannot directly contain another array value, though it can contain a map which contains another array.</p>
<p>In Enterprise edition databases, an array value can contain another array value.</p></td>
</tr>
<tr class="even">
<td><code>mapValue</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.MapValue"><code>MapValue</code></a><code> )</code></p>
<p>A map value.</p></td>
</tr>
<tr class="odd">
<td><code>fieldReferenceValue</code></td>
<td><p><code>string</code></p>
<p>Value which references a field.</p>
<p>This is considered relative (vs absolute) since it only refers to a field and not a field within a particular document.</p>
<p><strong>Requires:</strong></p>
<ul>
<li><p>Must follow [field reference][FieldReference.field_path] limitations.</p></li>
<li><p>Not allowed to be used when writing documents.</p></li>
</ul></td>
</tr>
<tr class="even">
<td><code>variableReferenceValue</code></td>
<td><p><code>string</code></p>
<p>Pointer to a variable defined elsewhere in a pipeline.</p>
<p>Unlike <code>field_reference_value</code> which references a field within a document, this refers to a variable, defined in a separate namespace than the fields of a document.</p></td>
</tr>
<tr class="odd">
<td><code>functionValue</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Function"><code>Function</code></a><code> )</code></p>
<p>A value that represents an unevaluated expression.</p>
<p><strong>Requires:</strong></p>
<ul>
<li>Not allowed to be used when writing documents.</li>
</ul></td>
</tr>
<tr class="even">
<td><code>pipelineValue</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Pipeline"><code>Pipeline</code></a><code> )</code></p>
<p>A value that represents an unevaluated pipeline.</p>
<p><strong>Requires:</strong></p>
<ul>
<li>Not allowed to be used when writing documents.</li>
</ul></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
</tbody>
</table>

### Timestamp

**JSON representation**

```
{
  "seconds": string,
  "nanos": integer
}
```

| Fields    |                                                                                                                                                                                                                                                                                                                      |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `seconds` | `string ( `[`int64`](https://developers.google.com/discovery/v1/type-format)` format)` Represents seconds of UTC time since Unix epoch 1970-01-01T00:00:00Z. Must be between -62135596800 and 253402300799 inclusive (which corresponds to 0001-01-01T00:00:00Z to 9999-12-31T23:59:59Z).                            |
| `nanos`   | `integer` Non-negative fractions of a second at nanosecond resolution. This field is the nanosecond portion of the duration, not an alternative to seconds. Negative second values with fractions must still have non-negative nanos values that count forward in time. Must be between 0 and 999,999,999 inclusive. |

### LatLng

**JSON representation**

```
{
  "latitude": number,
  "longitude": number
}
```

| Fields      |                                                                                |
|-------------|--------------------------------------------------------------------------------|
| `latitude`  | `number` The latitude in degrees. It must be in the range \[-90.0, +90.0\].    |
| `longitude` | `number` The longitude in degrees. It must be in the range \[-180.0, +180.0\]. |

### ArrayValue

**JSON representation**

```
{
  "values": [
    {
      object (Value)
    }
  ]
}
```

| Fields     |                                                                                                                                                       |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `values[]` | `object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` )` Values in the array. |

### MapValue

**JSON representation**

```
{
  "fields": {
    string: {
      object (Value)
    },
    ...
  }
}
```

| Fields   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `fields` | `map (key: string, value: object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` ))` The map's fields. The map keys represent field names. Field names matching the regular expression `__.*__` are reserved. Reserved field names are forbidden except in certain documented contexts. The map keys, represented as UTF-8, must not exceed 1,500 bytes and cannot be empty. An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |

### FieldsEntry

**JSON representation**

```
{
  "key": string,
  "value": {
    object (Value)
  }
}
```

| Fields  |                                                                                                                                  |
|---------|----------------------------------------------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                                                         |
| `value` | `object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` )` |

### Function

**JSON representation**

```
{
  "name": string,
  "args": [
    {
      object (Value)
    }
  ],
  "options": {
    string: {
      object (Value)
    },
    ...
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
<p>Required. The name of the function to evaluate.</p>
<p><strong>Requires:</strong></p>
<ul>
<li>must be in snake case (lower case with underscore separator).</li>
</ul></td>
</tr>
<tr class="even">
<td><code>args[]</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value"><code>Value</code></a><code> )</code></p>
<p>Optional. Ordered list of arguments the given function expects.</p></td>
</tr>
<tr class="odd">
<td><code>options</code></td>
<td><p><code>map (key: string, value: object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value"><code>Value</code></a><code> ))</code></p>
<p>Optional. Optional named arguments that certain functions may support.</p>
<p>An object containing a list of <code>"key": value</code> pairs. Example: <code>{ "name": "wrench", "mass": "1.3kg", "count": "3" }</code> .</p></td>
</tr>
</tbody>
</table>

### OptionsEntry

**JSON representation**

```
{
  "key": string,
  "value": {
    object (Value)
  }
}
```

| Fields  |                                                                                                                                  |
|---------|----------------------------------------------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                                                         |
| `value` | `object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` )` |

### Pipeline

**JSON representation**

```
{
  "stages": [
    {
      object (Stage)
    }
  ]
}
```

| Fields     |                                                                                                                                                                                |
|------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `stages[]` | `object ( `[`Stage`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Stage)` )` Required. Ordered list of stages to evaluate. |

### Stage

**JSON representation**

```
{
  "name": string,
  "args": [
    {
      object (Value)
    }
  ],
  "options": {
    string: {
      object (Value)
    },
    ...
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
<p>Required. The name of the stage to evaluate.</p>
<p><strong>Requires:</strong></p>
<ul>
<li>must be in snake case (lower case with underscore separator).</li>
</ul></td>
</tr>
<tr class="even">
<td><code>args[]</code></td>
<td><p><code>object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value"><code>Value</code></a><code> )</code></p>
<p>Optional. Ordered list of arguments the given stage expects.</p></td>
</tr>
<tr class="odd">
<td><code>options</code></td>
<td><p><code>map (key: string, value: object ( </code><a href="https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value"><code>Value</code></a><code> ))</code></p>
<p>Optional. Optional named arguments that certain functions may support.</p>
<p>An object containing a list of <code>"key": value</code> pairs. Example: <code>{ "name": "wrench", "mass": "1.3kg", "count": "3" }</code> .</p></td>
</tr>
</tbody>
</table>

### OptionsEntry

**JSON representation**

```
{
  "key": string,
  "value": {
    object (Value)
  }
}
```

| Fields  |                                                                                                                                  |
|---------|----------------------------------------------------------------------------------------------------------------------------------|
| `key`   | `string`                                                                                                                         |
| `value` | `object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/mcp/tools_list/get_document#Output.Schema.Value)` )` |

### NullValue

Represents a JSON `null` .

`NullValue` is a sentinel, using an enum with only one value to represent the null value for the `Value` type union.

A field of type `NullValue` with any value other than `0` is considered invalid. Most ProtoJSON serializers will emit a `Value` with a `null_value` set as a JSON `null` regardless of the integer value, and so will round trip to a `0` value.

| Enums        |             |
|--------------|-------------|
| `NULL_VALUE` | Null value. |

### Tool Annotations

[Tool annotations](https://modelcontextprotocol.io/specification/latest/schema#toolannotations) are sent to MCP clients to describe the basic risk of a given tool. Most clients treat these hints as untrusted, but they can be used to decide when a confirmation prompt might be sent to a user.

Along with the title string, the following boolean hints are defined as follows:

- `readOnlyHint` : If true, the tool doesn't modify its environment. Default: false.
- `destructiveHint` : If true, then the tool can perform destructive actions. If false, then the tool can only perform additive actions. Default: true.
- `idempotentHint` : If true, then calling the tool repeatedly with the same arguments will have no additional effect on its environment. Default: false.
- `openWorldHint` : If true, then the tool can interact with an 'open world' of external entities. If false, then the tool can only interact with internal entities. For example, a web search tool would be open world, while a memory tool would not be open world.

Destructive Hint: ❌ \| Idempotent Hint: ❌ \| Read Only Hint: ❌ \| Open World Hint: ❌
