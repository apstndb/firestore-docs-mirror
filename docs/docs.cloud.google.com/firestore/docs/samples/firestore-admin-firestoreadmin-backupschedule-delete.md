---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backupschedule-delete
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backupschedule-delete
title: Delete backup schedule (v1)
description: Delete a Firestore backup schedule.
data_source: docs.cloud.google.com
---

Delete a Firestore backup schedule.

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

// deleteBackupSchedule deletes a Firestore backup schedule.
func deleteBackupSchedule(ctx context.Context, w io.Writer, projectID string, databaseID string, backupScheduleID string) error {
    name := fmt.Sprintf("projects/%s/databases/%s/backupSchedules/%s", projectID, databaseID, backupScheduleID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.DeleteBackupScheduleRequest{
        Name: name,
    }

    if err := client.DeleteBackupSchedule(ctx, req); err != nil {
        return fmt.Errorf("DeleteBackupSchedule failed: %w", err)
    }

    fmt.Fprintf(w, "Deleted backup schedule: %s\n", name)
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
