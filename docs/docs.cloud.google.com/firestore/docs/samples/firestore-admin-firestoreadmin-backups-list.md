---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backups-list
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-backups-list
title: List backups (v1)
description: List all Firestore backups in a given project and location.
data_source: docs.cloud.google.com
---

List all Firestore backups in a given project and location.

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

// listBackups lists Firestore backups in a given project and location.
func listBackups(ctx context.Context, w io.Writer, projectID string, locationID string) error {
    parent := fmt.Sprintf("projects/%s/locations/%s", projectID, locationID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient: %w", err)
    }
    defer client.Close()

    req := &adminpb.ListBackupsRequest{
        Parent: parent,
    }

    resp, err := client.ListBackups(ctx, req)
    if err != nil {
        return fmt.Errorf("ListBackups: %w", err)
    }

    for _, backup := range resp.GetBackups() {
        fmt.Fprintf(w, "Backup: %s\n", backup.GetName())
    }

    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
