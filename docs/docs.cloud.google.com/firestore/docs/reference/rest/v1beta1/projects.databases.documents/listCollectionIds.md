---
name: documents/docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/projects.databases.documents/listCollectionIds
uri: https://docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/projects.databases.documents/listCollectionIds
title: 'Method: projects.databases.documents.listCollectionIds'
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

Lists all the collection IDs underneath a document.

### HTTP request

Choose an endpoint:

global africa-south1 asia-east1 asia-east2 asia-northeast1 asia-northeast2 asia-northeast3 asia-south1 asia-south2 asia-southeast1 asia-southeast2 asia-southeast3 australia-southeast1 australia-southeast2 europe-central2 europe-north1 europe-north2 europe-southwest1 europe-west1 europe-west10 europe-west12 europe-west2 europe-west3 europe-west4 europe-west6 europe-west8 europe-west9 me-central1 me-central2 me-west1 northamerica-northeast1 northamerica-northeast2 northamerica-south1 southamerica-east1 southamerica-west1 us-central1 us-east1 us-east4 us-east5 us-south1 us-west1 us-west2 us-west3 us-west4 eu us

  
`POST https://firestore.googleapis.com/v1beta1/{parent=projects/*/databases/*/documents}:listCollectionIds`

The URLs use [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                                                                                                                                                                                                                      |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`   | `string` Required. The parent document. In the format: `projects/{projectId}/databases/{databaseId}/documents/{document_path}` . For example: `projects/my-project/databases/my-database/documents/chatrooms/my-chatroom` Use `projects/{projectId}/databases/{databaseId}/documents` to list top-level collections. |

### Request body

The request body contains data with the following structure:

**JSON representation**

```
{
  "pageSize": integer,
  "pageToken": string,

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "readTime": string
  // End of mutually exclusive fields.
}
```

| Fields                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `pageSize`                                                                                                                                                                                    | `integer` The maximum number of results to return.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `pageToken`                                                                                                                                                                                   | `string` A page token. Must be a value from [`ListCollectionIdsResponse`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/projects.databases.documents/listCollectionIds#body.ListCollectionIdsResponse) .                                                                                                                                                                                                                                                                                                                                                                               |
| The consistency mode for this request. If not set, defaults to strong consistency. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response: |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `readTime`                                                                                                                                                                                    | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Reads documents as they were at the given time. This must be a microsecond precision timestamp within the past one hour, or if Point-in-Time Recovery is enabled, can additionally be a whole minute timestamp within the past 7 days. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| End of mutually exclusive fields.                                                                                                                                                             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

### Response body

The response from [`Firestore.ListCollectionIds`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/projects.databases.documents/listCollectionIds#google.firestore.v1beta1.Firestore.ListCollectionIds) .

If successful, the response body contains data with the following structure:

**JSON representation**

```
{
  "collectionIds": [
    string
  ],
  "nextPageToken": string
}
```

| Fields            |                                                              |
|-------------------|--------------------------------------------------------------|
| `collectionIds[]` | `string` The collection ids.                                 |
| `nextPageToken`   | `string` A page token that may be used to continue the list. |

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/datastore`
- `https://www.googleapis.com/auth/cloud-platform`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .
