---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-run-query
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-run-query
title: Run query (v1)
description: Run a structured query to retrieve documents from a Firestore collection.
data_source: docs.cloud.google.com
---

Run a structured query to retrieve documents from a Firestore collection.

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

// Use the RunQuery method.
func runQuery(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    parent := fmt.Sprintf("projects/%s/databases/%s/documents", projectID, databaseID)
    structuredQuery := &firestorepb.StructuredQuery{
        From: []*firestorepb.StructuredQuery_CollectionSelector{
            {
                CollectionId: "cities",
            },
        },
    }

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("firestore.NewClient: %w", err)
    }
    defer client.Close()

    req := &firestorepb.RunQueryRequest{
        Parent: parent,
        QueryType: &firestorepb.RunQueryRequest_StructuredQuery{
            StructuredQuery: structuredQuery,
        },
    }

    stream, err := client.RunQuery(ctx, req)
    if err != nil {
        return fmt.Errorf("RunQuery: %w", err)
    }

    for {
        resp, err := stream.Recv()
        if err == io.EOF {
            break
        }
        if err != nil {
            return fmt.Errorf("stream.Recv: %w", err)
        }
        if doc := resp.GetDocument(); doc != nil {
            fmt.Fprintf(w, "Document: %s\n", doc.GetName())
        }
    }

    return nil
}
```

### Node.js

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```javascript
'use strict';

const {FirestoreClient} = require('@google-cloud/firestore/build/src/v1');
const {status} = require('@grpc/grpc-js');

const client = new FirestoreClient();

/**
 * Executes a structured query against a Firestore database.
 *
 * @param {string} projectId - The Google Cloud project ID.
 * @param {string} databaseId - Caller-specified ID of the database, typically '(default)'.
 */
async function runQuery(projectId, databaseId) {
  try {
    const parent = `projects/${projectId}/databases/${databaseId}/documents`;
    const structuredQuery = {
      from: [
        {
          collectionId: 'example-collection',
        },
      ],
      limit: {
        value: 10,
      },
    };

    const request = {
      parent,
      structuredQuery,
    };

    const stream = client.runQuery(request);

    for await (const response of stream) {
      if (response.document) {
        console.log(`Document: ${response.document.name}`);
      }
    }
  } catch (err) {
    if (err.code === status.NOT_FOUND) {
      console.error(`error: resource not found for project=${projectId} database=${databaseId}: ${err.message}`);
    } else if (err.code === status.INVALID_ARGUMENT) {
      console.error(`error: invalid argument for project=${projectId} database=${databaseId}: ${err.message}`);
    } else if (err.code === status.PERMISSION_DENIED) {
      console.error(`error: permission denied for project=${projectId} database=${databaseId}: ${err.message}`);
    } else if (err.code !== undefined) {
      console.error(`error: Firestore API error (${err.code}) for project=${projectId} database=${databaseId}: ${err.message}`);
    } else {
      console.error(`error: runQuery failed for project=${projectId} database=${databaseId}: ${err.message}`);
    }
    throw err;
  }
}

module.exports = { runQuery };
```

### Python

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

import google.api_core.exceptions
from google.cloud.firestore_v1.services.firestore import FirestoreClient
from google.cloud.firestore_v1.types.firestore import RunQueryRequest
from google.cloud.firestore_v1.types.query import StructuredQuery

client = FirestoreClient()


def run_query(project_id: str, database_id: str) -> None:
    """Queries documents in a Firestore database using a structured query.

    Args:
        project_id: The Google Cloud project ID (for example, 'example-project-id').
        database_id: The database ID (for example, '(default)').
    """
    parent = f"projects/{project_id}/databases/{database_id}/documents"
    structured_query = StructuredQuery(
        from_=[
            StructuredQuery.CollectionSelector(
                collection_id="users",
            )
        ],
    )

    request = RunQueryRequest(
        parent=parent,
        structured_query=structured_query,
    )

    try:
        response = client.run_query(request=request)
        for result in response:
            if result.document:
                print(f"Document name: {result.document.name}")
    except google.api_core.exceptions.GoogleAPICallError as error:
        print(
            f"error: run_query failed for project_id={project_id}, database_id={database_id}: {error}",
            file=sys.stderr,
        )
        raise
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
