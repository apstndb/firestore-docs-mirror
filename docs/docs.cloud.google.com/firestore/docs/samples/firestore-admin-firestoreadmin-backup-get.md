---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backup-get
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backup-get
title: Get backup (v1)
description: Retrieve information about a specific Firestore backup.
data_source: docs.cloud.google.com
---

Retrieve information about a specific Firestore backup.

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

// getBackup retrieves a Firestore backup.
func getBackup(ctx context.Context, w io.Writer, projectID string, locationID string, backupID string) error {
    name := fmt.Sprintf("projects/%s/locations/%s/backups/%s", projectID, locationID, backupID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.GetBackupRequest{
        Name: name,
    }

    backup, err := client.GetBackup(ctx, req)
    if err != nil {
        return fmt.Errorf("GetBackup: %w", err)
    }

    fmt.Fprintf(w, "Retrieved backup: %s\n", backup.GetName())
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
