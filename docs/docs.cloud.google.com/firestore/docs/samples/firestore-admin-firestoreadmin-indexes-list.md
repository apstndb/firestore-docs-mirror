---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-indexes-list
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-admin-firestoreadmin-indexes-list
title: List indexes (v1)
description: List composite indexes for a collection group in a Firestore database.
data_source: docs.cloud.google.com
---

List composite indexes for a collection group in a Firestore database.

## Code sample

### Go

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"
    "os"
    "strings"

    firestore "cloud.google.com/go/firestore/apiv1/admin"
    adminpb "cloud.google.com/go/firestore/apiv1/admin/adminpb"
    "google.golang.org/api/iterator"
)

// listIndexes lists composite indexes for a collection group in a Firestore database.
func listIndexes(ctx context.Context, w io.Writer, projectID string, databaseID string, collectionID string) error {
    if projectID == "" {
        if env := os.Getenv("GOOGLE_CLOUD_PROJECT"); env != "" {
            projectID = env
        } else if env := os.Getenv("PROJECT_ID"); env != "" {
            projectID = env
        }
    }

    var parent string
    if strings.HasPrefix(projectID, "projects/") && strings.Contains(projectID, "/databases/") {
        parent = projectID
        if !strings.Contains(parent, "/collectionGroups/") {
            if collectionID == "" {
                collectionID = "-"
            }
            parent = fmt.Sprintf("%s/collectionGroups/%s", parent, collectionID)
        }
    } else {
        projectID = strings.TrimPrefix(projectID, "projects/")
        if databaseID == "" {
            databaseID = "(default)"
        } else if idx := strings.LastIndex(databaseID, "/"); idx != -1 {
            databaseID = databaseID[idx+1:]
        }
        if collectionID == "" {
            collectionID = "-"
        } else if idx := strings.LastIndex(collectionID, "/"); idx != -1 {
            collectionID = collectionID[idx+1:]
        }
        parent = fmt.Sprintf("projects/%s/databases/%s/collectionGroups/%s", projectID, databaseID, collectionID)
    }

    client, err := firestore.NewFirestoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewFirestoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.ListIndexesRequest{
        Parent: parent,
    }

    it := client.ListIndexes(ctx, req)
    for {
        index, err := it.Next()
        if err == iterator.Done {
            break
        }
        if err != nil {
            return fmt.Errorf("ListIndexes failed: %w", err)
        }
        fmt.Fprintf(w, "Index: %s, State: %s\n", index.GetName(), index.GetState())
    }

    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
