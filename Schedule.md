# Schedule (v1.3-beta and later)

To maintain critical states, keep caches up to date and your database healthy you should run `artisan schedule:run` every minute.

The simplest way to achieve this is to set up a cronjob:


```
# m h  dom mon dow   command
  * *   *   *   *    php /var/www/ciliatus/artisan schedule:run
```