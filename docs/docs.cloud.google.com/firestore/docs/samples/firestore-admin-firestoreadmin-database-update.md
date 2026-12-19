---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-database-update
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-database-update
title: Update database (v1)
description: Update the delete protection setting for an existing Firestore database.
data_source: docs.cloud.google.com
---

Update the delete protection setting for an existing Firestore database.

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
    "google.golang.org/protobuf/types/known/fieldmaskpb"
)

// updateDatabase updates the delete protection setting for a Firestore database.
func updateDatabase(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    database := &adminpb.Database{
        Name:                  fmt.Sprintf("projects/%s/databases/%s", projectID, databaseID),
        DeleteProtectionState: adminpb.Database_DELETE_PROTECTION_ENABLED,
    }
    updateMask := &fieldmaskpb.FieldMask{
        Paths: []string{"delete_protection_state"},
    }

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.UpdateDatabaseRequest{
        Database:   database,
        UpdateMask: updateMask,
    }

    op, err := client.UpdateDatabase(ctx, req)
    if err != nil {
        return fmt.Errorf("UpdateDatabase failed: %w", err)
    }

    resp, err := op.Wait(ctx)
    if err != nil {
        return fmt.Errorf("Wait failed: %w", err)
    }

    fmt.Fprintf(w, "Updated database: %s\n", resp.GetName())
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
