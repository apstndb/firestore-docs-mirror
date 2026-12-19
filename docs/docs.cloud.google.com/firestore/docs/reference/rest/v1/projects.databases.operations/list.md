---
name: documents/docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.operations/list
uri: https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.operations/list
title: 'Method: projects.databases.operations.list'
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

Lists operations that match the specified filter in the request. If the server doesn't support this method, it returns `UNIMPLEMENTED` .

### HTTP request

Choose an endpoint:

global africa-south1 asia-east1 asia-east2 asia-northeast1 asia-northeast2 asia-northeast3 asia-south1 asia-south2 asia-southeast1 asia-southeast2 asia-southeast3 australia-southeast1 australia-southeast2 europe-central2 europe-north1 europe-north2 europe-southwest1 europe-west1 europe-west10 europe-west12 europe-west2 europe-west3 europe-west4 europe-west6 europe-west8 europe-west9 me-central1 me-central2 me-west1 northamerica-northeast1 northamerica-northeast2 northamerica-south1 southamerica-east1 southamerica-west1 us-central1 us-east1 us-east4 us-east5 us-south1 us-west1 us-west2 us-west3 us-west4 eu us

  
`GET https://firestore.googleapis.com/v1/{name=projects/*/databases/*}/operations`

The URLs use [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                       |
|------------|-------------------------------------------------------|
| `name`     | `string` The name of the operation's parent resource. |

### Query parameters

| Parameters             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `filter`               | `string` The standard list filter.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `pageSize`             | `integer` The standard list page size.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `pageToken`            | `string` The standard list page token.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `returnPartialSuccess` | `boolean` When set to `true` , operations that are reachable are returned as normal, and those that are unreachable are returned in the [`ListOperationsResponse.unreachable`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.operations/list#body.ListOperationsResponse.FIELDS.unreachable) field. This can only be `true` when reading across collections. For example, when `parent` is set to `"projects/example/locations/-"` . This field is not supported by default and will result in an `UNIMPLEMENTED` error if set unless explicitly documented otherwise in service or product specific documentation. |

### Request body

The request body must be empty.

### Response body

The response message for [`Operations.ListOperations`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.operations/list#google.longrunning.Operations.ListOperations) .

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "operations": [
    {
      object (Operation)
    }
  ],
  "nextPageToken": string,
  "unreachable": [
    string
  ]
}
```

| Fields          |                                                                                                                                                                                                                                                 |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `operations[]`  | `object ( `[`Operation`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Operation)` )` A list of operations that matches the specified filter in the request.                                                         |
| `nextPageToken` | `string` The standard List next-page token.                                                                                                                                                                                                     |
| `unreachable[]` | `string` Unordered list. Unreachable resources. Populated when the request sets `ListOperationsRequest.return_partial_success` and reads across collections. For example, when attempting to list all resources across all supported locations. |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/datastore`
- `https://www.googleapis.com/auth/cloud-platform`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .
