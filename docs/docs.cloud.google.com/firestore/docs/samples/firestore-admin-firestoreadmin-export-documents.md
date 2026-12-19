---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-export-documents
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-export-documents
title: Export documents (v1)
description: Export documents from a Firestore database to a Cloud Storage bucket.
data_source: docs.cloud.google.com
---

Export documents from a Firestore database to a Cloud Storage bucket.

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

// exportDocuments exports documents from a Firestore database to a Cloud Storage bucket.
func exportDocuments(ctx context.Context, w io.Writer, projectID string, databaseID string, outputURIPrefix string) error {
    name := fmt.Sprintf("projects/%s/databases/%s", projectID, databaseID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.ExportDocumentsRequest{
        Name:            name,
        OutputUriPrefix: outputURIPrefix,
    }

    op, err := client.ExportDocuments(ctx, req)
    if err != nil {
        return fmt.Errorf("ExportDocuments: %w", err)
    }

    resp, err := op.Wait(ctx)
    if err != nil {
        return fmt.Errorf("Wait: %w", err)
    }

    fmt.Fprintf(w, "Export documents completed successfully: %s\n", resp.GetOutputUriPrefix())
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
