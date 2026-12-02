---
name: documents/docs.cloud.google.com/firestore/native/docs/enterprise-query-insights
uri: https://docs.cloud.google.com/firestore/native/docs/enterprise-query-insights
title: Analyze query performance statistics
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

# Analyze query performance statistics

This page describes how to use the Query insights dashboard to detect and analyze query performance.

## Query insights overview

Use the Query insights dashboard to monitor metrics-related queries. Based on the metrics, you can identify the most frequently used queries and queries with high latencies that might require optimization. Use the Query insights dashboard to help you with:

- **Query performance optimization** : identify queries with high latencies and that might need optimization.
- **Query cost management** : discover high-cost queries and optimize them to reduce costs.
- **Query stats monitoring** : track query stats over time.

### Query insights data

Query insights includes data from the following API methods:

- [`listDocuments`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents/listDocuments)
- [`listCollectionIds`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents/listCollectionIds)
- [`runQuery`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents/runQuery)
- [`runAggregationQuery`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents/runAggregationQuery)
- [`partitionQuery`](https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases.documents/partitionQuery)
- `executePipeline`

You can view data about the queries that use these methods for a given project, database, and time duration ranging from 1 minute to 30 days. Data for queries with equivalent structures is captured under a single normalized query.

Query insights returns the following information about a query:

|                                          |                                                                                                                 |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Normalized query text                    | The query structure represented in text.                                                                        |
| Execution count                          | Number of executions in the selected time window.                                                               |
| Error count                              | Number of errors in the selected time window.                                                                   |
| Average execution duration(ms)           | The average time in milliseconds it took the database to process the query.                                     |
| Average number of results returned       | The number of results returned by the query. Results include documents, collection IDs, and aggregated buckets. |
| Average number of documents scanned      | The number of documents scanned in a query.                                                                     |
| Average number of index entries scanned  | The number of index entries examined to execute the query.                                                      |
| Average latency                          | Data to help filter for the top queries based on average latency.                                               |
| Load by total (billable) read operations | Data to help filter for the top queries based on total billable read operations.                                |

### Data granularity and retention

Data granularity depends on the duration specified:

- 1 minute granularity for intervals up to 6 hours ago
- 10 minute granularity for intervals up to 4 days ago
- 1 hour granularity for intervals up to 30 days ago

The maximum data retention for query insights is 30 days. 1-minute data is stored for 6 hours, 10-minute data is stored for 4 days, and hourly data is stored for 30 days.

### Limitations

- [Real-time listeners](https://docs.cloud.google.com/firestore/native/docs/query-data/listen) are not included in query insights statistics.
- Query insights data is available within minutes of query execution.

## Pricing

There's no additional cost for query insights.

## Required roles

To get the permission that you need to view the Query insights dashboard, ask your administrator to grant you the [Datastore Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/firestore#datastore.viewer) ( `roles/datastore.viewer` ) IAM role on your project. For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

This predefined role contains the `datastore.insights.get` permission, which is required to view the Query insights dashboard.

You might also be able to get this permission with [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## View query insights

To view query insights for a Firestore database, do the following:

1.  In the Google Cloud console, go to the **Databases** page.

2.  From the list of databases, select a database.

3.  In the navigation menu, click **Query insights** .

The **Query insights** page displays a time-series graph of your top queries alongside a table of normalized query statistics. To analyze query performance:

- Select a time range to view historical trends or near real-time metrics at 1-minute intervals.
- Use the **Load type** list to rank the top queries by either average latency or total read operations.
- Select individual queries in the table to plot and compare their execution counts, latency, documents scanned, index entries scanned, and error counts on the graph.
