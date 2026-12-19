---
name: documents/docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.operations/cancel
uri: https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.operations/cancel
title: 'Method: projects.databases.operations.cancel'
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

Starts asynchronous cancellation on a long-running operation. The server makes a best effort to cancel the operation, but success is not guaranteed. If the server doesn't support this method, it returns `google.rpc.Code.UNIMPLEMENTED` . Clients can use [`Operations.GetOperation`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.operations/get#google.longrunning.Operations.GetOperation) or other methods to check whether the cancellation succeeded or whether the operation completed despite cancellation. On successful cancellation, the operation is not deleted; instead, it becomes an operation with an [`Operation.error`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Operation#FIELDS.error) value with a [`google.rpc.Status.code`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Operation#Status.FIELDS.code) of `1` , corresponding to `Code.CANCELLED` .

### HTTP request

Choose an endpoint:

global africa-south1 asia-east1 asia-east2 asia-northeast1 asia-northeast2 asia-northeast3 asia-south1 asia-south2 asia-southeast1 asia-southeast2 asia-southeast3 australia-southeast1 australia-southeast2 europe-central2 europe-north1 europe-north2 europe-southwest1 europe-west1 europe-west10 europe-west12 europe-west2 europe-west3 europe-west4 europe-west6 europe-west8 europe-west9 me-central1 me-central2 me-west1 northamerica-northeast1 northamerica-northeast2 northamerica-south1 southamerica-east1 southamerica-west1 us-central1 us-east1 us-east4 us-east5 us-south1 us-west1 us-west2 us-west3 us-west4 eu us

  
`POST https://firestore.googleapis.com/v1/{name=projects/*/databases/*/operations/*}:cancel`

The URLs use [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                              |
|------------|--------------------------------------------------------------|
| `name`     | `string` The name of the operation resource to be cancelled. |

### Request body

The request body must be empty.

### Response body

If successful, the response body is an empty JSON object.

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/datastore`
- `https://www.googleapis.com/auth/cloud-platform`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .
