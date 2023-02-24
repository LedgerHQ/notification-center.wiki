On this page, we will explain how to configure and use the Telegram connector locally. This is only attended to developers who want to test the integration of the Telegram service locally. Everything would be abstracted for end users.

Take a look at the [description of the connector](https://github.com/LedgerHQ/notification-center/blob/main/src/connectors/telegram/README.md) to have more information about it.

## Create the Telegram bot

To test the Telegram connector locally, you must first create a Telegram bot. Follow the instructions below to create a Telegram bot and get its token.

First, create an account on Telegram. Then, search for the BotFather bot and start a conversation with it ([I feel lucky](https://web.telegram.org/z/#93372553)). Send the /newbot command to the BotFather bot, and follow the instructions to create a new bot. Once the bot has been created, the BotFather bot will send you a message containing the token of your bot. Copy this token and save it in the .env file.

One problem with Telegram bots is that they do not provide you with your chat_id, which is required to receive notifications. To solve this problem, we have created a bot called @FreshBot, which is configured to automatically send your chat_id to you when you send it one of the authorized commands. The problem is that the bot need you know how to interact with our server, and this server is only available locally. To solve this problem, I suggest you to use [ngrok](https://ngrok.com/). ngrok is a tool that allows you to expose a local server to the internet. It is very easy to use, and you can find the instructions to install it on [here](https://ngrok.com/download).

Once you have installed ngrok, you can start our server in one tabe by running the following command:

```bash
pnpm run dev
```

Then, in another tab, you can start ngrok by running the following command:

```bash
# If you are using the default port
ngrok http 3000
```

In all the details of the ngrok session, you will find a line that looks like this:

```bash
Forwarding                    http://<random_string>.ngrok.io -> http://localhost:3000
```

Let ngrok run, and copy the URL in the Forwarding column (the one with the random_string in), and append to it `/telegram/webhook/<YOUR_TELEGRAM_TOKEN_YOU_SAVED_IN_ENV>`

This is the endpoint we will provide to your bot in order to receive updates from Telegram. To do so, you can open your browser and navigate to

> https://api.telegram.org/bot<YOUR_TELEGRAM_TOKEN_YOU_SAVED_IN_ENV>/setWebhook?url=<ENDPOINT_PREVIOUSLY_CREATED>

At this point, your bot should be ready to send to the server any updates from Telegram. To verify the endpoint has been set correctly, you can navigate to

> https://api.telegram.org/bot<YOUR_TELEGRAM_TOKEN_YOU_SAVED_IN_ENV>/getWebhookInfo

The endpoint is important because it is the only way for the bot to communicate with our server. The bot will send the chat_id to the server when the user sends it one of the authorized commands, such as /start or /fresh. The server will then send back the chat_id to the user, and the user will be able to store this information in the frontend application.

To receive your chat_id, search the bot you previously created in Telegram, and start a conversation with it. Send the /start command to the bot, and the bot will send you your chat_id. Copy this chat_id, we will storing it in the database in the next step.

## Store the chat_id in the Database

Perfect! Now that you have created your Telegram bot, ngrok is running and you have your chat_id, the setup is almost complete. The last step before sending the notification is to create a user with the webhook key in the Database. To do so, I suggest you use Postman.

### Postman

Below you can find a Postman collection that you can import to test the Telegram connector directly by requesting the server. The collection contains the update request and the notification one.

Before firing any requests, up the server and make sure the MongoDB is running.

Then, you need to fire the update request in order to create the account. Remove the value of the IFTTT field in the update request if you don't set it up yet and add your chat_id in the Teelgram field. Both of them are arrays. Note that the timestamp field must be updated by you with the current timestamp.

Finally, you can fire the notification request. The `to` field is the user's account address. The `message` field is the message you want to send to the user.

If everything went well, you should received a message on Telegram from your bot.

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
          "host": ["localhost"],
          "port": "3000",
          "path": ["notify"]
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
          "host": ["localhost"],
          "port": "3000",
          "path": ["updateNotificationPreferences"]
        }
      },
      "response": []
    }
  ]
}
```
