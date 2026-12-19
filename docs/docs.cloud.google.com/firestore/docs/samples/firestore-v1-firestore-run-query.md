---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-run-query
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-run-query
title: Run query (v1)
description: Run a structured query to retrieve documents from a Firestore collection.
data_source: docs.cloud.google.com
---

Run a structured query to retrieve documents from a Firestore collection.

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
)

// Use the RunQuery method.
func runQuery(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    parent := fmt.Sprintf("projects/%s/databases/%s/documents", projectID, databaseID)
    structuredQuery := &firestorepb.StructuredQuery{
        From: []*firestorepb.StructuredQuery_CollectionSelector{
            {
                CollectionId: "cities",
            },
        },
    }

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("firestore.NewClient: %w", err)
    }
    defer client.Close()

    req := &firestorepb.RunQueryRequest{
        Parent: parent,
        QueryType: &firestorepb.RunQueryRequest_StructuredQuery{
            StructuredQuery: structuredQuery,
        },
    }

    stream, err := client.RunQuery(ctx, req)
    if err != nil {
        return fmt.Errorf("RunQuery: %w", err)
    }

    for {
        resp, err := stream.Recv()
        if err == io.EOF {
            break
        }
        if err != nil {
            return fmt.Errorf("stream.Recv: %w", err)
        }
        if doc := resp.GetDocument(); doc != nil {
            fmt.Fprintf(w, "Document: %s\n", doc.GetName())
        }
    }

    return nil
}
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
