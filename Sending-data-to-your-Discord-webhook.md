## Configuring the webhook URL

First of all, open the `src/config.js` file and fill in your webhook URL.

## In your module

In your module, import the webhook utils: 
```js
const Webhook = require('../../utils/Webhook');
```

Then run the `Webhook.sendEmbed` function to send an embed.