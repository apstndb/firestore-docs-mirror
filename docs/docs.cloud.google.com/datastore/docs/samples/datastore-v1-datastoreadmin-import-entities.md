---
name: documents/docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastoreadmin-import-entities
uri: https://docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastoreadmin-import-entities
title: Import entities (v1)
description: Import entities into Datastore from Cloud Storage.
data_source: docs.cloud.google.com
---

Import entities into Datastore from Cloud Storage.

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

// importEntities imports entities into Datastore from Cloud Storage.
func importEntities(ctx context.Context, w io.Writer, projectID string, inputURL string) error {
    client, err := datastore.NewDatastoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewDatastoreAdminClient: %w", err)
    }
    defer client.Close()

    req := &adminpb.ImportEntitiesRequest{
        ProjectId: projectID,
        InputUrl:  inputURL,
    }

    op, err := client.ImportEntities(ctx, req)
    if err != nil {
        return fmt.Errorf("ImportEntities: %w", err)
    }

    // Long-running operations require waiting until completion.
    if err := op.Wait(ctx); err != nil {
        return fmt.Errorf("Wait: %w", err)
    }

    fmt.Fprintf(w, "Entities imported successfully from %s\n", inputURL)
    return nil
}
```

### Java

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Java API reference documentation](https://cloud.google.com/java/docs/reference/google-cloud-datastore/latest/history) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```java
import com.google.api.gax.longrunning.OperationFuture;
import com.google.cloud.datastore.admin.v1.DatastoreAdminClient;
import com.google.datastore.admin.v1.ImportEntitiesMetadata;
import com.google.datastore.admin.v1.ImportEntitiesRequest;
import com.google.protobuf.Empty;
import java.util.concurrent.TimeUnit;

public class ImportEntities {

  public static void main(String[] args) throws Exception {
    String projectId = "example-project_id";
    String inputUrl = "example-input_url";
    importEntities(projectId, inputUrl);
  }

  public static void importEntities(String projectId, String inputUrl) throws Exception {
    try (DatastoreAdminClient client = DatastoreAdminClient.create()) {
      ImportEntitiesRequest request =
          ImportEntitiesRequest.newBuilder()
              .setProjectId(projectId)
              .setInputUrl(inputUrl)
              .build();

      OperationFuture<Empty, ImportEntitiesMetadata> operationFuture =
          client.importEntitiesAsync(request);

      System.out.println("Waiting for operation to complete: " + operationFuture.getName());
      operationFuture.get(10, TimeUnit.MINUTES);
      System.out.println("Entities imported successfully from: " + inputUrl);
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
 * Use the importEntities method
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id')
 * @param {string} inputUrl - The full Cloud Storage resource URL of the export metadata file (for example, 'gs://my-bucket/export-dir/export.overall_export_metadata').
 */
async function importEntities(projectId, inputUrl) {
  try {
    const request = {
      projectId,
      inputUrl,
    };

    // Start the import operation
    const [operation] = await client.importEntities(request);
    console.log(`Import operation started: ${operation.name}`);

    // Wait for the long-running operation to complete
    const [response] = await operation.promise();
    console.log(`Entities imported successfully from ${inputUrl}`);
  } catch (err) {
    if (err.code === status.INVALID_ARGUMENT) {
      console.error(`Invalid argument provided: ${err.message}`);
    } else if (err.code === status.PERMISSION_DENIED) {
      console.error(`Permission denied: ${err.message}`);
    } else if (err.code === status.NOT_FOUND) {
      console.error(`Resource not found: ${err.message}`);
    } else if (err.code !== undefined) {
      console.error(`API operation failed with code ${err.code}: ${err.message}`);
    } else {
      throw err;
    }
  }
}

module.exports = { importEntities };
```

### Python

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Python API reference documentation](https://cloud.google.com/python/docs/reference/datastore/latest) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import google.api_core.exceptions
from google.cloud import datastore_admin_v1


def import_entities(project_id: str, input_url: str) -> None:
    """Imports entities into Google Cloud Datastore from Cloud Storage.

    Args:
        project_id: The Google Cloud project ID (for example,
          'example-project-id').
        input_url: The full Google Cloud Storage URL of the export metadata
          file (for example,
          'gs://example-bucket/2023-01-01T00:00:00_12345/2023-01-01T00:00:00_12345.overall_export_metadata').
    """
    client = datastore_admin_v1.DatastoreAdminClient()

    request = datastore_admin_v1.ImportEntitiesRequest(
        project_id=project_id,
        input_url=input_url,
    )

    try:
        operation = client.import_entities(request=request)
        operation.result()
        print(f"Successfully imported entities from {input_url}.")
    except google.api_core.exceptions.GoogleAPICallError as exc:
        print(f"Failed to import entities: {exc}")
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=datastore) .
