---
name: documents/docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams/list
uri: https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams/list
title: 'Method: projects.databases.changeStreams.list'
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

Lists all change streams in a database.

### HTTP request

Choose an endpoint:

global africa-south1 asia-east1 asia-east2 asia-northeast1 asia-northeast2 asia-northeast3 asia-south1 asia-south2 asia-southeast1 asia-southeast2 asia-southeast3 australia-southeast1 australia-southeast2 europe-central2 europe-north1 europe-north2 europe-southwest1 europe-west1 europe-west10 europe-west12 europe-west2 europe-west3 europe-west4 europe-west6 europe-west8 europe-west9 me-central1 me-central2 me-west1 northamerica-northeast1 northamerica-northeast2 northamerica-south1 southamerica-east1 southamerica-west1 us-central1 us-east1 us-east4 us-east5 us-south1 us-west1 us-west2 us-west3 us-west4 eu us

  
`GET https://firestore.googleapis.com/v1/{parent=projects/*/databases/*}/changeStreams`

The URLs use [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                           |
|------------|---------------------------------------------------------------------------------------------------------------------------|
| `parent`   | `string` Required. The parent database to list change streams from. Format is `projects/{project}/databases/{database}` . |

### Request body

The request body must be empty.

### Response body

Response to [`FirestoreAdmin.ListChangeStreams`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams/list#google.firestore.admin.v1.FirestoreAdmin.ListChangeStreams) .

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "changeStreams": [
    {
      object (ChangeStream)
    }
  ]
}
```

| Fields            |                                                                                                                                                                           |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `changeStreams[]` | `object ( `[`ChangeStream`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams#ChangeStream)` )` The list of change streams. |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/datastore`
- `https://www.googleapis.com/auth/cloud-platform`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .
