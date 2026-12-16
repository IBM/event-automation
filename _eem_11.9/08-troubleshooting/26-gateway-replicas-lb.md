---
title: "Kafka clients fail when Event Gateway has multiple replicas"
excerpt: "Kafka client connections fail intermittently when an Event Gateway is deployed with 2 or more replicas."
categories: troubleshooting
slug: gateway-replicas-lb
toc: true
---

## Symptoms
{: #symptoms}

When an [operator-managed](../../installing/install-gateway#operator-managed-gateways) or [Kubernetes Deployment](../../installing/install-gateway#remote-gateways) {{site.data.reuse.egw}} is configured with 2 or more replicas, Kafka clients experience intermittent connection failures or produce/consume errors. The problem is most commonly observed with Java-based Kafka clients.

## Causes
{: #causes}

The {{site.data.reuse.egw}} requires that all TCP connections from a single Kafka client are routed to the same gateway pod. If the ingress controller in front of the gateway distributes connections across pods using a per-connection load balancing algorithm, connections from the same client can reach different gateway pods, causing failures.

This problem does not occur on {{site.data.reuse.openshift_short}}, where HAProxy routes in pass-through mode maintain connection affinity by default. On other Kubernetes platforms that use ingress-nginx, the default load balancing algorithm does not guarantee this behavior, and failures can occur when 2 or more replicas are running.

## Resolving the problem
{: #resolving-the-problem}

Configure your ingress controller to always route TCP connections from the same client IP address to the same gateway pod.

### ingress-nginx
{: #ingress-nginx}

Add the `nginx.ingress.kubernetes.io/upstream-hash-by` annotation to your gateway ingress to enable consistent hashing based on client IP address:

```yaml
nginx.ingress.kubernetes.io/upstream-hash-by: "$remote_addr"
```

For an operator-managed {{site.data.reuse.egw}}, add this annotation to the gateway endpoint in your `EventGateway` custom resource:

```yaml
apiVersion: events.ibm.com/v1beta1
kind: EventGateway
# ...
spec:
  # ...
  endpoints:
    - name: gateway
      host: <gateway hostname>
      annotations:
        nginx.ingress.kubernetes.io/upstream-hash-by: "$remote_addr"
```

For more information about overriding ingress annotations, see [Configuring ingress](../../installing/configuring#ingress-default-settings).

### Other ingress controllers
{: #other-ingress-controllers}

Refer to the documentation for your ingress controller and configure the equivalent source IP-based or sticky-session load balancing option so that all TCP connections from a single client IP address are forwarded to the same pod.
