---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backup-delete
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backup-delete
title: Delete backup (v1)
description: Delete an existing Firestore backup.
data_source: docs.cloud.google.com
---

Delete an existing Firestore backup.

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

// deleteBackup deletes an existing Firestore backup.
func deleteBackup(ctx context.Context, w io.Writer, projectID string, locationID string, backupID string) error {
    name := fmt.Sprintf("projects/%s/locations/%s/backups/%s", projectID, locationID, backupID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.DeleteBackupRequest{
        Name: name,
    }

    if err := client.DeleteBackup(ctx, req); err != nil {
        return fmt.Errorf("DeleteBackup failed: %w", err)
    }

    fmt.Fprintf(w, "Deleted backup: %s\n", name)
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
