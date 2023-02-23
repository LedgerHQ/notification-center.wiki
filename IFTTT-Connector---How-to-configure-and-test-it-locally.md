# IFTTT Connector

On this page, we will explain how to configure and use the IFTTT connector locally. Take a look at the [description of the connector](https://github.com/LedgerHQ/notification-center/blob/main/src/connectors/ifttt/README.md) to have more information about it.

## Create the IFTTT applet

To create an IFTTT applet, start by creating an account on the IFTTT website (https://ifttt.com/). Once you have created an account, click on the "Create" button located at the top right corner of the page. You will then be redirected to the "Create" page, where you can select the service that will act as a trigger and the service that will act as an action.

For our example, we will use the "Webhooks" service as the trigger, and the "Email" service as the action (although you can choose any action you prefer). However, please note that during the setting process of the Webhooks service by the user, it is essential to use the same IFTTT_EVENT_NAME that we use in the IFTTTConnector class, which is `LEDGER_FRESH_EVENT`. This is a crucial step to ensure proper functioning of the IFTTT applet.

Once you have selected the services, click on the "Create trigger" button to proceed.

Now that you created your applet, you will have to store in the Database the webhook key associated to your account. This webhook key is used to target your IFTTT account, it is unique to your account. The event name is used to target the specific applet you created, that's why it is important to use the same event name that we use in the IFTTTConnector class. To get the webhook key, you can go to the webhook setting page [here](https://ifttt.com/maker_webhooks/settings) and copy the key at the end of the url (everything after the last slash).

## Store the webhook key in the Database

Perfect! Now that you have created your IFTTT applet and you have the webhook key, the setup is almost complete. The last step is to store the webhook key in the Database. To do so, instead of requesting the update route and ensure your payload pass all the checks, you can directly update the user document in the Database for the development purpose. To do so, you can:

- Open the MongoDB Compass GUI
- Connect to the Database
- Select the `notification-center` database
- Select or create the `users` collection
- Click on "Add Data" and select "Insert Document"
- Update the following JSON object then copy/paste it in the text area next to the `_id` field, and click on "Insert Document" button.

```json
{
  "id": "0x00b9bb7650a88f7e375ae8d31d48b4d4f13c6c34344839837d7dae7ffcdd3df0",
  "channels": {
    "telegram": [],
    "ifttt": ["<YOUR_WEBHOOK_KEY>"]
  }
}
```

⚠️ If you already created a user document in the Database, you can simply update the `channels.ifttt` field with your webhook key.

⚠️ Do not delete the auto-generated `_id` field, it is used internally by the Database.

The `id` field is the user's account address. The `channels.ifttt` field is an array of webhook keys that will be used to notify the user. The `channels.ifttt` array should contain the webhook key you copied from the webhook setting page.

Tada! You are all set! You can now play with your IFTTT applet.

## Test the IFTTT applet

In order to test your IFTTT applet intergration locally, you can use the `notify` route.

First, you need to start the server. To do so, follow the steps detailled in the README.md file located at the root of the project.

Once the server is started, you can send a POST request to the `notify` route using curl or Postman. The request should look like this:

```bash
curl -X POST http://localhost:3000/notify \
   -H 'Content-Type: application/json' \
   -d '{"to":"0x00b9bb7650a88f7e375ae8d31d48b4d4f13c6c34344839837d7dae7ffcdd3df0","message":"Hello World!"}'
```
