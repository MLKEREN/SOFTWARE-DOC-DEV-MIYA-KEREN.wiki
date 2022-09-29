This section shows how to access your Coralogix private key and incorporate it into the integration of your choice.

**Accessing your Coralogix Private Key**

1. [Access](https://dashboard.coralogix.com/#/login/user) your Coralogix account.

2. Choose **Data Flow** in your toolbar, then **API Keys** in the dropdown menu. 
![image](https://user-images.githubusercontent.com/101467531/178486693-754fcc44-7f61-4293-a662-08f403470c12.png)

3. On the API Keys page, copy the information in the **Send Your Data** field. 
![image](https://user-images.githubusercontent.com/101467531/178467597-17f06e51-0e2d-4c18-b065-5628e1d4e4f8.png)

**Incorporating your Coralogix Private Key into your Integration**

All integrations require a `secret` called `integrations-privatekey` with the relevant private key under a secret key called `PRIVATE_KEY`, inside the same namespace in which the helm chart is installed.

The secret key should read as follows:

<img width="1008" alt="Screen Shot 2022-09-29 at 15 12 17" src="https://user-images.githubusercontent.com/101467531/193028457-1a97df47-8fb4-45db-9ad7-afaf6c40dfbf.png">

The created secret should look like this:

<img width="1008" alt="Screen Shot 2022-09-29 at 15 14 52" src="https://user-images.githubusercontent.com/101467531/193028621-a438d504-22de-4198-b8a1-f1a01d8be2a1.png">

