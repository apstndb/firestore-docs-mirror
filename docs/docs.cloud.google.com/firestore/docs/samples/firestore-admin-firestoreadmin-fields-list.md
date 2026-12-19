---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-fields-list
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-fields-list
title: List field configurations (v1)
description: List the field configurations for a collection group.
data_source: docs.cloud.google.com
---

List the field configurations for a collection group.

## Code sample

### Go

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "errors"
    "fmt"
    "io"

    firestore "cloud.google.com/go/firestore/apiv1/admin"
    adminpb "cloud.google.com/go/firestore/apiv1/admin/adminpb"
    "google.golang.org/api/iterator"
)

// listFields lists the field configurations for a collection group.
func listFields(ctx context.Context, w io.Writer, projectID string, databaseID string, collectionID string) error {
    parent := fmt.Sprintf("projects/%s/databases/%s/collectionGroups/%s", projectID, databaseID, collectionID)

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    // Firestore Admin ListFields requires filtering for explicitly overridden fields or TTL configurations.
    req := &adminpb.ListFieldsRequest{
        Parent: parent,
        Filter: "indexConfig.usesAncestorConfig:false",
    }

    it := client.ListFields(ctx, req)
    var count int
    for {
        field, err := it.Next()
        if errors.Is(err, iterator.Done) {
            break
        }
        if err != nil {
            return fmt.Errorf("ListFields: %w", err)
        }
        fmt.Fprintf(w, "Field: %s\n", field.GetName())
        count++
    }

    if count == 0 {
        fmt.Fprintln(w, "No fields found.")
    }

    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
