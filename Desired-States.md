# Action

An `Action` describes a desired state for a component (e.g. `Valve` or `Pump`). Actions are arranged within an `ActionSequence`.

## Relations

* _belongsTo_ App\ActionSequence

# ActionSequence

An `ActionSequence` describes a sequence of actions to serve as certain task.
For example an ActionSequence to irrigate a terrarium contains two actions per default:

- Open a valve (for 10 minutes)
- Start a pump (for 10 minutes)

Each Action is sorted within it's sequence using the sequence_sort_id property. When fetching desired states, each ActionSequence which is schedule will evaulate it's actions using this property and checking if the dependencies to run this action are met (wait_for_started_action_id, wait_for_finished_action_id properties).


## Relations

* _belongsTo_ App\ActionSequenceSchedule
* _belongsTo_ App\Terrarium
* _hasMany_ App\Action

# ActionSequenceSchedule

An `ActionSequenceSchedule` sets a start time for an ActionSequence. 
When a Controlunit queries ciliatus to fetch desired states for components controlled by this Controlunit, every Action which should run is being copied to a `RunningAction`. When the Action's duration is up, relative to the RunningAction's started_at property, it's finished_at property will be set - if all action's associated with this schedule are finished, they're RunningActions will be deleted.
Controlunits can query ciliatus (/api/v1/controlunits/\<id\>/fetch_desired_states) to receive a list of components which should be turned on at this time.


## Relations

* _belongsTo_ App\ActionSequenceSchedule
* _hasMany_ App\ActionSequence
* _hasMany_ App\Action

# API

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