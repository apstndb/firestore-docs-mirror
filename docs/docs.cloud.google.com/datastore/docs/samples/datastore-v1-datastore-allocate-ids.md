---
name: documents/docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-allocate-ids
uri: https://docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-allocate-ids
title: Allocate IDs (v1)
description: Allocate unique IDs for incomplete keys in Cloud Datastore.
data_source: docs.cloud.google.com
---

Allocate unique IDs for incomplete keys in Cloud Datastore.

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
 * Allocates IDs for incomplete keys in Cloud Datastore.
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id')
 */
async function allocateIds(projectId) {
  try {
    // Incomplete key definitions for which unique IDs are allocated
    const keys = [
      {
        partitionId: {
          projectId,
        },
        path: [
          {
            kind: 'Task',
          },
        ],
      },
    ];

    const request = {
      projectId,
      keys,
    };

    const [response] = await client.allocateIds(request);
    console.log('Allocated keys:');
    for (const key of response.keys) {
      const pathElement = key.path[key.path.length - 1];
      console.log(`Kind: ${pathElement.kind}, ID: ${pathElement.id}`);
    }
  } catch (err) {
    if (err.code === status.INVALID_ARGUMENT) {
      console.error('Invalid argument provided:', err.message);
    } else if (err.code === status.NOT_FOUND) {
      console.error('Resource not found:', err.message);
    } else if (err.code) {
      console.error(`Google Cloud API error (${err.code}):`, err.message);
    } else {
      console.error('Unexpected error:', err);
    }
  }
}

module.exports = { allocateIds };
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=datastore) .
