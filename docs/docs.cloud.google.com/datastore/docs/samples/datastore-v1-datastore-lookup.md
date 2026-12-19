---
name: documents/docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-lookup
uri: https://docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-lookup
title: Look up entities by key (v1)
description: Look up entities by their keys in Cloud Datastore.
data_source: docs.cloud.google.com
---

Look up entities by their keys in Cloud Datastore.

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
 * Use the lookup method
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id')
 */
async function lookup(projectId) {
  try {
    const keys = [
      {
        path: [
          {
            kind: 'Task',
            name: 'example-task',
          },
        ],
      },
    ];

    const request = {
      projectId,
      keys,
    };

    const [response] = await client.lookup(request);

    if (response.found && response.found.length > 0) {
      for (const result of response.found) {
        console.log(`Found entity: ${JSON.stringify(result.entity)}`);
      }
    }

    if (response.missing && response.missing.length > 0) {
      for (const result of response.missing) {
        console.log(`Missing entity key: ${JSON.stringify(result.entity.key)}`);
      }
    }

    if (response.deferred && response.deferred.length > 0) {
      console.log(`Deferred keys count: ${response.deferred.length}`);
    }
  } catch (err) {
    if (err.code === status.NOT_FOUND) {
      console.error(`Entities not found: ${err.message}`);
    } else if (err.code === status.PERMISSION_DENIED) {
      console.error(`Permission denied: ${err.message}`);
    } else {
      console.error(`Datastore lookup failed: ${err.message}`);
    }
  }
}

module.exports = { lookup };
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=datastore) .
