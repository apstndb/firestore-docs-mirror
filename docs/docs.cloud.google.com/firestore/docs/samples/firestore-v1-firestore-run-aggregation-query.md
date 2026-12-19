---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-run-aggregation-query
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-run-aggregation-query
title: Run aggregation query (v1)
description: Run an aggregation query to count documents in a Firestore collection.
data_source: docs.cloud.google.com
---

Run an aggregation query to count documents in a Firestore collection.

## Code sample

### Go

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"

    firestore "cloud.google.com/go/firestore/apiv1"
    "cloud.google.com/go/firestore/apiv1/firestorepb"
)

// runAggregationQuery runs an aggregation query against a Firestore collection.
func runAggregationQuery(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    parent := fmt.Sprintf("projects/%s/databases/%s/documents", projectID, databaseID)

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("NewClient failed: %w", err)
    }
    defer client.Close()

    query := &firestorepb.StructuredQuery{
        From: []*firestorepb.StructuredQuery_CollectionSelector{
            {CollectionId: "users"},
        },
    }

    countAggregation := &firestorepb.StructuredAggregationQuery_Aggregation{
        Operator: &firestorepb.StructuredAggregationQuery_Aggregation_Count_{
            Count: &firestorepb.StructuredAggregationQuery_Aggregation_Count{},
        },
        Alias: "total_count",
    }

    aggregationQuery := &firestorepb.StructuredAggregationQuery{
        QueryType: &firestorepb.StructuredAggregationQuery_StructuredQuery{
            StructuredQuery: query,
        },
        Aggregations: []*firestorepb.StructuredAggregationQuery_Aggregation{
            countAggregation,
        },
    }

    req := &firestorepb.RunAggregationQueryRequest{
        Parent: parent,
        QueryType: &firestorepb.RunAggregationQueryRequest_StructuredAggregationQuery{
            StructuredAggregationQuery: aggregationQuery,
        },
    }

    stream, err := client.RunAggregationQuery(ctx, req)
    if err != nil {
        return fmt.Errorf("RunAggregationQuery failed: %w", err)
    }

    for {
        resp, err := stream.Recv()
        if err == io.EOF {
            break
        }
        if err != nil {
            return fmt.Errorf("Recv failed: %w", err)
        }

        for alias, val := range resp.GetResult().GetAggregateFields() {
            fmt.Fprintf(w, "%s: %d\n", alias, val.GetIntegerValue())
        }
    }

    return nil
}
```

### Node.js

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```javascript
'use strict';

const {v1} = require('@google-cloud/firestore');
const {status} = require('@grpc/grpc-js');

const client = new v1.FirestoreClient();

/**
 * Runs an aggregation query against a Firestore database.
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id')
 * @param {string} databaseId - ID of the Database (for example, 'example-database-id')
 */
async function runAggregationQuery(projectId, databaseId) {
  try {
    const parent = `projects/${projectId}/databases/${databaseId}/documents`;

    const structuredQuery = {
      from: [{collectionId: 'users'}],
    };

    const structuredAggregationQuery = {
      structuredQuery,
      aggregations: [
        {
          alias: 'totalUsers',
          count: {},
        },
      ],
    };

    const request = {
      parent,
      structuredAggregationQuery,
    };

    const stream = client.runAggregationQuery(request);

    for await (const response of stream) {
      if (response.result) {
        console.log('Aggregation result:', response.result.aggregateFields);
      }
      if (response.readTime) {
        console.log('Read time:', response.readTime);
      }
    }
  } catch (err) {
    if (err.code === status.NOT_FOUND) {
      console.error('Database or collection not found:', err.message);
    } else if (err.code === status.PERMISSION_DENIED) {
      console.error('Permission denied:', err.message);
    } else if (err.code === status.INVALID_ARGUMENT) {
      console.error('Invalid query argument:', err.message);
    } else {
      console.error('Failed to run aggregation query:', err);
    }
  }
}

module.exports = { runAggregationQuery };
```

### Python

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import google.api_core.exceptions
from google.cloud import firestore_v1
from google.cloud.firestore_v1.services.firestore import FirestoreClient


def run_aggregation_query(project_id: str, database_id: str) -> None:
    """Runs an aggregation query on a Firestore collection.

    Args:
        project_id: The Google Cloud project ID (for example, 'example-project-id')
        database_id: ID of the Database (for example, 'example-database-id')
    """
    client = FirestoreClient()

    parent = f"projects/{project_id}/databases/{database_id}/documents"

    aggregation = firestore_v1.types.StructuredAggregationQuery.Aggregation(
        alias="total_count",
        count=firestore_v1.types.StructuredAggregationQuery.Aggregation.Count(),
    )

    structured_query = firestore_v1.types.StructuredQuery(
        from_=[
            firestore_v1.types.StructuredQuery.CollectionSelector(
                collection_id="users"
            )
        ]
    )

    aggregation_query = firestore_v1.types.StructuredAggregationQuery(
        structured_query=structured_query,
        aggregations=[aggregation],
    )

    request = firestore_v1.types.RunAggregationQueryRequest(
        parent=parent,
        structured_aggregation_query=aggregation_query,
    )

    try:
        response = client.run_aggregation_query(request=request)
        for partition in response:
            if partition.result:
                for alias, value in partition.result.aggregate_fields.items():
                    print(f"Aggregation result '{alias}': {value.integer_value}")
    except google.api_core.exceptions.GoogleAPICallError as e:
        print(f"API call failed: {e}")
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
