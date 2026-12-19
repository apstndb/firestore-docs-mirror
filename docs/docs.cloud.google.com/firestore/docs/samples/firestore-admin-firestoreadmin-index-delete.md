---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-index-delete
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-index-delete
title: Delete index (v1)
description: Delete an existing Firestore index.
data_source: docs.cloud.google.com
---

Delete an existing Firestore index.

## Code sample

### Go

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"

    firestore "cloud.google.com/go/firestore/apiv1/admin"
    firestorepb "cloud.google.com/go/firestore/apiv1/admin/adminpb"
)

// deleteIndex deletes a Firestore index.
func deleteIndex(ctx context.Context, w io.Writer, projectID string, databaseID string, collectionID string, indexID string) error {
    name := fmt.Sprintf("projects/%s/databases/%s/collectionGroups/%s/indexes/%s", projectID, databaseID, collectionID, indexID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient: %w", err)
    }
    defer client.Close()

    req := &firestorepb.DeleteIndexRequest{
        Name: name,
    }

    if err := client.DeleteIndex(ctx, req); err != nil {
        return fmt.Errorf("DeleteIndex: %w", err)
    }

    fmt.Fprintf(w, "Deleted index: %s\n", name)
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
