# v1.2-beta -> v1.3-beta (under development)

## Basics

Copy all files from the repo and overwrite old files, then call `php artisan migrate` to update your database.

## Logs

To remove corrupted and incomplete log entries, call these queries on your database:

```
DELETE FROM logs WHERE target_type IS NULL OR target_id IS NULL;
DELETE FROM logs WHERE source_type IS NULL OR source_id IS NULL;
DELETE FROM logs WHERE associatedWith_type IS NULL XOR associatedWith_id IS NULL;
```

Next populate the new fields in the logs table using this PHP script (for example via `php artisan tinker`):

```
foreach (App\Log::get() as $l) {
    if (!is_null($l->source)) {
        $l->source_name = $l->source->name;
    }

    if (!is_null($l->target)) {
        $l->target_name = $l->target->name;
    }

    if (!is_null($l->associated)) {
        $l->associatedWith_name = $l->associated->name;
    }

    $l->save();
}
```