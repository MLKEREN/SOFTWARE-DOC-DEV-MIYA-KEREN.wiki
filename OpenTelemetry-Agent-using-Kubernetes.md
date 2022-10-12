# OpenTelemetry Agent using Kubernetes

# Table of Contents
1. [Overview](#Overview)
2. [Prerequisites](#Prerequisites)
3. [Installation](#Installation)
4. [Validation](#Validation)
5. [Troubleshooting](#Troubleshooting)
6. [Dashboard, Rules, Alerts (Versioned)](#Dashboard,-Rules,-Alerts-(Versioned))
7. [Demo](#Demo)
8. [Troubleshooting](#Troubleshooting)
9. [Additional References](#Additional-References)

<!-- toc -->

# Overview
[OpenTelemetry](https://opentelemetry.io/docs/) is a vendor-neutral, open-source observability framework for instrumenting, generating, collecting and exporting telemetry data such as traces, metrics and logs. Use OTel's collection of APIs, SDKs and tools to collect and export observability data from your environment to Coralogix. 
[Compatible with every observability backend; you dont need to configure agents per backend.  It gives the client libraries to configure in order to generate data + collector - which gets data that client produces and sends to Coralogix.  Has advantages over sending data directly to Coralogix - sending batches, encryption.  Collector as middleman- recieves data and sends to Coralogix.  Collector runs on every node when using dameonset.

The following section shows you how to run the OTel Collector in Kubernetes to export your data to Coralogix.  It assumes that you have already [instrumented your application](https://opentelemetry.io/docs/concepts/instrumenting/) with OTel SDKs and set up a [receiver](https://github.com/open-telemetry/opentelemetry-collector/tree/main/receiver) for your data. 

# Prerequisites
1. [Sign up](https://signup.coralogix.com/#/) for a Coralogix account and access your [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key).

3. Install an open-source text editor such as [Atom](https://atom.io/), [Notepad++](https://notepad-plus-plus.org/downloads/) or [Sublime Text](https://www.sublimetext.com/download).

4. Install [Kubernetes](https://kubernetes.io/).  This should include installation of the command-line tool [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl), designed to operate on your Kubernetes cluster. 

5. Install and configure [Helm](https://helm.sh/). We suggest you use this [guide](https://helm.sh/docs/intro/using_helm/) to familiarize yourself with the basics of using Helm to manage packages on your Kubernetes cluster. 

# Installation

**1. Install the Coralogix Helm Chart Repository**

Install the Coralogix Helm chart repository, as per the instructions in the [OpenTelemetry Collector Helm chart](https://github.com/open-telemetry/opentelemetry-helm-charts/tree/main/charts/opentelemetry-collector):

```bash
helm repo add coralogix-charts-virtual https://cgx.jfrog.io/artifactory/coralogix-charts-virtual
```

**2. Update Helm Charts**

Update the Helm charts from the added repository: 

```bash
helm repo update
```

**3. Create a Secret Private Key**

Create a `secret` called `integrations-privatekey` with your Coralogix [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key) under a secret key called `PRIVATE_KEY`, inside the same namespace in which the helm chart is installed.

The secret key should read as follows:

```bash
kubectl create secret generic integrations-privatekey \
  -n <the-namespace-of-the-release> \
  --from-literal=PRIVATE_KEY=<private-key>
```
> **Hint**: If you are working in a default name space, insert the term "default".  To do so, copy/paste the above command in a new file, insert "default".  Recopy the entire command and paste into the default name space.  

> **Hint**: If you receive this error `zsh: parse error...`, ensure that all angle brackets have been deleted and rerun the command.

The created secret should look like this:

```yaml
apiVersion: v1
data:
  PRIVATE_KEY: <encrypted-private-key>
kind: Secret
metadata:
  name: integrations-privatekey
  namespace: <the-release-namespace>
type: Opaque 
```
> **Hint**: If you are interested in seeing the details of your `secret` called `integrations-privatekey`, run `kubectl get secret integrations-privatekey -o yaml`.

**4. Add OpenTelemetry Helm repository**

Add the OTel Helm Repository:

```bash
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
```

**5. Create YAML-Formatted File**

Create a new YAML-formatted file that defines certain [values for opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-helm-charts/blob/main/charts/opentelemetry-collector/values.yaml) to be used as an override file when installing the associated OTel collector chart.  

In order to send your data to Coralogix, you are **required** to declare particular variables into your template:`mode`, `extraEnvs` and `config`.

* `mode`: There are multiple ways to deploy the OpenTelemetry Collector in a Kubernetes infrastructure. Given its flexibility and resource optimization, the most common and recommended mode for deployment is **Daemonset**.  Alternative modes such as **Deployment** and **StatefulSet** should be used for small clusters with minimal resources.

* `extraEnvs`: Insert your Coralogix private key, as demonstrated in the example below. Insert APP_NAME of your choice, which should be identical to the Application name in the `config` section.

* `config`: You have the option of sending traces, metrics and / or logs to Coralogix.  The example below includes all three.  For each, you will need to include your Coralogix endpoint, as displayed in the table below, which derives from the cluster URL associated with your Coralogix account.  The example below adopts a EUROPE1 endpoint.  In addition, choose the Application and Subsystem names that suit you.

| **Region**     | **Traces Endpoint **                      | **Metrics Endpoint **                  |
|:-------------- |:---------------------------------------:  | :-----------------------------------   |
| USA1           | tracing-ingress.**coralogix.us**:9443     | otel-metrics.**coralogix.us**:443      |
| APAC1          | tracing-ingress.**app.coralogix.in**:9443 | otel-metrics.**coralogix.in**:443      |
| APAC2          | tracing-ingress.**coralogixsg.com**:9443  | otel-metrics.**coralogixsg.com**:443   | 
| EUROPE1        | tracing-ingress.**coralogix.com**:9443    | otel-metrics.**coralogix.com**:443     |
| EUROPE2        | tracing-ingress.**eu2.coralogix.com**:9443| otel-metrics.eu2.**coralogix.com**:443 |

```bash
mode: daemonset

extraEnvs:
  - name: CORALOGIX_PRIVATE_KEY
    valueFrom:
      secretKeyRef:
        name: integrations-privatekey
        key: PRIVATE_KEY
  - name: APP_NAME
    value: production # Can be any other static value
  - name: KUBE_NODE_NAME
    valueFrom:
      fieldRef:
        apiVersion: v1
        fieldPath: spec.nodeName
config:
  exporters:
    coralogix:
      # The Coralogix traces ingress endpoint
      traces:
        endpoint: "otel-traces.coralogix.com:443"
      metrics:
        endpoint: "otel-metrics.coralogix.com:443"
      logs:
        endpoint: "otel-logs.coralogix.com:443"
    
      # Traces, Metrics and Logs emitted by this OpenTelemetry exporter
      # should be tagged in Coralogix with the following application and subsystem names
      application_name: "Application"
      subsystem_name: "Subsystem"

      # (Optional) Timeout is the timeout for every attempt to send data to the backend.
      timeout: 30s
  service:
    pipelines:
      logs:
        exporters:
        - coralogix
      metrics:
        exporters:
        - coralogix
      traces:
        exporters:
        - coralogix
```
Save this file.

> **Note**: You now have the option of sending host metrics to Coralogix.  If client wants another receiver to export more metrics, may need to override the configuration.

**6. Install the Associated OpenTelemetry Chart**

Install the associated chart with the release name of your choice:

```bash
helm upgrade otel-coralogix-agent open-telemetry/opentelemetry-collector 
   --install --namespace=default
   --create-namespace 
 -f <insert full path of values yaml file here>
```
> **Hint**: Installing a new package requires two arguments: a release name that you pick and the name of the chart you want to install.  You may choose any name that suits you; the example above adopts the release name `otel-coralogix-agent`.

> **Hint**: The `upgrade` command will both install the Otel Chart, then upgrade it to the latest version.

# Validation

Following installation, expect Kubernetes to run a pod with the installation name, `otel-coralogix-agent` in the previous example.  In order to ensure that this is the case, run: 

```bash
kubetcl get pods
```

The pod should appear exactly once with the STATUS "Running."  If the STATUS is "Pending", rerun the command.  The AGE appearing should be the time that has elapsed since your last helm upgrade.  

> **Hint**: Rerun this command at any later stage of the installation as necessary.

# Dashboard, Rules, Alerts (Versioned)

# Demo

Once you have installed and deployed OTel agent, run a demo:

```bash
helm install my-otel-demo open-telemetry/opentelemetry-demo
```

# Troubleshooting
[Troubleshoot](https://docs.fluentd.org/deployment/trouble-shooting) any problems that may arise.

**1.  Running a Demo**

Once you have installed and deployed OTel agent, run a demo:

```bash
helm install my-otel-demo open-telemetry/opentelemetry-demo`
```

Deploy the frontend UI by running these commands:

```bash
kubectl port-forward svc/my-otel-demo-frontend 8080:8080
```

The helm list (or `helm ls`) function will show you a list of all deployed releases.

**2. Troubleshooting your OTel logs**

The default logging tool is the command `kubectl logs` for retrieving logs from a specific pod or container. Running this command with the `--follow` flag streams logs from the specified resource, allowing you to live tail its logs from your terminal.  In order to troubleshoot your OTel logs, run:

```bash
kubetcl get pods
```

Locate and copy the full name of the OTel collector agent in your list of pods.  The status of this pod should appear "Running".

```bash
kubetcl logs --follow <paste full name of opentelemtry collector agent pod here>`
```

# References
[Coralogix Github documentation](https://github.com/coralogix/eng-integrations/blob/master/opel-agent/README.md)

https://coralogix.atlassian.net/wiki/spaces/SE/pages/2674622465/Integration+OpenTelemetery+Collector+on+AWS+EKS

https://www.notion.so/coralogix/DNS-Endpoints-04e9de059ec74070bfbb1091bdf8e016

https://github.com/orgs/signalfx/repositories?type=all


https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/coralogixexporter
https://github.com/open-telemetry/opentelemetry-helm-charts/blob/main/charts/opentelemetry-collector/values.yamlInstall](https://github.com/coralogix/eng-integrations/blob/master/opel-agent/README.md) OTel.  


