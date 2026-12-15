---
name: documents/docs.cloud.google.com/firestore/native/docs/manage-databases
uri: https://docs.cloud.google.com/firestore/native/docs/manage-databases
title: Create and manage databases
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

# Create and manage databases

This page describes how to create, update, and delete Firestore databases. You can create multiple Firestore databases per project. You can use multiple databases to set up production and testing environments, to isolate customer data, and for data regionalization.

## Required roles and permissions

To create and manage databases, you'll need the following Identity and Access Management role:

- [Cloud Datastore Owner](https://docs.cloud.google.com/iam/docs/roles-permissions/firestore#datastore.owner) ( `roles/datastore.owner` )

That role grants the following permissions that you need to create and manage databases:

- Create a database: `datastore.databases.create`
- Read database configuration: `datastore.databases.getMetadata`
- Configure a database: `datastore.databases.update`
- Delete a database: `datastore.databases.delete`
- Clone a database: `datastore.databases.clone`

## Create a database

To create a database, use one of the following methods:

##### Console

1.  In the Google Cloud console, go to the **Databases** page.

2.  Click **Create a Firestore database** .

3.  Enter a database ID.

4.  Select a Firestore edition. See the [editions overview](https://docs.cloud.google.com/firestore/native/docs/editions-overview) to learn more about each edition.

5.  Select a data access mode. The data access mode configures which API and which client libraries you can use with your database.

6.  If you select Firestore in Native mode:
    - Configure your initial security rules. Select **Restrictive** if you don't plan to use the Firebase mobile and web SDKs.
    - Enable or disable [real-time updates](https://docs.cloud.google.com/firestore/native/docs/manage-databases#realtime-updates) for your database. Real-time updates are enabled by default for Standard edition in Native mode and disabled by default for Enterprise edition.

7.  Select a location.

8.  (Optional) If you need Customer-managed encryption keys (CMEK), expand and configure the **encryption options** .

9.  Click **Create Database** .

##### gcloud

Use the [`gcloud firestore databases create`](https://cloud.google.com/sdk/gcloud/reference/firestore/databases/create) command.

- To create a Firestore Enterprise edition database in Native mode:

  ```
  gcloud firestore databases create \
  --database=DATABASE_ID \
  --location=LOCATION \
  --edition=enterprise \
  --enable-firestore-data-access \
  --no-enable-mongodb-compatible-data-access \
  --enable-realtime-updates
  ```

  Replace the following:

  - ` DATABASE_ID ` : a [valid database ID](https://docs.cloud.google.com/firestore/native/docs/manage-databases#database_id) .
  - ` LOCATION ` : the name of a [Firestore multi-region or region](https://docs.cloud.google.com/firestore/native/docs/locations#types) .

  To enable both the Native mode and MongoDB compatible mode APIs, set `--enable-firestore-data-access` and `--enable-mongodb-compatible-data-access` :

  ```
  gcloud firestore databases create \
  --database=DATABASE_ID \
  --location=LOCATION \
  --edition=enterprise \
  --enable-firestore-data-access \
  --enable-mongodb-compatible-data-access \
  --enable-realtime-updates
  ```

- To create a Firestore Standard edition database:

  ```
  gcloud firestore databases create \
  --database=DATABASE_ID \
  --location=LOCATION \
  --edition=standard \
  --type=DATABASE_TYPE
  ```

  Replace the following:

  - ` DATABASE_ID ` : a [valid database ID](https://docs.cloud.google.com/firestore/native/docs/manage-databases#database_id) .
  - ` LOCATION ` : the name of a [Firestore multi-region or region](https://docs.cloud.google.com/firestore/native/docs/locations#types) .
  - ` DATABASE_TYPE ` : either `firestore-native` for Native mode or `datastore-mode` for Datastore mode.

For databases in Native mode, you can optionally specify `--enable-realtime-updates` or `--no-enable-realtime-updates` to configure [real-time updates](https://docs.cloud.google.com/firestore/native/docs/manage-databases#realtime-updates) . Real-time updates are enabled by default for Standard edition in Native mode and disabled by default for Enterprise edition.

`--delete-protection` is an optional flag to enable deletion protection. You cannot delete a database with deletion protection enabled until you disable this setting. This setting is disabled by default.

To add [tags](https://docs.cloud.google.com/firestore/native/docs/tags) to the database, use the [`--tags`](https://cloud.google.com/sdk/gcloud/reference/firestore/databases/create#--tags) flag. For example:

- `--tags=123/environment=production,123/costCenter=marketing`
- `--tags=tagKeys/333=tagValues/444`

##### Terraform

```terraform
resource "google_firestore_database" "database" {
  project     = "project-id"
  name        = DATABASE_ID
  location_id = LOCATION
  type        = DATABASE_TYPE

  // Optional
  delete_protection_state = DELETE_PROTECTION_STATE
}
```

Replace the following:

- ` DATABASE_ID ` : a [valid database ID](https://docs.cloud.google.com/firestore/native/docs/manage-databases#database_id) .
- ` LOCATION ` : the name of a [Firestore multi-region or region](https://docs.cloud.google.com/firestore/native/docs/locations#types) .
- ` DATABASE_TYPE ` : either `FIRESTORE_NATIVE` for Native mode or `DATASTORE_MODE` for Datastore mode.
- ` DELETE_PROTECTION_ENABLEMENT ` : Either `DELETE_PROTECTION_ENABLED` or `DELETE_PROTECTION_DISABLED` .

`delete_protection_state` is an optional argument to enable deletion protection. You cannot delete a database with deletion protection enabled until you disable this setting. This setting is disabled by default.

### Real-time updates

When you create or update a database in Native mode, you can enable or disable real-time updates. For Enterprise edition databases, Firestore data access mode ( `--enable-firestore-data-access` ) must be enabled to enable real-time updates.

Real-time updates let client applications listen for changes to documents and query results in real time using snapshot listeners ( `onSnapshot()` ) and mobile or web client SDKs. However, routing changes to real-time listeners adds coordination overhead to write operations.

The following table compares the effects of enabling or disabling real-time updates:

| Setting      | Client SDK support                                                                                                                                                                                                                                                                                                  | Write performance                                                                                                                                                        | Default editions                                                  |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| **Enabled**  | Supports real-time snapshot listeners ( `onSnapshot()` ) and mobile or web client SDKs (iOS, Android, Web, Flutter, C++, Unity). Also supports server client libraries.                                                                                                                                             | Write operations coordinate with the real-time notification system, which adds transaction overhead. High write rates or hotspots can affect real-time listener latency. | Enabled by default for Standard edition databases in Native mode. |
| **Disabled** | Rejects all real-time snapshot listeners (including from server client libraries) and all read operations from mobile or web client SDKs. Supports non-real-time read and write operations from server client libraries (Java, Python, Go, Node.js, PHP, Ruby, C#), REST/gRPC APIs, and MongoDB-compatible drivers. | Eliminates real-time notification overhead, improving write throughput and reducing tail latency for backend workloads.                                                  | Disabled by default for Enterprise edition databases.             |

You can also [enable or disable real-time updates](https://docs.cloud.google.com/firestore/native/docs/manage-databases#update-realtime-updates) on an existing database. For more information about how real-time listeners interact with write operations, see [Understand real-time queries at scale](https://docs.cloud.google.com/firestore/native/docs/real-time_queries_at_scale#understand_how_writes_and_reads_interact) .

### Database ID

A valid database Id must conform to these rules:

- Only include letters, numbers, and hyphen ( `-` ) characters.
- Letters must be lowercase.
- The first character must be a letter.
- The last character must be a letter or number.
- Minimum of 4 characters.
- Maximum of 63 characters.
- Must not be a UUID or resemble a UUID. For example, don't use an ID like `f47ac10b-58cc-0372-8567-0e02b2c3d479` .

There is one exception to these rules: Standard edition will create a database named `(default)` if you don't enter an ID yourself.

Note that after you delete a database, you can't re-use its ID for about 5 minutes.

### Delete protection

Use delete protection to prevent accidental deletion of a database. You cannot delete a database with delete protection enabled until you disable delete protection. Delete protection is disabled by default. You can update the database configuration to [enable or disable delete protection](https://docs.cloud.google.com/firestore/native/docs/manage-databases#update-dp) .

## Set up Firestore Security Rules for your databases

Use the Firebase CLI to deploy Firestore Security Rules to each of your databases. Refer to the [guide for managing and deploying Firestore Security Rules](https://firebase.google.com/docs/rules/manage-deploy) .

## Access a named database with a client library

A named database includes any database not named `(default)` . By default, the Firebase SDKs and Google API Client Libraries connect to the `(default)` Firestore database in a project. To create a client connected to a named database, set the database ID when you instantiate a client.

> **Note:** To work with multiple databases, be sure to update to the latest [Firebase Client SDKs](https://docs.cloud.google.com/firestore/native/docs/reference/libraries#mobile-web-sdks) and [Google API Client Libraries](https://docs.cloud.google.com/firestore/native/docs/reference/libraries#google-cloud-client-libraries) .

## List databases

Use one of the following methods to list your databases:

##### Console

In the Google Cloud console, go to the **Databases** page.

> **Note:** You can view and list your databases in the Google Cloud console. You can create the `(default)` database using the Google Cloud console, but you must use the [Google Cloud CLI or another method](https://docs.cloud.google.com/firestore/native/docs/manage-databases#create_a_database) to create a named database. To delete a database [use the Google Cloud CLI](https://docs.cloud.google.com/firestore/native/docs/manage-databases#delete-database) .

##### gcloud

Use the [`gcloud firestore databases list`](https://cloud.google.com/sdk/gcloud/reference/firestore/databases/list) command to list all the databases in your project.

```
gcloud firestore databases list
```

### View database details

To view details about a single database, use one of the following methods:

##### gcloud

Use the [`gcloud firestore databases describe`](https://cloud.google.com/sdk/gcloud/reference/firestore/databases/describe) command:

```
gcloud firestore databases describe --database=DATABASE_ID
```

Replace ` DATABASE_ID ` with a database ID.

## Update database configuration

To update the configuration settings of a database, such as data access mode or delete protection, use the [`gcloud firestore databases update`](https://cloud.google.com/sdk/gcloud/reference/firestore/databases/update) command. Use this command to change the database type, toggle delete protection, or enable or disable real-time updates.

### Update data access mode

### Enterprise edition

To update the data access mode of an Enterprise edition database, use the `gcloud firestore databases update` command with the data access mode flags. Your database must have at least one data access mode enabled.

```bash
gcloud firestore databases update --database=DATABASE_ID \
        DATA_ACCESS_MODE_FLAGS
```

Replace the following:

- ` DATABASE_ID ` : a database ID.
- ` DATA_ACCESS_MODE_FLAGS ` : enable one or more APIs using the following data access mode flags:
  - For the Firestore API:
    - `--enable-firestore-data-access`

      You must enable the Firestore API before you can [enable real-time updates](https://docs.cloud.google.com/firestore/native/docs/manage-databases#update-realtime-updates) . This can be done in the same command by adding the `--enable-realtime-updates` flag.

    - `--no-enable-firestore-data-access`

      You must [disable real-time updates](https://docs.cloud.google.com/firestore/native/docs/manage-databases#update-realtime-updates) before you can disable the Firestore API. This can be done in the same command by adding the `--no-enable-realtime-updates` flag.
  - For the MongoDB compatibility API:
    - `--enable-mongodb-compatible-data-access`
    - `--no-enable-mongodb-compatible-data-access`

### Standard edition

To update the data access mode of a Standard edition database, use the `gcloud firestore databases update` command with the `--type=` flag. In Standard edition, you can change the type only if the database is empty.

```
gcloud firestore databases update --database=DATABASE_ID \
        --type=DATABASE_TYPE
```

Replace the following:

- ` DATABASE_ID ` : a database ID.
- ` DATABASE_TYPE ` : either `firestore-native` for Native mode or `datastore-mode` for Datastore mode.

### Update the delete protection setting

To enable delete protection on a database, use the `gcloud firestore databases update` command with the `--delete-protection` flag. For example:

##### gcloud

```
gcloud firestore databases update --database=DATABASE_ID --delete-protection
```

Replace ` DATABASE_ID ` with a database ID.

To disable delete protection on a database, use the `gcloud firestore databases update` command with the `--no-delete-protection` flag. For example:

##### gcloud

```
gcloud firestore databases update --database=DATABASE_ID --no-delete-protection
```

Replace ` DATABASE_ID ` with a database ID.

### Enable or disable real-time updates

To enable or disable [real-time updates](https://docs.cloud.google.com/firestore/native/docs/manage-databases#realtime-updates) on an existing database in Native mode, use the `gcloud firestore databases update` command. For Enterprise edition databases, Firestore data access mode ( `--enable-firestore-data-access` ) must be enabled either beforehand or in the same `gcloud firestore databases update` command to enable real-time updates. You cannot disable Firestore data access mode ( `--no-enable-firestore-data-access` ) while real-time updates remain enabled.

To enable real-time updates:

##### gcloud

```
gcloud firestore databases update --database=DATABASE_ID \
    --enable-realtime-updates
```

To disable real-time updates:

##### gcloud

```
gcloud firestore databases update --database=DATABASE_ID \
    --no-enable-realtime-updates
```

Replace ` DATABASE_ID ` with your database ID.

Updating the real-time updates setting starts a long-running operation (LRO):

- **Operation duration** : Enabling real-time updates typically takes about 40 minutes, while disabling real-time updates typically takes 5 to 10 minutes. Actual duration might vary.
- **Monitor progress** : You can monitor the status of the operation using the [`gcloud firestore operations describe`](https://cloud.google.com/sdk/gcloud/reference/firestore/operations/describe) or [`gcloud firestore operations list`](https://cloud.google.com/sdk/gcloud/reference/firestore/operations/list) commands.
- **Override an in-progress update** : You cannot directly cancel an in-flight update operation. However, if you issue a new update command with the opposite setting while an operation is still in progress (for example, running `--no-enable-realtime-updates` while an enable operation is running), Firestore aborts the previous operation and transitions to the newly requested state.

## Delete a database

To delete a database, use the console or command-line tool.

If the database has the delete protection setting enabled, you must first [disable delete protection](https://docs.cloud.google.com/firestore/native/docs/manage-databases#update-dp) .

If the database contains [App Engine search data](https://cloud.google.com/appengine/docs/legacy/standard/python/search) or [blob entities](https://cloud.google.com/appengine/docs/legacy/standard/python/blobstore) , you must delete that data first.

Deleting a database does not automatically delete any [Eventarc triggers](https://docs.cloud.google.com/firestore/native/docs/eventarc) for that database. The trigger stops delivering events but continues to exist until you [delete the trigger](https://cloud.google.com/eventarc/docs/managing-triggers#trigger-delete) .

Deleting a database does not incur charges for delete operations.

##### Console

1.  In the Google Cloud console, go to the **Databases** page.

2.  Click **View more** in the table row for the database you want to delete. Click **Delete** . A dialog appears.

3.  In the **Delete database?** dialog, confirm deletion by typing the database ID in the text field. Click **Delete** . The console informs you of operation success or failure.

    If the operation fails, [view the database details](https://docs.cloud.google.com/firestore/native/docs/manage-databases#view_database_details) and verify that delete protection is disabled. To disable delete protection, see [Update the delete protection setting](https://docs.cloud.google.com/firestore/native/docs/manage-databases#update-dp) .

##### gcloud

Use the [\`gcloud firestore databases delete\`](https://cloud.google.com/sdk/gcloud/reference/firestore/databases/delete) command.

```
gcloud firestore databases delete --database=DATABASE_ID
```

Replace ` DATABASE_ID ` with the ID of the database to delete. To delete the default database use the ID `'(default)'`

## Clone a database

You can clone an existing database at a selected timestamp into a new database:

- The cloned database is a new database that will be created in the same location as the source database.

  To make a clone, Firestore uses [point-in-time recovery (PITR) data](https://docs.cloud.google.com/firestore/native/docs/pitr) of the source database. The cloned database includes all data and indexes.

- By default, the cloned database will be encrypted in the same way as the source database, using either Google's default encryption or [CMEK encryption](https://docs.cloud.google.com/firestore/native/docs/use-cmek) . You can specify a different encryption type or use a different key for CMEK encryption.

- The timestamp has a granularity of one minute and specifies a point of time in the past, in the period defined by the [PITR window](https://docs.cloud.google.com/firestore/native/docs/pitr#pitr_window) :

  - If PITR is enabled for your database, you select any minute in the last 7 days (or less if PITR was enabled less than 7 days ago).
  - If PITR isn't enabled, you can select any minute in the past hour.
  - You can check the earliest timestamp that you can pick [in your database's description](https://docs.cloud.google.com/firestore/native/docs/use-pitr#get-period) .

> **Note:** To clone databases, your Google Account must have the [`datastore.databases.clone` IAM permission](https://docs.cloud.google.com/firestore/native/docs/manage-databases#permissions) .

### Console

1.  In the Google Cloud console, go to the **Databases** page.

<!-- -->

1.  Click **View more** in the table row for the database that you want to clone. Click **Clone** . The **Create a clone** dialog appears.

2.  In the **Create a clone** dialog, provide parameters for cloning the database:

    1.  In the **Give the clone an ID** field, a [database ID](https://docs.cloud.google.com/firestore/native/docs/manage-databases#database_id) for a new cloned database. This database ID must not be associated with an existing database.

    2.  In the **Clone from** field, select a point in time to use for cloning. The selected time corresponds to a PITR timestamp, at the minute granularity.

3.  Click **Create clone** .

> **Note:** The cloned database will have the **same encryption configuration** as the source database. If you want to specify a different encryption configuration for the cloned database, you can use Google Cloud CLI commands.

### gcloud

Use the [`gcloud firestore databases clone`](https://cloud.google.com/sdk/gcloud/reference/firestore/databases/clone) command to clone a database:

```bash
gcloud firestore databases clone \
--source-database='SOURCE_DATABASE' \
--snapshot-time='PITR_TIMESTAMP' \
--destination-database='DESTINATION_DATABASE_ID'
```

Replace the following:

- ` SOURCE_DATABASE ` : the database name of an existing database that you want to clone. The name uses the format `projects/ `` PROJECT_ID `` /databases/ `` SOURCE_DATABASE_ID` .

- ` PITR_TIMESTAMP ` : a [PITR timestamp](https://docs.cloud.google.com/firestore/native/docs/use-pitr#get-period) in the [RFC 3339 format](https://tools.ietf.org/html/rfc3339) , at minute granularity. For example: `2025-06-01T10:20:00.00Z` or `2025-06-01T10:30:00.00-07:00` .

- ` DESTINATION_DATABASE_ID ` : a [database ID](https://docs.cloud.google.com/firestore/native/docs/manage-databases#database_id) for a new cloned database. This database ID must not be associated with an existing database.

Example:

```bash
gcloud firestore databases clone \
--source-database='projects/example-project/databases/(default)' \
--snapshot-time='2025-06-01T10:20:00.00Z' \
--destination-database='example-dest-db'
```

If you want to bind to some tags while cloning a database, use the previous command with the `--tags` flag, which is an optional list of tags KEY=VALUE pairs to bind.

Example:

```bash
gcloud firestore databases clone \
--source-database='projects/example-project/databases/(default)' \
--snapshot-time='2025-06-01T10:20:00.00Z' \
--destination-database='example-dest-db'
```

By default, the cloned database will have the same encryption configuration as the source database. To change the encryption configuration, use the `--encryption-type` argument:

- (Default) `use-source-encryption` : use the same encryption configuration as the source database.
- `google-default-encryption` : use Google's default encryption.
- `customer-managed-encryption` : use CMEK encryption. Specify a [key ID](https://cloud.google.com/kms/docs/getting-resource-ids#getting_the_id_for_a_key_and_version) in the `--kms-key-name` argument.

The following example shows how to configure CMEK encryption for the cloned database:

```bash
gcloud firestore databases clone \
--source-database='projects/example-project/databases/(default)' \
--snapshot-time='2025-06-01T10:20:00.00Z' \
--destination-database='example-dest-db' \
--encryption-type='customer-managed-encryption' \
--kms-key-name='projects/example-project/locations/us-central1/keyRings/example-key-ring/cryptoKeys/example-key'
```

## Configure per-database access permissions

You can use [Identity and Access Management Conditions](https://cloud.google.com/iam/docs/conditions-overview) to configure access permissions on a per-database level. The following examples use the Google Cloud CLI to assign conditional access for one or more databases. You can also [define IAM conditions in the Google Cloud console](https://cloud.google.com/iam/docs/managing-conditional-role-bindings) .

> **Warning:** The Google Cloud console does not allow or deny access to databases based on IAM conditions configured at the database level. This only applies to accessing databases with the Google Cloud console. IAM conditions are enforced when accessing databases outside of the Google Cloud console such as with the REST API or the client libraries.

### View existing IAM policies

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Set `PROJECT_ID` to your project ID.

### Grant access to a database

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
--member='user:EMAIL' \
--role='roles/datastore.user' \
--condition='expression=resource.name=="projects/PROJECT_ID/databases/DATABASE_ID",title=TITLE,description=DESCRIPTION'
```

Set the following:

- `PROJECT_ID` : your project ID
- `EMAIL` : an email address that represents a specific Google Account. For example, `alice@example.com` .
- `DATABASE_ID` : a database ID.
- `TITLE` : an optional title for the expression.
- `DESCRIPTION` : an optional description of the expression.

### Grant access to all except one database

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
--member='user:EMAIL' \
--role='roles/datastore.user' \
--condition='expression=resource.name!="projects/PROJECT_ID/databases/DATABASE_ID",title=TITLE,description=DESCRIPTION'
```

Set the following:

- `PROJECT_ID` : your project ID
- `EMAIL` : an email address that represents a specific Google Account. For example, `alice@example.com` .
- `DATABASE_ID` : a database ID.
- `TITLE` : an optional title for the expression.
- `DESCRIPTION` : an optional description of the expression.

### Remove policies for a given member and role

```bash
gcloud projects remove-iam-policy-binding PROJECT_ID \
--member='user:EMAIL' \
--role='roles/datastore.user' --all
```

Set the following:

- `PROJECT_ID` : your project ID
- `EMAIL` : an email address that represents a specific Google Account. For example, `alice@example.com` .

## Cloud Monitoring

Firestore metrics are reported under two monitored resources.

- [firestore.googleapis.com/Database](https://cloud.google.com/monitoring/api/resources#tag_firestore.googleapis.com/Database)
- [firestore_instance](https://cloud.google.com/monitoring/api/resources#tag_firestore_instance) (Legacy)

You can inspect aggregate metrics at the database level by looking at `firestore.googleapis.com/Database` . The metrics reported under `firestore_instance` are aggregated at the project level.

## Limitations

- You can have a maximum of 100 databases per project. You can [contact support](https://docs.cloud.google.com/support-hub) to request an increase to this limit.
- You cannot delete your `(default)` database if it contains any [GAE search data](https://cloud.google.com/appengine/docs/legacy/standard/python/search) . Use the [index delete api](https://cloud.google.com/appengine/docs/legacy/standard/python/search#deleting_an_index) to delete GAE search data. If you recently deleted GAE Search data, there may be a waiting period before you are able to delete the database.
- You cannot delete your `(default)` database if it contains any [blob entities](https://cloud.google.com/appengine/docs/legacy/standard/python/blobstore) . Use the [Blobstore delete api](https://cloud.google.com/appengine/docs/legacy/standard/python/refdocs/google.appengine.ext.blobstore.blobstore#google.appengine.ext.blobstore.blobstore.delete) to delete Blobstore data. You can check if your `(default)` database has Blobstore data by running the following GQL query in the Google Cloud console: `SELECT * FROM __BlobInfo__` .
- You cannot reuse a database ID until 5 minutes after the delete happens.
- Cloud Function v1 does not support Firestore Named databases. Use [Cloud Firestore Triggers (2nd Gen)](https://cloud.google.com/functions/docs/calling/cloud-firestore) to configure events for named databases.
- [Firestore function triggers v1](https://docs.cloud.google.com/firestore/native/docs/extend-with-functions) and [Firestore event triggers](https://docs.cloud.google.com/firestore/native/docs/eventarc) may stop working after the database is deleted, even if a new database is created with the same name.

## What's next

- [Add data](https://docs.cloud.google.com/firestore/native/docs/manage-data/add-data)
- [Get data](https://docs.cloud.google.com/firestore/native/docs/query-data/get-data)
- [Delete data](https://docs.cloud.google.com/firestore/native/docs/manage-data/delete-data)
