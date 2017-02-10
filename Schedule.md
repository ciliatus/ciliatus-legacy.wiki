# Schedule

To maintain critical states, keep caches up to date and your database healthy you should run `artisan schedule:run` every minute. Best practice is a cronjob:


```
# m h  dom mon dow   command
  * *   *   *   *    php /var/www/ciliatus/artisan schedule:run
```