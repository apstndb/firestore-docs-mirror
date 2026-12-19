---
name: documents/docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-run-aggregation-query
uri: https://docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastore-run-aggregation-query
title: Run aggregation query (v1)
description: Run an aggregation query to count the number of entities of a specific kind.
data_source: docs.cloud.google.com
---

Run an aggregation query to count the number of entities of a specific kind.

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
 * Use the runAggregationQuery method
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id')
 */
async function runAggregationQuery(projectId) {
  try {
    const request = {
      projectId: projectId,
      aggregationQuery: {
        nestedQuery: {
          kind: [
            {
              name: 'Task',
            },
          ],
        },
        aggregations: [
          {
            alias: 'total_count',
            count: {},
          },
        ],
      },
    };

    const [response] = await client.runAggregationQuery(request);
    console.log('Aggregation query executed successfully.');
    if (response.batch && response.batch.aggregationResults) {
      for (const result of response.batch.aggregationResults) {
        console.log('Aggregation result:', JSON.stringify(result.aggregateProperties));
      }
    }
  } catch (err) {
    if (err.code === status.INVALID_ARGUMENT) {
      console.error('Invalid request parameters provided:', err.message);
    } else if (err.code === status.NOT_FOUND) {
      console.error('Requested resource not found:', err.message);
    } else if (err.code !== undefined) {
      console.error(`API call failed with status code ${err.code}:`, err.message);
    } else {
      console.error('Execution failed:', err);
    }
  }
}

module.exports = { runAggregationQuery };
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=datastore) .
