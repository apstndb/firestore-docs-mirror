---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-collectionids-list
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-collectionids-list
title: List collection IDs (v1)
description: List the subcollection IDs of a Firestore document.
data_source: docs.cloud.google.com
---

List the subcollection IDs of a Firestore document.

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
    "google.golang.org/api/iterator"
)

// listCollectionIds lists the subcollection IDs of a Firestore document.
func listCollectionIds(ctx context.Context, w io.Writer, projectID string, databaseID string, documentPathID string) error {
    parent := fmt.Sprintf("projects/%s/databases/%s/documents/%s", projectID, databaseID, documentPathID)

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("NewClient failed: %w", err)
    }
    defer client.Close()

    req := &firestorepb.ListCollectionIdsRequest{
        Parent: parent,
    }

    it := client.ListCollectionIds(ctx, req)
    for {
        collectionID, err := it.Next()
        if err == iterator.Done {
            break
        }
        if err != nil {
            return fmt.Errorf("failed to iterate collection IDs: %w", err)
        }
        fmt.Fprintf(w, "Collection ID: %s\n", collectionID)
    }

    return nil
}
```

### Node.js

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```javascript
'use strict';

const {FirestoreClient} = require('@google-cloud/firestore-api');
const {status} = require('@grpc/grpc-js');

const client = new FirestoreClient();

/**
 * Lists top-level collection IDs in a Firestore database.
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id')
 * @param {string} databaseId - The Firestore database ID. Use '(default)' for the default database.
 */
async function listCollectionIds(projectId, databaseId) {
  try {
    // Construct the parent document path to list top-level collections
    const parent = `projects/${projectId}/databases/${databaseId}/documents`;
    const request = {
      parent,
    };

    const [collectionIds] = await client.listCollectionIds(request);
    for (const collectionId of collectionIds) {
      console.log(`Collection ID: ${collectionId}`);
    }
  } catch (err) {
    if (err.code === status.NOT_FOUND) {
      console.error(`error: Database not found for project=${projectId} database=${databaseId}: ${err.message}`);
    } else if (err.code === status.PERMISSION_DENIED) {
      console.error(`error: Permission denied for project=${projectId} database=${databaseId}: ${err.message}`);
    } else {
      console.error(`error: Firestore API error (${err.code || 'UNKNOWN'}) for project=${projectId} database=${databaseId}: ${err.message}`);
    }
    throw err;
  }
}

module.exports = { listCollectionIds };
```

### Python

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

import google.api_core.exceptions
from google.cloud import firestore_v1
from google.cloud.firestore_v1.services.firestore import FirestoreClient

client = FirestoreClient()


def list_collection_ids(project_id: str, database_id: str) -> None:
    """Lists collection IDs in a Firestore database.

    Args:
        project_id: The Google Cloud project ID.
        database_id: The Firestore database ID, such as '(default)' for the
          default database or a custom database ID.
    """
    parent = f"projects/{project_id}/databases/{database_id}/documents"

    request = firestore_v1.types.ListCollectionIdsRequest(parent=parent)

    try:
        pager = client.list_collection_ids(request=request)
        for collection_id in pager:
            print(f"Collection ID: {collection_id}")
    except google.api_core.exceptions.NotFound as e:
        print(
            f"Error: Check that the database exists and the ID is correct: {e}",
            file=sys.stderr,
        )
    except google.api_core.exceptions.GoogleAPICallError as e:
        print(
            f"Error: ListCollectionIds request failed for database"
            f" {database_id} in project {project_id}: {e}",
            file=sys.stderr,
        )
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
