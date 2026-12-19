---
name: documents/docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams
uri: https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams
title: 'REST Resource: projects.databases.changeStreams'
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

## Resource: ChangeStream

A Change Stream is a resource that allows users to receive change notifications from a Firestore database.

**JSON representation**

```
{
  "name": string,
  "retentionPeriod": string,
  "createTime": string,
  "updateTime": string,
  "startTime": string,
  "etag": string,

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "databaseScope": {
    object (DatabaseScope)
  },
  "collectionGroupScope": {
    object (CollectionGroupScope)
  }
  // End of mutually exclusive fields.
}
```

| Fields                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                                                                                                                                                                                                                                                                                                                                                                                      | `string` Identifier. The external resource name of the change stream. Format `projects/{project}/databases/{database}/changeStreams/{changeStream}`                                                                                                                                                                                                                                                                                                                   |
| `retentionPeriod`                                                                                                                                                                                                                                                                                                                                                                           | `string ( `[`Duration`](https://protobuf.dev/reference/protobuf/google.protobuf/#duration)` format)` Required. The retention period of the change stream. This is the amount of time a change event is available on the change stream. Must be from 1 to 7 days, inclusive. The retentionPeriod must be in day granularity, i.e. it must be a multiple of 24 hours. A duration in seconds with up to nine fractional digits, ending with ' `s` '. Example: `"3.5s"` . |
| `createTime`                                                                                                                                                                                                                                                                                                                                                                                | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. The time the Change Stream was created. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                                            |
| `updateTime`                                                                                                                                                                                                                                                                                                                                                                                | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. The time the Change Stream was last updated. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                                       |
| `startTime`                                                                                                                                                                                                                                                                                                                                                                                 | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Output only. The time the Change Stream started recording events. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .                               |
| `etag`                                                                                                                                                                                                                                                                                                                                                                                      | `string` Optional. An etag used to determine which version of the configuration is being edited.                                                                                                                                                                                                                                                                                                                                                                      |
| The scope of the Change Stream determines which change events are visible to the Change Stream. If a Change Stream is scoped to a collection group and another database scoped Change Stream is enabled then the event will be recorded twice. One of the following must be set. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response: |                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `databaseScope`                                                                                                                                                                                                                                                                                                                                                                             | `object ( `[`DatabaseScope`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams#DatabaseScope)` )` If set, the change stream is scoped to the entire database.                                                                                                                                                                                                                                                           |
| `collectionGroupScope`                                                                                                                                                                                                                                                                                                                                                                      | `object ( `[`CollectionGroupScope`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams#CollectionGroupScope)` )` If set, the change stream is scoped to a collection group.                                                                                                                                                                                                                                              |
| End of mutually exclusive fields.                                                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

## DatabaseScope

This type has no fields.

The change stream is scoped to the entire database. All events in the database are visible to the Change Stream. One Database scope Change Stream is allowed per database.

## CollectionGroupScope

The change stream is scoped to a collection group. Only events associated with the given collection group are visible to the Change Stream. Only a single change stream can be enabled per collection group.

**JSON representation**

```
{
  "collectionGroupId": string
}
```

| Fields              |                                               |
|---------------------|-----------------------------------------------|
| `collectionGroupId` | `string` Required. The collection group name. |

| Methods                                                                                                            |                                               |
|--------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| [`create`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams/create) | Creates a new change stream for the database. |
| [`delete`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams/delete) | Deletes a change stream.                      |
| [`get`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams/get)       | Gets information about a change stream.       |
| [`list`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.changeStreams/list)     | Lists all change streams in a database.       |
