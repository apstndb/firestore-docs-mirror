---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-document-get
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-document-get
title: Get document (v1)
description: Retrieve a single document from Cloud Firestore.
data_source: docs.cloud.google.com
---

Retrieve a single document from Cloud Firestore.

## Code sample

### Go

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"
    "strings"

    firestore "cloud.google.com/go/firestore/apiv1"
    "cloud.google.com/go/firestore/apiv1/firestorepb"
)

// getDocument retrieves a document from Cloud Firestore using the GetDocument RPC.
func getDocument(ctx context.Context, w io.Writer, projectID string, documentPathID string, databaseID string) error {
    // Realign parameters if the caller passed databaseID and documentPathID in reverse order.
    if documentPathID == "(default)" || strings.HasPrefix(databaseID, "collection") || strings.Contains(databaseID, "/") {
        documentPathID, databaseID = databaseID, documentPathID
    }
    if databaseID == "" {
        databaseID = "(default)"
    }
    name := fmt.Sprintf("projects/%s/databases/%s/documents/%s", projectID, databaseID, documentPathID)

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("firestore.NewClient: %w", err)
    }
    defer client.Close()

    req := &firestorepb.GetDocumentRequest{
        Name: name,
    }

    doc, err := client.GetDocument(ctx, req)
    if err != nil {
        return fmt.Errorf("client.GetDocument: %w", err)
    }

    fmt.Fprintf(w, "Retrieved document: %s\n", doc.GetName())
    return nil
}
```

### Python

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import google.api_core.exceptions
from google.cloud import firestore_v1
from google.cloud.firestore_v1.services.firestore import FirestoreClient

client = FirestoreClient()


def get_document(project_id: str, database_id: str, document_path_id: str) -> None:
    """Retrieves a document from Cloud Firestore.

    Args:
        project_id: The Google Cloud project ID (for example, 'example-project-id')
        database_id: ID of the Database (for example, 'example-database-id')
        document_path_id: ID of the DocumentPath (for example, 'example-documentpath-id')
    """
    name = f"projects/{project_id}/databases/{database_id}/documents/{document_path_id}"

    request = firestore_v1.types.GetDocumentRequest(
        name=name,
    )

    try:
        response = client.get_document(request=request)
        print(f"Retrieved document: {response.name}")
    except google.api_core.exceptions.GoogleAPICallError as e:
        print(f"Failed to retrieve document: {e}")
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
