---
name: documents/docs.cloud.google.com/firestore/mongodb-compatibility/quotas
uri: https://docs.cloud.google.com/firestore/mongodb-compatibility/quotas
title: Quotas and limits
description: Learn about quotas and system limits for Firestore with MongoDB compatibility.
data_source: docs.cloud.google.com
---

# Quotas and limits

This page describes the request quotas and limits for Firestore with MongoDB compatibility.

## Free tier usage

Firestore with MongoDB compatibility offers a free tier that lets you get started with Firestore with MongoDB compatibility at no cost. The free tier amounts are listed in the following table.

Free tier amounts are applied daily and reset at midnight Pacific time.

The free tier applies to only one Firestore with MongoDB compatibility database per project. The first database that is created in a project without a free tier database will get the free tier. If the database with the free tier applied is deleted, the next database created will receive the free tier.

| Free tier              | Quota            |
|------------------------|------------------|
| Stored data            | 1 GiB            |
| Read units             | 50,000 per day   |
| Write units            | 40,000 per day   |
| Outbound data transfer | 10 GiB per month |

The following operations and features don't include free usage. You must [enable billing](https://cloud.google.com/billing/docs/how-to/modify-project) to use these features:

- Managed deletes (TTL)
- Backup data
- Restore operations

For more information about how these features are billed, see [Storage pricing](https://docs.cloud.google.com/firestore/enterprise/pricing#storage-size) .

## Standard limits

The following tables show the limits that apply to Firestore with MongoDB compatibility. These are hard limits unless otherwise noted.

### Databases

| Limit                                                                                                                                                      | Details                                                                                                                                                                                                                                                                                                 |
|------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of databases per project                                                                                                                    | 100 [Contact support](https://cloud.google.com/support-hub) to request an increase to this limit.                                                                                                                                                                                                       |
| Maximum number of [customer-managed encryption keys (CMEK) databases](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/cmek) per project | 0 By default the quota is 0 because this feature is behind an allowlist. You can request to increase the quota by filling in [the CMEK access request form](https://docs.google.com/forms/d/e/1FAIpQLSfKs8wJf4IXu1NizvfyU2vT59JDbdPvkehMVZ2ab5l_aDLIIA/viewform?resourcekey=0-O15dlRFvA0JIDmh6VFUEcA) . |

### Collections, documents, and fields

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Limit</th>
<th>Details</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Constraints on collection names</td>
<td><ul>
<li>Must be valid UTF-8 characters</li>
<li>Must be no longer than 1,500 bytes</li>
<li>Can't match the regular expression <code>__.*__</code></li>
<li>Can't contain <code>$</code></li>
<li>Can't be the empty string ( <code>""</code> )</li>
<li>Can't contain the null character</li>
<li>Can't begin with `system.` and can't contain `.system.`.</li>
</ul></td>
</tr>
<tr class="even">
<td>Constraints on document IDs ( <code>_id</code> )</td>
<td><ul>
<li>Must be an ObjectId, String, 64-bit integer, 32-bit integer, Double, Binary, Boolean, or Object. Other BSON types are not supported.</li>
<li>Must be no larger than 1,500 bytes</li>
<li><p>For Object-typed IDs:</p>
<ul>
<li>Each value within an Object-typed ID must also be of a supported ID type (ObjectId, String, 64-bit integer, 32-bit integer, Double, Binary, Boolean, or Object) or an Array of values, each of which is of a supported ID type.</li>
</ul></li>
<li><p>For String-typed IDs:</p>
<ul>
<li>Must be valid UTF-8 characters</li>
<li>Can't match the regular expression <code>__.*__</code></li>
</ul></li>
</ul></td>
</tr>
<tr class="odd">
<td>Maximum size for a document</td>
<td>16 MiB</td>
</tr>
<tr class="even">
<td>Constraints on field names</td>
<td><ul>
<li>Must be valid UTF-8 characters</li>
<li>Can't match the regular expressions <code>__fs_.*__</code> , <code>__.{1,3}:.*__</code> , or <code>__esc.*__</code> (reserved for system use and Firestore interoperability)</li>
</ul></td>
</tr>
<tr class="odd">
<td>Maximum size of a field name</td>
<td>1,500 bytes</td>
</tr>
<tr class="even">
<td>Maximum size of a field path</td>
<td>1,500 bytes</td>
</tr>
<tr class="odd">
<td>Maximum size of a field value</td>
<td>16MiB - 89 bytes</td>
</tr>
<tr class="even">
<td>Maximum depth of fields in a map or array</td>
<td><p>20</p>
<p>Map and array fields add one level to the overall depth of an object. For example, the following object has a total depth of three levels:</p>
<pre data-fenced=""><code>{
  nested_object: {      #depth 1
    nested_array: [     #depth 2
      {
        foo: &quot;bar&quot;      #depth 3
      }
    ]
  }
}</code></pre></td>
</tr>
</tbody>
</table>

### Reads, writes, and transactions

| Limit                        | Details                                            |
|------------------------------|----------------------------------------------------|
| Memory limit for a query     | 128 MiB                                            |
| Time limit for a transaction | 270 seconds, with a 60-second idle expiration time |

### Indexes

| Limit                                                  | Details                                                                                            |
|--------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| Maximum number of indexes for a database               | 1000 [Contact support](https://cloud.google.com/support-hub) to request an increase to this limit. |
| Maximum number of index entries for each document      | 40,000                                                                                             |
| Maximum number of fields in an index                   | 100                                                                                                |
| Maximum size of an index entry                         | 7.5 KiB                                                                                            |
| Maximum sum of the sizes of a document's index entries | 8 MiB                                                                                              |

### Time to live (TTL)

| Limit                                               | Details |
|-----------------------------------------------------|---------|
| Maximum number of TTL configurations for a database | 500     |

### Change streams

> **Preview — Change streams**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

| Limit                                           | Details                                                                                                                                                                                                                                                       |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Maximum number of change streams for a database | 400 Includes both active change streams and recently deleted change streams for up to 6 minutes after deletion. For more information, see [Change streams limits](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs/change-streams#limits) . |

### Saved queries limits

> **Preview — Saved queries**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

| Value                                                                                                 | Limit  |
|-------------------------------------------------------------------------------------------------------|--------|
| Maximum number of saved queries per project (including saved queries for other Google Cloud products) | 10,000 |
| Maximum size for each query                                                                           | 1 MiB  |
