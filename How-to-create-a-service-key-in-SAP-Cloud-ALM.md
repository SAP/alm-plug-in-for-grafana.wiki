# SAP Cloud ALM and Service keys

To successfully connect your **ALM Plugin for Grafana** to **SAP Cloud ALM**, you need a service key in the **SAP Cloud ALM API** instance so that the plugin can authenticate against the **SAP Cloud ALM** tenant.
The following steps describe the whole process.

Prerequisites:
 * You have access to the subaccount
 * A Cloud Foundry space has been created

## Step by Step

1. Connect to your **SAP Cloud ALM** subaccount and select the `Instances and Subscription` section under the `Services` area, then click on the `Create` button.

![2022-11-03_14-23-27](https://user-images.githubusercontent.com/71137661/199734677-b52a728c-f9e9-4e4a-825a-79f00f24cea9.png)


2. Select the `SAP Cloud ALM API` Service, assign a dedicated space (create one if needed) in the Cloud Foundry environment use a proper name for the  instance, then click on the `Next` button.

![2022-11-03_14-38-07](https://user-images.githubusercontent.com/71137661/199737747-51e5a33c-123d-4b7c-ab02-ce51d3ca05ad.png)

3. Copy the following scope and paste it in the instance parameter area (you can chose your own `xsappname`, in this case we selected **cloud-alm-api-grafana**), then click on the `Create` button.

```json
{
   "xs-security": {  
      "xsappname": "cloud-alm-api-grafana",
        "authorities": [
          "$XSMASTERAPPNAME.calm-api.analytics.read",
          "$XSMASTERAPPNAME.calm-api.analytics.providers.read",
          "$XSMASTERAPPNAME.calm-api.demo-tasks.read",
          "$XSMASTERAPPNAME.calm-api.projects.read",
          "$XSMASTERAPPNAME.calm-api.projects.write",
          "$XSMASTERAPPNAME.calm-api.tasks.read",
          "$XSMASTERAPPNAME.calm-api.tasks.write",
          "$XSMASTERAPPNAME.calm-api.tests.read",
          "$XSMASTERAPPNAME.calm-api.integration-monitoring.read",
          "$XSMASTERAPPNAME.calm-api.bsm.read",
          "$XSMASTERAPPNAME.calm-api.defects.read",
          "$XSMASTERAPPNAME.calm-api.requirements.read"
                        ]
                    }
}
```


![2022-11-03_16-35-19](https://user-images.githubusercontent.com/71137661/199765690-c110d87c-826d-461c-bacf-ab19cb42b7b4.png)


3. Once the new instance is generated, create a new service key by selecting the proper line in the `Instances` table and clicking on the `Action` button (the three dots on the top right section of the screen) 

![2022-11-03_16-39-26](https://user-images.githubusercontent.com/71137661/199772204-b55eb705-05b5-4b5a-ab2a-e7be7fa50469.png)

4. Assign a name to the service key and click on the `Create` button

![2022-11-03_17-04-27](https://user-images.githubusercontent.com/71137661/199772786-aa8a818b-739a-4c47-97d1-d8c9aea8ecc9.png)

***

You now have created a Service Key that can be used to configure the ALM Plugin, please refer to [Configure a new path in the plugin](Configure-a-Service-Key-in-the-plugin) for further details.



