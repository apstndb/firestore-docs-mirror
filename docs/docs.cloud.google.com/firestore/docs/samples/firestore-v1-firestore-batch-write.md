---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-batch-write
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-batch-write
title: Batch write documents (v1)
description: Apply a batch of write operations to Firestore documents.
data_source: docs.cloud.google.com
---

Apply a batch of write operations to Firestore documents.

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

// batchWrite performs atomic batch writes against Firestore documents.
func batchWrite(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    database := fmt.Sprintf("projects/%s/databases/%s", projectID, databaseID)

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("NewClient failed: %w", err)
    }
    defer client.Close()

    docName := fmt.Sprintf("%s/documents/users/example-user", database)

    req := &firestorepb.BatchWriteRequest{
        Database: database,
        Writes: []*firestorepb.Write{
            {
                Operation: &firestorepb.Write_Update{
                    Update: &firestorepb.Document{
                        Name: docName,
                        Fields: map[string]*firestorepb.Value{
                            "first": {
                                ValueType: &firestorepb.Value_StringValue{
                                    StringValue: "Ada",
                                },
                            },
                            "last": {
                                ValueType: &firestorepb.Value_StringValue{
                                    StringValue: "Lovelace",
                                },
                            },
                            "born": {
                                ValueType: &firestorepb.Value_IntegerValue{
                                    IntegerValue: 1815,
                                },
                            },
                        },
                    },
                },
            },
        },
    }

    resp, err := client.BatchWrite(ctx, req)
    if err != nil {
        return fmt.Errorf("BatchWrite: %w", err)
    }

    fmt.Fprintf(w, "Batch write succeeded: %d write result(s) returned.\n", len(resp.GetWriteResults()))
    for i, res := range resp.GetWriteResults() {
        fmt.Fprintf(w, "Result %d update time: %s\n", i, res.GetUpdateTime().AsTime())
    }

    return nil
}
```

### Node.js

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```javascript
'use strict';

const {v1} = require('@google-cloud/firestore-api');

const client = new v1.FirestoreClient();

/**
 * Applies batch write operations on a Firestore database.
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id').
 * @param {string} databaseId - The Firestore database ID (for example, '(default)' or a named database ID).
 */
async function batchWrite(projectId, databaseId) {
  try {
    const database = `projects/${projectId}/databases/${databaseId}`;

    const documentName = `${database}/documents/example-collection/example-document`;
    const documentFields = {
      name: {
        stringValue: 'example-value',
      },
    };
    const document = {
      name: documentName,
      fields: documentFields,
    };
    const writeOperation = {
      update: document,
      updateMask: {
        fieldPaths: ['name'],
      },
    };
    const writes = [writeOperation];

    const request = {
      database,
      writes,
    };

    // Apply writes non-atomically in a batch
    const [response] = await client.batchWrite(request);

    console.log(`Executed batch write on database: ${database}`);
    if (response.writeResults) {
      for (const [index, writeResult] of response.writeResults.entries()) {
        const updateSeconds = writeResult.updateTime ? writeResult.updateTime.seconds : 'N/A';
        console.log(`Write ${index} completed at: ${updateSeconds}`);
      }
    }
    if (response.status) {
      for (const [index, writeStatus] of response.status.entries()) {
        console.log(`Write ${index} status code: ${writeStatus.code}`);
      }
    }
  } catch (err) {
    console.error(
      `error: batchWrite failed for projectId=${projectId}, databaseId=${databaseId}: ${err.message}`
    );
    throw err;
  }
}

module.exports = {batchWrite};
```

### Python

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

import google.api_core.exceptions
from google.cloud import firestore_v1
from google.cloud.firestore_v1.services.firestore import FirestoreClient


def batch_write(project_id: str, database_id: str) -> None:
    """Execute batch write operations on a Firestore database.

    Args:
        project_id: The Google Cloud project ID (for example, 'example-project-id').
        database_id: The Firestore database ID (for example, '(default)').
    """
    client = FirestoreClient()

    database = f"projects/{project_id}/databases/{database_id}"
    document_path = f"{database}/documents/example-collection/example-document"
    writes = [
        firestore_v1.types.Write(
            update=firestore_v1.types.Document(
                name=document_path,
                fields={
                    "status": firestore_v1.types.Value(string_value="active"),
                },
            )
        )
    ]
    request = firestore_v1.types.BatchWriteRequest(
        database=database,
        writes=writes,
    )

    try:
        response = client.batch_write(request=request)
        for write_result in response.write_results:
            print(f"Applied write at: {write_result.update_time}")
    except google.api_core.exceptions.GoogleAPICallError as error:
        print(
            f"error: batch_write failed for project_id={project_id}, database_id={database_id}: {error}",
            file=sys.stderr,
        )
        raise
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
