---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/firestore/import
uri: https://docs.cloud.google.com/sdk/gcloud/reference/firestore/import
title: gcloud firestore import
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud firestore import - import Cloud Firestore documents from Google Cloud Storage

SYNOPSIS

`gcloud firestore import` [`INPUT_URI_PREFIX`](https://docs.cloud.google.com/sdk/gcloud/reference/firestore/import#INPUT_URI_PREFIX) \[ [`--async`](https://docs.cloud.google.com/sdk/gcloud/reference/firestore/import#--async) \] \[ [`--collection-ids`](https://docs.cloud.google.com/sdk/gcloud/reference/firestore/import#--collection-ids) =\[ `COLLECTION_GROUP_IDS` , …\]\] \[ [`--database`](https://docs.cloud.google.com/sdk/gcloud/reference/firestore/import#--database) = `DATABASE` ; default="(default)"\] \[ [`--namespace-ids`](https://docs.cloud.google.com/sdk/gcloud/reference/firestore/import#--namespace-ids) =\[ `NAMESPACE_IDS` , …\]\] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/firestore/import#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

import Cloud Firestore documents from Google Cloud Storage.

EXAMPLES

To import all collection groups from `mybucket/my/path` , run:

```bash
gcloud firestore import gs://mybucket/my/path
```

To import a specific set of collections groups asynchronously, run:

```bash
gcloud firestore import gs://mybucket/my/path --collection-ids='specific collection group1','specific
 collection group2' --async
```

To import all collection groups from certain namespace, run:

```bash
gcloud firestore import gs://mybucket/my/path --namespace-ids='specific namespace id'
```

POSITIONAL ARGUMENTS

`INPUT_URI_PREFIX`  
Location of the import files.

This location is the 'output_uri_prefix' field of a previous export, and can be found via the 'gcloud firestore operations describe' command.

FLAGS

`--async`  
Return immediately, without waiting for the operation in progress to complete.

`--collection-ids` =\[ `COLLECTION_GROUP_IDS` ,…\]  
List specifying which collection groups will be included in the operation. When omitted, all collection groups are included.

For example, to operate on only the `customers` and `orders` collections groups:

```bash
gcloud firestore import --collection-ids='customers','orders'
```

`--database` = `DATABASE` ; default="(default)"  
The database to operate on. The default value is `(default)` .

For example, to operate on database `foo` :

```bash
gcloud firestore import --database='foo'
```

`--namespace-ids` =\[ `NAMESPACE_IDS` ,…\]  
List specifying which namespaces will be included in the operation. When omitted, all namespaces are included.

This is only supported for Datastore Mode databases.

For example, to operate on only the `customers` and `orders` namespaces:

```bash
gcloud firestore import --namespaces-ids='customers','orders'
```

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

These variants are also available:

```bash
gcloud alpha firestore import
```

```bash
gcloud beta firestore import
```
