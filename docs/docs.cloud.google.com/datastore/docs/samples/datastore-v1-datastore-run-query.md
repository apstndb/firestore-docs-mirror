---
name: documents/docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-run-query
uri: https://docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-run-query
title: Run a query (v1)
description: Run a Datastore query to retrieve a limited number of entities of a specific kind.
data_source: docs.cloud.google.com
---

Run a Datastore query to retrieve a limited number of entities of a specific kind.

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
 * Use the runQuery method
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id')
 */
async function runQuery(projectId) {
  try {
    // Construct the query targeting entities of kind 'Task' and limit the results.
    const query = {
      kind: [{name: 'Task'}],
      limit: {value: 10},
    };

    const request = {
      projectId,
      query,
    };

    const [response] = await client.runQuery(request);

    const results = response.batch?.entityResults ?? [];
    console.log(`Entities retrieved: ${results.length}`);
    for (const result of results) {
      console.log(`Entity key: ${JSON.stringify(result.entity?.key)}`);
    }
  } catch (err) {
    if (err.code === status.INVALID_ARGUMENT) {
      console.error('Invalid query argument:', err.message);
    } else if (err.code === status.PERMISSION_DENIED) {
      console.error('Permission denied for Datastore request:', err.message);
    } else {
      console.error('Datastore runQuery encountered an error:', err.message);
    }
  }
}

module.exports = { runQuery };
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=datastore) .
