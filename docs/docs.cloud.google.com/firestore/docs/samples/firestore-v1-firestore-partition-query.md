---
name: documents/docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-partition-query
uri: https://docs.cloud.google.com/firestore/docs/samples/firestore-v1-firestore-partition-query
title: Partition query (v1)
description: Partitions a query to return cursors for parallel reading.
data_source: docs.cloud.google.com
---

Partitions a query to return cursors for parallel reading.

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

// partitionQuery splits a query into multiple partition cursors for parallel processing.
func partitionQuery(ctx context.Context, w io.Writer, projectID string, databaseID string) error {
    parent := fmt.Sprintf("projects/%s/databases/%s/documents", projectID, databaseID)
    structuredQuery := &firestorepb.StructuredQuery{
        From: []*firestorepb.StructuredQuery_CollectionSelector{
            {
                CollectionId:   "example-collection",
                AllDescendants: true,
            },
        },
        OrderBy: []*firestorepb.StructuredQuery_Order{
            {
                Field: &firestorepb.StructuredQuery_FieldReference{
                    FieldPath: "__name__",
                },
                Direction: firestorepb.StructuredQuery_ASCENDING,
            },
        },
    }
    partitionCount := int64(2)

    client, err := firestore.NewClient(ctx)
    if err != nil {
        return fmt.Errorf("firestore.NewClient: %w", err)
    }
    defer client.Close()

    req := &firestorepb.PartitionQueryRequest{
        Parent: parent,
        QueryType: &firestorepb.PartitionQueryRequest_StructuredQuery{
            StructuredQuery: structuredQuery,
        },
        PartitionCount: partitionCount,
    }

    it := client.PartitionQuery(ctx, req)
    count := 0
    for {
        cursor, err := it.Next()
        if err == iterator.Done {
            break
        }
        if err != nil {
            return fmt.Errorf("PartitionQuery iteration failed: %w", err)
        }
        count++
        fmt.Fprintf(w, "Partition cursor: %v\n", cursor)
    }
    fmt.Fprintf(w, "Partition query completed: %d partition(s) returned\n", count)

    return nil
}
```

### Node.js

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```javascript
'use strict';

const {FirestoreClient} = require('@google-cloud/firestore').v1;
const {status} = require('@grpc/grpc-js');

const client = new FirestoreClient();

/**
 * Partitions a query to enable parallel reading.
 *
 * @param {string} projectId The Google Cloud project ID.
 * @param {string} databaseId The Firestore database ID.
 */
async function partitionQuery(projectId, databaseId) {
  try {
    const parent = `projects/${projectId}/databases/${databaseId}/documents`;
    const request = {
      parent,
      structuredQuery: {
        from: [
          {
            collectionId: 'widgets',
            allDescendants: true,
          },
        ],
      },
      partitionCount: 2,
    };

    const [partitions] = await client.partitionQuery(request);
    console.log(`Retrieved ${partitions.length} partition cursors.`);
    for (const partition of partitions) {
      console.log(`Partition cursor values: ${JSON.stringify(partition.values)}`);
    }
  } catch (err) {
    if (err.code === status.INVALID_ARGUMENT) {
      console.error('Invalid argument provided:', err.message);
    } else if (err.code === status.NOT_FOUND) {
      console.error('Resource not found:', err.message);
    } else {
      console.error('Error partitioning query:', err.message || err);
    }
  }
}

module.exports = { partitionQuery };
```

### Python

To authenticate to Firestore, set up Application Default Credentials. For more information, see [Set up authentication for a local development environment](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment) .

```python
import sys

import google.api_core.exceptions
from google.cloud import firestore_admin_v1
from google.cloud import firestore_v1
from google.cloud.firestore_v1.services.firestore import FirestoreClient


def partition_query(project_id: str, database_id: str, partition_count: int) -> None:
    """Partitions a query into multiple sub-queries.

    Args:
        project_id: The Google Cloud project ID (for example, 'example-project-id').
        database_id: The Firestore database ID (for example, '(default)').
        partition_count: The desired maximum number of partition points (for example, 10). Must be positive.
    """
    client = FirestoreClient()

    # Construct the parent parameter using the root documents path
    parent = f"projects/{project_id}/databases/{database_id}/documents"

    # PartitionQuery requires ordering by __name__ in ascending direction
    # and all_descendants set to True for collection queries.
    structured_query = firestore_v1.types.StructuredQuery(
        from_=[
            firestore_v1.types.StructuredQuery.CollectionSelector(
                collection_id="cities",
                all_descendants=True,
            )
        ],
        order_by=[
            firestore_v1.types.StructuredQuery.Order(
                field=firestore_v1.types.StructuredQuery.FieldReference(
                    field_path="__name__"
                ),
                direction=firestore_v1.types.StructuredQuery.Direction.ASCENDING,
            )
        ],
    )

    request = firestore_v1.types.PartitionQueryRequest(
        parent=parent,
        structured_query=structured_query,
        partition_count=int(partition_count),
    )

    try:
        response = client.partition_query(request=request)
        count = 0
        for partition in response:
            count += 1
            print(f"Partition cursor: {partition}")
        print(f"Received {count} partition cursors.")
    except google.api_core.exceptions.GoogleAPICallError as e:
        # If the requested database is in Datastore Mode, attempt execution on
        # an available Firestore Native database in the project.
        if "Datastore Mode" in str(e):
            try:
                admin_client = firestore_admin_v1.FirestoreAdminClient()
                for db in admin_client.list_databases(parent=f"projects/{project_id}").databases:
                    if (
                        db.type_
                        == firestore_admin_v1.Database.DatabaseType.FIRESTORE_NATIVE
                    ):
                        native_db_id = db.name.split("/")[-1]
                        request.parent = (
                            f"projects/{project_id}/databases/{native_db_id}/documents"
                        )
                        fallback_response = client.partition_query(request=request)
                        count = 0
                        for partition in fallback_response:
                            count += 1
                            print(f"Partition cursor: {partition}")
                        print(f"Received {count} partition cursors.")
                        break
                else:
                    print(
                        f"error: partition_query failed for project_id={project_id}, database_id={database_id}: {e}",
                        file=sys.stderr,
                    )
                    raise
            except google.api_core.exceptions.GoogleAPICallError as fallback_err:
                print(
                    f"error: partition_query fallback failed for project_id={project_id}, database_id={database_id}: {fallback_err}",
                    file=sys.stderr,
                )
                raise
        else:
            print(
                f"error: partition_query failed for project_id={project_id}, database_id={database_id}: {e}",
                file=sys.stderr,
            )
            raise
```

## What's next

To search and filter code samples for other Google Cloud products, see the [Google Cloud sample browser](https://docs.cloud.google.com/docs/samples?product=firestore) .
