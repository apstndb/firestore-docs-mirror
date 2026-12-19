---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-begin-transaction
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-begin-transaction
title: Begin transaction (v1)
description: Start a new transaction on a Firestore database.
data_source: docs.cloud.google.com
---

Start a new transaction on a Firestore database.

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

// beginTransaction starts a new transaction on the specified Firestore database.
func beginTransaction(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    database := fmt.Sprintf("projects/%s/databases/%s", projectID, databaseID)

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("firestore.NewClient: %w", err)
    }
    defer client.Close()

    req := &firestorepb.BeginTransactionRequest{
        Database: database,
    }

    resp, err := client.BeginTransaction(ctx, req)
    if err != nil {
        return fmt.Errorf("BeginTransaction: %w", err)
    }

    fmt.Fprintf(w, "Started transaction: %x\n", resp.GetTransaction())
    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
