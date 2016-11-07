
Welcome to the ciliatus wiki!

# Setup

### 1. Download required vendor libraries
Run `composer update`

### 2. rename `.env.example` to `.env` and set parameters
##### Application settings (for details, see laravel documentation)
* `APP_DEBUG` Set to `true` while testing. Change to `false` before going live
* `APP_KEY` Random generated base64 key required by laravel (e.g. `base64:Y2lsaWF0dXM=`)
* `APP_URL` Base url of your website (e.g. `https://demo.ciliatus.io`)

##### Database connection (for details, see laravel documentation)
* `DB_CONNECTION` Database driver (e.g. `mysql`)
* `DB_HOST` Hostname of your database server
* `DB_PORT` Database server port
* `DB_DATABASE` Database you created for ciliatus
* `DB_USER`, `DB_PASSWORD` User with access to the ciliatus database

##### Caching (for details, see laravel documentation)
* `CACHE_DRIVER` Cache driver (e.g. `memcached`, `file`)
* `SESSION_DRIVER` Session driver (e.g. `file`)
* `QUEUE_DRIVER` Queue driver (e.g. `sync`)

##### Telegram settings
* `TELEGRAM_WEBHOOK_TOKEN` When using Telegram notifications you have to register a bot and use it's setWebhook to redirect messages to ciliatus (see Notifications/Telegram section). To make sure noone sends fake Telegram requests, generate a random key and store it in this variable. The route `/api/v1/telegram/<token>` can then be used as the webhook URL for Telegram
* `TELEGRAM_BOT_TOKEN` Token you received from BotFather upon creating your bot
* `TELEGRAM_BOT_NAME` Your bot's name

##### CriticalState settings
* `DEFAULT_SOFT_STATE_DURATION_MINUTES` Default duration a CriticalState will remain a soft state.
* `CACHE_API_TERRARIUM_SHOW_DURATION` How many minutes of should terraria/show data be kept in cache
* `CACHE_API_TERRARIUM_GRAPH_DURATION` How many minutes of sensorreadings for terrarium history graph should be kept in cache
* `TERRARIUM_DEFAULT_HISTORY_MINUTES` How many minutes of sensorreadings for real time graphs should be loaded

##### Cache settings
* `CACHE_API_TERRARIUM_SHOW_DURATION` Duration in seconds that data received through /api/v1/terraria/<id> will be held in cache
* `CACHE_API_TERRARIUM_GRAPH_DURATION` Duration in seconds the data for the Sensorreading graph of a terrairum should remain in cache.

##### Events and Broadcasting
* `BROADCAST_DRIVER` Driver, for example Pusher

##### Broadcasting provider: Pusher
* `PUSHER_KEY`
* `PUSHER_SECRET`
* `PUSHER_APP_ID`

### 3. Migrations

Populate your new database by running

`php artisan:migrate`

### 4. Pusher

Change pusher key in /resources/assets/js/echo.js and call `gulp` to recompile, or change it in the compiled version in /public/js/echo.js (close to the bottom of the file)

### 5. First login _(not yet implemented, see workaround)_

Open `<yourdomain.com>/setup/<APP_KEY>` and follow the steps to create your first user.

#### Workaround until first time setup is implemented

Do the following to create your first user and grant him full admin abilities:

```
php artisan tinker
$u = App\User::create(['name' => 'YourNewUsername', 'email' => 'YourEmail', 'password' => bcrypt('YourPassword')])
$u->grantFullAbilities()
```