---
title: "What's new"
excerpt: "Find out what is new in Event Streams."
categories: about
slug: whats-new
toc: true
---

Find out what is new in {{site.data.reuse.es_name}} version 13.2.x.

## Release {{site.data.reuse.es_current_version}}

### Removal of support for earlier OpenShift and other Kubernetes versions

{{site.data.reuse.es_name}} 13.2.0 and later cannot be installed on the following OpenShift and other Kubernetes versions:

- {{site.data.reuse.openshift}} versions earlier than 4.19
- Kubernetes versions earlier than 1.32

### Removal of support for Kaniko

Support for Kaniko is removed in {{site.data.reuse.es_name}} 13.2.0. Buildah is now the only tool that is used to build Kafka Connect images.

### Apicurio Registry version updated to 3.3.6

{{site.data.reuse.es_name}} 13.2.0 includes Apicurio Registry version 3.3.6 for [managing schemas](../../schemas/overview/#schema-registry). For more information about client application requirements, see [prerequisites](../../installing/prerequisites#schema-requirements).

### Security and bug fixes

{{site.data.reuse.es_name}} release 13.2.0 contains security and bug fixes.