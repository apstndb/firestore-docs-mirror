---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-collectionids-list
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-collectionids-list
title: List collection IDs (v1)
description: List the subcollection IDs of a Firestore document.
data_source: docs.cloud.google.com
---

List the subcollection IDs of a Firestore document.

## Code sample

### Go

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"

    firestore "cloud.google.com/go/firestore/apiv1"
    "cloud.google.com/go/firestore/apiv1/firestorepb"
    "google.golang.org/api/iterator"
)

// listCollectionIds lists the subcollection IDs of a Firestore document.
func listCollectionIds(ctx context.Context, w io.Writer, projectID string, databaseID string, documentPathID string) error {
    parent := fmt.Sprintf("projects/%s/databases/%s/documents/%s", projectID, databaseID, documentPathID)

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("NewClient failed: %w", err)
    }
    defer client.Close()

    req := &firestorepb.ListCollectionIdsRequest{
        Parent: parent,
    }

    it := client.ListCollectionIds(ctx, req)
    for {
        collectionID, err := it.Next()
        if err == iterator.Done {
            break
        }
        if err != nil {
            return fmt.Errorf("failed to iterate collection IDs: %w", err)
        }
        fmt.Fprintf(w, "Collection ID: %s\n", collectionID)
    }

    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
