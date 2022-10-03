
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
Coralogix supports a variety of open standards, including [OpenTelemetry](https://opentelemetry.io/docs/).  OTel is a vendor-neutral open-source [observability](https://opentelemetry.io/docs/concepts/observability-primer/#what-is-observability) framework for instrumenting, generating, collecting, and exporting telemetry data such as [traces](https://opentelemetry.io/docs/concepts/observability-primer/#distributed-traces), [metrics](https://opentelemetry.io/docs/concepts/observability-primer/#reliability--metrics), [logs](https://opentelemetry.io/docs/concepts/observability-primer/#logs). As an industry-standard it is [natively supported by a number of vendors](https://opentelemetry.io/vendors).

# Prerequisites
1. [Sign up](https://signup.coralogix.com/#/) for a Coralogix account.
2. Access your Coralogix [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key).

3. Install [Kubernetes](https://kubernetes.io/).

4. Install [Helm](https://helm.sh/).

5. Install the Coralogix Helm chart repository.

```bash
helm repo add coralogix-charts-virtual https://cgx.jfrog.io/artifactory/coralogix-charts-virtual
```
In order to get the updated helm charts from the added repository, run: 

```bash
helm repo update
```

# Set Up

## Installation

1. 

https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/coralogixexporter

2. Add OpenTelemetry Helm repository.

https://github.com/open-telemetry/opentelemetry-helm-charts/blob/main/charts/opentelemetry-collector/values.yaml
1. [Install](https://github.com/coralogix/eng-integrations/blob/master/opel-agent/README.md) OTel.  

2. Create a new yaml file and include all of the environment variables inside.  

```bash
opentelemetry-collector:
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
  - name: CORALOGIX_ENDPOINT
    value: # Must be filled
```
3. Then run this command:

helm upgrade otel-coralogix-agent coralogix-charts-virtual/opentelemetry-coralogix \

```bash
  --install --namespace=<your-namespace> \
  --create-namespace \
  -f override.yaml
```
3. Send metrics to Coralogix.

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

# Troubleshooting
[Troubleshoot](https://docs.fluentd.org/deployment/trouble-shooting) any problems that may arise.

# References
https://github.com/coralogix/eng-integrations/blob/master/opel-agent/README.md

https://coralogix.atlassian.net/wiki/spaces/SE/pages/2674622465/Integration+OpenTelemetery+Collector+on+AWS+EKS

https://www.notion.so/coralogix/DNS-Endpoints-04e9de059ec74070bfbb1091bdf8e016

https://github.com/orgs/signalfx/repositories?type=all

