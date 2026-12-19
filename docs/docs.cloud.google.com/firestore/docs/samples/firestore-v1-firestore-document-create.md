---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-document-create
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-document-create
title: Create document (v1)
description: Create a new document in a collection.
data_source: docs.cloud.google.com
---

Create a new document in a collection.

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

// createDocument creates a new document in a specified collection using the CreateDocument RPC method.
func createDocument(ctx context.Context, w io.Writer, collectionID string, projectID string, databaseID string) error {
    parent := fmt.Sprintf("projects/%s/databases/%s/documents", projectID, databaseID)
    document := &firestorepb.Document{
        Fields: map[string]*firestorepb.Value{
            "title": {
                ValueType: &firestorepb.Value_StringValue{
                    StringValue: "Example title",
                },
            },
            "status": {
                ValueType: &firestorepb.Value_StringValue{
                    StringValue: "active",
                },
            },
        },
    }

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("NewClient failed: %w", err)
    }
    defer client.Close()

    req := &firestorepb.CreateDocumentRequest{
        Parent:       parent,
        CollectionId: collectionID,
        Document:     document,
    }

    response, err := client.CreateDocument(ctx, req)
    if err != nil {
        return fmt.Errorf("CreateDocument failed: %w", err)
    }

    fmt.Fprintf(w, "Created document: %s\n", response.GetName())
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
