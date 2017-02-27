# PhysicalSensor
Namespace `app\PhysicalSensor`

A physical sensor has at least one logical sensor.

For example, the AM2302 includes a humidity and a temperature sensor, meaing AM2302 is the PhysicalSensor and has two LogcalSensors.

Controlunits read data from logical sensors through physical sensors and sends the retrieved data via /sensorreading (POST).

# LogicalSensor
Namespace `app\LogicalSensor`

A logical sensor belongs to a physical sensor.

For example, the AM2302 includes a humidity and a temperature sensor, meaing AM2302 is the PhysicalSensor and has two LogcalSensors.

Controlunits read data from logical sensors through physical sensors and sends the retrieved data via /sensorreading (POST).

# LogicalSensorThreshold

A `LogicalSensor` can have multiple thresholds. The threshold describes a time, from which on it is active and a value range.

If a `LogicalSensor`'s raw value is not withing the currently active threshold's bounds, it will be considered as breached an create a `CriticalState`

# Sensor readings
Namespace `app\Sensorreading`

A sensorreading represents a value of a logical sensor at a given time. Multiple sensoreadings can be grouped by a shared `group_id` for example when a humidity and temperature reading belong together or multiple sensors in one terrarium send a value of the same type (e.g. temperature_celsius) and the average should be used as the final value.


## API examples
Submitting a sensorreading:

_/api/v1/sensorreadings_ (POST)
```
{
    'group_id': <random uuid>
    'logical_sensor_id': 22c2db80-526f-11e6-a3b4-9f0c220ec948,
    'rawvalue': 23.5902932
}
```

# CriticalStates

A `CriticalState` is created when a `LogicalSensorThreshold` is being breached (for now - more thresholds might be introduced later), as long as the `LogicalSensorThreshold` is active. Upon creation a `CriticalState` is in a soft state. After `DEFAULT_SOFT_STATE_DURATION_MINUTES` is up the CriticalState will change to a hard state and checks whether notifications should be sent out.

The `CriticalState` will call `check_notifications_enabled` on the model it belongs to. (e.g. a `LogicalSensor`). This model will either check it's `notifications_enabled` property or again asks the model it belongs to by calling `check_notifications_enabled` on it, until a model with the `check_notifications_enabled` is found.

When a `LogicalSensorThreshold` fades, the `CriticalState` will again check whether it should send out notifications and send them if necessary.

## Creating and recovering CriticalStates

CriticalStates are created/recovered by evaluating LogicalSensor data and comparing them to their assigned thresholds.

### [Use cronjobs to run maintain critical states.](https://github.com/matthenning/ciliatus/wiki/Schedule)

# Notifications

ciliatus allows you to send out notifications for CriticalStates via different notification providers.
Currently only the Telegram provider is implemented.

## Telegram

Telegram allows you to create bots by using their master bot `BotFather`.
Detailed instructions can be found in the Telegram documentation: [https://core.telegram.org/bots#3-how-do-i-create-a-bot](https://core.telegram.org/bots#3-how-do-i-create-a-bot).

After you have obtained your bot's authorization token, set the `TELEGRAM_BOT_TOKEN` and `TELEGRAM_BOT_NAME` variables in `.env`.
To be able to receive bot messages, you now have to enable Telegram's webhook feature.
This will ask Telegram to redirect all messages directed to your bot via POST to ciliatus' API. Detailed instructions can be found here: [https://core.telegram.org/bots/api#setwebhook](https://core.telegram.org/bots/api#setwebhook). Make sure to set your `TELEGRAM_WEBHOOK_TOKEN` first. The webhook URL will be yourdomain.com/telegram/TELEGRAM_WEBHOOK_TOKEN.

After you finished the setup, you can go to you user settings and start the Telegram setup for your account.

### Troubleshooting

#### 1. No messages reach my server

This can have multiple causes. First make sure the webhook URL is correct and the token is defined in your `.env`

Telegram will only push you messages if you have a valid SSL certificate. You can either use a certificate signed by a public CA (e.g. you can obtain Let's Encrypt certificates for free) or use a self signed certificate. Make sure you use the `certificate` parameter when calling Telegram's `setWebhook` method when using self signed certificates, like it's explained in their documentation.

If you have multiple SSL certificates for multiple domains on one host it could be required that your server serves the certificate of your ciliatus domain first, in case Telegram can't handle SNI requests (I'm not 100% on this yet)

#### 2. I don't receive messages from my bot

Make sure you have contacted your bot first. Telegram bots can only talk to you, if you have initaed the conversation with /start`