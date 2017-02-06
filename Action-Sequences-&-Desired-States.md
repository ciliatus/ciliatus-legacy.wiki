# Action

An `Action` describes a state for a component (e.g. turn `Valve` or `Pump` on). Actions are arranged within an `ActionSequence`.

# ActionSequence

An `ActionSequence` describes a sequence of actions to serve as certain task.
For example an ActionSequence to irrigate a terrarium contains two actions per default:

- Open a valve (for 10 minutes)
- Start a pump (for 10 minutes)

Each Action is sorted within it's sequence using the sequence_sort_id property. When fetching desired states, each scheduled ActionSequence will evaluate it's Actions using this property and check if the dependencies to run this action are met (wait_for_started_action_id, wait_for_finished_action_id properties).

# ActionSequenceSchedule

An `ActionSequenceSchedule` sets a start time for an ActionSequence. 
When a Controlunit queries ciliatus to fetch desired states for components controlled by this Controlunit, every Action which should run is being copied to a `RunningAction`. When the Action's duration is up, relative to the RunningAction's started_at property, it's finished_at property will be set - if all action's associated with this schedule are finished, they're RunningActions will be deleted.
Controlunits can query ciliatus (/api/v1/controlunits/\<id\>/fetch_desired_states) to receive a list of components which should be turned on at this time.

# ActionSequenceTrigger

`ActionSequenceTriggers` are used to start an action sequence once the selected sensor's value reaches a certain state. You can also define how long the sensor value has to stay above/below this value and how often the action sequence is allowed to be started by this trigger.

For example: "Trigger _ActionSequence_ once _LogicalSensor_ is _greater/leser_ than _reference value_ for _duration_ minutes, but not more often then every _timeout_ minutes and only between _timeframestart_ and _timeframeend_ o'clock"

# ActionSequenceIntention

When assigning an intention to an action sequence you basically define it's usage. You can select a type of sensor reading (e.g. humidity) and the intended effect the action sequence on this value (e.g. lower humidity). When a critical state is created which can be solved by this intention.

For example: "If _CriticalState_ is present because _sensor reading type_ is _higher/lower_ than it's threshold find _ActionSequence_ with _ActionSequenceIntention_ to _increase/decrease_ it, but not more often then every _timeout_ minutes and only between _timeframestart_ and _timeframeend_ o'clock"

# DesiredStates

Once an action sequence is running a controlunit can fetch it's components' desired state.
This means if a control unit controls a component which's state is affected by an action sequence (e.g. Humidify a terrarium -> start Pump) it's desired state will be returned. If no desired state is returned for a component it should be off.

## API example

/api/v1/controlunits/\<id\>/fetch_desired_states:

```
{
  "http_code":200,
  "data": {
    "Valve": {
      "6d522760-526b-11e6-9bbe-7d56150a362c":"running"
    },
    "Pump": {
      "68678610-526b-11e6-b6a0-090ef00e70e6":"running"
    }
  },
  "meta":[]
}
```