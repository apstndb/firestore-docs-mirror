---
name: documents/docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-commit
uri: https://docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-commit
title: Commit a mutation (v1)
description: Commit a non-transactional mutation to insert a new entity into Datastore.
data_source: docs.cloud.google.com
---

Commit a non-transactional mutation to insert a new entity into Datastore.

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
 * Commits a mutation to Datastore.
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id')
 */
async function commit(projectId) {
  try {
    const request = {
      projectId: projectId,
      mode: 'NON_TRANSACTIONAL',
      mutations: [
        {
          insert: {
            key: {
              partitionId: {
                projectId: projectId,
              },
              path: [
                {
                  kind: 'Task',
                  name: 'task1',
                },
              ],
            },
            properties: {
              description: {
                stringValue: 'Task description',
              },
            },
          },
        },
      ],
    };

    const [response] = await client.commit(request);
    console.log(`Commit successful. Mutation results count: ${response.mutationResults.length}`);
  } catch (err) {
    if (err.code === status.INVALID_ARGUMENT) {
      console.error('Invalid argument provided:', err.message);
    } else if (err.code === status.ALREADY_EXISTS) {
      console.error('Entity already exists:', err.message);
    } else {
      console.error('Error during commit:', err.message || err);
    }
  }
}

module.exports = { commit };
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=datastore) .
