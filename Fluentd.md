# Fluentd
### Supported OS: linux | windows | macos integration v2.1.0

# Table of Contents
1. [Overview](#Overview)
2. [Benefits](#Benefits)
3. [Prerequisites](#Prerequisites)
4. [Set Up](#Set-Up)
    1. [Installation](#Installation)
    2. [Configuration](#Configuration)
5. [Supported Deployments](#Supported-Deployments)
6. [References](#References)

<!-- toc -->

# Overview
[Fluentd](https://www.fluentd.org/) is a fully open source data collector, allowing unified data collection and consumption for better use and understanding. 

# Benefits
Use Fluentd to:

* Unify all facets of processing log data across multiple sources and destinations. 
* Filter your logs for specific phrases like "error", "exception", etc. and have the plugin report metrics whenever any of those phrases is present in a log stream.
* Reliably and efficiently transfer your unified logging to Coralogix using plugins.

# Prerequisites
1. [Sign up](https://signup.coralogix.com/#/) for a Coralogix account.
2. Access your Coralogix [private key](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Coralogix-Private-Key).
INTERNAL NOTE @GIL: This should be a separate tab on the webpage under the "Getting Started" Section.  Please remove this from the Amazon Kinesis section of the website.
3. Ensure that your environment is [properly set up](https://docs.fluentd.org/installation/before-install) to avoid any inconsistencies at a later stage.

# Set Up

## Installation
1. [Install](https://docs.fluentd.org/installation) Fluentd.  

> Installations by RPM Package (Red Had Linux), DEB Package (Debian, Ubuntu), .dmg Package (MacOs), .msi Installer (Windows) should first install, the `td-agent` rpm package, the stable Fluentd distribution package maintained by [Treasure Data, Inc](http://www.treasuredata.com/).

2. Validate that the td-agent service is installed and operating as expected.

`# start the service`

`service td-agent start`

`# check the service status`

`service td-agent status`

`# stop the service`

`service td-agent stop`

## Configuration
This section shows how to create a Fluentd configuration file with Coralogix as your destination. The configuration file allows the user to control the input and output behavior of Fluentd by selecting input and output plugins and specifying the plugin parameters. The file is required for Fluentd to operate properly.

**Create a Fluentd [configuration file](https://docs.fluentd.org/configuration).**. MK START HERE

1. 

# Supported Deployments
- **cloud:** terraform | AWS cf | Azure rm | GCP dm
- **containers:** docker | kubernetes
- **serverless:** lambda
- **virtual machine:** OVA | packer

**Validation**

- validate metrics to compare input/outputs
- validate configuration, including supported images
- send demo tr**Supported deployments: each of those deployments need to be created**

- **cloud:** terraform | AWS cf | Azure rm | GCP dm
- **containers:** docker | kubernetes
- **serverless:** lambda
- **virtual machine:** OVA | packer

**Validation**

- validate metrics to compare input/outputs
- validate configuration, including supported images
- send demo traffic

**Troubleshooting**

**Dashboard, Rules, Alerts (Versioned)**

**Demo** **(Optional)** - ****instrumentation examples affic

**Troubleshooting**

**Dashboard, Rules, Alerts (Versioned)**

**Demo** **(Optional)** - ****instrumentation examples 

 Amazon Kinesis Data Firehouse
_Use Amazon Kinesis Data Firehouse to easily capture, transform and deliver streaming data to Coralogix_

# Table of Contents
1. [About](#About)
2. [Benefits](#Benefits)
3. [Pricing](#Pricing)
4. [Prerequisites](#Prerequisites)
5. [Configuration](#Configuration)
6. [Log Formatting](#Log-Formatting)

<!-- toc -->

# About
As an [AWS Partner Network (APN) Advanced Technology Partner](https://aws.amazon.com/partners/work-with-partners/) with AWS Competencies in DevOps, we highly recommend using our services with the support of [Amazon Kinesis Data Firehose](https://aws.amazon.com/kinesis/data-firehose/). Amazon Kinesis Data Firehose is a fully managed service for delivering real-time streaming data to multiple data destinations, including Coralogix. You can use this service to easily transform logs and metrics to Coralogix through [CloudWatch](https://docs.aws.amazon.com/cloudwatch/index.html) or [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-working-with-log-files.html) without the need for structuring.

# Benefits
Enjoy the benefits of Amazon Kinesis Data Firehouse:
* Easily capture, transform and load streaming data without writing applications or managing resources.
* Enjoy built-in, fully managed error handling, transformation, conversion, aggregation and compression functionality.
* Benefit from unlimited delivery streaming of logs and metrics to Coralogix from multiple AWS services.
* Automatically provision and scale compute, memory, and network resources without ongoing administration.
* Save time with minimum maintenance and flawless integration.

# Pricing
With Amazon Kinesis Firehose, [pricing](https://aws.amazon.com/kinesis/data-firehose/pricing/?nc=sn&loc=3) is determined by the volume of data you ingest into the service. There are no set up fees or upfront commitments. There are four types of on demand usage with Kinesis Data Firehose: ingestion, format conversion, VPC delivery, and Dynamic Partitioning. Additional data transfer charges can apply. 

# Prerequisites
In order to configure Amazon Kinesis Data Firehose, you will need your Coralogix Private Key.

**Accessing your Coralogix Private Key**

1. Access your Coralogix account at https://dashboard.coralogix.com/#/login/user.

2. Choose **Data Flow** in your toolbar, then **API Keys** in the dropdown menu. 
![image](https://user-images.githubusercontent.com/101467531/178486693-754fcc44-7f61-4293-a662-08f403470c12.png)

3. On the API Keys page, copy the information in the **Send Your Data** field. 
![image](https://user-images.githubusercontent.com/101467531/178467597-17f06e51-0e2d-4c18-b065-5628e1d4e4f8.png)

# Configuration
This section shows how to create a Kinesis Data Firehose delivery stream using the Kinesis Data Firehose console, with Coralogix as your destination.

[Endpoints](https://www.notion.so/coralogix/DNS-Endpoints-04e9de059ec74070bfbb1091bdf8e016)
Hint: While we recommend the use of plugins, they are not a must.  Native configurations are available.

each of those deployments need to be created**

- **cloud:** terraform | AWS cf | Azure rm | GCP dm
- **containers:** docker | kubernetes
- **serverless:** lambda
- **virtual machine:** OVA | packer
5. [Validation](#Validation)
6. Troubleshooting
7. Dashboard, Rules, Alerts (Versioned)
8. Demo Optional - Instrumentation examples