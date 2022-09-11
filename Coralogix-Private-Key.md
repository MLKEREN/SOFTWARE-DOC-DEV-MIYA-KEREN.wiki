In this section you will learn how to access your Coralogix private key and incorporate it into the integration of your choice.

**Accessing your Coralogix Private Key**

1. [Access](https://dashboard.coralogix.com/#/login/user) your Coralogix account.

2. Choose **Data Flow** in your toolbar, then **API Keys** in the dropdown menu. 
![image](https://user-images.githubusercontent.com/101467531/178486693-754fcc44-7f61-4293-a662-08f403470c12.png)

3. On the API Keys page, copy the information in the **Send Your Data** field. 
![image](https://user-images.githubusercontent.com/101467531/178467597-17f06e51-0e2d-4c18-b065-5628e1d4e4f8.png)

**Incorporating your Coralogix Private Key into your Integration**

All integrations require a `secret` called `integrations-privatekey` with the relevant private key under a secret key called `PRIVATE_KEY`, inside the same namespace in which the helm chart is installed.

The secret key should read as follows:
> kubectl create secret generic integrations-privatekey \
>   -n <the-namespace-of-the-release> \
>   --from-literal=PRIVATE_KEY=<private-key>

The created secret should look like this:

> apiVersion: v1
> data:
>   PRIVATE_KEY: <encrypted-private-key>
> kind: Secret
> metadata:
>   name: integrations-privatekey
>   namespace: <the-release-namespace>
> type: Opaque 
