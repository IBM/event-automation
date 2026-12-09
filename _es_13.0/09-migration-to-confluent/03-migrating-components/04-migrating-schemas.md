---
title: "Migrating schemas"
excerpt: "Migrate schemas from Event Streams Apicurio Registry to Confluent Schema Registry with schema ID preservation."
categories: migration
slug: migrate-schemas
toc: true
---

Migrate your schemas from {{site.data.reuse.es_name}} Apicurio Registry to Confluent Schema Registry with schema ID preservation.

## Overview
{: #overview}

This topic describes how to move your schemas from {{site.data.reuse.es_name}} to Confluent Schema Registry while keeping the same schema IDs, and how to update producers and consumers so they can read replicated topic data on Confluent.

Confluent Schema Registry stores schemas in a similar way to the {{site.data.reuse.es_name}} schema store. In both, schemas are registered under subjects with integer versions and numeric schema IDs. {{site.data.reuse.es_name}} implements its schema store with an embedded Apicurio Registry and exposes a Confluent-compatible API (ccompat) so you can list and export subjects in the same shape Confluent uses. This topic uses subject, version, and schema ID in that Schema Registry sense. The native Apicurio API calls the same thing an artifact. You need that term only if you use Apicurio-native tooling.

Migration has two parts:

1. **Schemas (Steps 1-3):** Export subjects from {{site.data.reuse.es_name}} through ccompat and import them into Confluent Schema Registry in `IMPORT` mode so the numeric schema IDs stay the same. The schema migration has two stages:

   - **Export:** Use the {{site.data.reuse.es_name}} CLI to export each schema version through ccompat to local JSON files. For more information about the ccompat API, see the [Apicurio ccompat API reference](https://www.apicur.io/registry/docs/apicurio-registry/3.3.x/getting-started/assembly-confluent-schema-registry-compatibility.html){:target="_blank"}.
   - **Import:** Register those files into Confluent Schema Registry by using `IMPORT` mode, which is the only method that preserves the original schema IDs.

2. **Clients (Step 4):** Identify how your producers put the schema ID on Kafka records, and then apply the matching cutover path (for example, a consumer deserializer under Cluster Linking, or a Connect single message transform (SMT) with Confluent Replicator). Schema import alone is not enough when the record format differs from what Confluent clients expect.

Before you export, read [schema IDs on Kafka messages](#before-concepts), then complete the [checks](#before-checks).

## Known limitations
{: #known-limitations}

The following limitations apply to this migration process:

| Limitation | Notes |
|------------|-------|
| Header-based record format (Apicurio 2.x serde default) | The producer uses `ENABLE_HEADERS=true` and `USE_ID=globalId`. These are the 2.x serde defaults, so they apply even if the producer does not set them. The schema ID is in the `apicurio.value.globalId` header (8-byte long). The payload is raw Avro. Confluent deserializers cannot read this format. See [header mode in step 4](#cutover-header). |
| 8-byte payload record format | Applies only when producers set `ENABLE_HEADERS=false` and use the 2.x `DefaultIdHandler`. The payload starts with `0x00` followed by an 8-byte ID. Cluster Linking copies the bytes unchanged, so Confluent reads the wrong ID. See [8-byte payload in step 4](#cutover-payload-8byte). |
| `LEGACY_ID_MODE` mismatch | ccompat exports `contentId` when legacy ID mode is disabled (server default), and `globalId` when it is enabled. Apicurio 2.x serde defaults put `globalId` in the record. If ccompat exports `contentId` while records carry `globalId`, and those two numbers differ, deserialization fails after you import the schemas into Confluent. Set the flag to match the ID in your records before you export. The flag is global. See [before you begin](#before-you-begin). |
| Changing `USE_ID` or upgrading only the client serde partway through the migration | Do not switch producers from `USE_ID=globalId` to `contentId` while older `globalId` records remain on the topic, or after you import the `globalId` values into Confluent. An upgrade to the Apicurio 3.x client also makes this switch, because it defaults to `contentId`. New records then carry a different ID type, and standard Confluent consumers and a single IMPORT cannot serve both. Keep the same `USE_ID` until cutover. Alternatively, rewrite the topic or wait for the older records to expire first. |
| Topic has more than one record format | One Confluent `IMPORT` can preserve only one ID type, so a topic that contains both Apicurio 2.x and 3.x serde records, or both `globalId` and `contentId` records, cannot be served by Confluent consumers. Make the topic use a single format before you export. See [topics with mixed record formats](#cutover-mixed). |
| Schema depends on a deleted schema | The export skips soft-deleted schemas in Apicurio. If a schema that you still use depends on a deleted one, Confluent rejects it on import. The export reports *version not found* or *referenced subject is not in the registry*. Register the deleted schema again in Apicurio, or remove the dependency, and then export again. See [schema references](#schema-references). |
| `DEPRECATED` versions still exported | `DEPRECATED` versions are included in the export. Use a targeted `--name` regex if you must skip whole subjects that are deprecated. |
| Circular schema references | If subjects reference each other in a cycle, the CLI warns and writes `manifest.json` in the order that it found the subjects. Confluent then rejects the import because no valid import order exists. Resolve circular references in Apicurio before exporting. |
| Schema uses another schema, but Apicurio has no reference link | Example: an `Order` schema uses an `Address` type, but the dependency on `Address` was not recorded when `Order` was registered. The export then includes `Order` alone. Confluent rejects it because `Address` is missing. To fix this, register the schema again in Apicurio and include the dependency in the references list, and then export. |
| Subject list capped at 1000 by default | The export discovers subjects with a single call to the ccompat `GET /subjects` endpoint. Apicurio limits that response with `apicurio.ccompat.max-subjects` (default `1000`) and truncates silently, so subjects beyond the limit are not exported. A larger subject list also increases response size and latency, which can reach OpenShift Route, Kubernetes Ingress, or endpoint timeout limits before the export finishes. For more information, see [exporting a large number of subjects](#export-large-subject-list). |
| Named Schema Registry contexts | The export uses the Apicurio ccompat default context only (Apicurio does not expose Confluent-style named contexts over ccompat). Schemas are stored in the default context of Confluent Schema Registry. If you need a named context on Confluent, import the exported files into that context manually. |
| Schema labels and custom metadata | These have no direct Confluent equivalent. After migration, recreate the tags and metadata that you need by using [Confluent Schema Registry data contracts](https://docs.confluent.io/platform/current/schema-registry/fundamentals/data-contracts.html){:target="_blank"}. |

## Before you begin
{: #before-you-begin}

Before you migrate schemas, review how schema IDs are stored in Kafka records, and then complete the checks in this section.

### Schema IDs on Kafka messages
{: #before-concepts}

Consumers need a numeric schema ID on each Avro field so they can fetch the matching schema from the registry. For the migration to work, both the location of the ID on the Kafka record and the ID number must be correct.

These rules apply to the record value. They also apply to the record key if you serialize the key with Avro. If you serialize both with Avro, export both subjects (for example, `orders-value` and `orders-key`), and apply the same record format fix from [updating client applications](#cutover) to each.

The record format depends on where the schema ID is stored:

| Location of the schema ID | What the message looks like | Typical cause |
|---|---|---|
| Kafka header | The `apicurio.value.globalId` or `apicurio.value.contentId` header (`apicurio.key.*` for keys). The body is raw Avro. | Apicurio 2.x serde default (`ENABLE_HEADERS=true`) |
| Message body, 8-byte ID | The body starts with `0x00`, then an 8-byte ID, then the Avro data. | Producer sets `ENABLE_HEADERS=false` and uses the default ID handler |
| Message body, 4-byte ID | The body starts with `0x00`, then a non-zero 4-byte ID, then the Avro data. | Confluent serde, Apicurio 3.x serde default (`contentId`), or Apicurio 2.x with `Legacy4ByteIdHandler` |

The standard Confluent Avro deserializer can read only records where the message body starts with `0x00` and a 4-byte ID. Records with the ID in a header, or with an 8-byte ID in the body, need a record format fix after you import the schemas. For more information, see [updating client applications](#cutover).

When you inspect a message, check the headers first, and then the body. Raw Avro can start with `0x00` even when the ID is only in a header.

The schema ID number can also differ. Apicurio can assign two different numbers to the same schema version:

- `globalId`: registry-wide ID (Apicurio 2.x serde default, set by `USE_ID=globalId`)
- `contentId`: ID of the schema content (ccompat default when legacy ID mode is disabled, and also the Apicurio 3.x client default)

The `globalId` and `contentId` for the same schema version are often different. The ID on the Kafka record must be the same ID that you import into Confluent. The producer `USE_ID` setting chooses which ID goes on the record. Legacy ID mode chooses which ID ccompat exports:

| `LEGACY_ID_MODE_ENABLED` | ccompat exports | Producer `USE_ID` | Result |
|---|---|---|---|
| `true` | `globalId` | `globalId` (2.x serde default) | Works. |
| `false` (ccompat server default) | `contentId` | `contentId` | Works. |
| Mismatched. For example, ccompat exports `contentId` but the records carry `globalId`. | `contentId` | `globalId` | Fails if the `globalId` and `contentId` of the schema version are different numbers. |

Do not change producer `USE_ID` or switch the client serde between Apicurio 2.x and 3.x as part of this migration, because either can mix ID types on the topic. Set legacy ID mode (server and export only) to match the ID already in the records.

### Checks before you export
{: #before-checks}

Complete the following checks before you begin the migration:

- **Destination registry:**

  Confirm that `mode.mutability=true` is set on the destination Confluent Schema Registry. `IMPORT` mode requires this setting. For more information, see [Schema Registry configuration](https://docs.confluent.io/platform/current/schema-registry/installation/config.html){:target="_blank"}.

- **Source registry:**

  - **Identify your path:** Inspect one record or check producer configuration (see [identifying your record format](#cutover-identify)), then use the following table. Concepts are in [schema IDs on Kafka messages](#before-concepts).

    | What producers already use | What is on the topic | Legacy ID mode for export | Client update path |
    |---|---|---|---|
    | 2.x defaults (`ENABLE_HEADERS=true` and `USE_ID=globalId`, unset or set explicitly) | Header `apicurio.value.globalId`, raw Avro | Enabled (`globalId`) | [Header mode](#cutover-header) |
    | `USE_ID=contentId`, headers enabled | Header `apicurio.value.contentId`, raw Avro | Disabled (ccompat default) | [Header mode](#cutover-header). Use the same deserializer or SMT, and set SMT `prefer.content.id=true`. |
    | `ENABLE_HEADERS=false`, default 8-byte handler | `0x00` + 8-byte ID in payload | Match `USE_ID` (enabled for `globalId`, disabled for `contentId`) | [8-byte payload](#cutover-payload-8byte) |
    | `ENABLE_HEADERS=false` + `Legacy4ByteIdHandler` | `0x00` + 4-byte ID in payload (Confluent framing) | Match `USE_ID` | [Already Confluent-compatible](#cutover-path-b) for record format. Export and import are still required, but no custom deserializer or SMT is needed. |
    | Apicurio 3.x serde defaults (`USE_ID=contentId`, headers disabled) | `0x00` + 4-byte `contentId` in payload (Confluent framing) | Disabled (ccompat default) | [Already Confluent-compatible](#cutover-path-b) for record format. Export and import are still required, but no custom deserializer or SMT is needed. |

  - **Legacy ID mode:** Set this to match the ID in your records before you export (see [step 1](#export-schemas)). The setting is global for the Apicurio Registry. Every ccompat client (including Confluent serde pointed at `/apis/ccompat/v7`) starts seeing the chosen ID type. It does not change how native Apicurio serdes write records.

    - If live applications already write through ccompat with the opposite ID type, schedule a coordinated cutover before you change the setting.
    - If producers on the same topic mix `globalId` and `contentId` records, see [topics with mixed record formats](#cutover-mixed) before proceeding.

  - **Undocumented schemas:** Only schemas registered in Apicurio are exported. Audit your producers and consumers and register any missing schemas before you start.

- **CLI:**

  - The `schemas-ccompat-export` command is part of the {{site.data.reuse.es_name}} CLI plug-in for `kubectl`. [Install the {{site.data.reuse.es_name}} CLI plug-in](../../installing/post-installation/#installing-the-event-streams-command-line-interface) if it is not already installed.

  - {{site.data.reuse.es_cli_init_111}}

## Migration steps
{: #migration-steps}

Complete the following steps to migrate your schemas and update your client applications.

The following steps assume that your producers use the Apicurio 2.x serde defaults, so your records carry `globalId` (usually in the header `apicurio.value.globalId`). Because of this, you enable legacy ID mode in Step 1, and then export and import the `globalId` values.

If your records carry `contentId` instead, leave legacy ID mode disabled, and use the `contentId` rows in the table in [checks before you export](#before-checks) and in [updating client applications](#cutover). To confirm which ID your records carry, inspect one message before you export. For more information, see [schema IDs on Kafka messages](#before-concepts).

### Step 1: Exporting schemas from {{site.data.reuse.es_name}}
{: #export-schemas}

Export the schemas from the Apicurio Registry in {{site.data.reuse.es_name}} to local JSON files by using the ccompat API.

1. Confirm the record format and ID type that your producers use.

   Complete [identifying your record format](#cutover-identify) for each topic that has schemas you are migrating, and check both the key and the value if they use Avro. Use the table in [checks before you export](#before-checks) to decide whether legacy ID mode must be enabled (`globalId`) or disabled (`contentId`). If a topic contains more than one record format or ID type, see [topics with mixed record formats](#cutover-mixed) and resolve it before you continue.

1. Set legacy ID mode to match the ID type that your records carry.

   If your records carry `globalId` (`USE_ID=globalId`), enable legacy ID mode so that ccompat exports `globalId`. If your records carry `contentId`, leave legacy ID mode disabled.

   On {{site.data.reuse.es_name}}, set `APICURIO_CCOMPAT_LEGACY_ID_MODE_ENABLED` on the Apicurio Registry component in the `EventStreams` custom resource (`spec.apicurioRegistry.env`). For example, to enable legacy ID mode:

   ```yaml
   spec:
     apicurioRegistry:
       env:
         - name: APICURIO_CCOMPAT_LEGACY_ID_MODE_ENABLED
           value: "true"
   ```

   Apply the change and wait for the Apicurio Registry pods to become ready before you export. The setting is global for ccompat, so coordinate with any live Confluent-serde clients that still point at `/apis/ccompat/v7`.

1. Run the following command to export schemas from Apicurio to local JSON files:

   ```bash
   kubectl es schemas-ccompat-export --name ".*" --output-dir ./schema-export
   ```

   This command exports all schemas to the output directory. For each subject, it creates a subdirectory and saves each schema version as `v{version}.json` (for example, `./orders-value/v1.json`). Each file contains the Confluent-compatible payload ready for import. A self-contained schema looks like the following example:

   ```json
   {
     "subject": "orders-value",
     "id": 42,
     "version": 1,
     "schemaType": "AVRO",
     "schema": "{...}"
   }
   ```

   If the schema depends on another subject, the same file also includes a `references` array (omitted when there are none):

   ```json
   {
     "subject": "orders-value",
     "id": 42,
     "version": 1,
     "schemaType": "AVRO",
     "references": [
       {
         "name": "com.example.Address",
         "subject": "address-value",
         "version": 1
       }
     ],
     "schema": "{...}"
   }
   ```

   If a subject name contains any of the characters `/ \ : * ? " < > |`, each of those characters becomes `_` in the subdirectory name.

1. Review the `manifest.json` file that the command writes to the output directory.

   This file lists the exported subjects in a safe import order by using the original subject names:

   ```json
   {
     "subjects": ["address-value", "order-with-address-value", "order-summary-value"]
   }
   ```

   The manifest is always written, whether or not your schemas reference each other. You do not have to use it. It matters only when a schema reuses types from another subject, because Confluent rejects such a schema unless the subject it depends on is registered first. Following the manifest order is always safe, and the sample import script uses it.

1. Review the exported files.

   Confirm that the `id` in each file matches the schema ID that your Kafka records carry, either `globalId` or `contentId`. Do this before you import the schemas.

The `--name` flag accepts a regular expression (regex) that is matched against the full subject name. The expression is automatically anchored, so it must match the entire subject name, not a substring. The following table shows some example expressions:

| Regex | Matches |
|-------|---------|
| `my-topic-value` | Exact subject name |
| `orders\..*` | All subjects starting with `orders.` |
| `topic-a|topic-b` | Two specific subjects |
| `.*` | All subjects |
| `orders\..*-value` | All subjects starting with `orders.` and ending with `-value` |

The following table describes the available flags:

| Flag | Description |
|------|-------------|
| `--name` | Required. Regular expression to match full subject names. |
| `--output-dir` | Required. Directory where output files are created. The directory is created if it does not exist. |
| `--no-references` | Optional. Export only the subjects matched by `--name`. Referenced subjects are not included. |
| `--force` | Optional. Skip the confirmation prompt and allow writing to a non-empty directory. |

#### Exporting a large number of subjects
{: #export-large-subject-list}

If your registry has more than 1000 subjects, use one of the following options before you export with `--name ".*"`:

- Raise the Apicurio subject-list limit. Set `apicurio.ccompat.max-subjects` (environment variable `APICURIO_CCOMPAT_MAX_SUBJECTS`) above your subject count. On {{site.data.reuse.es_name}}, set it on the Apicurio Registry component in the `EventStreams` custom resource, for example:

  ```yaml
  spec:
    apicurioRegistry:
      env:
        - name: APICURIO_CCOMPAT_MAX_SUBJECTS
          value: "5000"
  ```

- Export in batches. Use a narrower `--name` regex so that each run stays under the current limit.

If you raise the subject-list limit, the `GET /subjects` response becomes larger and takes longer. On OpenShift, that traffic usually goes through a Route. On other Kubernetes platforms, it goes through an Ingress or similar endpoint. Route or Ingress timeouts and per-pod connection limits on the router can then cause the export to fail, even after you raise `max-subjects`.

Use the following options to adjust Route or Ingress timeout and connection limits:

- On OpenShift, increase the Route timeout or related router annotations for the Apicurio Registry route. For example, set `haproxy.router.openshift.io/timeout`. For more information, see [Configuring route timeouts](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/ingress_and_load_balancing/routes#nw-configuring-route-timeouts_configuring-routes){:target="_blank"} in the OpenShift documentation.
- On {{site.data.reuse.es_name}}, configure the Apicurio Registry endpoint (`spec.apicurioRegistry.endpoints`), including optional route or ingress annotations, as described in [REST services access](../../installing/configuring/#rest-services-access).
- Export in batches by using `--name` if you cannot change Route or Ingress limits in your cluster.

#### Schema references
{: #schema-references}

Most schemas are self-contained and do not depend on any other subject. If none of your schemas reuse types from another subject, this section does not apply, and the export and import steps work as described.

A schema can reuse types that are defined in another subject. For example, an `order` schema might use an `Address` type that belongs to the `address-value` subject. Confluent requires the referenced subject to be registered before the schema that uses it.

You do not need to list referenced subjects in `--name`. The export includes them for you, and `manifest.json` gives you an import order that satisfies the dependencies. A subject that is included only as a dependency contains just the version that is referenced, so its subdirectory might hold a single file such as `v3.json` instead of `v1.json`.

Use `--no-references` if you want only the subjects that `--name` matched. In that case, make sure that the referenced subjects already exist in Confluent, and determine the import order manually.

If the command warns that a referenced subject is not in the registry, restore or re-register that subject in Apicurio and export again. Importing the schema without it fails.

### Step 2: Importing schemas into Confluent Schema Registry
{: #import-schemas}

Import each schema version by using the [Confluent Schema Registry REST API](https://docs.confluent.io/platform/current/schema-registry/develop/api.html){:target="_blank"} in [`IMPORT` mode](https://docs.confluent.io/platform/current/schema-registry/installation/migrate.html){:target="_blank"}.

The following steps import one subject at a time, so you can import a single subject or work through the whole export. If any of your schemas reuse types from another subject, import the subjects in the order listed in `manifest.json`. Otherwise, the order does not matter.

To import everything in one run instead, use the sample script in [{{site.data.reuse.es_name}} Schema Registry samples](https://github.com/ibm-messaging/event-streams-samples/tree/master/schema-registry){:target="_blank"}. The script reads `manifest.json` from the export directory to process the subjects in the correct order, and exits if that file is missing. The script does not cover every migration scenario. Review and extend the script to suit your environment and requirements before you run it.

**Important:** If your Confluent Schema Registry endpoint requires authentication or uses a custom TLS certificate, add the appropriate options to the `curl` commands in this section:
- For basic authentication or RBAC credentials, add `--user "<username>:<password>"`.
- For TLS validation with an internal or custom CA certificate, add `--cacert <ca-cert-path>`.
- For more information, see [securing Confluent Schema Registry](https://docs.confluent.io/platform/current/schema-registry/security/index.html){:target="_blank"}.

1. Set the global compatibility to `NONE`.

   Record the original global compatibility value first, so that you can restore it after the import. Run the following command:

   ```bash
   curl -X PUT https://<confluent-sr>/config \
     -H "Content-Type: application/vnd.schemaregistry.v1+json" \
     -d '{"compatibility": "NONE"}'
   ```

   Setting the compatibility to `NONE` prevents Confluent from rejecting versions during the import.

2. For each subject that you want to import, complete the following steps:

   a. Set the subject to `IMPORT` mode by running the following command:

      ```bash
      curl -X PUT https://<confluent-sr>/mode/<subject> \
        -H "Content-Type: application/vnd.schemaregistry.v1+json" \
        -d '{"mode": "IMPORT"}'
      ```

      **Note:** Confluent Schema Registry returns HTTP 422 if the subject already has registered versions. This occurs when a subject is pre-created before the import, and in all re-import scenarios. Pass `?force=true` to override this check on an existing subject, or delete the subject before re-importing. For more information, see [re-importing a subject](#re-import).

   b. Register each version in ascending order by using the exported JSON file as the request body. Run the following command:

      ```bash
      curl -X POST https://<confluent-sr>/subjects/<subject>/versions \
        -H "Content-Type: application/vnd.schemaregistry.v1+json" \
        -d @./orders-value/v1.json
      ```

   c. Return the subject to `READWRITE` mode by running the following command:

      ```bash
      curl -X PUT https://<confluent-sr>/mode/<subject> \
        -H "Content-Type: application/vnd.schemaregistry.v1+json" \
        -d '{"mode": "READWRITE"}'
      ```

3. After you import all subjects, restore the global compatibility to its original value by running the following command:

   ```bash
   curl -X PUT https://<confluent-sr>/config \
     -H "Content-Type: application/vnd.schemaregistry.v1+json" \
     -d '{"compatibility": "<original_value>"}'
   ```

**Note:** If a registration returns HTTP 422 with a message such as `Subject 'address-value' not found`, the schema uses types from a subject that is not registered yet. Import that subject first, and then retry the registration. If the subject is not in `manifest.json` at all, the schema was registered in Apicurio without reference metadata. Re-register it in Apicurio with explicit references and export again.

### Step 3: Validating the imported schemas
{: #validate}

Confirm that each schema ID exported from Apicurio resolves correctly in Confluent before you switch any traffic to Confluent.

#### Verifying the imported schema IDs
{: #verify-schema-ids}

For each exported JSON file, run the following command:

```bash
curl https://<confluent-sr>/schemas/ids/<id>
```

Where `<id>` is the value of the `id` field in the exported file.

Verify that the response body matches the schema in the exported file. If any ID is missing or returns the wrong schema, [re-import the affected subject](#re-import) before you proceed to application migration.

#### Re-importing a subject
{: #re-import}

If a schema import fails or produces incorrect results, you can re-import the affected subject. `PUT /mode/{subject}` returns HTTP 422 if the subject already has registered versions. The following two options are available depending on the state of the subject:

- **Option A: Append new versions only**

  Use this option when the existing versions are correct and you only need to add versions that were missed or added to Apicurio after the initial export.

  Follow [step 2 in the import steps](#import-schemas) with the following changes:

  - In step 2a, append `?force=true` to the mode URL (`PUT /mode/<subject>?force=true`).
  - In step 2b, register only the new version files, not all versions.

    To identify the versions that already exist, run `GET /subjects/<subject>/versions` on Confluent. For example, a response of `[1,2]` means that versions 1 and 2 are already registered. The exported files are named `v<version>.json`, such as `v1.json` and `v2.json`, so in this example you register only `v3.json` and later files.

    Compare version numbers, not the `id` field, because multiple versions that contain the same schema share a single schema ID.

- **Option B: Full subject replacement**

  Use this option when the subject has versions with wrong IDs or corrupted data that cannot be corrected by appending.

  1. Soft-delete the subject by running the following command:

     ```bash
     curl -X DELETE https://<confluent-sr>/subjects/<subject>
     ```

  2. Permanently delete the subject (hard delete) by running the following command:

     ```bash
     curl -X DELETE "https://<confluent-sr>/subjects/<subject>?permanent=true"
     ```

  3. Follow [step 2 in the import steps](#import-schemas) to set the subject to `IMPORT` mode, register all versions in ascending order, and return it to `READWRITE` mode.

### Step 4: Updating client applications
{: #cutover}

After you validate the schema IDs in Confluent Schema Registry, update each producer and consumer application.

Steps 1 to 3 preserve the schema IDs. This step makes the record format readable by Confluent clients, and then switches your applications to Confluent Schema Registry. For information about `globalId` and `contentId`, and where the ID is on a message, see [schema IDs on Kafka messages](#before-concepts).

This step includes the following sections:

- [Importance of the record format](#cutover-why-wire): Why importing schemas is not enough.
- [Identifying your record format](#cutover-identify): Find out how your producers write the schema ID, and which path applies to you.
- [Topics with mixed record formats](#cutover-mixed): What to do if one topic contains more than one record format.
- [Header mode (Apicurio 2.x default)](#cutover-header): The schema ID is in a Kafka header. Includes the [header deserializer](#header-deserializer), a [Connect SMT](#header-wire-format-smt) for Replicator or MirrorMaker 2, and [fix-and-republish](#header-wire-format-republish) on {{site.data.reuse.es_name}}.
- [8-byte payload (`ENABLE_HEADERS=false`)](#cutover-payload-8byte): The schema ID is an 8-byte value in the message body. Includes the [payload deserializer](#payload-8byte-deserializer), a [payload SMT](#payload-8byte-smt), and how to [stop writing 8-byte payload records](#payload-8byte-producer-fix).
- [Already Confluent-compatible (URL change only)](#cutover-path-b): The schema ID is already a 4-byte value in the message body, so only the registry URL changes.
- [Dependency changes](#cutover-dependencies): Library changes in your applications.
- [Choosing how to fix the record format](#header-wire-format-choosing): Compare the deserializer, SMT, and fix-and-republish options.
- [Cutover sequence](#cutover-sequence): The order in which to switch consumers and producers.

#### Importance of the record format
{: #cutover-why-wire}

Cluster Linking copies headers and payload bytes unchanged. If records use Apicurio header mode or an 8-byte ID in the message body, standard Confluent consumers fail with errors such as `Unknown magic byte!` or `Schema 0 not found`. These errors occur even when every schema ID exists in Confluent Schema Registry.

Import the ID type that the records already carry, then follow the matching path in this step. Use a consumer deserializer with Cluster Linking, or a [Connect SMT](#header-wire-format-smt) with Confluent Replicator.

Alternatively, you can change the producers instead of using a custom deserializer or a Connect SMT. This option can simplify the migration if the application is not yet live, or if you can change the producers before cutover. Switch the producers to the Confluent serde (`KafkaAvroSerializer`) and point them at the Apicurio ccompat endpoint (`/apis/ccompat/v7`). New records then use Confluent framing, so consumers need no custom deserializer after Cluster Linking. For more information, see [already Confluent-compatible](#cutover-path-b).

#### Identifying your record format
{: #cutover-identify}

Start by checking the producer client configuration. On OpenShift or Kubernetes, check the Deployment, ConfigMap, Secret, or application properties of the application that writes to the topic for Apicurio or Confluent serializer settings.

This topic refers to the serde settings by their Java constant names. In application properties, ConfigMaps, or environment variables, search for the following property keys instead:

| Name in this topic | Property key to search for |
|---|---|
| `ENABLE_HEADERS` | `apicurio.registry.headers.enabled` |
| `USE_ID` | `apicurio.registry.use-id` |
| `ID_HANDLER` | `apicurio.registry.id-handler` |

If the producer uses the Apicurio 2.x serde and does not set `ENABLE_HEADERS` or `USE_ID`, the library defaults apply. Headers are enabled and `USE_ID` is `globalId`. This is the usual case, and the [migration steps](#migration-steps) assume it.

Also check the serde library version. The Apicurio 3.x serde (Maven artifacts such as `apicurio-registry-avro-serde-kafka`) defaults to headers disabled, `USE_ID=contentId`, and a 4-byte ID in the message body.

The following table shows what the client settings usually mean:

| Client setting | What it usually means |
|---|---|
| Apicurio 2.x serde with neither property set, or with `apicurio.registry.headers.enabled=true` and `apicurio.registry.use-id=globalId` | The ID is in the `apicurio.value.globalId` header (2.x serde default). This is [header mode](#cutover-header). |
| Apicurio 2.x serde with `apicurio.registry.use-id=contentId` and headers enabled | The ID is in the `apicurio.value.contentId` header. This is [header mode](#cutover-header). |
| Apicurio 2.x serde with `apicurio.registry.headers.enabled=false` | The ID is in the message body. It is 8 bytes, unless `apicurio.registry.id-handler` is `Legacy4ByteIdHandler`, which makes it 4 bytes. |
| Apicurio 3.x serde with neither property set | The body starts with `0x00` followed by a 4-byte `contentId`. This is [already Confluent-compatible](#cutover-path-b), so keep legacy ID mode disabled. |
| Confluent `KafkaAvroSerializer` | The record is already Confluent-compatible. |

If producers moved from the 2.x serde to the 3.x serde, the defaults changed (8-byte `globalId` to 4-byte `contentId`), so the topic might contain more than one record format. If several producers write to the same topic, check each one. If they do not all use the same format, see [topics with mixed record formats](#cutover-mixed) before you export.

Also check whether the key uses an Avro serializer. If it does, identify the key format in the same way as the value (`apicurio.key.*` headers, or key payload framing). The key and value formats can differ. For example, a record can have an Avro value and a string key.

**Optional: confirm from a live message:**

You can also inspect one record. Check the headers first, and then the key and value bodies. The {{site.data.reuse.es_name}} UI **Messages** tab might show message headers. Look for the header names, such as `apicurio.value.globalId` or `apicurio.key.globalId`, because the ID value is binary and might not display as a readable number. If the UI does not show the headers clearly, use a Kafka consumer that prints headers, for example `kafka-console-consumer` with header printing enabled. For information about browsing messages in the UI, see [Creating a Kafka topic](../../getting-started/creating-topics/).

If the client configuration and a live message disagree, trust the message on the topic.

**Path from what you find:**

Use the following table to find your path. If both the key and the value are Avro, go through the table for the key, and then go through it again for the value. The key and the value can lead to different paths.

| What you see | Your path |
|---|---|
| Header `apicurio.value.*` or `apicurio.key.*` (`globalId` or `contentId`) | [Header mode](#cutover-header) (consumer deserializer with Cluster Linking, or Connect SMT with Replicator or MirrorMaker 2) |
| No Apicurio ID headers for that field. The bytes start with `0x00` followed by four zero bytes. | [8-byte payload](#cutover-payload-8byte) (consumer deserializer or Connect SMT) |
| No Apicurio ID headers for that field. The bytes start with `0x00` followed by a non-zero 4-byte ID. | [Already Confluent-compatible](#cutover-path-b) |

The Connect SMT is not a separate path. It is an alternative within [header mode](#header-wire-format-smt) or [8-byte payload](#payload-8byte-smt) if you use Replicator or MirrorMaker 2 instead of a per-consumer deserializer.

#### Topics with mixed record formats
{: #cutover-mixed}

A topic can contain records with different schema ID formats, depending on the serde that each producer uses. For example:

- Records written by producers that use the Apicurio 2.x serde client (8-byte `globalId`, usually in a header) and by producers that use the 3.x serde client (4-byte `contentId` in the body). This mix of record formats can occur during a rolling serde upgrade. The registry server and the serde client are versioned separately, so a 3.x server accepts 2.x serde clients, and both formats can appear on the same topic. For more information, see the [Apicurio documentation](https://www.apicur.io/registry/docs/apicurio-registry/3.1.x/getting-started/assembly-migrating-registry-v2-v3.html#_serdes_id_encoding_has_changed){:target="_blank"}.
- Records from producers that were switched from `USE_ID=globalId` to `USE_ID=contentId`, or the reverse.
- Records from some producers that put the ID in headers and others that put it in the message body.

One Confluent `IMPORT` can preserve only one ID type, and a standard Confluent consumer can read only a 4-byte ID in the message body. A single registry import and a single deserializer therefore cannot serve a topic that carries both ID types.

Before you migrate, make the topic use a single format. Choose one of the following options:

- Wait for the older records to expire, or rewrite them, so that only one format remains.
- Keep writing `globalId` in headers, and follow [header mode](#cutover-header).
- Standardize on a 4-byte `contentId` in the message body, and follow [already Confluent-compatible](#cutover-path-b).

If none of these options is possible, contact IBM Support before you export. Include the following information:

- The topic and subject names.
- For each producer, the serde library version and the `ENABLE_HEADERS`, `USE_ID`, and `ID_HANDLER` settings.
- For each record format, an example record header and the key and value prefix.

#### Header mode (Apicurio 2.x default)
{: #cutover-header}

If your producers use the Apicurio 2.x serde with headers enabled, the schema ID is in a Kafka header. This includes the library defaults. If `ENABLE_HEADERS` and `USE_ID` are not set, headers are enabled and `USE_ID` is `globalId`. To confirm, check the client configuration or a live message for the `apicurio.value.globalId` or `apicurio.value.contentId` header. For more information, see [identifying your record format](#cutover-identify).

A record on the topic has the following format:

```
Kafka headers:
  apicurio.value.globalId   =  00 00 00 00 00 00 00 05  (8-byte big-endian long)
  apicurio.value.encoding   =  BINARY

Message value (payload):
  Raw Avro binary, no magic byte, no schema ID prefix
```

If producers set `USE_ID=contentId`, the ID header is `apicurio.value.contentId` instead. Only the header that matches `USE_ID` is written.

The standard Confluent `KafkaAvroDeserializer` fails with `Unknown magic byte!` because it expects `0x00` followed by a 4-byte ID in the payload. Cluster Linking copies the headers and payload unchanged.

Before cutover, ensure that the IDs in Confluent match the IDs in the records. The Apicurio 2.x default writes `globalId`, so enable legacy ID mode before you export. The export then contains `globalId` values, which you import into Confluent. For more information, see [step 1](#export-schemas).

Use the following table to choose how to fix the record format:

| Replication | What to do |
|---|---|
| Cluster Linking (preferred) | Add the [header deserializer](#header-deserializer) to every consumer of the mirrored topic. Offsets are preserved byte-for-byte. |
| Confluent Replicator (or MirrorMaker 2) | Use a [Connect SMT](#header-wire-format-smt) so the destination topic already uses Confluent framing, and consumers use the standard `KafkaAvroDeserializer`. Offsets are translated, not preserved. Prefer Replicator over MirrorMaker 2 on a Confluent destination. For more information, see [Confluent Replicator](https://docs.confluent.io/platform/current/multi-dc-deployments/replicator/index.html){:target="_blank"} in the Confluent documentation. |
| Cannot change consumers or the connector | Use [fix-and-republish](#header-wire-format-republish) on {{site.data.reuse.es_name}}, and then Cluster Linking. |

##### Header deserializer
{: #header-deserializer}

Implement the following class in your application. The class wraps the Confluent `KafkaAvroDeserializer`. Before it calls the Confluent deserializer, it moves the schema ID from the Apicurio header into a Confluent payload prefix. Set `schema.registry.url` to your Confluent Schema Registry. The class does not call Apicurio.

```java
import io.confluent.kafka.serializers.KafkaAvroDeserializer;
import org.apache.kafka.common.header.Header;
import org.apache.kafka.common.header.Headers;
import org.apache.kafka.common.serialization.Deserializer;
import java.nio.ByteBuffer;
import java.util.Map;

public class ApicurioToConfluentDeserializer implements Deserializer<Object> {

    private final KafkaAvroDeserializer inner = new KafkaAvroDeserializer();
    private boolean isKey;

    @Override
    public void configure(Map<String, ?> configs, boolean isKey) {
        this.isKey = isKey;
        inner.configure(configs, isKey);
    }

    // Required by Deserializer. No headers are available here, so only
    // records that already use Confluent framing can be read.
    @Override
    public Object deserialize(String topic, byte[] data) {
        return inner.deserialize(topic, data);
    }

    // The Kafka consumer calls this overload, which passes the record headers.
    @Override
    public Object deserialize(String topic, Headers headers, byte[] data) {
        return inner.deserialize(topic, reframe(headers, data, isKey));
    }

    @Override
    public void close() {
        inner.close();
    }

    static byte[] reframe(Headers headers, byte[] data, boolean isKey) {
        // Prefer globalId (2.x default); fall back to contentId. Use apicurio.key.* when isKey.
        String global = isKey ? "apicurio.key.globalId" : "apicurio.value.globalId";
        String content = isKey ? "apicurio.key.contentId" : "apicurio.value.contentId";
        Long id = readLongHeader(headers, global);
        if (id == null) {
            id = readLongHeader(headers, content);
        }
        if (id == null) {
            return data; // no Apicurio ID header: already Confluent framing, or pass through
        }
        if (id < 0 || id > Integer.MAX_VALUE) {
            throw new IllegalStateException("Schema ID " + id + " does not fit in 4 bytes");
        }
        // Confluent framing: magic + 4-byte ID + raw Avro body
        ByteBuffer out = ByteBuffer.allocate(5 + (data == null ? 0 : data.length));
        out.put((byte) 0x00);
        out.putInt(id.intValue());
        if (data != null) {
            out.put(data);
        }
        return out.array();
    }

    // Apicurio writes the ID header as an 8-byte big-endian long.
    private static Long readLongHeader(Headers headers, String name) {
        if (headers == null) {
            return null;
        }
        Header h = headers.lastHeader(name);
        if (h == null || h.value() == null || h.value().length != 8) {
            return null;
        }
        return ByteBuffer.wrap(h.value()).getLong();
    }
}
```

```java
// Value (typical)
props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
    "com.example.ApicurioToConfluentDeserializer"); // your package
// Key: only if the key is also Avro with Apicurio headers.
// Same class; configure() sets isKey=true and reads apicurio.key.*
props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG,
    "com.example.ApicurioToConfluentDeserializer");
props.put(KafkaAvroDeserializerConfig.SCHEMA_REGISTRY_URL_CONFIG,
    "https://schema-registry.confluent.svc:8081");
```

If only the value is Avro, leave the key deserializer as your existing string or bytes deserializer. Keep the custom deserializer until the header-mode records expire from the topic or you rewrite the topic. After a successful import, the custom deserializer communicates only with Confluent Schema Registry, so Apicurio does not need to stay online.

Before you deploy the deserializer, test it in a non-production environment against a sample of records from the mirrored topic. Confirm that each record deserializes and resolves to the expected schema.

##### Connect SMT (Replicator or MirrorMaker 2)
{: #header-wire-format-smt}

Use this only if you chose Confluent Replicator or MirrorMaker 2 as your replication method. The SMT rewrites the same header-mode records so destination consumers can use the standard `KafkaAvroDeserializer`.

Cluster Linking does not support SMTs. For more information, see [Cluster Linking](https://docs.confluent.io/platform/current/multi-dc-deployments/cluster-linking/index.html){:target="_blank"} in the Confluent documentation. Use the [header deserializer](#header-deserializer) unless you need to rewrite the records in Kafka Connect.

On a Confluent destination, use Confluent Replicator. Use MirrorMaker 2 only if Replicator is unavailable. Offsets are translated, not preserved, so validate the offsets for your consumer groups before cutover. For more information about SMTs, see [Kafka Connect transforms](https://docs.confluent.io/platform/current/connect/transforms/overview.html){:target="_blank"} in the Confluent documentation.

**Important:** The following sample SMT is a template, not a published IBM product library, and it is not supported by IBM.

Implement a Kafka Connect `Transformation` in your Connect plugin, build a JAR, and put it on the Connect worker plugin path. The package name must match the `transforms.*.type` value. Use `ByteArrayConverter` for the key, value, and headers so that the Apicurio header bytes stay intact.

The SMT uses the same approach as the [header deserializer](#header-deserializer):

```java
// Template: implement Transformation<R extends ConnectRecord<R>>
// Config (see table below): prefer.content.id, strip.apicurio.headers,
// global.id.header, content.id.header, applies.to, payload.id.length
public abstract class ApicurioHeaderToConfluentWire<R extends ConnectRecord<R>>
        implements Transformation<R> {

    @Override
    public R apply(R record) {
        byte[] payload = /* record value or key bytes */;
        Long id = /* read Apicurio ID header first (globalId by default) */;

        if (id != null) {
            // Same approach as the header deserializer:
            ByteBuffer out = ByteBuffer.allocate(5 + payload.length);
            out.put((byte) 0x00);
            out.putInt(id.intValue());
            out.put(payload);
            payload = out.array();
            // optionally strip apicurio.* headers
        } else if (/* payload.id.length is 8 or auto-detected 8-byte framing */) {
            // 0x00 + 4 zero bytes + 4-byte ID + body  →  0x00 + 4-byte ID + body
            ByteBuffer out = ByteBuffer.allocate(payload.length - 4);
            out.put((byte) 0x00);
            out.put(payload, 5, 4);
            out.put(payload, 9, payload.length - 9);
            payload = out.array();
        }
        // else already Confluent framing: pass through
        // Do not call any registry. The ID must already exist in Confluent after IMPORT.
        return /* record with rewritten value/key */;
    }

    public static class Value<R extends ConnectRecord<R>> extends ApicurioHeaderToConfluentWire<R> {}
    public static class Key<R extends ConnectRecord<R>> extends ApicurioHeaderToConfluentWire<R> {}
}
```

The following connector configuration is for header mode (Apicurio 2.x default):

```json
{
  "transforms": "headerToWire",
  "transforms.headerToWire.type": "com.example.ApicurioHeaderToConfluentWire$Value",
  "transforms.headerToWire.prefer.content.id": "false",
  "transforms.headerToWire.strip.apicurio.headers": "true"
}
```

Leave `prefer.content.id` as `false` for the 2.x serde default (`globalId`). Set it to `true` only if the producers used `USE_ID=contentId`. The following table describes the properties:

| Property | Default | Description |
|----------|---------|-------------|
| `prefer.content.id` | `false` | By default, the SMT uses `apicurio.value.globalId` and falls back to `contentId`. Set to `true` only for `USE_ID=contentId` producers. The value must match the ID type that you imported into Confluent. |
| `strip.apicurio.headers` | `true` | Removes the `apicurio.*` headers after the rewrite. |
| `content.id.header` | `apicurio.value.contentId` | The header name for `contentId`. |
| `global.id.header` | `apicurio.value.globalId` | The header name for `globalId`. |
| `applies.to` | `value` | Set to `value` or `key`. |
| `payload.id.length` | `4` | For records with the ID in the message body, set to `4` (pass through), `8` (rewrite an 8-byte ID to 4 bytes), or `auto`. |

##### Fix-and-republish on {{site.data.reuse.es_name}}
{: #header-wire-format-republish}

With this approach, a Kafka Streams or Kafka Connect job on {{site.data.reuse.es_name}} reads each record and writes it to a new topic. The job moves the schema ID from the Apicurio header (or the 8-byte payload prefix) into `0x00` followed by a 4-byte ID. Cluster Linking then replicates the new topic without an SMT.

Use this approach when you cannot attach an SMT and do not want a deserializer on every consumer. This approach requires an extra topic and job, creates new offsets, and requires all destination consumers to use the new topic name.

#### 8-byte payload (`ENABLE_HEADERS=false`)
{: #cutover-payload-8byte}

If your producers set `ENABLE_HEADERS=false` on the Apicurio 2.x serde, the schema ID is in the message body. This is not the library default. If even one such producer wrote to a topic, every consumer of that topic needs the record format fix described in this section.

A record on the topic has the following format:

```
byte[0]    = 0x00                         (magic byte, same as Confluent)
byte[1..4] = 0x00 0x00 0x00 0x00          (high 4 bytes of the 8-byte long)
byte[5..8] = actual schema ID (4 bytes)
byte[9..]  = Avro binary body
```

A Confluent consumer reads bytes `[1..4]` as schema ID `0` and fails. Schema ID `0` is never assigned, so if `bytes[1..4]` is `0`, the record always has an 8-byte Apicurio ID.

Use the following table to choose how to fix the record format:

| Situation | What to do |
|---|---|
| Cluster Linking (preferred) | Use the [payload deserializer](#payload-8byte-deserializer) on every consumer. |
| Confluent Replicator (or MirrorMaker 2) | Use the [SMT with `payload.id.length=8`](#payload-8byte-smt). |
| Stop writing 8-byte records early | Change the [producer configuration](#payload-8byte-producer-fix). You still need a deserializer or SMT for the records already on the topic. |

##### Payload deserializer
{: #payload-8byte-deserializer}

Implement the following class in your application. The class wraps the Confluent `KafkaAvroDeserializer`. Before it calls the Confluent deserializer, it rewrites an 8-byte Apicurio ID prefix to the 4-byte Confluent prefix. Set `schema.registry.url` to your Confluent Schema Registry.

```java
import io.confluent.kafka.serializers.KafkaAvroDeserializer;
import org.apache.kafka.common.serialization.Deserializer;
import java.nio.ByteBuffer;
import java.util.Map;

public class ApicurioPayloadToConfluentDeserializer implements Deserializer<Object> {

    private final KafkaAvroDeserializer inner = new KafkaAvroDeserializer();

    // Must forward configure; otherwise the inner deserializer has no schema.registry.url.
    @Override
    public void configure(Map<String, ?> configs, boolean isKey) {
        inner.configure(configs, isKey);
    }

    @Override
    public Object deserialize(String topic, byte[] data) {
        return inner.deserialize(topic, reframe(data));
    }

    @Override
    public void close() {
        inner.close();
    }

    static byte[] reframe(byte[] data) {
        if (data == null || data.length < 9 || data[0] != 0x00) {
            return data;
        }
        // 8-byte Apicurio framing: magic + 4 zero bytes + 4-byte ID + body
        int firstFour = ByteBuffer.wrap(data, 1, 4).getInt();
        if (firstFour != 0) {
            return data; // already Confluent 4-byte ID
        }
        ByteBuffer out = ByteBuffer.allocate(data.length - 4);
        out.put((byte) 0x00);
        out.put(data, 5, 4);                 // real schema ID
        out.put(data, 9, data.length - 9);   // Avro body
        return out.array();
    }
}
```

```java
props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
    "com.example.ApicurioPayloadToConfluentDeserializer"); // your package
props.put(KafkaAvroDeserializerConfig.SCHEMA_REGISTRY_URL_CONFIG,
    "https://schema-registry.confluent.svc:8081");
```

This change is temporary. After the 8-byte records expire (or, on compacted topics, after every key is rewritten), switch consumers to the standard `KafkaAvroDeserializer`.

Set the ccompat ID mode to match the `USE_ID` value that the producers used (`globalId` or `contentId`). For more information, see [before you begin](#before-you-begin).

##### Payload SMT (`payload.id.length=8`)
{: #payload-8byte-smt}

If you use Confluent Replicator or MirrorMaker 2, use the SMT template from [header mode](#header-wire-format-smt) and set `payload.id.length` to `8`:

```json
{
  "transforms": "payloadReframe",
  "transforms.payloadReframe.type": "com.example.ApicurioHeaderToConfluentWire$Value",
  "transforms.payloadReframe.payload.id.length": "8"
}
```

The SMT rewrites only the records that pass through the connector after you deploy it.

##### Stopping 8-byte payload records
{: #payload-8byte-producer-fix}

To make Apicurio 2.x producers write a 4-byte ID that Confluent can read, add the following property to the producer configuration:

```properties
apicurio.registry.id-handler=io.apicurio.registry.serde.Legacy4ByteIdHandler
```

Alternatively, set the property in code:

```java
// io.apicurio.registry.serde.SerdeConfig
props.put(SerdeConfig.ID_HANDLER, Legacy4ByteIdHandler.class.getName());
```

Add the property to the configuration that you pass to the serializer. The serde does not read environment variables.

Do not switch the producer to the Apicurio 3.x serde as part of this migration, because its defaults write a different ID type. For more information, see [known limitations](#known-limitations).

Records already on the topic still need the [payload deserializer](#payload-8byte-deserializer) or [payload SMT](#payload-8byte-smt) until they expire.

#### Already Confluent-compatible (URL change only)
{: #cutover-path-b}

This path applies to applications that already use `io.confluent:kafka-avro-serializer`, or that can switch to it before migration.

These applications already write the Confluent message format. Point the serializer at the Apicurio ccompat endpoint (`/apis/ccompat/v7`) before migration, and then at Confluent Schema Registry. Change only the URL and the credentials. Topics written this way need no custom deserializer after Cluster Linking.

Legacy ID mode affects every ccompat client. One schema has two IDs, `contentId` and `globalId`. Legacy ID mode sets which ID the ccompat endpoint returns, and every application that calls the endpoint gets the same ID, including these Confluent serde applications.

If you enable legacy ID mode so that native Apicurio producers export `globalId`, these clients also start receiving `globalId`. New registrations and lookups use `globalId`, but older records on the topic might still contain `contentId`. A consumer that looks up the old ID can fail.

Change the setting at the same time as you update every application that still uses `/apis/ccompat/v7`. Alternatively, move those applications to Confluent Schema Registry in the same period.

When you switch an application to Confluent Schema Registry, change the following settings:

| Setting | Before ({{site.data.reuse.es_name}}) | After (Confluent) |
|---|---|---|
| Registry URL | `https://<es-host>/apis/ccompat/v7` | `https://<confluent-sr>:<port>` |
| Auth credentials | {{site.data.reuse.es_name}} API key or SCRAM credentials | Confluent Schema Registry API key or mTLS certificate |
| CA certificate | {{site.data.reuse.es_name}} cluster CA | Confluent cluster CA |

The following example shows the same changes in the Java client configuration:

```java
// Before: {{site.data.reuse.es_name}}
props.put("schema.registry.url",
    "https://<es-host>/apis/ccompat/v7");
props.put("schema.registry.ssl.truststore.location", "<path-to-es-truststore.jks>");
props.put("schema.registry.ssl.truststore.password",  "<es-truststore-password>");
props.put("basic.auth.credentials.source",  "USER_INFO");
props.put("basic.auth.user.info", "apikey:<es-api-secret>");

// After: Confluent Schema Registry
props.put("schema.registry.url",
    "https://<confluent-sr-host>:<port>");
props.put("schema.registry.ssl.truststore.location", "<path-to-confluent-truststore.jks>");
props.put("schema.registry.ssl.truststore.password",  "<confluent-truststore-password>");
props.put("basic.auth.credentials.source",  "USER_INFO");
props.put("basic.auth.user.info", "<sr-api-key>:<sr-api-secret>");
```

The serializer class, topic name, Avro schema, and other Kafka configuration remain unchanged.

**Note:** If the topic also contains header-mode or 8-byte records, consumers of that topic need the deserializer from the matching path until those records expire.

#### Dependency changes
{: #cutover-dependencies}

For Java applications that use Maven, complete the following steps:

1. Add the `kafka-avro-serializer` dependency:

   ```xml
   <dependency>
     <groupId>io.confluent</groupId>
     <artifactId>kafka-avro-serializer</artifactId>
     <version>8.3.2</version>
   </dependency>
   ```

   The version `8.3.2` is an example. Use the `kafka-avro-serializer` version that matches your Confluent Platform release.

2. Add the Confluent Maven repository:

   ```xml
   <repository>
     <id>confluent</id>
     <url>https://packages.confluent.io/maven/</url>
   </repository>
   ```

**Note:** The custom deserializers and the Connect SMT in this step are templates that you implement in your own project. They are not a published IBM product library. Review and test them in a non-production environment before you use them.

#### Choosing how to fix the record format
{: #header-wire-format-choosing}

The following table compares the approaches for fixing the record format:

| Approach | Replication | Offsets | Consumer code changes | Best when |
|---|---|---|---|---|
| Header or payload deserializer | Cluster Linking (preferred) | Preserved | Yes, in every consumer. | You want the typical Confluent migration. |
| [Header](#header-wire-format-smt) or [payload](#payload-8byte-smt) SMT | Confluent Replicator (preferred Connect option) or MirrorMaker 2 | Translated, not preserved | No. Consumers use the standard deserializer. | You have many consumers, or you need to rewrite the records in Kafka Connect. |
| [Fix-and-republish](#header-wire-format-republish) | Cluster Linking on a new topic | Not preserved, because the records are in a new topic | No. Consumers must use the new topic name. | You cannot use an SMT and do not want a deserializer in every consumer. |

#### Cutover sequence
{: #cutover-sequence}

Cut over producers and consumers separately rather than all at once. Complete the following steps:

1. Confirm that every schema ID in the topic resolves in Confluent Schema Registry, as described in [step 3](#validate).

   Note which topics use header mode and which use 8-byte payload. For more information, see [identifying your record format](#cutover-identify).

   If you use a custom deserializer or a Connect SMT, test it in a non-production environment against a sample of records from each topic. Confirm that the records deserialize without errors and that each record resolves to the expected schema.

2. Point each consumer at the mirror topic and Confluent Schema Registry.

   Use the header deserializer, payload deserializer, or the standard `KafkaAvroDeserializer`, depending on your record format. For more information, see [identifying your record format](#cutover-identify).

   Producers keep writing to {{site.data.reuse.es_name}}, and Cluster Linking keeps mirroring.

3. Confirm that the consumer groups process records without deserialization errors. Monitor the lag and error rates.

4. Promote each mirror topic and switch its producers to Confluent.

   A mirror topic is read-only, so producers cannot write to it until you promote it. For each topic:

   1. Stop the producers that write to the topic on {{site.data.reuse.es_name}}.
   2. Wait until the mirror lag for the topic reaches `0`, so that every record is copied.
   3. Promote the mirror topic on the Confluent cluster. This stops mirroring for that topic and makes it writable.
      For more information, see [Mirror topics](https://docs.confluent.io/platform/current/multi-dc-deployments/cluster-linking/mirror-topics-cp.html){:target="_blank"} in the Confluent documentation.
   4. Start the producers against the Confluent cluster with the Confluent serde (`KafkaAvroSerializer`) and Confluent Schema Registry. New records use Confluent framing.

   Producers cannot write to the topic until you start them against the Confluent cluster, so plan a short write outage for each topic. Delete the cluster link only after you promote every mirror topic that uses it.

5. Replace the custom deserializers with `KafkaAvroDeserializer` after the header-mode or 8-byte records expire. On compacted topics, wait until every key is rewritten.

**Note:** If a producer registers a new schema version in Apicurio between export and cutover, re-export the subject and use [option A](#re-import) to append it to Confluent before that producer switches. Use [option B](#re-import) only for a full subject replacement.
