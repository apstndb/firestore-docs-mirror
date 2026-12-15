---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/datastore/indexes/describe
uri: https://docs.cloud.google.com/sdk/gcloud/reference/datastore/indexes/describe
title: gcloud datastore indexes describe
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud datastore indexes describe - show details about an Cloud Datastore index

SYNOPSIS

`gcloud datastore indexes describe` [`INDEX`](https://docs.cloud.google.com/sdk/gcloud/reference/datastore/indexes/describe#INDEX) \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/datastore/indexes/describe#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

Show details about an Cloud Datastore index.

EXAMPLES

To describe the index with id `exampleIndexId` , run:

```bash
gcloud datastore indexes describe exampleIndexId
```

POSITIONAL ARGUMENTS

Index resource - The index you want to get the details of. This represents a Cloud resource. (NOTE) Some attributes are not given arguments in this group but can be set in other ways.

To set the `project` attribute:

- provide the argument `index` on the command line with a fully specified name;
- provide the argument `--project` on the command line;
- set the property `core/project` .

This must be specified.

`INDEX`  
ID of the index or fully qualified identifier for the index.

To set the `index` attribute:

- provide the argument `index` on the command line.

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

API REFERENCE

This command uses the `datastore/v1` API. The full documentation for this API can be found at: <https://cloud.google.com/datastore/>

NOTES

These variants are also available:

```bash
gcloud alpha datastore indexes describe
```

```bash
gcloud beta datastore indexes describe
```
