---
name: documents/docs.cloud.google.com/firestore/mongodb-compatibility/docs/pass-request-tags
uri: https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/pass-request-tags
title: Pass request tags
description: A cloud-hosted NoSQL database that's simple enough for rapid prototyping yet scalable and flexible enough to grow to any size.
data_source: docs.cloud.google.com
---

# Pass request tags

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

In Firestore with MongoDB compatibility, you pass request tags using the standard MongoDB `comment` field. You can pass tags as a string or as a structured BSON document.

### Comment as a plain string

If you pass a string as the comment, it is treated as a single request tag.

**Java driver example:**

```java
// Using options (e.g., InsertOneOptions)
collection.insertOne(doc, new InsertOneOptions().comment("my-single-tag"));
```

### Multiple tags (structured BSON document)

To pass multiple request tags in a single operation, use a structured BSON document under the `firestoreOptions` key.

**Format:**

```json
comment: {
     firestoreOptions: {
       requestTags: [
         "app=my-app",
         "action=find"
       ]
     }
   }
```

**Java driver example:**

```java
BsonArray tagsArray = new BsonArray();
tagsArray.add(new BsonString("app=firestore"));
tagsArray.add(new BsonString("action=insert"));

BsonDocument commentBdoc = new BsonDocument()
    .append("firestoreOptions", new BsonDocument().append("requestTags", tagsArray));
collection.insertOne(doc, new InsertOneOptions().comment(commentBdoc));
```

#### Supported operations

You can pass request tags using the `comment` field in most operations. The following are some common ways to pass them using the MongoDB Java Driver:

| Operation         | Java Code                                                                                       |
|-------------------|-------------------------------------------------------------------------------------------------|
| Insert            | `collection.insertOne(doc, new InsertOneOptions().comment(comment))`                            |
| Update            | `collection.updateOne(filter, update, new UpdateOptions().comment(comment))`                    |
| Delete            | `collection.deleteOne(filter, new DeleteOptions().comment(comment))`                            |
| Find & Modify     | `collection.findOneAndUpdate(filter, update, new FindOneAndUpdateOptions().comment(comment))`   |
| Bulk Write        | `collection.bulkWrite(requests, new BulkWriteOptions().comment(comment))`                       |
| Find              | `database.runCommand(new Document("find", collectionName).append("comment", comment))`          |
| Count             | `collection.countDocuments(filter, new CountOptions().comment(comment))`                        |
| Distinct          | `collection.distinct(field, Class).comment(comment)`                                            |
| Aggregate         | `collection.aggregate(pipeline).comment(comment)`                                               |
| Create Index      | `database.runCommand(new Document("createIndexes", collectionName).append("comment", comment))` |
| Drop Index        | `database.runCommand(new Document("dropIndexes", collectionName).append("comment", comment))`   |
| List Indexes      | `collection.listIndexes().comment(comment)`                                                     |
| Create Collection | `database.runCommand(new Document("create", collectionName).append("comment", comment))`        |
| Drop Collection   | `database.runCommand(new Document("drop", collectionName).append("comment", comment))`          |
| List Collections  | `database.listCollectionNames().comment(comment)`                                               |
