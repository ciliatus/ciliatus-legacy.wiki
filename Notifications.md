# Notifications

ciliatus allows you to send out notifications for CriticalStates via different notification providers.
Currently only the Telegram provider is implemented.

## Telegram

Telegram allows you to create bots by using their master bot `BotFather`.
Detailed instructions can be found in the Telegram documentation: [https://core.telegram.org/bots#3-how-do-i-create-a-bot](https://core.telegram.org/bots#3-how-do-i-create-a-bot).

After you have obtained your bot's authorization token, set the `TELEGRAM_BOT_TOKEN` and `TELEGRAM_BOT_NAME` variables in `.env`.
To be able to receive bot messages, you now have to enable Telegram's webhook feature.
This will ask Telegram to redirect all messages directed to your bot via POST to ciliatus' API. Detailed instructions can be found here: [https://core.telegram.org/bots/api#setwebhook](https://core.telegram.org/bots/api#setwebhook). Make sure to set your `TELEGRAM_WEBHOOK_TOKEN` first. The webhook URL will be yourdomain.com/telegram/TELEGRAM_WEBHOOK_TOKEN.

After you finished the setup, you can go to you user settings and start the Telegram setup for your account.

### Troubleshooting

#### 1. No messages reach my server

This can have multiple causes. First make sure the webhook URL is correct and the token is defined in your `.env`

Telegram will only push you messages if you have a valid SSL certificate. You can either use a certificate signed by a public CA (e.g. you can obtain Let's Encrypt certificates for free) or use a self signed certificate. Make sure you use the `certificate` parameter when calling Telegram's `setWebhook` method when using self signed certificates, like it's explained in their documentation.

If you have multiple SSL certificates for multiple domains on one host it could be required that your server serves the certificate of your ciliatus domain first, in case Telegram can't handle SNI requests (I'm not 100% on this yet)

#### 2. I don't receive messages from my bot

Make sure you have contacted your bot first. Telegram bots can only talk to you, if you have initaed the conversation with /start`