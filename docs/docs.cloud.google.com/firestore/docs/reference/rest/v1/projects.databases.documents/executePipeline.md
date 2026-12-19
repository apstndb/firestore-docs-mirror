---
name: documents/docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents/executePipeline
uri: https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents/executePipeline
title: 'Method: projects.databases.documents.executePipeline'
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

Executes a pipeline query.

### HTTP request

Choose an endpoint:

global africa-south1 asia-east1 asia-east2 asia-northeast1 asia-northeast2 asia-northeast3 asia-south1 asia-south2 asia-southeast1 asia-southeast2 asia-southeast3 australia-southeast1 australia-southeast2 europe-central2 europe-north1 europe-north2 europe-southwest1 europe-west1 europe-west10 europe-west12 europe-west2 europe-west3 europe-west4 europe-west6 europe-west8 europe-west9 me-central1 me-central2 me-west1 northamerica-northeast1 northamerica-northeast2 northamerica-south1 southamerica-east1 southamerica-west1 us-central1 us-east1 us-east4 us-east5 us-south1 us-west1 us-west2 us-west3 us-west4 eu us

  
`POST https://firestore.googleapis.com/v1/{database=projects/*/databases/*}/documents:executePipeline`

The URLs use [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                 |
|------------|-------------------------------------------------------------------------------------------------|
| `database` | `string` Required. Database identifier, in the form `projects/{project}/databases/{database}` . |

### Request body

The request body contains data with the following structure:

**JSON representation**

```
{
  "autoCommitTransaction": boolean,

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "structuredPipeline": {
    object (StructuredPipeline)
  }
  // End of mutually exclusive fields.

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "transaction": string,
  "newTransaction": {
    object (TransactionOptions)
  },
  "readTime": string
  // End of mutually exclusive fields.
}
```

| Fields                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `autoCommitTransaction`                                                                                                                                                    | `boolean` Optional. Automatically commits the transaction after the pipeline has been executed. Only permitted in combination with `transaction` or `newTransaction` .                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:                                                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `structuredPipeline`                                                                                                                                                       | `object ( `[`StructuredPipeline`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents/executePipeline#StructuredPipeline)` )` A pipelined operation.                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| End of mutually exclusive fields.                                                                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Optional consistency arguments, defaults to strong consistency. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response: |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `transaction`                                                                                                                                                              | `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)` Run the query within an already active transaction. The value here is the opaque transaction ID to execute the query in. A base64-encoded string.                                                                                                                                                                                                                                                                                                                                                                                       |
| `newTransaction`                                                                                                                                                           | `object ( `[`TransactionOptions`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/TransactionOptions)` )` Execute the pipeline in a new transaction. The identifier of the newly created transaction will be returned in the first response on the stream. This defaults to a read-only transaction.                                                                                                                                                                                                                                                                                                            |
| `readTime`                                                                                                                                                                 | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Execute the pipeline in a snapshot transaction at the given time. This must be a microsecond precision timestamp within the past one hour, or if Point-in-Time Recovery is enabled, can additionally be a whole minute timestamp within the past 7 days. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| End of mutually exclusive fields.                                                                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

### Response body

The response for [`Firestore.ExecutePipeline`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents/executePipeline#google.firestore.v1.Firestore.ExecutePipeline) .

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "transaction": string,
  "results": [
    {
      object (Document)
    }
  ],
  "executionTime": string,
  "explainStats": {
    object (ExplainStats)
  }
}
```

| Fields          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `transaction`   | `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)` Newly created transaction identifier. This field is only specified as part of the first response from the server, alongside the `results` field when the original request specified \[ExecuteRequest.new_transaction\]\[\]. A base64-encoded string.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `results[]`     | `object ( `[`Document`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents#Document)` )` An ordered batch of results returned executing a pipeline. The batch size is variable, and can even be zero for when only a partial progress message is returned. The fields present in the returned documents are only those that were explicitly requested in the pipeline, this includes those like [`__name__`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents#Document.FIELDS.name) and [`__update_time__`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents#Document.FIELDS.update_time) . This is explicitly a divergence from `Firestore.RunQuery` / `Firestore.GetDocument` RPCs which always return such fields even when they are not specified in the [`mask`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/DocumentMask) . |
| `executionTime` | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` The time at which the results are valid. This is a (not strictly) monotonically increasing value across multiple responses in the same stream. The API guarantees that all previously returned results are still valid at the latest `executionTime` . This allows the API consumer to treat the query if it ran at the latest `executionTime` returned. If the query returns no results, a response with `executionTime` and no `results` will be sent, and this represents the time at which the operation was run. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                                                                                         |
| `explainStats`  | `object ( `[`ExplainStats`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents/executePipeline#ExplainStats)` )` Query explain stats. This is present on the **last** response if the request configured explain to run in 'analyze' or 'explain' mode in the pipeline options. If the query does not return any results, a response with `explainStats` and no `results` will still be sent.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/datastore`
- `https://www.googleapis.com/auth/cloud-platform`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

## StructuredPipeline

A Firestore query represented as an ordered list of operations / stages.

This is considered the top-level function which plans and executes a query. It is logically equivalent to `query(stages, options)` , but prevents the client from having to build a function wrapper.

**JSON representation**

```
{
  "pipeline": {
    object (Pipeline)
  },
  "options": {
    string: {
      object (Value)
    },
    ...
  }
}
```

| Fields     |                                                                                                                                                                                                                                                                                                               |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `pipeline` | `object ( `[`Pipeline`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/ArrayValue#Pipeline)` )` Required. The pipeline query to execute.                                                                                                                                            |
| `options`  | `map (key: string, value: object ( `[`Value`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/ArrayValue#Value)` ))` Optional. Optional query-level arguments. An object containing a list of `"key": value` pairs. Example: `{ "name": "wrench", "mass": "1.3kg", "count": "3" }` . |

## ExplainStats

Pipeline explain stats.

Depending on the explain options in the original request, this can contain the optimized plan and / or execution stats.

**JSON representation**

```
{
  "data": {
    "@type": string,
    field1: ...,
    ...
  },
  "indexRecommendations": [
    {
      object (IndexRecommendation)
    }
  ]
}
```

| Fields                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `data`                   | `object` The format depends on the `output_format` options in the request. Currently there are two supported options: `TEXT` and `JSON` . Both supply a `google.protobuf.StringValue` . An object containing fields of an arbitrary type. An additional field `"@type"` contains a URI identifying the type. Example: `{ "id": 1234, "@type": "types.example.com/standard/id" }` .                                                                                                                       |
| `indexRecommendations[]` | `object ( `[`IndexRecommendation`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents/executePipeline#IndexRecommendation)` )` Indexes that would reduce the cost of the explained query. Only populated when `indexRecommendations` is enabled in the request's `explainOptions` and at least one index that does not exist yet would make the query cheaper. Recommendations are returned here regardless of `output_format` and are not included in `data` . |

## IndexRecommendation

A recommended index for a query.

A recommendation can be passed to `FirestoreAdmin.CreateIndex` after building the parent collection group resource name from `collectionId` and unpacking `index` .

**JSON representation**

```
{
  "collectionId": string,
  "index": {
    "@type": string,
    field1: ...,
    ...
  }
}
```

| Fields         |                                                                                                                                                                                                                                                                                                   |
|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `collectionId` | `string` The collection ID (or kind) the recommended index applies to.                                                                                                                                                                                                                            |
| `index`        | `object` The layout of the recommended index. Currently supplies a `google.firestore.admin.v1.Index` . An object containing fields of an arbitrary type. An additional field `"@type"` contains a URI identifying the type. Example: `{ "id": 1234, "@type": "types.example.com/standard/id" }` . |
