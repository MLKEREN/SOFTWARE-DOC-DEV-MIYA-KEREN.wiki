# Amazon Kinesis Data Firehouse
_Use Amazon Kinesis Data Firehouse to easily capture, transform, and deliver streaming data to Coralogix_

# Table of Contents
1. [About](#About)
2. [Requirements](#Requirements)
3. [Configuration](#Configuration)
4. [XXX](#XXX)

<!-- toc -->

# About
As an AWS Partner Network (APN) Advanced Technology Partner with AWS Competencies in DevOps, we recommend that you use our services with the support of [Amazon Kinesis Data Firehose](https://aws.amazon.com/kinesis/data-firehose/):

* Easily capture, transform and load streaming data without coding.
* Enjoy built-in, fully managed error handling, transformation, conversion, aggregation, and compression functionality.
* Enjoy unlimited delivery streaming to Coralogix from multiple AWS services.
* Automatically provision and scale compute, memory, and network resources without ongoing administration.
* Save time with minimum maintenance and flawless integration.

With Amazon Kinesis Firehose, you only pay for the amount of data you transmit through the service. There is no minimum fee or setup cost.

# Requirements
In order to configure [Amazon Kinesis Data Firehose](https://aws.amazon.com/kinesis/data-firehose/), you will need your Coralogix Private Key:

Access your Coralogix account at https://dashboard.coralogix.com/#/login/user.

1. Choose **Data Flow** in your toolbar, then **API Keys** in the dropdown menu. 
![image](https://user-images.githubusercontent.com/101467531/178486693-754fcc44-7f61-4293-a662-08f403470c12.png)

2. On the API Keys page, copy the information in the **Send Your Data** field. 
![image](https://user-images.githubusercontent.com/101467531/178467597-17f06e51-0e2d-4c18-b065-5628e1d4e4f8.png)

# Configuration
This section shows how to create a Kinesis Data Firehose delivery stream using the Kinesis Data Firehose console, with Coralogix as your destination.

Sign in to the AWS Management Console and open the Kinesis Data Firehose console at https://console.aws.amazon.com/firehose/.

1. Choose **Create Delivery Stream**.
2. On the **Destination** page, choose the following options.

* Source - Choose **Direct PUT**
* Destination – Choose **Coralogix**.
* Delivery stream name – Type a name for the delivery stream.
* HTTP endpoint name – Type a name for the endpoint.
* HTTP endpoint URL – Choose the URL based on your region.
* Private Key – Enter your **Coralogix Private Key**.

1. S3 bucket – Choose an existing bucket, or choose New S3 Bucket. If you create a new bucket, type a name for the bucket and choose the region your console is currently using.

1. S3 prefix – Leave this field empty.

1. Choose Next.

1. On the Configuration page, leave the fields at the default settings. The only required step is to select an IAM role that enables Kinesis Data Firehose to access your resources, as follows:

1. For IAM Role, choose Select an IAM role.

1. In the drop-down menu, under Create/Update existing IAM role, choose Firehose delivery IAM role.

1. You are taken to the IAM console.

In the IAM console, leave the fields at their default settings, and then choose Allow.



You return to the Kinesis Data Firehose delivery stream set-up steps in the Kinesis Data Firehose console.

Choose Next.

On the Review page, review your settings, and then choose Create Delivery Stream.

Next Step
[Step 2: Set up a Configuration Set](https://docs.aws.amazon.com/ses/latest/dg/event-publishing-kinesis-analytics-configuration-set.html)Go to the Kinesis Data Firehose console and choose ‘Create delivery stream’.

Under ‘Choose source and destination’ choose these:

For ‘Source’ choose ‘Direct PUT’
For ‘Destination’ choose Coralogix 
Under ‘Delivery stream name’ fill desired stream name:

create delivery stream
Scroll down to ‘Destination settings’ to select your ‘HTTP endpoint URL’ based on your Region and Coralogix account configuration:

firehose destination settings
For ‘Private key’ enter your Coralogix Private Key.
For ‘Content encoding’ select DISABLED.
For ‘Retry duration’ select 30 seconds.

In order to override the associated ‘applicationName’ or ‘subsystemName’, under the Parameters section, enter the parameter you want to change as the key and choose a new value.

It will then be overridden as a different value, the default is ‘firehose’.

app and subsystem name firehose
In order to use Firehose to send CloudWatch Metrics natively to Coralogix, set the value for ‘integrationType’ to ‘CloudWatch_Metrics_OpenTelemetry070’.
This is mandatory.


In order to use Firehose to send CloudWatch Logs and CloudTrail logs natively to Coralogix, set the value for ‘integrationType’ accordingly.

For CloudWatch logs use ‘CloudWatch_JSON’.


For CloudTrail logs use ‘CloudWatch_CloudTrail’.


If using either CloudWatch Logs, CloudWatch Metrics or CloudTrail logs change the content encoding to GZIP.


Scroll down to ‘Backup settings’ and fill it to your liking.

Ideally for ‘Source record backup in Amazon S3’ select ‘Failed data only’.

For ‘S3 backup bucket’ either choose an existing bucket or create a new one.
You can keep ‘Buffer hints, compression and encryption’ as is.


You can keep ‘Advanced settings’ as is.
Review your settings and choose ‘Create delivery stream’.
Logs subscribed to your delivery stream will be immediately sent and available for analysis within Coralogix.