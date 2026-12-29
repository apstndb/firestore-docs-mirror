---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-begin-transaction
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-begin-transaction
title: Begin transaction (v1)
description: Start a new transaction on a Firestore database.
data_source: docs.cloud.google.com
---

Start a new transaction on a Firestore database.

## Code sample

### Go

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"

    firestore "cloud.google.com/go/firestore/apiv1"
    firestorepb "cloud.google.com/go/firestore/apiv1/firestorepb"
)

// beginTransaction starts a new transaction on the specified Firestore database.
func beginTransaction(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    database := fmt.Sprintf("projects/%s/databases/%s", projectID, databaseID)

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("firestore.NewClient: %w", err)
    }
    defer client.Close()

    req := &firestorepb.BeginTransactionRequest{
        Database: database,
    }

    resp, err := client.BeginTransaction(ctx, req)
    if err != nil {
        return fmt.Errorf("BeginTransaction: %w", err)
    }

    fmt.Fprintf(w, "Started transaction: %x\n", resp.GetTransaction())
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
 * Begins a transaction on the specified Firestore database.
 *
 * @param {string} projectId - The Google Cloud project ID.
 * @param {string} databaseId - The caller-chosen database ID, or '(default)' for the default database.
 */
async function beginTransaction(projectId, databaseId) {
  const database = `projects/${projectId}/databases/${databaseId}`;
  const request = {
    database,
    options: {
      readWrite: {},
    },
  };

  try {
    const [response] = await client.beginTransaction(request);
    console.log(`Transaction started: ${Buffer.from(response.transaction).toString('base64')}`);
  } catch (err) {
    if (
      err.code === status.FAILED_PRECONDITION ||
      err.code === status.NOT_FOUND ||
      err.code === status.PERMISSION_DENIED
    ) {
      console.error(
        `error: failed to begin transaction for project=${projectId} database=${databaseId}: ${err.message}`
      );
    }
    throw err;
  }
}

module.exports = { beginTransaction };
```

### Python

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

import google.api_core.exceptions
from google.cloud import firestore_v1
from google.cloud.firestore_v1.services.firestore import FirestoreClient


def begin_transaction(project_id: str, database_id: str) -> None:
    """Begins a transaction on a Firestore database.

    Args:
        project_id: The Google Cloud project ID (for example, 'example-project-id').
        database_id: The Firestore database ID (for example, '(default)' or
          'example-database-id').
    """
    client = FirestoreClient()

    database = f"projects/{project_id}/databases/{database_id}"

    # Configure options for a read-write transaction.
    options = firestore_v1.types.TransactionOptions(
        read_write=firestore_v1.types.TransactionOptions.ReadWrite()
    )

    request = firestore_v1.types.BeginTransactionRequest(
        database=database,
        options=options,
    )

    try:
        response = client.begin_transaction(request=request)
    except google.api_core.exceptions.GoogleAPICallError as error:
        print(
            f"error: failed to begin transaction for project={project_id} database={database_id}: {error}",
            file=sys.stderr,
        )
        raise

    print(f"Transaction began with identifier: {response.transaction.hex()}")
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
