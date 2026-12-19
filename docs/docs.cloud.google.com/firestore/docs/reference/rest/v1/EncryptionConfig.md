---
name: documents/docs.cloud.google.com/firestore/docs/reference/rest/v1/EncryptionConfig
uri: https://docs.cloud.google.com/firestore/docs/reference/rest/v1/EncryptionConfig
title: EncryptionConfig
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

Encryption configuration for a new database being created from another source.

The source could be a [`Backup`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.locations.backups#Backup) or a [`PitrSnapshot`](https://docs.cloud.google.com/firestore/docs/reference/rest/Shared.Types/CloneDatabaseMetadata#PitrSnapshot) .

**JSON representation**

```
{

  // The following is a list of mutually exclusive fields. At most one of the
  // fields will be set in a response:
  "googleDefaultEncryption": {
    object (GoogleDefaultEncryptionOptions)
  },
  "useSourceEncryption": {
    object (SourceEncryptionOptions)
  },
  "customerManagedEncryption": {
    object (CustomerManagedEncryptionOptions)
  }
  // End of mutually exclusive fields.
}
```

| Fields                                                                                                                                             |                                                                                                                                                                                                                                   |
|----------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The method for encrypting the database. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response: |                                                                                                                                                                                                                                   |
| `googleDefaultEncryption`                                                                                                                          | `object ( `[`GoogleDefaultEncryptionOptions`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/EncryptionConfig#GoogleDefaultEncryptionOptions)` )` Use Google default encryption.                                  |
| `useSourceEncryption`                                                                                                                              | `object ( `[`SourceEncryptionOptions`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/EncryptionConfig#SourceEncryptionOptions)` )` The database will use the same encryption configuration as the source.        |
| `customerManagedEncryption`                                                                                                                        | `object ( `[`CustomerManagedEncryptionOptions`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/EncryptionConfig#CustomerManagedEncryptionOptions)` )` Use Customer Managed Encryption Keys (CMEK) for encryption. |
| End of mutually exclusive fields.                                                                                                                  |                                                                                                                                                                                                                                   |

## GoogleDefaultEncryptionOptions

This type has no fields.

The configuration options for using Google default encryption.

## SourceEncryptionOptions

This type has no fields.

The configuration options for using the same encryption method as the source.

## CustomerManagedEncryptionOptions

The configuration options for using CMEK (Customer Managed Encryption Key) encryption.

**JSON representation**

```
{
  "kmsKeyName": string
}
```

| Fields       |                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `kmsKeyName` | `string` Required. Only keys in the same location as the database are allowed to be used for encryption. For Firestore's nam5 multi-region, this corresponds to Cloud KMS multi-region us. For Firestore's eur3 multi-region, this corresponds to Cloud KMS multi-region europe. See <https://cloud.google.com/kms/docs/locations> . The expected format is `projects/{projectId}/locations/{kms_location}/keyRings/{key_ring}/cryptoKeys/{crypto_key}` . |
