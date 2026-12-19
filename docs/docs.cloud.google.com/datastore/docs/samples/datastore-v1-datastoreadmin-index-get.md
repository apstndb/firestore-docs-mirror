---
name: documents/docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastoreadmin-index-get
uri: https://docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastoreadmin-index-get
title: Get index (v1)
description: Get an existing Datastore composite index by ID.
data_source: docs.cloud.google.com
---

Get an existing Datastore composite index by ID.

## Code sample

### Go

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Go API reference documentation](https://cloud.google.com/go/docs/reference/cloud.google.com/go/datastore/latest) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"

    datastore "cloud.google.com/go/datastore/admin/apiv1"
    adminpb "cloud.google.com/go/datastore/admin/apiv1/adminpb"
)

// getIndex retrieves an existing Datastore composite index by ID.
func getIndex(ctx context.Context, w io.Writer, projectID string, indexID string) error {
    client, err := datastore.NewDatastoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewDatastoreAdminClient failed: %w", err)
    }
    defer client.Close()

    req := &adminpb.GetIndexRequest{
        ProjectId: projectID,
        IndexId:   indexID,
    }

    index, err := client.GetIndex(ctx, req)
    if err != nil {
        return fmt.Errorf("GetIndex: %w", err)
    }

    fmt.Fprintf(w, "Retrieved index: %s (kind: %s, state: %s)\n", index.GetIndexId(), index.GetKind(), index.GetState())
    return nil
}
```

### Java

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Java API reference documentation](https://cloud.google.com/java/docs/reference/google-cloud-datastore/latest/history) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```java
import com.google.cloud.datastore.admin.v1.DatastoreAdminClient;
import com.google.datastore.admin.v1.GetIndexRequest;
import com.google.datastore.admin.v1.Index;
import java.io.IOException;

public class GetIndex {

  public static void main(String[] args) throws IOException {
    String projectId = "example-project-id";
    String indexId = "example-index-id";
    getIndex(projectId, indexId);
  }

  public static void getIndex(String projectId, String indexId) throws IOException {
    // Initializes client that manages composite indexes using Application Default Credentials
    try (DatastoreAdminClient client = DatastoreAdminClient.create()) {
      GetIndexRequest request =
          GetIndexRequest.newBuilder()
              .setProjectId(projectId)
              .setIndexId(indexId)
              .build();

      Index index = client.getIndex(request);

      System.out.println("Index ID: " + index.getIndexId());
      System.out.println("Kind: " + index.getKind());
      System.out.println("State: " + index.getState());
    }
  }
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
 * Gets the specified composite index from Cloud Datastore.
 */
async function getIndex() {
  try {
    const projectId = await client.getProjectId();

    // Acquire the target index identifier from the environment or list existing indexes.
    let indexId = process.env.INDEX_ID;
    if (!indexId) {
      const [indexes] = await client.listIndexes({projectId});
      if (indexes && indexes.length > 0) {
        indexId = indexes[0].indexId;
      }
    }

    if (!indexId) {
      console.log('No indexes found to retrieve.');
      return;
    }

    const request = {
      projectId,
      indexId,
    };

    const [index] = await client.getIndex(request);

    console.log(`Index ID: ${index.indexId}`);
    console.log(`Kind: ${index.kind}`);
    console.log(`State: ${index.state}`);
  } catch (err) {
    if (err.code === status.NOT_FOUND) {
      console.error(`Index not found: ${err.message}`);
    } else if (err.code === status.PERMISSION_DENIED) {
      console.error(`Permission denied: ${err.message}`);
    } else {
      console.error(`API error retrieving index: ${err.message}`);
    }
  }
}

module.exports = { getIndex };
```

### Python

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Python API reference documentation](https://cloud.google.com/python/docs/reference/datastore/latest) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
from google.api_core import exceptions
from google.cloud import datastore_admin_v1


def get_index(project_id: str, index_id: str) -> None:
    """Retrieves information about a Cloud Datastore composite index.

    Args:
        project_id: The ID of the Google Cloud project containing the composite index.
        index_id: The server-generated resource ID of the Datastore composite index to retrieve.
    """
    client = datastore_admin_v1.DatastoreAdminClient()

    request = datastore_admin_v1.GetIndexRequest(
        project_id=project_id,
        index_id=index_id,
    )

    try:
        response = client.get_index(request=request)
        print(f"Index ID: {response.index_id}")
        print(f"Kind: {response.kind}")
        print(f"State: {response.state.name}")
    except exceptions.GoogleAPICallError as e:
        print(f"Failed to retrieve index: {e.message}")
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=datastore) .
