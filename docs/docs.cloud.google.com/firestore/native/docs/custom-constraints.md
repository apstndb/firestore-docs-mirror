---
name: documents/docs.cloud.google.com/firestore/native/docs/custom-constraints
uri: https://docs.cloud.google.com/firestore/native/docs/custom-constraints
title: Manage Firestore resources using custom constraints
description: How to use Organization Policy Service custom constraints to restrict specific Firestore operations.
data_source: docs.cloud.google.com
---

# Manage Firestore resources using custom constraints

This page shows you how to use Organization Policy Service custom constraints to restrict specific operations on the following Google Cloud resources:

- `firestore.googleapis.com/Database`

To learn more about Organization Policy, see [Custom organization policies](https://docs.cloud.google.com/organization-policy/overview#custom-organization-policies) .

## About organization policies and constraints

The Google Cloud Organization Policy Service gives you centralized, programmatic control over your organization's resources. As the [organization policy administrator](https://docs.cloud.google.com/iam/docs/roles-permissions/orgpolicy#orgpolicy.policyAdmin) , you can define an organization policy, which is a set of restrictions called *constraints* that apply to Google Cloud resources and descendants of those resources in the [Google Cloud resource hierarchy](https://docs.cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy) . You can enforce organization policies at the organization, folder, or project level.

Organization Policy provides built-in [managed constraints](https://docs.cloud.google.com/organization-policy/reference/org-policy-constraints) for various Google Cloud services. However, if you want more granular, customizable control over the specific fields that are restricted in your organization policies, you can also create *custom constraints* and use those custom constraints in an organization policy.

### Policy inheritance

By default, organization policies are inherited by the descendants of the resources on which you enforce the policy. For example, if you enforce a policy on a folder, Google Cloud enforces the policy on all projects in the folder. To learn more about this behavior and how to change it, refer to [Hierarchy evaluation rules](https://docs.cloud.google.com/organization-policy/hierarchy-evaluation#disallow_inheritance) .

### Benefits

- **Security, compliance, and governance** : you can use custom organization policies as follows:

  - To enforce disaster recovery requirements, you can require specific disaster recovery settings on databases like delete protection, and point in time recovery.

  - You can restrict database creation to only certain locations.

  - You can require CMEK (Customer Managed Encryption Key) for databases.

- **Auditing** : Custom org policy constraints are audit logged. Any operation including constraint modifications and constraint checks will generate corresponding Cloud Audit Logs.

## Before you begin

1.  Ensure that you know your [organization ID](https://docs.cloud.google.com/resource-manager/docs/creating-managing-organization#retrieving_your_organization_id) .

### Required roles

To get the permissions that you need to manage custom organization policies, ask your administrator to grant you the [Organization Policy Administrator](https://docs.cloud.google.com/iam/docs/roles-permissions/orgpolicy#orgpolicy.policyAdmin) ( `roles/orgpolicy.policyAdmin` ) IAM role on the organization resource. For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Firestore supported resources

The following table lists the Firestore resources that you can reference in custom constraints.

| Resource                                   | Field                               |
|--------------------------------------------|-------------------------------------|
| firestore.googleapis.com/Database          | `resource.appEngineIntegrationMode` |
| `resource.cmekConfig.kmsKeyName`           |                                     |
| `resource.concurrencyMode`                 |                                     |
| `resource.databaseEdition`                 |                                     |
| `resource.deleteProtectionState`           |                                     |
| `resource.enhancedTextSearchQueryMode`     |                                     |
| `resource.firestoreDataAccessMode`         |                                     |
| `resource.freeTierLimited`                 |                                     |
| `resource.locationId`                      |                                     |
| `resource.mongodbCompatibleDataAccessMode` |                                     |
| `resource.name`                            |                                     |
| `resource.pointInTimeRecoveryEnablement`   |                                     |
| `resource.realtimeUpdatesMode`             |                                     |
| `resource.type`                            |                                     |

## Set up a custom constraint

A custom constraint is defined in a YAML file by the resources, methods, conditions, and actions that are supported by the service on which you are enforcing the organization policy. Conditions for your custom constraints are defined using [Common Expression Language (CEL)](https://github.com/google/cel-spec/blob/master/doc/intro.md) . For more information about how to build conditions in custom constraints using CEL, see the CEL section of [Creating and managing custom constraints](https://docs.cloud.google.com/organization-policy/create-custom-constraints#common_expression_language) .

### Console

To create a custom constraint, do the following:

1.  In the Google Cloud console, go to the **Organization policies** page.
2.  From the project picker, select the project that you want to set the organization policy for.
3.  Click **Custom constraint** .
4.  In the **Display name** box, enter a human-readable name for the constraint. This name is used in error messages and can be used for identification and debugging. Don't use personally identifiable information (PII) or sensitive data in display names because this name could be exposed in error messages. This field can contain up to 200 characters.
5.  In the **Constraint ID** box, enter the ID that you want for your new custom constraint. A custom constraint can only contain letters (including upper and lowercase) or numbers, for example `custom.deleteProtectionRequired` . This field can contain up to 70 characters, not counting the prefix ( `custom.` ), for example, `organizations/123456789/customConstraints/custom` . Don't include PII or sensitive data in your constraint ID, because it could be exposed in error messages.
6.  In the **Description** box, enter a human-readable description of the constraint. This description is used as an error message when the policy is violated. Include details about why the policy violation occurred and how to resolve the policy violation. Don't include PII or sensitive data in your description, because it could be exposed in error messages. This field can contain up to 2000 characters.
7.  In the **Resource type** box, select the name of the Google Cloud REST resource containing the object and field that you want to restrict—for example, `container.googleapis.com/Cluster` . Most resource types support up to 20 custom constraints. If you attempt to create more custom constraints, the operation fails.
8.  Under **Enforcement method** , select whether to enforce the constraint on a REST `CREATE` method or both `CREATE` and `UPDATE` methods. If you enforce the constraint with the `UPDATE` method on a resource that violates the constraint, changes to that resource are blocked by the organization policy unless the change resolves the violation.

To see supported methods for each service, find the service in [Services that support custom constraints](https://docs.cloud.google.com/organization-policy/reference/custom-constraint-supported-services) .

1.  To define a condition, click **Edit condition** .
    1.  In the **Add condition** panel, create a CEL condition that refers to a supported service resource, for example, `resource.autopilot.enabled == false` . This field can contain up to 1,500 characters. For details about CEL usage, see [Common Expression Language](https://docs.cloud.google.com/resource-manager/docs/organization-policy/creating-managing-custom-constraints#common_expression_language) . For more information about the service resources you can use in your custom constraints, see [Custom constraint supported services](https://docs.cloud.google.com/resource-manager/docs/organization-policy/custom-constraint-supported-services) .
    2.  Click **Save** .
2.  Under **Action** , select whether to allow or deny the evaluated method if the condition is met.

The deny action means that the operation to create or update the resource is blocked if the condition evaluates to true.

The allow action means that the operation to create or update the resource is permitted only if the condition evaluates to true. Every other case except those explicitly listed in the condition is blocked.

1.  Click **Create constraint** .

When you have entered a value into each field, the equivalent YAML configuration for this custom constraint appears on the right.

### gcloud

1.  To create a custom constraint, create a YAML file using the following format:

```yaml
name: organizations/ORGANIZATION_ID/customConstraints/CONSTRAINT_NAME
resourceTypes: RESOURCE_NAME
methodTypes:
  - CREATE
  - UPDATE 
condition: "CONDITION"
actionType: ACTION
displayName: DISPLAY_NAME
description: DESCRIPTION
```

Replace the following:

- `ORGANIZATION_ID` : your organization ID, such as `123456789` .
- `CONSTRAINT_NAME` : the name that you want for your new custom constraint. A custom constraint can only contain letters (including upper and lowercase) or numbers, for example, `custom.deleteProtectionRequired` . This field can contain up to 70 characters, not counting the prefix ( `custom.` )— for example, `organizations/123456789/customConstraints/custom` . Don't include PII or sensitive data in your constraint ID, because it could be exposed in error messages.
- `RESOURCE_NAME` : the fully qualified name of the Google Cloud resource containing the object and field that you want to restrict. For example, `firestore.googleapis.com/Database` . Most resource types support up to 20 custom constraints. If you attempt to create more custom constraints, the operation fails.
- `methodTypes` : the REST methods that the constraint is enforced on. Can be `CREATE` or both `CREATE` and `UPDATE` . If you enforce the constraint with the `UPDATE` method on a resource that violates the constraint, changes to that resource are blocked by the organization policy unless the change resolves the violation.

To see the supported methods for each service, find the service in [Services that support custom constraints](https://docs.cloud.google.com/organization-policy/reference/custom-constraint-supported-services) .

- `CONDITION` : a [CEL condition](https://docs.cloud.google.com/resource-manager/docs/organization-policy/creating-managing-custom-constraints#common_expression_language) that is written against a representation of a supported service resource. This field can contain up to 1,500 characters. For example, `"resource.deleteProtectionState == \"DELETE_PROTECTION_ENABLED\""` .

For more information about the resources available to write conditions against, see [Supported resources](https://docs.cloud.google.com/firestore/native/docs/custom-constraints#supported_resources) .

- `ACTION` : the action to take if the `condition` is met. Possible values are `ALLOW` and `DENY` .

The allow action means that if the condition evaluates to true, the operation to create or update the resource is permitted. This also means that every other case except the one explicitly listed in the condition is blocked.

The deny action means that if the condition evaluates to true, the operation to create or update the resource is blocked.

- `DISPLAY_NAME` : a human-readable name for the constraint. This name is used in error messages and can be used for identification and debugging. Don't use PII or sensitive data in display names because this name could be exposed in error messages. This field can contain up to 200 characters.
- `DESCRIPTION` : a human-friendly description of the constraint to display as an error message when the policy is violated. This field can contain up to 2000 characters.

1.  After you have created the YAML file for a new custom constraint, you must set it up to make it available for organization policies in your organization. To set up a custom constraint, use the [`gcloud org-policies set-custom-constraint`](https://docs.cloud.google.com/sdk/gcloud/reference/org-policies/set-custom-constraint) command:

```bash
gcloud org-policies set-custom-constraint CONSTRAINT_PATH
```

Replace `CONSTRAINT_PATH` with the full path to your custom constraint file. For example, `/home/user/customconstraint.yaml` .

After this operation is complete, your custom constraints are available as organization policies in your list of Google Cloud organization policies.

1.  To verify that the custom constraint exists, use the [`gcloud org-policies list-custom-constraints`](https://docs.cloud.google.com/sdk/gcloud/reference/org-policies/list-custom-constraints) command:

```bash
gcloud org-policies list-custom-constraints --organization=ORGANIZATION_ID
```

Replace `ORGANIZATION_ID` with the ID of your organization resource.

For more information, see [Viewing organization policies](https://docs.cloud.google.com/resource-manager/docs/organization-policy/creating-managing-policies#viewing_organization_policies) .

## Enforce a custom organization policy

You can enforce a constraint by creating an organization policy that references it, and then applying that organization policy to a Google Cloud resource.

### Console

1.  In the Google Cloud console, go to the **Organization policies** page.
2.  From the project picker, select the project that you want to set the organization policy for.
3.  From the list on the **Organization policies** page, select your constraint to view the **Policy details** page for that constraint.
4.  To configure the organization policy for this resource, click **Manage policy** .
5.  On the **Edit policy** page, select **Override parent's policy** .
6.  Click **Add a rule** .
7.  In the **Enforcement** section, select whether this organization policy is enforced or not.
8.  Optional: To make the organization policy conditional on a tag, click **Add condition** . Note that if you add a conditional rule to an organization policy, you must add at least one unconditional rule or the policy cannot be saved. For more information, see [Scope organization policies with tags](https://docs.cloud.google.com/organization-policy/scope-policies) .
9.  Click **Test changes** to simulate the effect of the organization policy. For more information, see [Test organization policy changes with Policy Simulator](https://docs.cloud.google.com/policy-intelligence/docs/test-organization-policies) .
10. To enforce the organization policy in dry-run mode, click **Set dry run policy** . For more information, see [Test organization policies](https://docs.cloud.google.com/organization-policy/test-policies) .
11. After you verify that the organization policy in dry-run mode works as intended, set the live policy by clicking **Set policy** .

### gcloud

1.  To create an organization policy with boolean rules, create a policy YAML file that references the constraint:

```yaml
name: projects/PROJECT_ID/policies/CONSTRAINT_NAME
spec:
  rules:
  - enforce: true

dryRunSpec:
  rules:
  - enforce: true
```

Replace the following:

- `PROJECT_ID` : the project that you want to enforce your constraint on.
- `CONSTRAINT_NAME` : the name you defined for your custom constraint. For example, `custom.deleteProtectionRequired` .

1.  To enforce the organization policy in [dry-run mode](https://docs.cloud.google.com/organization-policy/test-policies) , run the following command with the `dryRunSpec` flag:

```bash
gcloud org-policies set-policy POLICY_PATH --update-mask=dryRunSpec
```

Replace `POLICY_PATH` with the full path to your organization policy YAML file. The policy requires up to 15 minutes to take effect.

1.  After you verify that the organization policy in dry-run mode works as intended, set the live policy with the `org-policies set-policy` command and the `spec` flag:

```bash
gcloud org-policies set-policy POLICY_PATH --update-mask=spec
```

Replace `POLICY_PATH` with the full path to your organization policy YAML file. The policy requires up to 15 minutes to take effect.

## Test the custom organization policy

Before you begin, you must know the following:

- Your organization ID

1.  Create the `deleteProtectionRequired.yaml` file as follows:

    ```yaml
     name: organizations/ORGANIZATION_ID/customConstraints/custom.deleteProtectionRequired
     resourceTypes:
     - firestore.googleapis.com/Database
     methodTypes:
     - CREATE
     - UPDATE
     condition: "resource.deleteProtectionState == \"DELETE_PROTECTION_ENABLED\""
     actionType: ALLOW
     displayName: Firestore Delete Protection Required
     description: To ensure the data security, Delete Protection is required to be enabled for Firestore databases.
    ```

    This ensures that all `CREATE` and `UPDATE` methods on a Firestore database meet the constraint of `deleteProtectionState` being `DELETE_PROTECTION_ENABLED` . As a result, any databases create/update/restore/clone operations without explicitly enabling Delete Protection are rejected.

2.  Set up the custom constraint at the organization level:

    ```bash
    gcloud org-policies set-custom-constraint deleteProtectionRequired.yaml
    ```

### Test the policy

Try to create a database without setting the `--delete-protection` flag in a project in the organization:

```bash
gcloud firestore database create \
   --project=PROJECT_ID \
   --database=DATABASE_ID \
```

The output is the following:

```
Operation denied by custom org policies: ["customConstraints/custom.deleteProtectionRequired": "To ensure the data security, Delete Protection is required to be enabled for Firestore databases"]
```

### Test and analyze organization policy changes

We recommend that you test and dry-run all changes to your organization policies, to better understand the state of your environment and how changes affect it.

Policy Simulator for Organization Policy helps you understand the effect of a constraint and organization policy on your current environment. Using this tool, you can review all resource configurations to see where violations occur, before it is enforced on your production environment. For detailed instructions, see [Test organization policy changes with Policy Simulator](https://docs.cloud.google.com/policy-intelligence/docs/test-organization-policies) .

When you understand the current effect, you can create an organization policy in dry-run mode to understand the impact and potential violations of a policy over the next 30 days. An organization policy in dry-run mode is a type of organization policy where violations of the policy are audit-logged, but the violating actions aren't denied. You can create an organization policy in dry-run mode from a custom constraint using the Google Cloud console or Google Cloud CLI. For detailed instructions, see [Create an organization policy in dry-run mode](https://docs.cloud.google.com/resource-manager/docs/organization-policy/dry-run-policy#create_dry_run_boolean_policy) .

## Example custom organization policies for common use cases

This table provides syntax examples for some common custom constraints.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Description</th>
<th>Constraint syntax</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Database names must follow a certain pattern. Note that the format of a database name in custom organization policies is <code>projects/ </code><var translate="no"> project-id </var><code> /databases/ </code><var translate="no"> database-id</var> while only <var translate="no"> database-id </var> is specified in database management operations.</td>
<td><pre class="yaml"><code>name: organizations/ORGANIZATION_ID/customConstraints/custom.nameSuffixMobile
resourceTypes:
- firestore.googleapis.com/Database
methodTypes:
- CREATE
condition: &quot;resource.name.endsWith(&#39;-mobile&#39;)&quot;
actionType: ALLOW
displayName: Firestore database names end with &quot;-mobile&quot;
description: Only allow the creation of database names ending with suffix &quot;-mobile&quot;</code></pre></td>
</tr>
<tr class="even">
<td>Databases can only be created in specified <a href="https://docs.cloud.google.com/firestore/docs/locations">locations</a> .</td>
<td><pre class="yaml"><code>name: organizations/ORGANIZATION_ID/customConstraints/custom.locationUsCentral1
resourceTypes:
- firestore.googleapis.com/Database
methodTypes:
- CREATE
condition: &quot;resource.locationId == &#39;us-central1&#39;&quot;
actionType: ALLOW
displayName: Firestore database location id us-central1
description: Only allow the creation of databases in region us-central1</code></pre></td>
</tr>
<tr class="odd">
<td>Databases must be of the specified <a href="https://docs.cloud.google.com/firestore/docs/firestore-or-datastore">type</a> .</td>
<td><pre class="yaml"><code>name: organizations/ORGANIZATION_ID/customConstraints/custom.typeFirestore
resourceTypes:
- firestore.googleapis.com/Database
methodTypes:
- CREATE
- UPDATE
condition: &quot;resource.type==&quot;FIRESTORE_NATIVE&quot;&quot;
actionType: ALLOW
displayName: Firestore database type Firestore_Native
description: Only allow creation and updating of databases if the type is Firestore in native mode.</code></pre></td>
</tr>
<tr class="even">
<td>Databases must use the specified <a href="https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases#concurrencymode">concurrency mode</a> .</td>
<td><pre class="yaml"><code>name: organizations/ORGANIZATION_ID/customConstraints/custom.concurrencyNotPessimistic
resourceTypes:
- firestore.googleapis.com/Database
methodTypes:
- CREATE
- UPDATE
condition: &quot;resource.concurrencyMode == &#39;PESSIMISTIC&#39;&quot;
actionType: DENY
displayName: Firestore database concurrencyMode not pessimistic
description: Disallow the creation and updating of databases with pessimistic concurrency mode.</code></pre></td>
</tr>
<tr class="odd">
<td>Databases must enable <a href="https://docs.cloud.google.com/firestore/docs/use-pitr">point-in-time-recovery</a> .</td>
<td><pre class="yaml"><code>name: organizations/ORGANIZATION_ID/customConstraints/custom.pitrEnforce
resourceTypes:
- firestore.googleapis.com/Database
methodTypes:
- CREATE
- UPDATE
condition: &quot;resource.pointInTimeRecoveryEnablement == &quot;POINT_IN_TIME_RECOVERY_ENABLED&quot;&quot;
actionType: ALLOW
displayName: Firestore database enables PiTR
description: Only allow the creation and updating of a databases if PiTR is enabled.</code></pre></td>
</tr>
<tr class="even">
<td>Databases must use the specified <a href="https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases#appengineintegrationmode">App Engine integration mode</a> .</td>
<td><pre class="yaml"><code>name: organizations/ORGANIZATION_ID/customConstraints/custom.enableAppEngineIntegrationMode
resourceTypes:
- firestore.googleapis.com/Database
methodTypes:
- CREATE
- UPDATE
condition: &quot;resource.appEngineIntegrationMode == &#39;ENABLED&#39;&quot;
actionType: ALLOW
displayName: Firestore Database App Engine integration mode enabled
description: Only allow the creation and updating of databases with App Engine Integration Mode enabled.</code></pre></td>
</tr>
<tr class="odd">
<td>Don't allow creation of databases unless delete protection is enabled.</td>
<td><pre class="yaml"><code>name: organizations/ORGANIZATION_ID/customConstraints/custom.deleteProtectionRequired
resourceTypes:
- firestore.googleapis.com/Database
methodTypes:
- CREATE
- UPDATE
condition: &quot;resource.deleteProtectionState == &quot;DELETE_PROTECTION_ENABLED&quot;&quot;
actionType: ALLOW
displayName: Firestore Delete Protection Required
description: To ensure the data security, Delete Protection is required to be enabled for Firestore databases.</code></pre></td>
</tr>
<tr class="even">
<td>Databases must use the specified <a href="https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases#cmekconfig">CMEK (Customer Managed Encryption Key) configuration</a> .</td>
<td><pre class="yaml"><code>name: organizations/ORGANIZATION_ID/customConstraints/custom.cmekKeyNotDev
resourceTypes:
- firestore.googleapis.com/Database
methodTypes:
- CREATE
- UPDATE
condition: &quot;resource.cmekConfig.kmsKeyName.matches(&#39;dev$&#39;)&quot;
actionType: DENY
displayName: Firestore database CMEK key not dev
description: Disallow the creation and updating of databases with CMEK KMS keys ending with &quot;dev&quot;.</code></pre></td>
</tr>
<tr class="odd">
<td>Databases must use the specified <a href="https://docs.cloud.google.com/firestore/docs/reference/rest/v1/projects.databases#databaseedition">Database Edition</a> .</td>
<td><pre class="yaml"><code>name: organizations/ORGANIZATION_ID/customConstraints/custom.standardEditionRequired
resourceTypes:
- firestore.googleapis.com/Database
methodTypes:
- CREATE
- UPDATE
condition: &quot;resource.databaseEdition == &quot;STANDARD&quot;&quot;
actionType: ALLOW
displayName: Firestore Standard Edition Required
description: Only allow the creation and updating of databases with Standard Edition.</code></pre></td>
</tr>
<tr class="even">
<td>Database resource creation must be associated a specific tag.</td>
<td><pre class="yaml"><code>name: organizations/ORGANIZATION_ID/customConstraints/custom.requireTagAtDbCreation
resourceTypes:
- firestore.googleapis.com/Database
methodTypes:
  - GOVERN_TAGS
condition: &#39;!resource.matchDirectTag(&quot;ORGANIZATION_ID/TAG_KEY&quot;, &quot;TAG_VALUE&quot;)&#39;
actionType: DENY
displayName: Require a specific tag when databases get created
description: Denies the database creation operations if the request does not contain the tag ORGANIZATION_ID/TAG_KEY with the value TAG_VALUE.</code></pre></td>
</tr>
</tbody>
</table>

## What's next

- Learn more about [Organization Policy Service](https://docs.cloud.google.com/organization-policy/overview) .
- Learn more about how to [create and manage organization policies](https://docs.cloud.google.com/organization-policy/create-organization-policies) .
- See the full list of managed [organization policy constraints](https://docs.cloud.google.com/organization-policy/reference/org-policy-constraints) .
