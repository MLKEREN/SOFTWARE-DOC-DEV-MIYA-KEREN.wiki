This section shows how to configure CloudWatch Logs when [creating a Kinesis Data Firehouse Delivery Stream](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Amazon-Kinesis-Data-Firehouse#Configuration).  Logs subscribed to your delivery stream will be immediately sent and available for analysis within Coralogix.

**To configure CloudWatch Logs**

1. Enable **CloudWatch Logs** in the trail settings to a designated log group.
![image](https://user-images.githubusercontent.com/101467531/178716473-a5a20e13-11f1-4614-bf9c-9e40ab9443df.png)

2. In **Kinesis Firehose delivery stream**, choose the stream you just created.
![image](https://user-images.githubusercontent.com/101467531/178716685-5c64f4b0-9b20-4a78-9e50-acf03c9fb9a3.png)

3. In “Grant Permission”, create a new IAM role in the following manner:

a. After selecting **Create Role** in the IAM console, select **Custom trust policy**.

b. In **Custom trust policy** copy, paste and edit:

![image](https://user-images.githubusercontent.com/101467531/178715064-57a821db-dd6f-4c4c-acf1-b4a6eb55de69.png)
<![image](https://user-images.githubusercontent.com/101467531/178712734-00626657-36a4-4e79-9a7d-686c3c541e7a.png)

c. In **Add permissions**, create a new policy:
![image](https://user-images.githubusercontent.com/101467531/178712909-612bec87-37af-4a9f-ab91-c496ace80af3.png)

d. Choose the newly created role.

5. In **Log format** choose the correct format for the ingested logs.
6. Choose **Subscription filter** name of your choice.
7. Click **Start streaming**.

