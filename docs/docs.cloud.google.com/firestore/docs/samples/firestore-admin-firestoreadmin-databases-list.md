---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-databases-list
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-databases-list
title: List databases (v1)
description: List all Firestore databases for a project.
data_source: docs.cloud.google.com
---

List all Firestore databases for a project.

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

// listDatabases lists all Firestore databases for a given project.
func listDatabases(ctx context.Context, w io.Writer, projectID string) error {
    parent := fmt.Sprintf("projects/%s", projectID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.ListDatabasesRequest{
        Parent: parent,
    }

    resp, err := client.ListDatabases(ctx, req)
    if err != nil {
        return fmt.Errorf("ListDatabases: %w", err)
    }

    for _, db := range resp.GetDatabases() {
        fmt.Fprintf(w, "Database: %s\n", db.GetName())
    }

    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
