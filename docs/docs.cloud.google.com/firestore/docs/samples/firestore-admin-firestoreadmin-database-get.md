---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-database-get
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-database-get
title: Get database (v1)
description: Retrieve metadata for a Cloud Firestore database.
data_source: docs.cloud.google.com
---

Retrieve metadata for a Cloud Firestore database.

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

// getDatabase retrieves metadata for a Cloud Firestore database.
func getDatabase(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    name := fmt.Sprintf("projects/%s/databases/%s", projectID, databaseID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient: %w", err)
    }
    defer client.Close()

    req := &adminpb.GetDatabaseRequest{
        Name: name,
    }

    db, err := client.GetDatabase(ctx, req)
    if err != nil {
        return fmt.Errorf("GetDatabase: %w", err)
    }

    fmt.Fprintf(w, "Database name: %s\n", db.GetName())
    fmt.Fprintf(w, "Location ID: %s\n", db.GetLocationId())
    fmt.Fprintf(w, "Database type: %s\n", db.GetType())

    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
