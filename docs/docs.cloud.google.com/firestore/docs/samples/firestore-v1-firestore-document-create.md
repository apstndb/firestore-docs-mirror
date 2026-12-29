---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-document-create
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-document-create
title: Create document (v1)
description: Create a new document in a collection.
data_source: docs.cloud.google.com
---

Create a new document in a collection.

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

// createDocument creates a new document in a specified collection using the CreateDocument RPC method.
func createDocument(ctx context.Context, w io.Writer, collectionID string, projectID string, databaseID string) error {
    parent := fmt.Sprintf("projects/%s/databases/%s/documents", projectID, databaseID)
    document := &firestorepb.Document{
        Fields: map[string]*firestorepb.Value{
            "title": {
                ValueType: &firestorepb.Value_StringValue{
                    StringValue: "Example title",
                },
            },
            "status": {
                ValueType: &firestorepb.Value_StringValue{
                    StringValue: "active",
                },
            },
        },
    }

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("NewClient failed: %w", err)
    }
    defer client.Close()

    req := &firestorepb.CreateDocumentRequest{
        Parent:       parent,
        CollectionId: collectionID,
        Document:     document,
    }

    response, err := client.CreateDocument(ctx, req)
    if err != nil {
        return fmt.Errorf("CreateDocument failed: %w", err)
    }

    fmt.Fprintf(w, "Created document: %s\n", response.GetName())
    return nil
}
```

### Node.js

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```javascript
'use strict';

const {FirestoreClient} = require('@google-cloud/firestore/build/src/v1');

const client = new FirestoreClient();

/**
 * Creates a document in a Firestore collection.
 *
 * @param {string} collectionId - The collection ID relative to parent under which the document is created (for example, 'chatrooms'). Caller-chosen identifier.
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id'). Caller-chosen identifier.
 * @param {string} databaseId - The Firestore database ID (for example, '(default)'). Caller-chosen or default database identifier.
 * @param {string} documentId - The client-assigned document ID to use for this document. Caller-chosen identifier. Optional; if not specified, Firestore generates an ID automatically.
 */
async function createDocument(collectionId, projectId, databaseId, documentId) {
  const parent = `projects/${projectId}/databases/${databaseId}/documents`;
  const document = {
    fields: {
      title: {
        stringValue: 'Sample Title',
      },
    },
  };

  const request = {
    parent,
    collectionId,
    document,
  };

  if (documentId) {
    request.documentId = documentId;
  }

  try {
    const [response] = await client.createDocument(request);
    console.log(`Resource ID: ${response.name}`);
    if (response.createTime && response.createTime.seconds !== undefined) {
      const createDate = new Date(Number(response.createTime.seconds) * 1000).toISOString();
      console.log(`Creation Date: ${createDate}`);
    }
  } catch (err) {
    console.error(
      `error: createDocument failed for project_id=${projectId} database_id=${databaseId} collection_id=${collectionId} document_id=${documentId || 'auto'}: ${err.message}`
    );
    throw err;
  }
}

module.exports = {createDocument};
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
