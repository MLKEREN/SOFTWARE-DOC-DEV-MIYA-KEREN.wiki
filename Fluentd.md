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

> Installations by RPM Package (Red Had Linux), DEB Package (Debian, Ubuntu), .dmg Package (MacOs), .msi Installer (Windows) should first install the `td-agent` rpm package, the stable Fluentd distribution package maintained by [Treasure Data, Inc](http://www.treasuredata.com/).

2. Validate that the td-agent service is installed and operating as expected.

> `# start the service`

> `service td-agent start`

> `# check the service status`

> `service td-agent status`

> `# stop the service`

> `service td-agent stop`

## Configuration
This section shows you how to create a Fluentd configuration file with Coralogix as your destination. The configuration file allows the user to control the input and output behavior of Fluentd by selecting input and output plugins and specifying the plugin parameters. The file is required for Fluentd to operate properly.

Create a Fluentd [configuration file](https://docs.fluentd.org/configuration).

1. **`source`**

Fluentd input sources are enabled by selecting and configuring the desired input plugins using **source** directives. Fluentd standard input plugins include `http`, which we recommend for its flexibility. Each **source** directive must include a `@type` parameter to specify the input plugin to use. 

The example below collects all log files from the /var/log/ path using the `in_tail` input plugin allows Fluentd to read events from the tail of text files and using the `multiline` parser plugin.

> `> `# Receive events from 24224/tcp``

> `> `# This is used by log forwarding and the fluent-cat command``

> `> `<source>``

> `>   `@type forward``

> `>   `port 24224``

> `> `</source>``

> `> `# http://<ip>:9880/myapp.access?json={"event":"data"}``

> `> `<source>``

> `>   `@type http``

> `>   `port 9880``

> `> `</source>``

2. **`match`**

The `match` directive looks for events with matching tags and processes them. The most common use of the match directive is to output events **output plugins** to other systems such as Coralogix.

The example below sets Coralogix as an output using the URL of relevance provided by Coralogix. Add link. It also includes private key. 

> `<match **>`
> `# http is the output plugin to use`
>   `@type http`

> `# we give this output plugin an id of coralogix`
>   `@id coralogix`

> `# we specify the endpoint as the Coralogix API with /logs/rest/singles`
>   `endpoint "https://api.coralogix.com/logs/rest/singles"`

> `# we specify the private_key header and populate it with the private_key from our`
> `# Coralogix team, example - {"private_key":"f02611e9-5eb6-a56d-da7a-21b00dde983d"}`
>   `headers {"private_key":"<insert_your_privatekey_here>"}`
>   
> `# if we recieve a 503 response we will retry sending the data`
>   `retryable_response_codes 503`

> `# prevents raising an UnrecoverableError if we recieve a 503 response`
>   `error_response_as_unrecoverable false`

> `# we set the output plugin format to JSON `
>   `<format>`
>     `@type json`
>   `</format>`

> `# we set the buffer flush_interval to 10s`
>   `<buffer>`
>     `flush_interval 10s`
>   `</buffer>`
> `</match>`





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

https://github.com/coralogix/eng-integrations/tree/master/fluentd
https://www.notion.so/coralogix/DNS-Endpoints-04e9de059ec74070bfbb1091bdf8e016
https://github.com/orgs/signalfx/repositories?type=all

