---
title: "What's new"
excerpt: "Find out what is new in Event Streams."
categories: about
slug: whats-new
toc: true
---

Find out what is new in {{site.data.reuse.es_name}} version 12.2.x.

## Release 12.2.2

### Support for installing cluster-scoped resources separately
{: #support-for-installing-cluster-scoped-resources-separately}

{{site.data.reuse.es_name}} 12.2.2 supports management of cluster-scoped resources (Custom Resource Definitions and ClusterRoles) and namespace-scoped resources independently. For more information, see [installing the operator and cluster-scoped resources separately](../../installing/installing-on-kubernetes/#installing-by-using-separate-releases).

### Apicurio version updated to 3.1.7
{: #apicurio-version-updated-to-317}

{{site.data.reuse.es_name}} 12.2.2 includes Apicurio Registry version 3.1.7 for [managing schemas](../../schemas/overview/#schema-registry). For more information about client application requirements, see [prerequisites](../../installing/prerequisites#schema-requirements).

### Support for {{site.data.reuse.openshift}} 4.21
{: #support-for-openshift-421}

{{site.data.reuse.es_name}} version 12.2.2 introduces [support]({{ 'support/matrix/#event-streams' | relative_url }}) for {{site.data.reuse.openshift}} 4.21.

### Documentation: Highlighting differences between versions
{: #documentation-highlighting-differences-between-versions-1222}

Any difference in features or behavior introduced by {{site.data.reuse.es_name}} 12.2.2 compared to 12.2.1 or earlier is highlighted in this documentation by using the following graphic: ![Event Streams 12.2.2 icon]({{ 'images' | relative_url }}/12.2.2.svg "In Event Streams 12.2.2 and later.")

### Security and bug fixes
{: #security-and-bug-fixes-1222}

{{site.data.reuse.es_name}} release 12.2.2 contains security and bug fixes.

## Release 12.2.1

### Kafka version upgraded to 4.1.1
{: #kafka-version-upgraded-to-411}

{{site.data.reuse.es_name}} version 12.2.1 includes Kafka release 4.1.1, and supports the use of all Kafka interfaces.

### Apicurio version updated to 3.1.6
{: #apicurio-version-updated-to-316}

{{site.data.reuse.es_name}} 12.2.1 includes Apicurio Registry version 3.1.6 for [managing schemas](../../schemas/overview/#schema-registry). For more information about client application requirements, see [prerequisites](../../installing/prerequisites#schema-requirements).

### Security and bug fixes
{: #security-and-bug-fixes-1221}

{{site.data.reuse.es_name}} release 12.2.1 contains security and bug fixes.

## Release 12.2.0

### Support for auto-scaling Kafka brokers
{: #support-for-auto-scaling-kafka-brokers}

{{site.data.reuse.es_name}} 12.2.0 and later include support for automatic scaling of Kafka brokers. You can configure auto-scaling by creating a Kubernetes HorizontalPodAutoscaler (HPA), which dynamically adjusts the number of broker pods based on resource usage. Pairing this with Cruise Control enables topic partitions to rebalance when Kafka brokers are added or removed. For more information, see the [auto-scaling](../../administering/scaling/#auto-scaling-kafka-brokers) section.

### Collect producer metrics without the Kafka Proxy
{: #collect-producer-metrics-without-the-kafka-proxy}

In {{site.data.reuse.es_name}} release 12.2.0 and later, you can collect producer client metrics without depending on the Kafka Proxy. For more information, see [configuring](../../installing/configuring#enabling-collection-of-producer-metrics).

### Deprecation of the Kafka Proxy
{: #deprecation-of-the-kafka-proxy}

The Kafka Proxy is deprecated in {{site.data.reuse.es_name}} 12.2.0 and later. Existing connections use Kafka Proxy routes to ensure your applications can continue to access Kafka. For more information, see the [post-upgrade tasks](../../installing/upgrading#remove-kafka-proxy).

### Message browser requires authentication
{: #message-browser-requires-authentication}

In {{site.data.reuse.es_name}} 12.2.0 and later, UI authentication must be enabled to access the message browser, Producers dashboard, Monitoring dashboard, and certain {{site.data.reuse.cp4i}} features. This requirement also applies to deployments upgraded from earlier releases.

To use these features:

1. Enable authentication on at least one Kafka listener in `spec.strimziOverrides.kafka.listeners` of your `EventStreams` custom resource. For more information, see [Kafka access](../../installing/configuring#kafka-access).
2. Configure authentication for the UI and CLI, which requires Kafka authentication. For more information, see [configuring UI and CLI security](../../installing/configuring#configuring-ui-and-cli-security).

### Support for {{site.data.reuse.openshift}} 4.20
{: #support-for-openshift-420}

{{site.data.reuse.es_name}} version 12.2.0 introduces [support]({{ 'support/matrix/#event-streams' | relative_url }}) for {{site.data.reuse.openshift}} 4.20.


### Security and bug fixes
{: #security-and-bug-fixes-1220}

{{site.data.reuse.es_name}} release 12.2.0 contains security and bug fixes.
