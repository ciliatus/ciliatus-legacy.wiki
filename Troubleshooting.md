# Troubleshooting

Most problems can be identified by checking your webserver's log files as well as the laravel log located in `storage/logs/laravel.log`

This overview will give basic tips for a Ciliatus installation on Ubuntu 16.04 using PHP 7.0 (FPM).

### Telegram problems? Look [here](https://github.com/matthenning/ciliatus/wiki/Monitoring#troubleshooting).

### PusherException: There is missing dependant extensions - please ensure both cURL and JSON modules are installed

Install the missing dependancies like this:
`apt-get install php7.0-curl php7.0-json`

### RuntimeException: The only supported ciphers are AES-128-CBC and AES-256-CBC with the correct key lengths

You might have forgotten to call `php artisan key:generate`.

### Class 'Memcached' not found

Make sure you have installed Memcache for php: `apt-get install memcached`

### Could not establish Memcached connection.

Make sure your memcache service is running. `service memcache status`

### QueryException: could not find driver (SQL: select * from `properties` where `type` = SetupCompleted)

You probably forgot to install the php driver for your chosen database provider.

In case of MySQL/MariaDB you can install them like this: `apt-get install php7.0-mysql`

### BroadcastException in PusherBroadcaster.php: 404 NOT FOUND

If you con't intend to use pusher or another push service, you'll have to change the default broadcast driver to `log`.
You should do this in your `.env` file by changing the variable `BROADCAST_DRIVER`.

### laravel/framework vX.y.z requires ext-mbstring * -> the requested PHP extension mbstring is missing from your system.

Install mbstring: `apt-get install php7.0-mbstring`

###  phpunit/phpunit X.y.z requires ext-dom * -> the requested PHP extension dom is missing from your system.

Install the php XML extension: apt-get install php7.0-xml