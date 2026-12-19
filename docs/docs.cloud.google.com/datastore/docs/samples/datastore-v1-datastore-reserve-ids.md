---
name: documents/docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-reserve-ids
uri: https://docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-reserve-ids
title: Reserve IDs (v1)
description: Reserve numeric IDs for entity keys to prevent Datastore from generating them during automatic ID allocation.
data_source: docs.cloud.google.com
---

Reserve numeric IDs for entity keys to prevent Datastore from generating them during automatic ID allocation.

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
 * Use the reserveIds method
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id').
 */
async function reserveIds(projectId) {
  try {
    // Reserve numeric IDs to prevent Datastore auto-allocation from generating them.
    const keys = [
      {
        partitionId: {
          projectId,
        },
        path: [
          {
            kind: 'Task',
            id: 1001,
          },
        ],
      },
    ];

    const request = {
      projectId,
      keys,
    };

    const [response] = await client.reserveIds(request);
    console.log(`Successfully reserved IDs for ${keys.length} key(s) in project ${projectId}.`);
    return response;
  } catch (err) {
    if (err.code === status.INVALID_ARGUMENT) {
      console.error('Invalid argument provided:', err.details || err.message);
    } else if (err.code === status.PERMISSION_DENIED) {
      console.error('Permission denied:', err.details || err.message);
    } else {
      console.error(`API error (${err.code}):`, err.details || err.message);
    }
  }
}

module.exports = { reserveIds };
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=datastore) .
