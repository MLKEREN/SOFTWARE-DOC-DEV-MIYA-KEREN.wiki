# OpenTelemetry Agent using Kubernetes

# Table of Contents
1. [Overview](#Overview)
2. [Prerequisites](#Prerequisites)
3. [Set Up](#Set-Up)
    1. [Installation](#Installation)
    2. [Configuration](#Configuration)
5. [Supported Deployments](#Supported-Deployments)
6. [Validation](#Validation)
6. [Troubleshooting](#Troubleshooting)
7. [Dashboard, Rules, Alerts (Versioned)](Dashboard,-Rules,-Alerts-(Versioned))
8. [Demo](Demo)
9. [Additional References](Additional-References)

<!-- toc -->

# Overview
[OpenTelemetry](https://opentelemetry.io/docs/) is a vendor-neutral open-source observability framework for instrumenting, generating, collecting and exporting telemetry data such as traces, metrics and logs. Use OpenTelemetry’s collection of APIs, SDKs and tools to collect and export observability data from your environment to Coralogix.

The following section shows you how to run the OpenTelemetry Collector in Kubernetes to export your data to Coralogix.  It assumes that you have already [instrumented your application](https://opentelemetry.io/docs/concepts/instrumenting/) with OpenTelemetry SDKs and set up a [receiver](https://github.com/open-telemetry/opentelemetry-collector/tree/main/receiver) for your data. 

# Prerequisites
1. [Sign up](https://signup.coralogix.com/#/) for a Coralogix account and access your [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key).

3. Install an open-source text editor such as [Atom](https://atom.io/), [Notepad++](https://notepad-plus-plus.org/downloads/) or [Sublime Text](https://www.sublimetext.com/download).

4. Install [Kubernetes](https://kubernetes.io/).  This should include installation of the command-line tool [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl), designed to operate on your Kubernetes cluster. 

5. Install and configure [Helm](https://helm.sh/). We suggest you use this [guide](https://helm.sh/docs/intro/using_helm/) to familiarize yourself with the basics of using Helm to manage packages on your Kubernetes cluster. 

# Set Up

## Installation

**1. Install the Coralogix Helm chart repository**

Install the Coralogix Helm chart repository, as per the instructions in the [OpenTelemetry Collector Helm chart](https://github.com/open-telemetry/opentelemetry-helm-charts/tree/main/charts/opentelemetry-collector).

```bash
helm repo add coralogix-charts-virtual https://cgx.jfrog.io/artifactory/coralogix-charts-virtual
```

**2. Update Helm charts**

In order to get the updated Helm charts from the added repository, run: 

```bash
helm repo update
```

**3. Create a secret private key**

Create a `secret` called `integrations-privatekey` with your Coralogix [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key) under a secret key called `PRIVATE_KEY`, inside the same namespace in which the helm chart is installed.

The secret key should read as follows:

```bash
kubectl create secret generic integrations-privatekey \
  -n <the-namespace-of-the-release> \
  --from-literal=PRIVATE_KEY=<private-key>
```
> **Hint**: If you are working in a default name space, insert the term "default".  To do so, copy/paste the above command in a new file, insert "default".  Recopy the entire command and paste into the default name space.  

> **Hint**: If you receive this error `zsh: parse error near `\n`, ensure that angle brackets have been deleted and rerun the command.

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

In order to add the OTel Helm repository, run the following command:

```bash
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
```
**5. Install the associated chart**

Install the associated chart with the release name of your choice.  The example below employs the release name `my-opentelemetry-collector`.

```bash
helm install my-opentelemetry-collector open-telemetry/opentelemetry-collector
```
> **Hint**: Installing a new package requires two arguments: a release name that you pick and the name of the chart you want to install.  You may choose any name that suits you; the example above adopts the release name `my-opentelemetry-collector`.

**6. Verifying Installation**

We should now expect Kubernetes to run a pod with the installation name, in this case 'my-opentelemetry-collector'.  In order to ensure that this is the case, run: 

`kubetcl get pods`

The pod should appear exactly once with the STATUS "Running."  If the STATUS is "Pending", rerun the command.  The AGE appearing should be the time that has elapsed since your last helm upgrade.  

> **Hint**: Rerun this command at any later stage of the installation as necessary.

**4. Override the OTEL chart’s defaults**

Create a new YAML-formatted file that defines certain [values for opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-helm-charts/blob/main/charts/opentelemetry-collector/values.yaml).  In order to send your data to Coralogix, you are **required** to declare particular variables into your template - `mode`, `extraEnvs`, `config`.

> **Note**: `mode`: There are multiple ways to deploy the OpenTelemetry Collector in a Kubernetes infrastructure. Given its flexibility and resource optimization, the most common and recommended mode for deployment is **Daemonset**.  Alternative modes such as **Deployment** and **StatefulSet** should be used for small clusters with minimal resources.

> **Note**: `config`: You have the option of sending traces, metrics and / or logs to Coralogix.  The example below includes all three.  For each, you will need to include the [Coraglogix endpoint](https://github.com/coralogix/eng-integrations/tree/master/opel-agent), which is based on your Coralogix account domain.  The example below adopts a EUROPE1 endpoint. Choose the Application and Subsystem names that suit you.

```bash
mode: daemonset

extraEnvs:
  - name: CORALOGIX_PRIVATE_KEY
    valueFrom:
      secretKeyRef:
        name: integrations-privatekey
        key: PRIVATE_KEY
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

**5. Deploy OpenTelemetry Collector **

Deploy OTel Collector using the inputed values:

```bash
helm upgrade otel-coralogix-agent open-telemetry/opentelemetry-collector 
   --install --namespace=default
   --create-namespace 
 -f <insert full path of values yaml file here>
```
# Deployment

There are multiple ways to deploy the OpenTelemetry Collector in a Kubernetes infrastructure. The most common and recommended way is by using a Daemonset.

INTERNAL NOTE: @ Oded, do we deal with deployment here?  And if so, what to do for other deployments?
- **containers:** docker | kubernetes
- **serverless:** lambda
- **virtual machine:** OVA | packer

# Validation

INTERNAL NOTE - @ODED, not sure what to do here
- validate metrics to compare input/outputs
- validate configuration, including supported images
- send demo traffic- **cloud:** terraform | AWS cf | Azure rm | GCP dm

# Dashboard, Rules, Alerts (Versioned)

# Demo

Once you have installed and deployed OTel agent, run a demo:

`helm install my-otel-demo open-telemetry/opentelemetry-demo`

# Troubleshooting
[Troubleshoot](https://docs.fluentd.org/deployment/trouble-shooting) any problems that may arise.

1.  Running a Demo

Once you have installed and deployed OTel agent, run a demo:

`helm install my-otel-demo open-telemetry/opentelemetry-demo`

Deploy the frontend UI by running these commands:

`kubectl port-forward svc/my-otel-demo-frontend 8080:8080`

The helm list (or `helm ls`) function will show you a list of all deployed releases.

2. Troubleshooting your OTel logs

The default logging tool is the command `kubectl logs` for retrieving logs from a specific pod or container. Running this command with the `--follow` flag streams logs from the specified resource, allowing you to live tail its logs from your terminal.  In order to troubleshoot your OTel logs, run:

`kubetcl get pods`

Locate and copy the full name of the opentelemtry collector agent in your list of pods.  The status of this pod should appear "Running".

`kubetcl logs --follow <paste full name of opentelemtry collector agent pod here>`

# References
https://github.com/coralogix/eng-integrations/blob/master/opel-agent/README.md

https://coralogix.atlassian.net/wiki/spaces/SE/pages/2674622465/Integration+OpenTelemetery+Collector+on+AWS+EKS

https://www.notion.so/coralogix/DNS-Endpoints-04e9de059ec74070bfbb1091bdf8e016

https://github.com/orgs/signalfx/repositories?type=all


https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/coralogixexporter
https://github.com/open-telemetry/opentelemetry-helm-charts/blob/main/charts/opentelemetry-collector/values.yamlInstall](https://github.com/coralogix/eng-integrations/blob/master/opel-agent/README.md) OTel.  


