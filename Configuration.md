## Enabling & configuring MQTT

MQTT is enabled by un-commenting the `- mqtt` line in the `docker-compose.yml` file. See the comment above
the line in the file to be sure the right line is changed.

MQTT is configured using the _mqtt.conf_ file. The following properties are supported:

| Property             | Description                                                                                                                                                                                               | Example                       |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| `uri`                | Required. The address of the MQTT server.                                                                                                                                                                 | `"mqtt://192.168.1.100:1883"` |
| `username`           | Optional. The username to log into the server with.                                                                                                                                                       | `"mqttuser"`                  |
| `password`           | Optional. The password to log into the server with.                                                                                                                                                       | `"mqttpass"`                  |
| `rejectUnauthorized` | Optional. Default true. Controls whether connections to mqtts:// servers should allow self-signed certificates. Set to false if your MQTT certificates are self-signed and are getting connection errors. | `false`                       |
| `retain`             | Optional. Default false. If true all MQTT messages are sent with the retain flag on.                                                                                                                      | `true`                        |
| `statusTopic`        | Optional. The topic to send status messages to. Defaults to `node-deepstack-ai/status`.                                                                                                                   | `"aimotion/status"`           |

The only authentication method currently supported is basic.

When MQTT is enabled status messages are automatically sent that report the health of the server. These messages
are useful in conjunction with MQTT binary sensors in Home Assistant to monitor whether the server is running
and send notifications to people if it goes down for some reason.

### Online status message after successful startup

```javascript
{
   "state": "online"
}
```

### Online status message after each image is processed

```javascript
{
   "state": "online",
   "triggeredCount": 5
   "analyzedFilesCount": 60
}
```

`triggeredCount` is the total number of times a trigger met all the defined requirements and fired its registered handlers. `analyzedFilesCount` is the total number of times a trigger evaluated an image. Note: if multiple triggers are registered for the same `watchPattern` then each trigger will increment the analyzed file count.

### Offline status message after failed startup

```javascript
{
   "state": "offline",
   "details": "error details included here"
}
```

### Offline status in LWT message

```javascript
{
   "state": "offline"
}
```

## Enabling & configuring Telegram

Telegram is enabled by un-commenting the `- telegram` line in the `docker-compose.yml` file. See the comment above
the line in the file to be sure the right line is changed.

Telegram is configured using the _telegram.conf_ file. The following properties are supported:

| Property | Description                                           | Example                                 |
| -------- | ----------------------------------------------------- | --------------------------------------- |
| botToken | Required. The bot token for your Telegram bot server. | `"123987123:adfk2893r7akdskanfsdalskf"` |

Obtaining the `botToken` and `chatIds` for the trigger configuration is not hard but does take a few
steps. Here's what you need to do:

1. Contact `BotFather` on Telegram
2. Send the `/newbot` command. Follow the instructions and you'll get back a token that looks something like
   the one in the example above.
3. Connect to the bot in your Telegram personal account and send it a message
4. Go to `https://api.telegram.org/bot123987123:adfk2893r7akdskanfsdalskf/getUpdates`, after replacing
   the token in the URL with the one you obtained in step 2.
5. In the response look for the `id` field to obtain the chatId. In the below sample response the chatId is `12345`.

```javascript
{"ok":true,"result":[{"update_id":297596982,
"message":{"message_id":2,"from":{"id":12345,"is_bot":false,"first_name":"Neil","last_name":"Enns","language_code":"en"},"chat":{"id":12345,"first_name":"Neil","last_name":"Enns","type":"private"},"date":1590551469,"text":"hi"}}]}
```

## Enabling & configuring Pushover

Pushover is enabled by un-commenting the `- pushover` line in the `docker-compose.yml` file. See the comment above
the line in the file to be sure the right line is changed.

Pushover is configured using the _pushover.conf_ file. The following properties are supported:

| Property | Description                                            | Example                  |
| -------- | ------------------------------------------------------ | ------------------------ |
| apiKey   | Required. The apiKey token for your Pushover app.      | `"asdflj234xvnmwekl234"` |
| userKey  | Required. The userKey token for your Pushover account. | `"4dkgj34sdfn430234"`    |

The apiKey is created at the [Pushover apps page](https://pushover.net/apps/build).
