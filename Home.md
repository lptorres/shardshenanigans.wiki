## Background
This bot was primarily inspired by https://swgohdiscordbot.github.io/. In fact, my SWGOH arena shardmates and I originally used swgohdiscordbot on our discord server. However, glitch.com has recently banned ping bots and a migration to a different service was required. I'm not privy to node.js (the language that swgohdiscordbot was written in) so I chose to write my own version with pretty much the same functionality, but in Python.

## Setting up
Disclaimer: I've long since retired from SWGOH, so I wasn't really inclined to make the setup easy for non-technical people. You'll at least need to be familiar with Git/GitHub, and Heroku.
### Discord
Prepping Discord is exactly the same as with swgohdiscordbot.
1. Browse to https://discordapp.com/developers/applications/.
1. Click "Create an application" (You can set an icon and give the project a name, but it doesn’t really matter. What you set here won’t appear anywhere besides the Discord application list.).
1. Click "Copy" under "Client ID", and paste the Client ID somewhere. You’ll need it later on.
1. Select "Bot" under "Settings".
1. Click "Add Bot" and set the bot’s name and icon.
1. Now, click "Copy" under "Token", and again paste this somewhere for later use.
1. Replace the zeros in this URL with the Client ID from step 3: https://discordapp.com/api/oauth2/authorize?client_id=000000000000000000&scope=bot&permissions=8
1. Copy the edited URL into your browser and you’ll be prompted to choose which server the bot should join. Select the channel you want the bot to operate in and copy the last part of the URL. The numbers after the last slash are the Channel ID. (For example, in https://discordapp.com/channels/000000000000000000/111111111111111111 the Channel ID is 111111111111111111). **Note:** It's recommended that you create a dedicated channel for this bot, because the bot deletes all messages in the channel before sending the message containing the countdown.
### Heroku
1. First, fork or [duplicate](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/duplicating-a-repository) this repo into your own.
1. Checkout the `heroku` branch and update _shard-data.json_ as needed. The format of the payout data is like so:

    ```
    [
        {
            "name": "player1",
            "emoji": ":flag_au:",
            "swgoh.gg": "<https://swgoh.gg/p/123456789>",
            "payout": "08:00"
        },
        {
            "name": "player2",
            "emoji": ":flag_kr:",
            "swgoh.gg": "<https://swgoh.gg/p/123456789/>",
            "payout": "13:00"
        },
        ...
    ]
    ```
    The emoji code shows up before the player's name and can be any valid emoji code, and the payout time is in UTC. After editing the data, make sure to commit your changes.
1. Create a heroku app, and define the following Config vars:
   | Name | Description |
   | --- | --- |
   | AUTH_PASSWORD | Password that ping bots will provide when connecting to the app. |
   | AUTH_USERNAME | Username that ping bots will provide when connecting to the app. |
   | BOT_TOKEN | The bot token copied from Step 6 of the [Discord setup](#discord). |
   | CHANNEL_ID | The channel id from Step 8 of the [Discord setup](#discord). |
   | CORS_ALLOWED_ORIGINS | Domains of bots, separated by commas, allowed to access the app. For example: `uptimerobot.com` will only allow uptimerobot. `uptimerobot.com, pingdom.com` will allow uptimerobot.com and pingdom.com. You can also just provide the value `*` to allow any domains.
   | LOG_LEVEL | _Optional_. The default is `20`. Set this to `10` to view more detailed debugging logs in the app logs. |
   | SHARD_DATA | _Optional_. Set this to the path of the shard data json file in your repo, if you don't name it the default (`shard-data.json`). |
1. Deploy the Heroku app.
If the app was deployed successfully and is actually running, you should be able to access it on your browser at `https://<your-app-name>.herokuapp.com/payouts`. For example, mine is deployed on https://shardshenanigans.herokuapp.com/payouts. If you see a page saying it's unauthorized, that's fine - it's running as intended.
### Uptimerobot
Setup is mostly the same as swgohdiscordbot. Technically you don't have to use uptimerobot, just make sure that whatever pingbot you use supports HTTP Basic Authentication.
1. Log in to https://uptimerobot.com/.
1. Browse to the Dashboard and click on "+ Add New Monitor".
1. Choose "HTTP(S)" for monitor type, give it a name, and paste the Heroku app's URL (including the `/payouts` part) into the URL field.
1. Set the interval to 5 minutes.
1. Show the Advanced Settings, and then Authentication Settings.
1. Under username and password, enter the values of `AUTH_USERNAME` and `AUTH_PASSWORD` from the config vars in step 3 of the [Heroku setup](#heroku). Make sure that `HTTP Basic` is selected as the Authentication Type.
1. Finally, click on "Create Monitor"

If everything was set-up correctly, you should start seeing countdown messages from the bot on your discord channel. A message can contain up to 25 payouts, so expect the bot to send 1 message per 25 payouts.