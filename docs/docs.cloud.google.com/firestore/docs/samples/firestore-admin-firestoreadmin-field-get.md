---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-field-get
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-field-get
title: Get field (v1)
description: Retrieve metadata and index configuration for a specified Firestore field.
data_source: docs.cloud.google.com
---

Retrieve metadata and index configuration for a specified Firestore field.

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

// getField retrieves metadata and index configuration for a specified Firestore field.
func getField(ctx context.Context, w io.Writer, projectID string, databaseID string, collectionID string, fieldID string) error {
    name := fmt.Sprintf("projects/%s/databases/%s/collectionGroups/%s/fields/%s", projectID, databaseID, collectionID, fieldID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient: %w", err)
    }
    defer client.Close()

    req := &adminpb.GetFieldRequest{
        Name: name,
    }

    field, err := client.GetField(ctx, req)
    if err != nil {
        return fmt.Errorf("GetField: %w", err)
    }

    fmt.Fprintf(w, "Retrieved field: %s\n", field.GetName())
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
