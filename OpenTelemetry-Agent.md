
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
1. [Install](https://docs.fluentd.org/installation) Fluentd.  

Installations by RPM Package (Red Had Linux), DEB Package (Debian, Ubuntu), .dmg Package (MacOs), .msi Installer (Windows) should first install the `td-agent` rpm package, the stable Fluentd distribution package maintained by [Treasure Data, Inc](http://www.treasuredata.com/).

Use curl to install the `td-agent`.

<img width="714" alt="Screen Shot 2022-09-19 at 10 22 32" src="https://user-images.githubusercontent.com/101467531/190968057-7d4657a4-0320-4709-825a-21cb65da66fa.png">

2. Validate that the td-agent service is installed and operating as expected.

<img width="713" alt="Screen Shot 2022-09-19 at 9 19 12" src="https://user-images.githubusercontent.com/101467531/190959624-25a71e56-7cf2-4536-8a37-c2964b23bcfd.png">

## Configuration
This section shows you how to create a Fluentd configuration file with Coralogix as your destination. The configuration file allows the user to control the input and output behavior of Fluentd by selecting input and output plugins and specifying the plugin parameters. The file is required for Fluentd to operate properly.

Create a Fluentd [configuration file](https://docs.fluentd.org/configuration).

1. **`source`**

Fluentd input sources are enabled by selecting and configuring the desired input plugins using **source** directives. Fluentd standard input plugins include [`http`](https://docs.fluentd.org/input/http), which we **highly recommend** for its flexibility. Each **source** directive must include a `@type` parameter to specify the input plugin to use. 

The example below collects all log files from the /var/log/ path using the `in_tail` input plugin allows Fluentd to read events from the tail of text files and using the `multiline` [parser plugin](https://docs.fluentd.org/parser).

<img width="689" alt="Screen Shot 2022-09-19 at 9 14 37" src="https://user-images.githubusercontent.com/101467531/190959735-865fb915-a072-437c-9fff-9ca64c7dc015.png">

2. **`match`**

The `match` directive enable you to look for events with matching tags and process them. The most common use of the `match` directive is to output events **output plugins** to other systems such as Coralogix.

The example below sets Coralogix as an output using the [URL of relevance](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/URL) for Coralogix, as well as a [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key).

<img width="688" alt="Screen Shot 2022-09-19 at 9 23 03" src="https://user-images.githubusercontent.com/101467531/190960501-e1b0e629-5d87-4b8f-b13e-19f55b8eb39a.png">

3. **`filter`**

The `filter` directive allows you to organize your data and append the necessary metadata fields that Coralogix is expecting to receive.  The example below adds standard 'record_transformer'.  It also includes **application** and **subsystem** names, a **requirement** for analyzing your data with Coralogix. It structures logs using [JSON](https://coralogix.com/blog/json-logging-why-how-what-tips/), which we **highly recommend**. Computer name and timestamp additions are optional.   

<img width="688" alt="Screen Shot 2022-09-19 at 10 33 50" src="https://user-images.githubusercontent.com/101467531/190969926-670601b2-7b6c-4410-9bb1-788fc8453ac0.png">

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
https://github.com/coralogix/eng-integrations/tree/master/fluentd

https://www.notion.so/coralogix/DNS-Endpoints-04e9de059ec74070bfbb1091bdf8e016

https://github.com/orgs/signalfx/repositories?type=all


No file chosen
Attach files by dragging & dropping, selecting or pasting them.
Styling with Markdown is supported
Edit message
Write a small message here explaining this change. (Optional)
Footer
© 2022 GitHub, Inc.
Footer navigation
Terms
Privacy
Security
Status
Docs
Contact GitHub
Pricing
API
Training
Blog
About
Editing Fluentd · MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN [Wiki](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki)