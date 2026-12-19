---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-partition-query
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-partition-query
title: Partition query (v1)
description: Partitions a query to return cursors for parallel reading.
data_source: docs.cloud.google.com
---

Partitions a query to return cursors for parallel reading.

## Code sample

### Node.js

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```javascript
'use strict';

const {FirestoreClient} = require('@google-cloud/firestore').v1;
const {status} = require('@grpc/grpc-js');

const client = new FirestoreClient();

/**
 * Partitions a query to enable parallel reading.
 *
 * @param {string} projectId The Google Cloud project ID.
 * @param {string} databaseId The Firestore database ID.
 */
async function partitionQuery(projectId, databaseId) {
  try {
    const parent = `projects/${projectId}/databases/${databaseId}/documents`;
    const request = {
      parent,
      structuredQuery: {
        from: [
          {
            collectionId: 'widgets',
            allDescendants: true,
          },
        ],
      },
      partitionCount: 2,
    };

    const [partitions] = await client.partitionQuery(request);
    console.log(`Retrieved ${partitions.length} partition cursors.`);
    for (const partition of partitions) {
      console.log(`Partition cursor values: ${JSON.stringify(partition.values)}`);
    }
  } catch (err) {
    if (err.code === status.INVALID_ARGUMENT) {
      console.error('Invalid argument provided:', err.message);
    } else if (err.code === status.NOT_FOUND) {
      console.error('Resource not found:', err.message);
    } else {
      console.error('Error partitioning query:', err.message || err);
    }
  }
}

module.exports = { partitionQuery };
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
