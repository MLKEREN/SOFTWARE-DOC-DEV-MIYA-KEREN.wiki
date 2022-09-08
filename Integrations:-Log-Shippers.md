Log Shippers 
_Use Amazon Kinesis Data Firehouse to easily capture, transform and deliver streaming data to Coralogix_

are the components that send logs (or log files) from a file-based data source to a supported output destination.  A Log shipper is a tool that functions as the glue between your system and RDA, making it possible to transfer log files and metrics easily and reliably to the configured destination.

These integrations describe how you can ingest logs into Humio using the Humio Log collector and a variety of third-party log shippers. A log shipper is a tool that sends logs from your system to Humio, making it possible to transfer log files and metrics easily and reliably.

Using a log shipper has many benefits when compared to using the [Ingest API](https://library.humio.com/humio-server/api-ingest.html) including the fact that data can be retransmitted on failure and messages can be batched. Currently, Humio is aware of the following log shippers:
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
[FluentD](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/FluentD)