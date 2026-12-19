---
name: documents/docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/TransactionOptions
uri: https://docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/TransactionOptions
title: TransactionOptions
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

Options for creating a new transaction.

**JSON representation**

```
{

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "readOnly": {
    object (ReadOnly)
  },
  "readWrite": {
    object (ReadWrite)
  }
  // End of mutually exclusive fields.
}
```

| Fields                                                                                                                                  |                                                                                                                                                                                                |
|-----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The mode of the transaction. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response: |                                                                                                                                                                                                |
| `readOnly`                                                                                                                              | `object ( `[`ReadOnly`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/TransactionOptions#ReadOnly)` )` The transaction can only be used for read operations.             |
| `readWrite`                                                                                                                             | `object ( `[`ReadWrite`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/TransactionOptions#ReadWrite)` )` The transaction can be used for both read and write operations. |
| End of mutually exclusive fields.                                                                                                       |                                                                                                                                                                                                |

## ReadOnly

Options for a transaction that can only be used to read documents.

**JSON representation**

```
{

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "readTime": string
  // End of mutually exclusive fields.
}
```

| Fields                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The consistency mode for this transaction. If not set, defaults to strong consistency. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response: |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `readTime`                                                                                                                                                                                        | `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)` Reads documents at the given time. This must be a microsecond precision timestamp within the past one hour, or if Point-in-Time Recovery is enabled, can additionally be a whole minute timestamp within the past 7 days. Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` . |
| End of mutually exclusive fields.                                                                                                                                                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

## ReadWrite

Options for a transaction that can be used to read and write documents.

**JSON representation**

```
{
  "retryTransaction": string,
  "concurrencyMode": enum (ConcurrencyMode)
}
```

| Fields             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `retryTransaction` | `string ( `[`bytes`](https://developers.google.com/discovery/v1/type-format)` format)` An optional transaction to retry. A base64-encoded string.                                                                                                                                                                                                                                                                                                                                                      |
| `concurrencyMode`  | `enum ( `[`ConcurrencyMode`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1beta1/TransactionOptions#ConcurrencyMode)` )` Optional. The concurrency control mode to use for this transaction. A database is able to use different concurrency modes for different transactions simultaneously. 3rd party auth requests are only allowed to create optimistic read-write transactions and must specify that here even if the database-level setting is already configured to optimistic. |

## ConcurrencyMode

The type of concurrency control mode for transactions.

| Enums                          |                                                                         |
|--------------------------------|-------------------------------------------------------------------------|
| `CONCURRENCY_MODE_UNSPECIFIED` | Start the transaction with the database-level default concurrency mode. |
| `OPTIMISTIC`                   | Use optimistic concurrency control for the new transaction.             |
| `PESSIMISTIC`                  | Use pessimistic concurrency control for the new transaction.            |
