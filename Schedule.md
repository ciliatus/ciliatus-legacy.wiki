# Schedule (v1.3-beta and later)

Ciliatus uses artisan schedules to run timed tasks.
These tasks include:
* Creating/deleting/updating critical states
* Sending scheduled notifications like alerts
* Rebuilding caches to accelerate page load times


The simplest way to achieve this is to set up a cronjob:


```
# m h  dom mon dow   command
  * *   *   *   *    php /var/www/ciliatus/artisan schedule:run
```