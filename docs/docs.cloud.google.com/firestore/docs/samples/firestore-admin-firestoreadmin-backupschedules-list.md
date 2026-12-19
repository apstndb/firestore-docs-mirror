---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backupschedules-list
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backupschedules-list
title: List backup schedules (v1)
description: List all backup schedules for a Firestore database.
data_source: docs.cloud.google.com
---

List all backup schedules for a Firestore database.

## Code sample

### Go

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"

    firestore "cloud.google.com/go/firestore/apiv1/admin"
    "cloud.google.com/go/firestore/apiv1/admin/adminpb"
)

// listBackupSchedules retrieves all backup schedules for a given Firestore database.
func listBackupSchedules(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    parent := fmt.Sprintf("projects/%s/databases/%s", projectID, databaseID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.ListBackupSchedulesRequest{
        Parent: parent,
    }

    resp, err := client.ListBackupSchedules(ctx, req)
    if err != nil {
        return fmt.Errorf("ListBackupSchedules failed: %w", err)
    }

    for _, schedule := range resp.GetBackupSchedules() {
        fmt.Fprintf(w, "Backup schedule: %s\n", schedule.GetName())
    }

    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
