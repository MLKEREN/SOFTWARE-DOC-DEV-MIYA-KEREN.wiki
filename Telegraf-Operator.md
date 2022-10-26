# Telegraf Operator

# Table of Contents
1. [Overview](#Overview)
2. [Prerequisites](#Prerequisites)
3. [Set Up](#Set-Up)
    1. [Installation](#Installation)
    2. [Configuration](#Configuration)
3. [Installation](#Installation)
4. [Configuration](#Configuration)
4. [Troubleshooting](#Troubleshooting)
5. [Additional References](#Additional-References)

<!-- toc -->

# Overview
[Telegraf Operator](https://www.influxdata.com/blog/expand-kubernetes-monitoring-telegraf-operator/) is an application designed to create and manage individual [Telegraf](https://www.influxdata.com/time-series-platform/telegraf/?utm_source=vendor&utm_medium=referral&utm_campaign=2021-09-23_blog_telegraf-operator_tns&utm_content=tns) instances in Kubernetes clusters. Use it to collect, process and aggregate metrics from applications in your Kubernetes cluster and send them to Coralogix.

Once installed, Telegraf Operator watches for pods deployed with a specific set of [pod annotations](https://github.com/influxdata/telegraf-operator#pod-level-annotations). The advantage of using Telegraf Operator is that you only have to define the input plugin configuration for Telegraf when creating the pod annotations. Telegraf Operator then sets the configuration for the entire cluster, avoiding the need to configure a metrics destination when deploying applications.

This guide shows you how to run Telegraf Operator in Kubernetes to export your data to Coralogix.  

# Prerequisites
1. [Sign up](https://signup.coralogix.com/#/) for a Coralogix account and access your [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key).

3. Install an open-source text editor such as [Visual Studio Code](https://code.visualstudio.com/download), [Atom](https://atom.io/), [Notepad++](https://notepad-plus-plus.org/downloads/) or [Sublime Text](https://www.sublimetext.com/download).  

4. Install [Kubernetes](https://kubernetes.io/).  This should include installation of the command-line tool [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl), designed to operate on your Kubernetes cluster. 

5. Install and configure [Helm](https://helm.sh/). We suggest you use this [guide](https://helm.sh/docs/intro/using_helm/) to familiarize yourself with the basics of using Helm to manage packages on your Kubernetes cluster. 

# Set Up

## Installation

**1. Add the Influxdata Helm Chart Repository**

Using your text editor, open a new terminal and install the Influxdata Helm chart repository: 

```bash
helm repo add influxdata https://helm.influxdata.com/
```

```bash
helm repo update
```
**2. Install Telegraf Operator**

Update the Helm chart from the added repository: 

```bash
helm upgrade --install telegraf-operator influxdata/telegraf-operator
```

# Configuration

**1. Create YAML-Formatted Override File**

Telegraf Operator allows you to configure how Telegraf sidecars send data using classes. You can create or modify existing classes using Helm values file, as shown in the example below.

In order to send your data to Coralogix, you are **required** to declare particular variables into your template:

* `service_address`: In order to send metrics to Coralogix, you will need to include your Coralogix endpoint, as displayed in the table below, which derives from the cluster URL associated with your Coralogix account.   

> > | **Region**     | **Metrics Endpoint **                 | 
> > |:-------------- |:---------------------------------------  
> > | USA1           | otel-metrics.**coralogix.us**:443     | 
> > | APAC1          | otel-metrics.**coralogix.in**:443     | 
> > | APAC2          | otel-metrics.**coralogixsg.com**:443  | 
> > | EUROPE1        | otel-metrics.**coralogix.com**:443    | 
> > | EUROPE2        | otel-metrics.eu2.**coralogix.com**:443| 

* `private_key`: Access your Coralogix [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key).

* `application` and `subsystem`: Choose the Application and Subsystem names that suit you or keep the default values provided in the example. Find out [more](link) about the importance of organizing your data with Coralogix using Application and Subsystem names.

```bash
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

Save this file.

**2. Apply the Configuration**

Apply the configuration by running the following command: 

```bash
helm upgrade --install telegraf-operator influxdata/telegraf-operator --values values.yaml 
```

# Validation

1. To test your configuration,  [deploy a Redis instance with Telegraf Operator annotations](https://github.com/influxdata/telegraf-operator#pod-level-annotations):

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

2. Query the monitored targets using PromQL sing PromQL in your Coralogix - Grafana dashboard.  A prerequisite for doing so is executing the [Grafana Dashboard setup](https://coralogix.com/blog/getting-started-with-grafana-dashboards-using-coralogix/).

3. Query the monitored targets using PromQL in your Coralogix - Grafana dashboard:

```bash
target_info
```

4. The query above should return metrics similar to the following:

```bash
target_info{__meta_applicationname="<redis-namespace>", __meta_subsystem="redis-0", cx_tenant_id="32680"}
```

5. To discover all Redis metrics, use the following PromQL:

```bash
{__meta_applicationname="<redis-namespace>", __meta_subsystem="redis-0"}
```

This should result in:

```
...
redis_total_connections_received{__meta_applicationname="<redis-namespace>, __meta_subsystem="redis-0", cx_tenant_id="32680", env="ci", host="redis-0", hostname="redis-0", namespace="<redis-namespace>", nodename="rock64-1", port="6379", replication_role="master", server="localhost", type="infra"}
```

## Additional References

[Github: Official Telegraf-Operator Documentation](https://github.com/influxdata/telegraf-operator)


Custom Application name

In Coralogix Application Name typically represents the environment name. You can map the Application Name differently if you have many Kubernetes clusters or some custom setup. The following example shows mapping application name to `production-$NAMESPACE` for Telegraf Operator deployed in the production Kubernetes cluster.

```
    infra: |
      [[outputs.opentelemetry]]
        [outputs.opentelemetry.coralogix]
          private_key = "<private-key>"
          application = "production-$NAMESPACE"
          subsystem = "$HOSTNAME"=
```