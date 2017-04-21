## v1.4-beta -> v1.5-beta

_n/a_

## v1.3-beta -> v1.4-beta

### Preparation

_n/a_

### Update

1. Copy all files from the repo and overwrite old files
2. Call `php artisan migrate` to update your database.
3. Run `php artisan update:v1.3tov1.4`

### Post Update

_n/a_


## v1.2-beta -> v1.3-beta

### Preparation

#### Logs

To remove corrupted and incomplete log entries, execute these queries on your database:

```
DELETE FROM logs WHERE target_type IS NULL OR target_id IS NULL;
DELETE FROM logs WHERE source_type IS NULL OR source_id IS NULL;
DELETE FROM logs WHERE associatedWith_type IS NULL XOR associatedWith_id IS NULL;
```

### Update

1. Copy all files from the repo and overwrite old files
2. Call `php artisan migrate` to update your database.
3. Run `php artisan update:v1.2tov1.3`
4. Modify the cronjob you used to maintain critical states to [php artisan schedule:run](https://github.com/matthenning/ciliatus/wiki/Setup#7-schedules)

### Post Update

#### Passport/OAuth

Run `php artisan passport:install` to generate your own passport encryption keys.

Controlunits will need to use OAuth from now on. A new version of the python controlunit script will be available. Create a personal access token in the controlunit's user's settings.