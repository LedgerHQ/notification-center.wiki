On this page, we will explain how to configure and use the IFTTT connector locally. This is only attended to developers who want to test the integration of the IFTTT service locally. Everything would be abstracted for end users.

Take a look at the [description of the connector](https://github.com/LedgerHQ/notification-center/blob/main/src/connectors/ifttt/README.md) to have more information about it.

## Create the IFTTT applet

To create an IFTTT applet, start by creating an account on the IFTTT website (https://ifttt.com/). Once you have created an account, click on the "Create" button located at the top right corner of the page. You will then be redirected to the "Create" page, where you can select the service that will act as a trigger and the service that will act as an action.

In order to receive our notification, we will use the "Webhooks" service as the trigger (using the "receive a web request with a JSON payload" template), and the "Email" service as the action (although you can choose any action you prefer). However, please note that during the setting process of the Webhooks service by the user, it is essential to use the same IFTTT_EVENT_NAME that we use in the IFTTTConnector class, which is `LEDGER_FRESH_EVENT`. This is a crucial step to ensure the proper functioning of the IFTTT applet.

Once you have selected the services, click on the "Continue" button and then the "Finish" button to proceed.

Now that you created your applet, you will have to store in the Database the webhook key associated with your account. This webhook key is used to target your IFTTT account, it is unique to your account. The event name is used to target the specific applet you created, that's why it is important to use the same event name that we use in the IFTTTConnector class. To get the webhook key, you can go to the webhook setting page [here](https://ifttt.com/maker_webhooks/settings) and copy the key at the end of the URL (everything after the last slash).

## Store the webhook key in the Database

Perfect! Now that you have created your IFTTT applet and you have the webhook key, the setup is almost complete. The last step before sending the notification is to create a user with the webhook key in the Database. To do so, I suggest you use Postman.

### Postman

Below you can find a Postman collection that you can import to test the IFTTT applet directly by requesting the server. The collection contains the update request and the notification one.

Before firing any requests, up the server and make sure the MongoDB is running.

Then, you need to fire the update request in order to create the account. Remove the value of the Telegram field in the update request if you don't set it up yet and add your webhook key in the IFTTT field. Both of them are arrays. Note that the timestamp field must be updated by you with the current timestamp.

Finally, you can fire the notification request. The `to` field is the user's account address. The `message` field is the message you want to send to the user.

If everything went well, you should receive an email with the message you sent in the notification request.


```json
{
	"info": {
		"_postman_id": "f368fd9e-7efb-4e09-a3db-6afd47ea5e51",
		"name": "Fresh - notification center",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "25992773"
	},
	"item": [
		{
			"name": "Notify",
			"request": {
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\n    \"to\": \"0x00b9bb7650a88f7e375ae8d31d48b4d4f13c6c34344839837d7dae7ffcdd3df0\",\n    \"message\": \"Hello World!\"\n}\n",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "http://localhost:3000/notify",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "3000",
					"path": [
						"notify"
					]
				}
			},
			"response": []
		},
		{
			"name": "Update",
			"request": {
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\n    \"walletAddress\": \"0x00b9bb7650a88f7e375ae8d31d48b4d4f13c6c34344839837d7dae7ffcdd3df0\",\n    \"values\": {\n        \"telegram\": [\"1658065410\"],\n        \"ifttt\": [\"bK_O0Miy2CZBtLzP45bhtX\"]\n    },\n    \"timestamp\": \"1677251646000\",\n    \"signature\": \"\",\n    \"publicKey\": \"\"\n}\n",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "http://localhost:3000/updateNotificationPreferences",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "3000",
					"path": [
						"updateNotificationPreferences"
					]
				}
			},
			"response": []
		}
	]
}
```