Please refer to [the Slack Setup section](#slack-setup) for information in setting up a Slack Application, and [the Discord Setup section](#discord-setup) for information in setting up a new Discord bot.

# Slack Setup

Here are the steps to set up a new Slack application with the correct permissions set up.

1. Go to [https://api.slack.com/apps](https://api.slack.com/apps)
1. Select "Create New App" and then select "From Scratch"
1. Give it a name and choose a workspace. Then press "Create App"
1. In the side panel on the left, select "Socket Mode". Enable Socket Mode which should provide a dialogue saying "Generate an app-level token to enable Socket Mode". Give the token a name and press "Generate". Copy this token and paste it into the `SLACK_APP_TOKEN` field in `slackbot/.env`. Press "Done".
1. In the side panel on the left, select "OAuth & Permissions". Scroll down to the "Scopes" section.
1. Under "Bot Token Scopes", add the following permissions:
   
   ![image](./bot-token-scopes.png)
1. Scroll to the top and select "Install to Workspace"
1. Select "Allow"
1. Copy the Bot User OAuth Token to the `SLACK_BOT_TOKEN` section of `slackbot/.env`
1. In the side panel on the left, select "Event Subscriptions". Enable events with the slider.
1. Under "Subscribe to bot events", add the `app_mention` event. Press "Save Changes".
1. Invite the bot to your desired channel in Slack (you can use the slack `/invite` command)
1. In your desired channel in Slack, press the name of the channel to open the channel info. The Channel ID should be visible at the bottom of the "About" tab. Copy this into the `ALLOWED_CHANNEL` field in `slackbot/.env`.
1. Finally, change `BOT_TAG` in `slackbot/.env` to be `@APPNAME` where APPNAME is the name of your Slack Application.
1. Test it out by pinging your bot in the allowed channel in Slack! You should receive the following response (assuming you have the development server running):
   ![image](./expected-response.png)

# Discord Setup

1. Go to [https://discord.com/developers/applications](https://discord.com/developers/applications).
1. Select "New Application", and pick a name.
   
   ![image](./discord-new-app.png)

1. Go to "Bot"

   ![image](./discord-bot-tab.png)

1. Enable "Message Content Intent" and save changes.

   ![image](./message-content-intent.png)

1. Reset the token at the top of the page and copy it into the `DISCORD_BOT_TOKEN` field of `slackbot/.env`.
1. Go to OAuth2 on the sidebar, and select URL Generator.

   ![image](./oauth-url-generator.png)

1. Enable bot scope, then enable send messages text permission. Copy the generated URL at the bottom of the page and go to it in a browser. This should allow you to add the bot to a server you have admin permissions on.
1. In `slackbot/.env`, set `BOT_TAG` to your bot username, and `ALLOWED_CHANNEL` to your desired channel ID (instructions for finding the channel ID can be found [here](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID))
1. Test the bot by pinging it in the allowed channel in Discord.