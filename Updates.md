## v1.2-beta -> v1.3-beta (under development)

### Preparation

To remove corrupted and incomplete log entries, call these queries on your database:

```
DELETE FROM logs WHERE target_type IS NULL OR target_id IS NULL;
DELETE FROM logs WHERE source_type IS NULL OR source_id IS NULL;
DELETE FROM logs WHERE associatedWith_type IS NULL XOR associatedWith_id IS NULL;
```

### Update

1. Copy all files from the repo and overwrite old files, then call `php artisan migrate` to update your database.
2. Run `php artisan update:v1.2tov1.3`
3. Modify the cronjob you used to maintain critical states to [php artisan schedule:run](https://github.com/matthenning/ciliatus/wiki/Schedule)