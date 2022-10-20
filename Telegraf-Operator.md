# Telegraf Operator

Telegraf Operator helps monitor applications on Kubernetes using Telegraf. Coralogix supports
Telegraf is detailed as "The plugin-driven server agent for collecting & reporting metrics". It is an agent for collecting, processing, aggregating, and writing metrics. Design goals are to have a minimal memory footprint with a plugin system so that developers in the community can easily add support for collecting metrics.

# Prerequisites

You need to have Telegraf Operator installed. You can install Telegraf Operator using Influxdata Helm Charts. For example:

```
helm repo add influxdata https://helm.influxdata.com/
helm upgrade --install telegraf-operator influxdata/telegraf-operator
```

# Configuration

Telegraf Operator allows you to configure how Telegraf sidecars send data using classes. You can create or modify existing classes using Helm values file. The following example configures the infra class to send data to Coralogix.

values.yaml
```
image:
 # 
  sidecarImage: "docker.io/library/telegraf:1.24.2"
classes:
  secretName: "telegraf-operator-classes"
  default: "infra"
  data:
    infra: |
      [[outputs.opentelemetry]]
        service_address = "<yourclusterURL>:443"
        compression = "gzip"
        [outputs.opentelemetry.coralogix]
          private_key = "<private_key>"
          application = "$NAMESPACE"
          subsystem = "$HOSTNAME"
      [global_tags]
        env = "ci"
        hostname = "$HOSTNAME"
        nodename = "$NODENAME"
        namespace = "$NAMESPACE"
        type = "infra"
```
 
You can apply the configuration using:

```
helm upgrade --install telegraf-operator influxdata/telegraf-operator --values values.yaml 
```

In the above configuration, we map the Coralogix Application name to the monitored applications Namespace and Subsystem to the name of the application.

TODO: table with coralogix urls here.

# Testing the Configuration

To test the configuration above, you can deploy a Redis instance with Telegraf Operator annotations. For example:

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
spec:
  selector:
    matchLabels:
      app: redis
  serviceName: redis
  template:
    metadata:
      labels:
        app: redis
      annotations:
        telegraf.influxdata.com/inputs: |+
          [[inputs.redis]]
            servers = ["tcp://localhost:6379"]
        telegraf.influxdata.com/class: infra
        telegraf.influxdata.com/env-fieldref-NAMESPACE: metadata.namespace
    spec:
      containers:
      - name: redis
        image: redis:alpine3.16
```

Then in Coralogix Grafana, you can query the monitored targets using PromQL:

```
target_info
```

The query above should return metrics similar to the following:

```
target_info{__meta_applicationname="<redis-namespace>", __meta_subsystem="redis-0", cx_tenant_id="32680"}
```

To discover all Redis metrics, you can use the following PromQL:
```
{__meta_applicationname="<redis-namespace>", __meta_subsystem="redis-0"}
```

Which results in:

```
...
redis_total_connections_received{__meta_applicationname="<redis-namespace>, __meta_subsystem="redis-0", cx_tenant_id="32680", env="ci", host="redis-0", hostname="redis-0", namespace="<redis-namespace>", nodename="rock64-1", port="6379", replication_role="master", server="localhost", type="infra"}
```

## Custom Application name

In Coralogix Application Name typically represents the environment name. You can map the Application Name differently if you have many Kubernetes clusters or some custom setup. The following example shows mapping application name to `production-$NAMESPACE` for Telegraf Operator deployed in the production Kubernetes cluster.

```
    infra: |
      [[outputs.opentelemetry]]
        [outputs.opentelemetry.coralogix]
          private_key = "<private-key>"
          application = "production-$NAMESPACE"
          subsystem = "$HOSTNAME"=
```