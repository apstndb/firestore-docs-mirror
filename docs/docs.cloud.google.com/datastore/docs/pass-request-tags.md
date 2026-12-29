---
name: documents/docs.cloud.google.com/datastore/docs/pass-request-tags
uri: https://docs.cloud.google.com/datastore/docs/pass-request-tags
title: Pass request tags
description: A highly-scalable NoSQL database for your web and mobile applications that automatically handles sharding and replication.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

This page describes how to pass request tags to your database to enable granular usage tracking in usage insights.

## Request tag processing and limits

When you pass request tags, the backend applies the following processing rules and limits:

- **Truncation:** Each tag is truncated to a maximum of 510 characters.
- **Trimming:** Leading and trailing whitespaces are automatically removed.
- **Deduplication:** Duplicate tags within the same request are automatically removed.
- **Limits:** A maximum of 50 tags can be associated with a single request. If you provide more than 50 tags, only the first 50 valid tags are kept.
- **Fail-safe:** If the formatting is invalid or doesn't match the expected schema, the request tags are silently ignored, and no tags are recorded for that request.

## Pass request tags

In Firestore in Datastore mode, you can pass request tags using the Datastore mode client library.

The client library supports configuring tags at both the client instance level (applying to all requests) and the individual request level.

### Client-level tags

You can configure default request tags during client initialization. These tags are automatically attached to every request sent by this client instance.

**Java client library example:**

```java
Datastore datastore = DatastoreOptions.newBuilder()
    .setProjectId("my-project")
    .setDatabaseId("my-database")
    .setRequestTags(ImmutableList.of("app=my-app", "env=prod")) // Client-level tags
    .build()
    .getService();
```

### Request-level tags

You can specify request tags for individual operations to supplement client-level tags. Request-level tags merge with client-level tags configured with `DatastoreOptions.Builder.setRequestTags` and don't override them.

To pass request-level tags, build a `com.google.cloud.datastore.models.RequestOptions` instance with `setRequestTags(List<String>)` , pass it to `DatastoreExecutionOptions.newBuilder().setRequestOptions(...).build()` , and pass the resulting `DatastoreExecutionOptions` instance to the operation.

**Key-based, write, and transaction operations:**

Pass `DatastoreExecutionOptions` to `datastore.get` , `datastore.put` , `datastore.delete` , or `datastore.newTransaction` .

```java
import com.google.cloud.datastore.DatastoreExecutionOptions;
import com.google.cloud.datastore.models.RequestOptions;
import com.google.datastore.v1.TransactionOptions;

ImmutableList<String> tags =
    ImmutableList.of("action=lookup", "user-type=premium");

RequestOptions requestOptions = RequestOptions.newBuilder()
    .setRequestTags(tags)
    .build();
DatastoreExecutionOptions executionOptions =
    DatastoreExecutionOptions.newBuilder()
        .setRequestOptions(requestOptions)
        .build();

// Lookup (Get)
Entity entity = datastore.get(key, executionOptions);

// Write (Put)
datastore.put(ImmutableList.of(entity), executionOptions);

// Delete
datastore.delete(ImmutableList.of(key), executionOptions);

// Transaction
TransactionOptions options = TransactionOptions.getDefaultInstance();
Transaction transaction = datastore.newTransaction(options, executionOptions);
```

**Query and aggregation query operations:**

Pass `DatastoreExecutionOptions` to `datastore.run` or `datastore.runAggregation` .

```java
import com.google.cloud.datastore.aggregation.Aggregation;

RequestOptions queryRequestOptions = RequestOptions.newBuilder()
    .setRequestTags(
        ImmutableList.of("action=runQuery", "query-type=filter"))
    .build();
DatastoreExecutionOptions queryExecutionOptions =
    DatastoreExecutionOptions.newBuilder()
        .setRequestOptions(queryRequestOptions)
        .build();

// Standard query
EntityQuery query = Query.newEntityQueryBuilder()
    .setKind("users")
    .setFilter(PropertyFilter.eq("name", "rahul"))
    .build();
QueryResults<Entity> results = datastore.run(query, queryExecutionOptions);

// Aggregation query
AggregationQuery aggregationQuery = Query.newAggregationQueryBuilder()
    .addAggregation(Aggregation.count().as("total_users"))
    .over(query)
    .build();
AggregationResults aggregationResults =
    datastore.runAggregation(aggregationQuery, queryExecutionOptions);
```
