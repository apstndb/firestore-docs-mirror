---
name: documents/docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/projects.databases.indexes/create
uri: https://docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/projects.databases.indexes/create
title: 'Method: projects.databases.indexes.create'
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

Creates the specified index. A newly created index's initial state is `CREATING` . On completion of the returned [`google.longrunning.Operation`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Operation) , the state will be `READY` . If the index already exists, the call will return an `ALREADY_EXISTS` status.

During creation, the process could result in an error, in which case the index will move to the `ERROR` state. The process can be recovered by fixing the data that caused the error, removing the index with [`delete`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/projects.databases.indexes/delete#google.firestore.admin.v1beta1.FirestoreAdmin.DeleteIndex) , then re-creating the index with [`create`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/projects.databases.indexes/create#google.firestore.admin.v1beta1.FirestoreAdmin.CreateIndex) .

Indexes with a single field cannot be created.

### HTTP request

Choose an endpoint:

global africa-south1 asia-east1 asia-east2 asia-northeast1 asia-northeast2 asia-northeast3 asia-south1 asia-south2 asia-southeast1 asia-southeast2 asia-southeast3 australia-southeast1 australia-southeast2 europe-central2 europe-north1 europe-north2 europe-southwest1 europe-west1 europe-west10 europe-west12 europe-west2 europe-west3 europe-west4 europe-west6 europe-west8 europe-west9 me-central1 me-central2 me-west1 northamerica-northeast1 northamerica-northeast2 northamerica-south1 southamerica-east1 southamerica-west1 us-central1 us-east1 us-east4 us-east5 us-south1 us-west1 us-west2 us-west3 us-west4 eu us

  
`POST https://firestore.googleapis.com/v1beta1/{parent=projects/*/databases/*}/indexes`

The URLs use [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                        |
|------------|------------------------------------------------------------------------------------------------------------------------|
| `parent`   | `string` The name of the database this index will apply to. For example: `projects/{projectId}/databases/{databaseId}` |

### Request body

The request body contains an instance of [`Index`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/projects.databases.indexes#Index) .

### Response body

If successful, the response body contains a newly created instance of [`Operation`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/Operation) .

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/datastore`
- `https://www.googleapis.com/auth/cloud-platform`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .
