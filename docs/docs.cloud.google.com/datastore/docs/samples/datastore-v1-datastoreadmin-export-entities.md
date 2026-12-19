---
name: documents/docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastoreadmin-export-entities
uri: https://docs.cloud.google.com/datastore/docs/samples/datastore-v1-datastoreadmin-export-entities
title: Export entities (v1)
description: Export entities from a Datastore project to Cloud Storage.
data_source: docs.cloud.google.com
---

Export entities from a Datastore project to Cloud Storage.

## Code sample

### Go

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Go API reference documentation](https://cloud.google.com/go/docs/reference/cloud.google.com/go/datastore/latest) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```go
import (
    "context"
    "fmt"
    "io"

    admin "cloud.google.com/go/datastore/admin/apiv1"
    "cloud.google.com/go/datastore/admin/apiv1/adminpb"
)

// exportEntities exports entities from a Datastore project to Cloud Storage.
func exportEntities(ctx context.Context, w io.Writer, projectID string, outputURLPrefix string) error {
    client, err := admin.NewDatastoreAdminClient(ctx)
    if err != nil {
        return fmt.Errorf("NewDatastoreAdminClient: %w", err)
    }
    defer client.Close()

    req := &adminpb.ExportEntitiesRequest{
        ProjectId:       projectID,
        OutputUrlPrefix: outputURLPrefix,
    }

    op, err := client.ExportEntities(ctx, req)
    if err != nil {
        return fmt.Errorf("ExportEntities: %w", err)
    }

    resp, err := op.Wait(ctx)
    if err != nil {
        return fmt.Errorf("Wait: %w", err)
    }

    fmt.Fprintf(w, "Export completed successfully: %s\n", resp.GetOutputUrl())
    return nil
}
```

### Java

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Java API reference documentation](https://cloud.google.com/java/docs/reference/google-cloud-datastore/latest/history) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```java
import com.google.cloud.datastore.admin.v1.DatastoreAdminClient;
import com.google.datastore.admin.v1.ExportEntitiesRequest;
import com.google.datastore.admin.v1.ExportEntitiesResponse;
import java.util.concurrent.TimeUnit;

public class ExportEntities {

  public static void main(String[] args) throws Exception {
    String projectId = "example-project-id";
    String outputUrlPrefix = "gs://example-bucket/exports";
    exportEntities(projectId, outputUrlPrefix);
  }

  public static void exportEntities(String projectId, String outputUrlPrefix) throws Exception {
    try (DatastoreAdminClient client = DatastoreAdminClient.create()) {
      ExportEntitiesRequest request =
          ExportEntitiesRequest.newBuilder()
              .setProjectId(projectId)
              .setOutputUrlPrefix(outputUrlPrefix)
              .build();

      // ExportEntities is a long-running operation; block until completion.
      ExportEntitiesResponse response =
          client.exportEntitiesAsync(request).get(60, TimeUnit.MINUTES);
      System.out.println("Entities exported successfully to: " + response.getOutputUrl());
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
 * Use the exportEntities method
 *
 * @param {string} projectId - The Google Cloud project ID (for example, 'example-project-id')
 * @param {string} outputUrlPrefix - The Google Cloud Storage URL prefix to export entities to (for example, 'gs://example-bucket' or 'gs://example-bucket/export-prefix').
 */
async function exportEntities(projectId, outputUrlPrefix) {
  try {
    const request = {
      projectId,
      outputUrlPrefix,
    };

    // ExportEntities initiates a long-running operation.
    const [operation] = await client.exportEntities(request);
    console.log(`Export operation initiated: ${operation.name}`);

    // Wait for the long-running operation to complete.
    const [response] = await operation.promise();
    console.log(`Entities successfully exported to: ${response.outputUrl}`);
  } catch (err) {
    if (err.code === status.INVALID_ARGUMENT) {
      console.error(`Invalid argument provided: ${err.message}`);
    } else if (err.code === status.PERMISSION_DENIED) {
      console.error(`Permission denied: ${err.message}`);
    } else if (err.code === status.FAILED_PRECONDITION) {
      console.error(`Operation failed precondition: ${err.message}`);
    } else {
      console.error(`Export operation encountered an error: ${err.message}`);
    }
  }
}

module.exports = { exportEntities };
```

### Python

To learn how to install and use the client library for Datastore mode, see [Datastore mode client libraries](https://docs.cloud.google.com/datastore/docs/reference/libraries) . For more information, see the [Datastore mode Python API reference documentation](https://cloud.google.com/python/docs/reference/datastore/latest) .

To authenticate to Datastore mode, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import google.api_core.exceptions
from google.cloud import datastore_admin_v1


def export_entities(project_id: str, output_url_prefix: str) -> None:
    """Exports entities from Cloud Datastore to Cloud Storage.

    Args:
        project_id: The Google Cloud project ID (for example,
          'example-project-id').
        output_url_prefix: The Cloud Storage URI prefix to export entities to,
          formatted as 'gs://bucket_name' or 'gs://bucket_name/path'.
    """
    client = datastore_admin_v1.DatastoreAdminClient()

    request = datastore_admin_v1.ExportEntitiesRequest(
        project_id=project_id,
        output_url_prefix=output_url_prefix,
    )

    try:
        # Start the long-running export operation
        operation = client.export_entities(request=request)
        print(f"Waiting for operation {operation.operation.name} to complete...")

        response = operation.result()
        print(f"Export completed successfully. Metadata file: {response.output_url}")
    except google.api_core.exceptions.GoogleAPICallError as error:
        print(f"Export operation failed: {error}")
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=datastore) .
