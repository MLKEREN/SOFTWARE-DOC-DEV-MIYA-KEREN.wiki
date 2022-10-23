# Telegraf Operator

# Table of Contents
1. [Overview](#Overview)
2. [Prerequisites](#Prerequisites)
3. [Installation](#Installation)
4. [Configuration](#Configuration)
4. [Troubleshooting](#Troubleshooting)
5. [Additional References](#Additional-References)

<!-- toc -->

# Overview
Telegraf Operator is an application designed to create and manage individual [Telegraf](https://www.influxdata.com/time-series-platform/telegraf/?utm_source=vendor&utm_medium=referral&utm_campaign=2021-09-23_blog_telegraf-operator_tns&utm_content=tns) instances in Kubernetes clusters. Use it to collect, process and aggregate metrics from applications in your Kubernetes cluster and send them to Coralogix.

See our [Coralogix blog](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Blog:-OpenTelemetry) for more information on how Telegraf Operator can work for you.

This guide shows you how to run Telegraf Operator in Kubernetes to export your data to Coralogix.  It assumes that you have already...

# Prerequisites
1. [Sign up](https://signup.coralogix.com/#/) for a Coralogix account and access your [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key).

3. Install an open-source text editor such as [Visual Studio Code](https://code.visualstudio.com/download), [Atom](https://atom.io/), [Notepad++](https://notepad-plus-plus.org/downloads/) or [Sublime Text](https://www.sublimetext.com/download).  

4. Install [Kubernetes](https://kubernetes.io/).  This should include installation of the command-line tool [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl), designed to operate on your Kubernetes cluster. 

5. Install and configure [Helm](https://helm.sh/). We suggest you use this [guide](https://helm.sh/docs/intro/using_helm/) to familiarize yourself with the basics of using Helm to manage packages on your Kubernetes cluster. 

# Installation

**1. Install Telegraf Operator by Adding Influxdata Helm Chart Repository**

Using your text editor, open a new terminal and install Telegraf Operator using Influxdata Helm charts. Run the following command:

```bash
helm repo add influxdata https://helm.influxdata.com/
```

**2. Update Helm Chart**

Update the Helm charts from the added repository: 

```bash
helm upgrade --install telegraf-operator influxdata/telegraf-operator
```

# Configuration

**1. Create a Secret Private Key**

Create a `secret` called `integrations-privatekey` with your Coralogix [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key) under a secret key called `PRIVATE_KEY`, **inside the same namespace in which the helm chart is installed**.

The secret key should read as follows:

```bash
kubectl create secret generic integrations-privatekey -n <the-namespace-of-the-release> --from-literal=PRIVATE_KEY=<private-key>
```

If you are working in a default name space, insert the term "default" in the above command.  To do so, copy/paste the above command in a new file, insert "default".  Recopy the entire command and paste into the default name space.  Ensure that all angle brackets **<>** have been deleted.  

> **Troubleshooting:**: What happens if I receive the following error when I create my `secret`?  
> <img width="1024" alt="Screen Shot 2022-10-23 at 9 05 37" src="https://user-images.githubusercontent.com/101467531/197376874-ff2c0a38-d322-456c-ba44-cce7abe6d3de.png">


> **Hint**: If you are interested in seeing the details of your `secret` called `integrations-privatekey`, run:
> ```bash
> kubectl get secret integrations-privatekey -o yaml -n <namespace>
> ```
> The created secret should look like this:
> ```yaml
> apiVersion: v1
> data:
>   PRIVATE_KEY: <encrypted-private-key>
> kind: Secret
> metadata:
>   name: integrations-privatekey
>   namespace: <the-release-namespace>
> type: Opaque 
> ```

**2. Create YAML-Formatted Override File**

Telegraf Operator allows you to configure how Telegraf sidecars send data using classes. You can create or modify existing classes using Helm values file. The following example configures the `infra` class to send data to Coralogix.

In order to send your data to Coralogix, you are **required** to declare particular variables into your template:

values.yaml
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
* sidecarImage: "docker.io/library/telegraf:1.24.2"

* secretName: "telegraf-operator-classes"

* default: "infra"

infra:
* `service_address`: In order to send metrics to Coralogix, you will need to include your Coralogix endpoint, as displayed in the table below, which derives from the cluster URL associated with your Coralogix account.  

> > | **Region**     | **Traces Endpoint **                      | **Metrics Endpoint **                  |
> > |:-------------- |:---------------------------------------   | :-----------------------------------   |
> > | USA1           | tracing-ingress.**coralogix.us**:9443     | otel-metrics.**coralogix.us**:443      |
> > | APAC1          | tracing-ingress.**app.coralogix.in**:9443 | otel-metrics.**coralogix.in**:443      |
> > | APAC2          | tracing-ingress.**coralogixsg.com**:9443  | otel-metrics.**coralogixsg.com**:443   | 
> > | EUROPE1        | tracing-ingress.**coralogix.com**:9443    | otel-metrics.**coralogix.com**:443     |
> > | EUROPE2        | tracing-ingress.**eu2.coralogix.com**:9443| otel-metrics.eu2.**coralogix.com**:443 |

The example below adopts a EUROPE1 endpoint.  

* `compression` = "gzip"
        [outputs.opentelemetry.coralogix]
          private_key = "<private_key>"
          application = "$NAMESPACE"
          subsystem = "$HOSTNAME"

* private_key:

* `application` and `subsystem`: Choose the Application and Subsystem names that suit you or keep the default values provided in the example. Find out [more](link) about the importance of organizing your data with Coralogix using Application and Subsystem names.

values.yaml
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