---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backupschedule-get
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backupschedule-get
title: Get backup schedule (v1)
description: Get an existing Firestore backup schedule.
data_source: docs.cloud.google.com
---

Get an existing Firestore backup schedule.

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

// getBackupSchedule gets an existing Firestore backup schedule.
func getBackupSchedule(ctx context.Context, w io.Writer, projectID string, databaseID string, backupScheduleID string) error {
    name := fmt.Sprintf("projects/%s/databases/%s/backupSchedules/%s", projectID, databaseID, backupScheduleID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.GetBackupScheduleRequest{
        Name: name,
    }

    schedule, err := client.GetBackupSchedule(ctx, req)
    if err != nil {
        return fmt.Errorf("GetBackupSchedule: %w", err)
    }

    fmt.Fprintf(w, "Retrieved backup schedule: %s\n", schedule.GetName())
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
