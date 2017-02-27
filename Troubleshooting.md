# Troubleshooting

Most problems can be identified by checking your webserver's log files as well as the laravel log located in `storage/logs/laravel.log`

This overview will give basic tips for a Ciliatus installation on Ubuntu 16.04 using PHP 7.0 (FPM).

### PusherException: There is missing dependant extensions - please ensure both cURL and JSON modules are installed

Install the missing dependancies like this:
`apt-get install php7.0-curl php7.0-json`