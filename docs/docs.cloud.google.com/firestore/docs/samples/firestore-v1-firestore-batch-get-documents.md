---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-batch-get-documents
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-batch-get-documents
title: Batch get documents (v1)
description: Retrieve multiple documents in a single batch request.
data_source: docs.cloud.google.com
---

Retrieve multiple documents in a single batch request.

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

// batchGetDocuments reads multiple documents in a single request.
func batchGetDocuments(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    database := fmt.Sprintf("projects/%s/databases/%s", projectID, databaseID)

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("firestore.NewClient: %w", err)
    }
    defer client.Close()

    req := &firestorepb.BatchGetDocumentsRequest{
        Database: database,
        Documents: []string{
            fmt.Sprintf("%s/documents/cities/SF", database),
            fmt.Sprintf("%s/documents/cities/LA", database),
        },
    }

    stream, err := client.BatchGetDocuments(ctx, req)
    if err != nil {
        return fmt.Errorf("BatchGetDocuments: %w", err)
    }

    for {
        resp, err := stream.Recv()
        if err == io.EOF {
            break
        }
        if err != nil {
            return fmt.Errorf("stream.Recv: %w", err)
        }

        switch result := resp.Result.(type) {
        case *firestorepb.BatchGetDocumentsResponse_Found:
            fmt.Fprintf(w, "Found document: %s\n", result.Found.GetName())
        case *firestorepb.BatchGetDocumentsResponse_Missing:
            fmt.Fprintf(w, "Missing document: %s\n", result.Missing)
        }
    }

    return nil
}
```

### Node.js

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```javascript
const {v1} = require('@google-cloud/firestore');
const {status} = require('@grpc/grpc-js');

const client = new v1.FirestoreClient();

/**
 * Retrieves documents in batches from Firestore.
 *
 * @param {string} projectId - The Google Cloud project ID.
 * @param {string} databaseId - The ID of the Firestore database, typically '(default)'.
 * @param {string} collectionId - The ID of the Firestore collection containing the target documents.
 * @param {string} documentId - The ID of the Firestore document to retrieve.
 */
async function batchGetDocuments(projectId, databaseId, collectionId, documentId) {
  try {
    const database = `projects/${projectId}/databases/${databaseId}`;
    const documents = [
      `projects/${projectId}/databases/${databaseId}/documents/${collectionId}/${documentId}`,
    ];

    const stream = client.batchGetDocuments({
      database,
      documents,
    });

    for await (const response of stream) {
      if (response.found) {
        console.log(`Found document: ${response.found.name}`);
      } else if (response.missing) {
        console.log(`Missing document: ${response.missing}`);
      }
    }
  } catch (err) {
    if (err.code === status.NOT_FOUND) {
      console.error(
        `Error: Check that the resource exists and the ID is correct: ${err.message}`
      );
    } else {
      console.error(
        `Error: BatchGetDocuments request failed for document ${documentId} in project ${projectId}: ${err.message}`
      );
    }
  }
}
```

### Python

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import google.api_core.exceptions
from google.cloud import firestore_v1
from google.cloud.firestore_v1.services.firestore import FirestoreClient

client = FirestoreClient()


def batch_get_documents(project_id: str, database_id: str) -> None:
    """Batch gets multiple documents from Firestore.

    Args:
        project_id: The Google Cloud project ID (for example, 'example-project-id').
        database_id: ID of the Database (for example, 'example-database-id').
    """
    database = f"projects/{project_id}/databases/{database_id}"
    documents = [
        f"{database}/documents/example-collection/example-document-1",
        f"{database}/documents/example-collection/example-document-2",
    ]

    request = firestore_v1.types.BatchGetDocumentsRequest(
        database=database,
        documents=documents,
    )

    try:
        response_stream = client.batch_get_documents(request=request)
        for response in response_stream:
            if response.found:
                print(f"Found document: {response.found.name}")
            elif response.missing:
                print(f"Missing document: {response.missing}")
    except google.api_core.exceptions.GoogleAPICallError as error:
        print(f"API call failed: {error}")
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
