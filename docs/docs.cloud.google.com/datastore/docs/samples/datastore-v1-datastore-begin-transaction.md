---
name: documents/docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-begin-transaction
uri: https://docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-begin-transaction
title: Begin transaction (v1)
description: Begin a new read-write transaction.
data_source: docs.cloud.google.com
---

Begin a new read-write transaction.

## Code sample

### Node.js

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Node.js API reference documentation](https://cloud.google.com/nodejs/docs/reference/datastore/latest) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```javascript
'use strict';

const {DatastoreClient} = require('@google-cloud/datastore');
const {status} = require('@grpc/grpc-js');

const client = new DatastoreClient();

/**
 * Use the beginTransaction method
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id')
 */
async function beginTransaction(projectId) {
  try {
    // Configure read-write transaction options
    const request = {
      projectId,
      transactionOptions: {
        readWrite: {},
      },
    };

    const [response] = await client.beginTransaction(request);
    console.log(`Transaction started with ID: ${response.transaction.toString('base64')}`);
    return response;
  } catch (err) {
    if (err.code === status.INVALID_ARGUMENT) {
      console.error('Invalid argument provided:', err.message);
    } else if (err.code === status.PERMISSION_DENIED) {
      console.error('Permission denied:', err.message);
    } else {
      console.error('Failed to begin transaction:', err.message);
    }
    throw err;
  }
}

module.exports = { beginTransaction };
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=datastore) .
