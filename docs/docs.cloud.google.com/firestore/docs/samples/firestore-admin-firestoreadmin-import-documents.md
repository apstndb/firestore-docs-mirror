---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-import-documents
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-import-documents
title: Import documents (v1)
description: Import documents into a Firestore database from a specified input URI prefix.
data_source: docs.cloud.google.com
---

Import documents into a Firestore database from a specified input URI prefix.

## Code sample

### Go

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"

    firestore "cloud.google.com/go/firestore/apiv1/admin"
    adminpb "cloud.google.com/go/firestore/apiv1/admin/adminpb"
)

// importDocuments imports documents into the specified Firestore database.
func importDocuments(ctx context.Context, w io.Writer, projectID string, databaseID string, inputURIPrefix string) error {
    name := fmt.Sprintf("projects/%s/databases/%s", projectID, databaseID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.ImportDocumentsRequest{
        Name:           name,
        InputUriPrefix: inputURIPrefix,
    }

    op, err := client.ImportDocuments(ctx, req)
    if err != nil {
        return fmt.Errorf("ImportDocuments: %w", err)
    }

    // Wait for the long-running operation to complete.
    if err := op.Wait(ctx); err != nil {
        return fmt.Errorf("Wait: %w", err)
    }

    fmt.Fprintf(w, "Imported documents from %s to %s\n", inputURIPrefix, name)
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
