This section shows how to configure CloudWatch Logs when [creating a Kinesis Data Firehouse Delivery Stream](https://github.com/MLKEREN/SOFTWARE-DOC-DEV-MIYA-KEREN/wiki/Amazon-Kinesis-Data-Firehouse#Configuration).

**To configure CloudWatch Logs**

1. Enable CloudWatch Logs in the trail settings to a designated log group.
2. Inside the log group, in the “Subscription filters” create a new filter for Kinesis Firehose.
3. In Kinesis Firehose delivery stream - Choose the stream we just created
4. In the “Grant Permission”, create a new IAM role in the following manner:

a. After selecting “Create Role” in the IAM console, select “Custom trust policy”

b. In “Custom trust policy” copy, paste and edit:

![image](https://user-images.githubusercontent.com/101467531/178715064-57a821db-dd6f-4c4c-acf1-b4a6eb55de69.png)
<![image](https://user-images.githubusercontent.com/101467531/178712734-00626657-36a4-4e79-9a7d-686c3c541e7a.png)

c. In the “Add permissions” screen - Create a new policy
![image](https://user-images.githubusercontent.com/101467531/178712909-612bec87-37af-4a9f-ab91-c496ace80af3.png)

d. Choose the newly created role

5. In Log format choose the correct format for the ingested logs (e.g. Amazon CloudTrail)
6. Choose Subscription filter name of your choice
7. Click “Start streaming”

