# Overview

Ciliatus monitoring works by submitting [sensor readings](#sensor-readings), defining a [time and value range](#logicalsensorthreshold) in which those readings are considered healthy and when they are considered [critical](#criticalstates).

Finally you can setup (notifications)[#notifications] to alert in case your defined thresholds are breached.

## Sensor readings

A sensor reading represents a value of a logical sensor at a given time. 

When submitting sensor readings you have to assign group IDs so Ciliatus knows which readings belong together. This means every time you start to retrieve and submit sensor data you have to generate a new random UUID as a group id (see [example](#example)).

This allows Ciliatus to:
* Calculate averages for a terrarium at a given time if you have multiple sensors of the same type installed
* Match readings of different types for a terrarium to a single point in time if two related readings (e.g. humidity and temperature of the same terrarium) are not submitted at the exact same time to avoid gaps in graphs.


### Example

This is an example procedure of how you could submit sensor data to Ciliatus with two logical sensors.

[Ciliatus Controlunit](https://github.com/matthenning/ciliatus_controlunit) implements this procedure.

1. Generate new group id
2. Read sensor 1
3. Submit sensor 1 (see [API example](#api-example))
4. Read sensor 2
5. Submit sensor 2
6. Sleep for n seconds
7. Go to step 1.

### API example
Submitting a sensorreading:

_/api/v1/sensorreadings_ (POST)
```
{
    'group_id': <random uuid>
    'logical_sensor_id': 22c2db80-526f-11e6-a3b4-9f0c220ec948,
    'rawvalue': 23.5902932
}
```

# LogicalSensorThreshold

A `LogicalSensor` can have multiple thresholds. A threshold defines a reference value and whether the sensor's reading should stay below or above this value. 

The threshold's `starts_at` property defines a time of day from which on the threshold is active. The currently active threshold per sensor is determined by sorting them by `starts_at` in descending order and selecting the first one which's `starts_at` property is lower then the current time of day.

If a `LogicalSensor`'s raw value is not withing the currently active threshold's bounds, it will be considered as breached an create a `CriticalState`

# CriticalStates

A `CriticalState` is created when a `LogicalSensorThreshold` is being breached (for now - more thresholds might be introduced later), as long as the `LogicalSensorThreshold` is active. Upon creation a `CriticalState` is in a soft state. After `DEFAULT_SOFT_STATE_DURATION_MINUTES` is up the CriticalState will change to a hard state and checks whether notifications should be sent out.

The `CriticalState` will call `check_notifications_enabled` on the model it belongs to. (e.g. a `LogicalSensor`). This model will either check it's `notifications_enabled` property or again asks the model it belongs to by calling `check_notifications_enabled` on it, until a model with the `check_notifications_enabled` is found.

When a `LogicalSensorThreshold` fades, the `CriticalState` will again check whether it should send out notifications and send them if necessary.

## Creating and recovering CriticalStates

CriticalStates are created and recovered by evaluating `LogicalSensorReadings` and comparing them to their sensor's assigned thresholds. 

Upon creation a critical state is considered "soft". If the reading stays above or below it's threshold for the sensor's `soft_state_duration_minutes` property (default 10 minutes) the soft-flag will be removed and notifications will be sent out.

### [Use cronjobs to run maintain critical states.](https://github.com/matthenning/ciliatus/wiki/Setup#8-schedules)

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