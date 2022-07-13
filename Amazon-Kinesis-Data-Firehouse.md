# Amazon Kinesis Data Firehouse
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
As an AWS Partner Network (APN) Advanced Technology Partner with AWS Competencies in DevOps, we recommend that you use our services with the support of [Amazon Kinesis Data Firehose](https://aws.amazon.com/kinesis/data-firehose/). Amazon Kinesis Data Firehose is a fully managed service for delivering real-time [streaming data](http://aws.amazon.com/streaming-data/) to multiple data destinations, including Coralogix. You can also configure Kinesis Data Firehose to transform your logs and metrics before delivering it.

In particular, you can use this service to easily transform logs and metrics to Coralogix through [CloudWatch](https://docs.aws.amazon.com/cloudwatch/index.html) or [CloudTrail] (https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-working-with-log-files.html) without the need for structuring.

# Benefits
Enjoy the benefits of Amazon Kinesis Data Firehouse:
* Easily capture, transform and load streaming data without writing applications or managing resources.
* Enjoy built-in, fully managed error handling, transformation, conversion, aggregation and compression functionality.
* Enjoy unlimited delivery streaming of logs & metrics to Coralogix from multiple AWS services.
* Automatically provision and scale compute, memory, and network resources without ongoing administration.
* Save time with minimum maintenance and flawless integration.

# Pricing
With Amazon Kinesis Firehose, [pricing](https://aws.amazon.com/kinesis/data-firehose/pricing/?nc=sn&loc=3) is determined by the volume of data you ingest into the service. There are no set up fees or upfront commitments. There are four types of on demand usage with Kinesis Data Firehose: ingestion, format conversion, VPC delivery, and Dynamic Partitioning. Additional data transfer charges can apply. 

# Prerequisites
In order to configure [Amazon Kinesis Data Firehose](https://aws.amazon.com/kinesis/data-firehose/), you will need your Coralogix Private Key.

**Accessing your Coralogix Private Key**

1. Access your Coralogix account at https://dashboard.coralogix.com/#/login/user.

2. Choose **Data Flow** in your toolbar, then **API Keys** in the dropdown menu. 
![image](https://user-images.githubusercontent.com/101467531/178486693-754fcc44-7f61-4293-a662-08f403470c12.png)

3. On the API Keys page, copy the information in the **Send Your Data** field. 
![image](https://user-images.githubusercontent.com/101467531/178467597-17f06e51-0e2d-4c18-b065-5628e1d4e4f8.png)

# Configuration
This section shows how to create a Kinesis Data Firehose delivery stream using the Kinesis Data Firehose console, with Coralogix as your destination.

Sign in to the AWS Management Console and open the Kinesis Data Firehose console at https://console.aws.amazon.com/firehose/.

1. Choose **Create Delivery Stream**.
2. On the **Destination** page, choose the following initial options.
>* Source – Choose **Direct PUT**.
>* Destination – Choose **Coralogix**.
>* Delivery stream name – Type a name for the delivery stream.

3. Scroll down to **Destination settings** and choose the following initial options.
>* HTTP endpoint name – Type a name for the endpoint.
>* HTTP endpoint URL – Choose the URL based on your region.
>* Private Key – Enter your **Coralogix Private Key**.
>* Content encoding – Select **Disabled**.
>* Retry duration – Select **30** seconds.

4. Parameters - _optional_. Click on the **Add Parameters** button to input optional and mandatory information. You will enter the parameter you want to change as the key and choose a new value. 
>* applicationName, subsystemName – In order to override the associated applicationName or subsystemName, enter the parameter you want to change as the key and choose a new value. The default is **firehose**.
>* integrationType
>>*  To send [CloudWatch](https://docs.aws.amazon.com/cloudwatch/index.html) Metrics natively to Coralogix, set the value to **CloudWatch_Metrics_OpenTelemetry070**. 
>>*  To send [CloudWatch](https://docs.aws.amazon.com/cloudwatch/index.html) Logs natively to Coralogix, set the value to **CloudWatch_JSON**.
>>* To send [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-working-with-log-files.html) Logs natively to Coralogix, set the value for **CloudWatch_CloudTrail**.
>* Content encoding – If using either CloudWatch Logs, CloudWatch Metrics or CloudTrail logs, change the content encoding to **GZIP**.

5.  [Configuring CloudWatch Logs](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Configure-**CloudWatch-Logs**-to-monitor-your-trail-logs) to monitor your trail logs

6. Scroll down to **Backup settings**.
>* Source record backup in Amazon S3 – We suggest selecting **Failed data only**.
>* S3 backup bucket – Choose an existing bucket or create a new one.
>* Buffer hints, compression, encryption – Leave these fields as is.

7. Scroll down to **Advanced settings**.  Leave the fields in this section as is.

8. On the **Review** page, review your settings and then choose **Create Delivery Stream**.

# Log Formatting
This section shows how logs should be structured when sent directly to Coralogix through your Kinesis Data Firehouse delivery stream. Logs sent through [CloudWatch](https://docs.aws.amazon.com/cloudwatch/index.html) or [CloudTrail] (https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-working-with-log-files.html) do not need any structure.

**Structuring a log sent directly to Coralogix through your Kinesis Data Firehouse delivery stream**

![image](https://user-images.githubusercontent.com/101467531/178719661-bdf3c0a9-ae34-4286-bc12-c8a17aac9c73.png)

Find more information in our [Coralogix Rest API documentation](https://coralogix.com/docs/coralogix-rest-api/).


