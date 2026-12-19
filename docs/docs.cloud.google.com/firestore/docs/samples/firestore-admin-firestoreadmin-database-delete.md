---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-database-delete
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-database-delete
title: Delete database (v1)
description: Delete an existing Firestore database.
data_source: docs.cloud.google.com
---

Delete an existing Firestore database.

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

// deleteDatabase deletes a Firestore database.
func deleteDatabase(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    name := fmt.Sprintf("projects/%s/databases/%s", projectID, databaseID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("firestore.NewFirestoreAdminClient: %w", err)
    }
    defer client.Close()

    req := &adminpb.DeleteDatabaseRequest{
        Name: name,
    }

    _, err = client.DeleteDatabase(ctx, req)
    if err != nil {
        return fmt.Errorf("client.DeleteDatabase: %w", err)
    }

    fmt.Fprintf(w, "Deleted database: %s\n", name)
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
