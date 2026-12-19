---
name: documents/docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastoreadmin-indexes-list
uri: https://docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastoreadmin-indexes-list
title: List indexes (v1)
description: List the composite indexes in a Datastore project.
data_source: docs.cloud.google.com
---

List the composite indexes in a Datastore project.

## Code sample

### Go

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Go API reference documentation](https://cloud.google.com/go/docs/reference/cloud.google.com/go/datastore/latest) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"
    "os"

    datastore "cloud.google.com/go/datastore/admin/apiv1"
    "google.golang.org/api/iterator"
    datastoreadminpb "google.golang.org/genproto/googleapis/datastore/admin/v1"
)

// listIndexes lists Datastore composite indexes in a project.
func listIndexes(ctx context.Context, w io.Writer) error {
    client, err := datastore.NewDatastoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewDatastoreAdminClient: %w", err)
    }
    defer client.Close()

    projectID := os.Getenv("GOOGLE_CLOUD_PROJECT")
    if projectID == "" {
        return fmt.Errorf("GOOGLE_CLOUD_PROJECT environment variable is required")
    }

    req := &datastoreadminpb.ListIndexesRequest{
        ProjectId: projectID,
    }

    it := client.ListIndexes(ctx, req)
    for {
        index, err := it.Next()
        if err == iterator.Done {
            break
        }
        if err != nil {
            return fmt.Errorf("ListIndexes iteration failed: %w", err)
        }
        fmt.Fprintf(w, "Index ID: %s, Kind: %s, State: %s\n", index.GetIndexId(), index.GetKind(), index.GetState())
    }

    return nil
}
```

### Node.js

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Node.js API reference documentation](https://cloud.google.com/nodejs/docs/reference/datastore/latest) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```javascript
'use strict';

const {DatastoreAdminClient} = require('@google-cloud/datastore');
const {status} = require('@grpc/grpc-js');

const client = new DatastoreAdminClient();

/**
 * Lists composite indexes in Google Cloud Datastore.
 */
async function listIndexes() {
  const projectId = await client.getProjectId();

  const request = {
    projectId,
  };

  try {
    const [indexes] = await client.listIndexes(request);
    console.log('Indexes:');
    for (const index of indexes) {
      console.log(`Index ID: ${index.indexId}`);
      console.log(`Kind: ${index.kind}`);
      console.log(`State: ${index.state}`);
      console.log(`Ancestor: ${index.ancestor}`);
    }
  } catch (err) {
    if (err.code === status.PERMISSION_DENIED) {
      console.error('Permission denied:', err.message);
    } else if (err.code === status.INVALID_ARGUMENT) {
      console.error('Invalid argument provided:', err.message);
    } else if (err.code === status.NOT_FOUND) {
      console.error('Resource not found:', err.message);
    } else {
      console.error('Failed to list indexes:', err.message);
    }
  }
}

module.exports = {listIndexes};
```

### Python

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Python API reference documentation](https://cloud.google.com/python/docs/reference/datastore/latest) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import google.api_core.exceptions
from google.cloud import datastore_admin_v1


def list_indexes(project_id: str) -> None:
    """Lists composite indexes in Google Cloud Datastore.

    Args:
        project_id: The ID of the Google Cloud project to list composite indexes for.
    """
    client = datastore_admin_v1.DatastoreAdminClient()

    request = datastore_admin_v1.ListIndexesRequest(
        project_id=project_id,
    )

    try:
        indexes = client.list_indexes(request=request)
        for index in indexes:
            print(f"Index ID: {index.index_id}")
            print(f"Kind: {index.kind}")
            print(f"State: {index.state.name}")
    except google.api_core.exceptions.GoogleAPICallError as error:
        print(f"API request failed: {error.message}")
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=datastore) .
