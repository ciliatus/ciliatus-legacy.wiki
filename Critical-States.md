# CriticalStates

A `CriticalState` is created when a `LogicalSensorThreshold` is being breached (for now - more thresholds might be introduced later), as long as the `LogicalSensorThreshold` is active. Upon creation a `CriticalState` is in a soft state. After `DEFAULT_SOFT_STATE_DURATION_MINUTES` is up the CriticalState will change to a hard state and checks whether notifications should be sent out.

The `CriticalState` will call `check_notifications_enabled` on the model it belongs to. (e.g. a `LogicalSensor`). This model will either check it's `notifications_enabled` property or again asks the model it belongs to by calling `check_notifications_enabled` on it, until a model with the `check_notifications_enabled` is found.

When a `LogicalSensorThreshold` fades, the `CriticalState` will again check whether it should send out notifications and send them if necessary.

## Creating and recovering CriticalStates

CriticalStates are created/recovered by evaluating LogicalSensor data and comparing them to their assigned thresholds.
This process is trigged by calling /api/v1/critical_states/evaluate.

#### Depracted as of v1.3-beta
#### New version: [Schedule](https://github.com/matthenning/ciliatus/wiki/Schedule)

As an example you could use a cron job which calls this URI every minute, like this:

```
webuser@host: crontab -e

# m h  dom mon dow   command
  * *   *   *   *    /(..)ciliatus/services/CriticalState_evaluate.sh >> /(..)ciliatus/services/log.log
```