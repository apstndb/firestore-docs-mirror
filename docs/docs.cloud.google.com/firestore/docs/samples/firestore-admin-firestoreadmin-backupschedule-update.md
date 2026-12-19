---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backupschedule-update
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backupschedule-update
title: Update backup schedule (v1)
description: Update the retention period of an existing Firestore backup schedule.
data_source: docs.cloud.google.com
---

Update the retention period of an existing Firestore backup schedule.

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
    "google.golang.org/protobuf/types/known/durationpb"
    "google.golang.org/protobuf/types/known/fieldmaskpb"
)

// updateBackupSchedule updates the retention period of an existing Firestore backup schedule.
func updateBackupSchedule(ctx context.Context, w io.Writer, projectID string, databaseID string, backupScheduleID string) error {
    scheduleName := fmt.Sprintf("projects/%s/databases/%s/backupSchedules/%s", projectID, databaseID, backupScheduleID)

    backupSchedule := &adminpb.BackupSchedule{
        Name: scheduleName,
        Retention: &durationpb.Duration{
            Seconds: 604800, // 7 days
        },
    }
    updateMask := &fieldmaskpb.FieldMask{
        Paths: []string{"retention"},
    }

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.UpdateBackupScheduleRequest{
        BackupSchedule: backupSchedule,
        UpdateMask:     updateMask,
    }

    updatedSchedule, err := client.UpdateBackupSchedule(ctx, req)
    if err != nil {
        return fmt.Errorf("UpdateBackupSchedule failed: %w", err)
    }

    fmt.Fprintf(w, "Updated backup schedule: %s\n", updatedSchedule.GetName())
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
