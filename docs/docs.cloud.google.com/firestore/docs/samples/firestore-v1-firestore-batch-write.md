---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-batch-write
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-batch-write
title: Batch write documents (v1)
description: Apply a batch of write operations to Firestore documents.
data_source: docs.cloud.google.com
---

Apply a batch of write operations to Firestore documents.

## Code sample

### Go

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"

    firestore "cloud.google.com/go/firestore/apiv1"
    firestorepb "cloud.google.com/go/firestore/apiv1/firestorepb"
)

// batchWrite performs atomic batch writes against Firestore documents.
func batchWrite(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    database := fmt.Sprintf("projects/%s/databases/%s", projectID, databaseID)

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("NewClient failed: %w", err)
    }
    defer client.Close()

    docName := fmt.Sprintf("%s/documents/users/example-user", database)

    req := &firestorepb.BatchWriteRequest{
        Database: database,
        Writes: []*firestorepb.Write{
            {
                Operation: &firestorepb.Write_Update{
                    Update: &firestorepb.Document{
                        Name: docName,
                        Fields: map[string]*firestorepb.Value{
                            "first": {
                                ValueType: &firestorepb.Value_StringValue{
                                    StringValue: "Ada",
                                },
                            },
                            "last": {
                                ValueType: &firestorepb.Value_StringValue{
                                    StringValue: "Lovelace",
                                },
                            },
                            "born": {
                                ValueType: &firestorepb.Value_IntegerValue{
                                    IntegerValue: 1815,
                                },
                            },
                        },
                    },
                },
            },
        },
    }

    resp, err := client.BatchWrite(ctx, req)
    if err != nil {
        return fmt.Errorf("BatchWrite: %w", err)
    }

    fmt.Fprintf(w, "Batch write succeeded: %d write result(s) returned.\n", len(resp.GetWriteResults()))
    for i, res := range resp.GetWriteResults() {
        fmt.Fprintf(w, "Result %d update time: %s\n", i, res.GetUpdateTime().AsTime())
    }

    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
