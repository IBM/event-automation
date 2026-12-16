---
title: "What's new"
excerpt: "Find out what is new in Event Processing."
categories: about
slug: whats-new
toc: true
---


## Update to Flink support policy
{: #update-to-flink-support-policy}

IBM's conditions of support for Apache Flink in {{site.data.reuse.ea_long}} has been expanded. For more information, see the [support policy statement]({{ '/support/support-policy/' | relative_url}}).







Find out what is new in {{site.data.reuse.ep_name}} version 1.5.x.

## Release {{site.data.reuse.ep_current_version}}
{: #release-156}

### Security and bug fixes
{: #security-and-bug-fixes-156}

{{site.data.reuse.ep_name}} release 1.5.6 contains security and bug fixes.


## Release 1.5.5
{: #release-155}


### Deduplicate node: export as SQL and directly migrate to Confluent Platform for Apache Flink
{: #deduplicate-ptf-sql-155}

The [deduplicate node](../../nodes/processornodes/#deduplicate) is reimplemented as a Process Table Function (PTF), a custom stateful function that is callable from SQL. This enables the following capabilities that were not available before 1.5.5:

- **Export as SQL**: Flows containing the deduplicate node can now be exported in the **SQL** format and deployed by using the [Flink SQL client](../../advanced/deploying-development) or the [Apache SQL Runner sample](../../advanced/deploying-production).
- **Direct migration to {{site.data.reuse.cpf_long}}**: Flows that contain the deduplicate node can be migrated directly to {{site.data.reuse.cpf_long}}. For more information, see [migrating flows to {{site.data.reuse.cpf_long}}](../../reference/migrate-to-confluent).

**Note:** Existing jobs that were deployed before 1.5.5 are not affected on upgrade and retain their application state. Only jobs deployed in 1.5.5 or later use the new deduplicate implementation.

### API enrichment node now uses the Apache Flink HTTP connector
{: #api-enrichment-flink-http-connector-155}

The [API enrichment node](../../nodes/enrichmentnode/#enrichment-from-an-api) now uses the official Apache Flink HTTP connector, replacing the previous community-maintained connector. The following aspects of the node have changed:

- The connector is an officially supported Apache Flink component.
- Request and response payloads use standard JSON.
- Literal values can be injected directly into query creator configuration.
- External API responses are mapped to event fields by using schema definitions.

### Documentation: Highlighting differences between versions
{: #documentation-highlighting-differences-between-versions-155}

Any difference in features or behavior introduced by {{site.data.reuse.ep_name}} 1.5.5 compared to 1.5.4 or earlier is highlighted in this documentation by using the following graphic: ![Event Processing 1.5.5 icon]({{ 'images' | relative_url }}/1.5.5.svg "In Event Processing 1.5.5 and later.")


### Security and bug fixes
{: #security-and-bug-fixes-155}

{{site.data.reuse.ep_name}} release 1.5.5 contains security and bug fixes.


## Release 1.5.4
{: #release-154}

### Event source node: Select topic from {{site.data.reuse.eem_name}}
{: #eem-integration}

In {{site.data.reuse.ep_name}} 1.5.4, you can discover and select topics directly from {{site.data.reuse.eem_name}} 11.8.0 and later, when you configure event source nodes. You can now connect more easily to virtual topics that are published and managed in {{site.data.reuse.eem_name}}.

To use this feature, [configure the {{site.data.reuse.eem_name}}](../../installing/configuring/#configuring-event-endpoint-management-integration) connection details in your {{site.data.reuse.ep_name}} instance, then follow the steps to configure your [event source node](../../nodes/eventnodes/#selecting-from-event-endpoint-management).


### UI enhancements: Enhanced landing page with flow management
{: #enhanced-home-page-flow-management}

{{site.data.reuse.ep_name}} 1.5.4 introduces an enhanced landing page with improved flow management capabilities:

- **Flow overview section**: displays total number of flows and number of flows in each status.
- **Flow filtering**: filter flows by status and running time to locate long-running flows.
- **Flow metrics**: expand individual flows to view detailed metrics such as running time, restart count, consumer lag, checkpoint duration, and checkpoint count.

For more information, see [managing flows](../../getting-started/canvas/#managing-flows).


### Run flow from time offset
{: #run-flow-from-time-offset}

{{site.data.reuse.ep_name}} 1.5.4 introduces the ability to start processing events from a time offset when running flows. You can replay events from a relative point in time, providing more flexibility in testing and debugging flows.

You can use the time offset when running flows to:

- Test flows with historical data without processing all events from the beginning.
- Debug issues that occurred at a specific time.
- Replay events from a known point in time for analysis.

For more information, see [running a flow](../../getting-started/canvas/#run-flow).


### Event activity metrics: Latest Flink watermark
{: #watermark-metrics}

{{site.data.reuse.ep_name}} 1.5.4 introduces an additional metric for event source and event destination nodes in the **Flow metrics > Event activity** tab.

You can now monitor the most recent watermark for all the event source and event destination nodes in your flow. These metrics provide insights into the temporal behavior of your flows and can be used to identify timing-related issues.

For more information, see [monitoring event activity](../../administering/flow-metrics#event-activity).

### Support for {{site.data.reuse.openshift}} 4.22
{: #support-for-openshift-422}

{{site.data.reuse.ep_name}} version 1.5.4 introduces [support]({{ 'support/matrix/#event-processing' | relative_url }}) for {{site.data.reuse.openshift}} 4.22.

### Apache Flink updated to 1.20.4
{: #apache-flink-updated-to-1204}

{{site.data.reuse.ibm_flink_operator}} version 1.5.4 update includes Apache Flink version 1.20.4. For more information about what changed in this release, see the [Apache Flink 1.20 release notes](https://nightlies.apache.org/flink/flink-docs-release-1.20/release-notes/flink-1.20/){:target="_blank"}.

Flink 1.20 is supported only for deploying Flink jobs outside the {{site.data.reuse.ep_name}} UI. The {{site.data.reuse.ep_name}} UI is not supported when running a Flink instance with Flink 1.20.

### Support for Kubernetes 1.34 and 1.35
{: #support-for-kubernetes-135}

{{site.data.reuse.ep_name}} version 1.5.4 introduces [support]({{ 'support/matrix/#event-processing' | relative_url }}) for Kubernetes platform versions 1.34 and 1.35 that support the Red Hat Universal Base Image (UBI) containers.

### Documentation: Highlighting differences between versions
{: #documentation-highlighting-differences-between-versions-154}

Any difference in features or behavior introduced by {{site.data.reuse.ep_name}} 1.5.4 compared to 1.5.3 or earlier is highlighted in this documentation by using the following graphic: ![Event Processing 1.5.4 icon]({{ 'images' | relative_url }}/1.5.4.svg "In Event Processing 1.5.4 and later.")

### Security and bug fixes
{: #security-and-bug-fixes-154}

{{site.data.reuse.ep_name}} release 1.5.4 contains security and bug fixes.


## Release 1.5.3
{: #release-153}

### Combine node: enhancements for mapping properties
{: #combine-node-enhancements}

{{site.data.reuse.ep_name}} 1.5.3 introduces usability enhancements for mapping properties in the combine node. You can now search properties in the reference input stream, clear all mappings, expand or collapse property groups, and undo or redo changes when working with complex schemas that contain many properties or nested structures.

For more information, see [combine node](../../nodes/processornodes/#combine).

### Monitoring event activity in running flows
{: #event-activity-metrics}

{{site.data.reuse.ep_name}} 1.5.3 introduces event activity metrics in the **Flow metrics** tab. You can now monitor detailed activity for event source and event destination nodes, including:

- Number of events sent or received by event source and event destination nodes
- Bytes read from event source nodes and bytes written to event destination nodes
- Message lag for event source nodes

These metrics provide deeper insights into the data flow through your event processing pipelines. You can use these insights to identify bottlenecks and optimize performance.

For more information, see [monitoring event activity](../../administering/flow-metrics#event-activity).

### Session cluster monitoring
{: #session-cluster-monitoring}

{{site.data.reuse.ep_name}} 1.5.3 introduces the **Session cluster** page for monitoring the health and capacity of the Flink session cluster that supports your authoring environment. This page provides real-time visibility into TaskManager resource utilization and cluster capacity:

- **TaskManager overview**: view the number of free processing slots and total TaskManagers in your session cluster.
- **Resource metrics**: monitor CPU load and memory usage for each TaskManager with visual indicators.
- **Slot allocation**: see how processing slots are distributed and utilized across TaskManagers.
- **Log downloads**: download logs from individual TaskManagers, all TaskManagers, JobManager, or all logs combined using the dropdown menu.

For more information, see [monitoring session cluster](../../administering/session-cluster/).

### Apache Flink updated to 2.2.1
{: #apache-flink-updated-to-221}

{{site.data.reuse.ibm_flink_operator}} version 1.5.3 update includes Apache Flink version 2.2.1. For more information about what changed in this release, see the [Apache Flink 2.2 release notes](https://nightlies.apache.org/flink/flink-docs-release-2.2/release-notes/flink-2.2/){:target="_blank"}.

Flink 1.20.3 is also supported, but only for deploying Flink jobs outside the {{site.data.reuse.ep_name}} UI.
The {{site.data.reuse.ep_name}} UI is not supported when running a Flink instance with Flink 1.20.3.


### Documentation: Highlighting differences between versions
{: #documentation-highlighting-differences-between-versions-153}

Any difference in features or behavior introduced by {{site.data.reuse.ep_name}} 1.5.3 compared to 1.5.2 or earlier is highlighted in this documentation by using the following graphic: ![Event Processing 1.5.3 icon]({{ 'images' | relative_url }}/1.5.3.svg "In Event Processing 1.5.3 and later.")

### Security and bug fixes
{: #security-and-bug-fixes-153}

{{site.data.reuse.ep_name}} release 1.5.3 contains security and bug fixes.


## Release 1.5.2
{: #release-152}


### User-defined functions (UDFs) in SQL processor nodes
{: #udfs-sql-processor-nodes}

{{site.data.reuse.ep_name}} 1.5.2 introduces support for user-defined functions (UDFs) in SQL processor nodes. You can use UDFs to extend the built-in functionality of Flink by writing custom logic in Java.

All UDFs available in Flink are supported. For more information, see [configuring UDFs](../../nodes/custom#using-udfs-in-sql-processor-nodes).

### Processor node: merge multiple input streams with the combine node
{: #combine-node}

{{site.data.reuse.ep_name}} version 1.5.2 introduces the **Combine** node to merge multiple event sources into a single unified event stream by mapping properties to a reference event source schema.

Unlike [joins](../../nodes/joins), the combine node does not correlate events across streams. Instead, it merges events from multiple sources with the same schema into a single stream, allowing downstream nodes to process them consistently.

For more information, see [combine node](../../nodes/processornodes/#combine).


### Metrics for monitoring running flows
{: #flow-metrics}

{{site.data.reuse.ep_name}} 1.5.2 introduces the **Flow metrics** tab where you can monitor the health and performance of running flows. The tab is available next to the **Output events** tab, and provides real-time insights into the current state of your flow including uptime, restarts, and checkpoint metrics.

For more information, see [monitoring flow metrics](../../administering/flow-metrics/).

### Documentation: Highlighting differences between versions
{: #documentation-highlighting-differences-between-versions-152}

Any difference in features or behavior introduced by {{site.data.reuse.ep_name}} 1.5.2 compared to 1.5.1 or earlier is highlighted in this documentation by using the following graphic: ![Event Processing 1.5.2 icon]({{ 'images' | relative_url }}/1.5.2.svg "In Event Processing 1.5.2 and later.")

### Security and bug fixes
{: #security-and-bug-fixes-152}

{{site.data.reuse.ep_name}} release 1.5.2 contains security and bug fixes.

## Release 1.5.1
{: #release-151}

### Additional outputs for conditional branching
{: #additional-outputs-for-conditional-branching}

{{site.data.reuse.ep_name}} version 1.5.1 introduces additional output support for the [Filter](../../nodes/processornodes/#filter) and [SQL Processor](../../nodes/custom/#sql-processor) nodes, enabling conditional branching with multiple output paths.

- **Filter node**: Configure an additional output to capture events that do not match the filter expression, enabling the use of both matched and unmatched events in downstream nodes for separate processing.
- **SQL Processor node**: Define multiple VIEW statements to create side outputs that split the processing logic and send different results to separate downstream nodes.

This feature provides greater flexibility in designing event processing flows with conditional logic and multiple processing paths.


### Automatic merge of public certificates to the custom truststore
{: #automatic-truststore-merge-for-ssl-connections}

In {{site.data.reuse.ep_name}} 1.5.1 and later, when you provide a custom truststore containing self-signed or internal CA certificates, public CA certificates are automatically added from the Java truststore to your custom truststore. This means that public CA certificates are maintained through regular Java version updates, and you are not required to manually add and update them. The truststore merge feature is enabled by default.

For more information, see [configuring SSL](../../installing/configuring/#configuring-ssl-for-api-server-database-and-schema-registry).

### Annotate on canvas with comments
{: #annotate-canvas-comments}

{{site.data.reuse.ep_name}} 1.5.1 introduces the commenting feature on the flow canvas. With comments, you can document your work directly on the canvas and collaborate with team members.

For more information, see [adding comments to your flow](../../getting-started/canvas/#adding-comments).


### Documentation: Highlighting differences between versions
{: #documentation-highlighting-differences-between-versions-151}

Any difference in features or behavior introduced by {{site.data.reuse.ep_name}} 1.5.1 compared to 1.5.0 or earlier is highlighted in this documentation by using the following graphic: ![Event Processing 1.5.1 icon]({{ 'images' | relative_url }}/1.5.1.svg "In Event Processing 1.5.1 and later.")

### Security and bug fixes
{: #security-and-bug-fixes-151}

{{site.data.reuse.ep_name}} release 1.5.1 contains security and bug fixes.

## Release 1.5.0
{: #release-150}

### Support for Apache Flink 2.2.0
{: #support-for-apache-flink-220}

{{site.data.reuse.ep_name}} 1.5.0 and later supports [Apache Flink 2.2.0](https://nightlies.apache.org/flink/flink-docs-release-2.2/release-notes/flink-2.2/){:target="_blank"} for both UI-based flows and for Flink jobs deployed outside the {{site.data.reuse.ep_name}} UI.

Flink 1.20.3 is also supported, but only for deploying Flink jobs outside the {{site.data.reuse.ep_name}} UI. This includes:

- [Testing jobs by using the Flink SQL client](../../advanced/deploying-development)
- [Deploying jobs by using the Apache SQL Runner sample](../../advanced/deploying-production)
- [Deploying customized jobs](../../advanced/deploying-customized)

The {{site.data.reuse.ep_name}} UI is not supported when running a Flink instance with Flink 1.20.3.

To use Flink 1.20.3 for deploying Flink jobs, you must configure the `FlinkDeployment` custom resource to prevent automatic version upgrades. For more information, see [upgrading](../../installing/upgrading#prerequisites).

### Support for {{site.data.reuse.openshift}} 4.21
{: #support-for-openshift-421}

{{site.data.reuse.ep_name}} version 1.5.0 introduces [support]({{ 'support/matrix/#event-processing' | relative_url }}) for {{site.data.reuse.openshift}} 4.21.


### Removal of support for {{site.data.reuse.openshift_short}} 4.15

{{site.data.reuse.ep_name}} 1.5.0 and later do not support {{site.data.reuse.openshift_short}} version 4.15. For more information about supported versions, see the [support matrix]({{ 'support/matrix/#event-processing' | relative_url }}).

### Removal of support for Kubernetes 1.25 and 1.26

{{site.data.reuse.ep_name}} 1.5.0 and later do not support Kubernetes versions 1.25 and 1.26. For more information about supported versions, see the [support matrix]({{ 'support/matrix/#event-processing' | relative_url }}).

### Security and bug fixes

{{site.data.reuse.ep_name}} release 1.5.0 and {{site.data.reuse.ibm_flink_operator}} version 1.5.0 contain security and bug fixes.

