
# Open Telemetry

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

INTERNAL NOTE @GIL: This should be a separate tab on the webpage under the "Getting Started" Section.  Please remove this from the Amazon Kinesis section of the website.

3. [Install](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Installing-Helm-Chart-Repository) our Helm chart repository.

# Set Up

## Installation
1. [Install](https://github.com/coralogix/eng-integrations/blob/master/opel-agent/README.md) OTel.  

2. Send tracing to Coralogix.

3. Send metrics to Coralogix.

# Container Deployment

Use Fluentd to [deploy containers](https://docs.fluentd.org/container-deployment): 

* Use of the offical [Docker image](http://www.docker.com/).
* Implement a unified logging system for your [Docker containers](http://www.docker.com/).
* Deploy Fluentd [in Kubernetes](https://docs.fluentd.org/container-deployment/kubernetes) and extend the possibilities to have different destinations for your logs.

INTERNAL NOTE: @ Oded, what to do for other deployments?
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

https://www.notion.so/coralogix/DNS-Endpoints-04e9de059ec74070bfbb1091bdf8e016

https://github.com/orgs/signalfx/repositories?type=all

