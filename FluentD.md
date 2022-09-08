# FluentD
_Use FluentD to ingest easily ingest logs with Coralogix_

# Table of Contents
1. [About](#About)
2. [Benefits](#Benefits)
3. [Pricing](#Pricing)
4. [Prerequisites](#Prerequisites)
5. [Configuration](#Configuration)
6. [Log Formatting](#Log-Formatting)

<!-- toc -->

# About

# Benefits

## Integrations 

Page FluentD - an open-source data collector alternative for Logstash (log shipper). Runs in the background to collect, parse, transform, analyze and store various types of data. It is our preferred method to collect logs, and is our native integration method for logs In a Kubernetes cluster.

https://coralogix.com/docs/coralogix-logstash-integration/
Benefits of FluentD
Advanced Deployment with FluentD
FluentD provides both active-active and active-passive deployment patterns for both availability and scale. FluentD can forward log and event data to any number of additional processing nodes. Those nodes will automatically failover, and semantics exist to ensure idempotency, where necessary. This same forwarding approach also allows for both even and weighted load-balancing, ideal for horizontal scale.

Tagging and Dynamic Routing with FluentD
Input events in FluentD are tagged and output plugins have data routed to them based on their associated way. The routing is inherent to the way that FluentD is configured, and conditional logic isn’t necessary.

Larger Plugin Library with FluentD
FluentD hosts a very large and a well-organized repository of plugins. They are effectively Ruby gems and installed using typical “gem install” commands. These plugins vary across a range of legacy and modern use cases and are often a bit more relevant than their Logstash counterparts. 

Why Choose FluentD Over Logstash?
One of the great things about free software is that we often have our choice of solutions and can curate the very best one for our use case. With FluentD, you get everything you love about Logstash and more.

Where Logstash sends all input data to all output endpoints, FluentD gives us the ability to route.  Where Logstash provides acceptable truly open high availability Lumberjack, FluentD gives us a more sophisticated solution. When it comes to plugins, FluentD simply has more of them.

If you'd like, you can keep ElasticSearch and Grafana, and replace your log collection functionality with FluentD.

Get Support For FluentD or Logstash
FluentD and Logstash are both useful for collecting, preparing, storing, and presenting logging data. But using them — and getting the most out of them — isn't so easy. That's why it's important to enlist the help of the experts.

OpenLogic experts can help you maximize FluentD or Logstash. They can even help you migrate from Logstash to FluentD. 


All integrations should be built based on the new structure appears below. The goal is to automate the behavior to fit any platform and any CI/CD solution in order to make it ready to use OOTB. 

**<Integration name>** - the name of the integration

**Supported OS:** linux | windows | macos

**About** - Description of the suggested integration

**Benefits** - What are the benefits of using this integration in Coralogix

**Pricing/Benchmark** - The amount of expected resources (translated to cost) the expected deployment should cost

**Prerequisites** - ****Information required before we start

**Configuration** 

**Supported deployments: each of those deployments need to be created**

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