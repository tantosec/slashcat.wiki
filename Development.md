# Local setup

Requirements
- Python version 3.12
- For ease of development, install nodejs and run `npm install -g nodemon concurrently`

1. Clone the repo
1. Execute `scripts/init-venv.sh`
1. Copy `slackbox/.env.example` to `slackbox/.env` and fill in the relevant values. The setup is described in more detail on [this page](https://github.com/tantosec/slashcat/wiki/Setting-up-a-new-Slack-Application-or-Discord-bot).
1. Copy `worker/.env.example` to `worker/.env`. You can customise the fields; in particular make sure `RULES_DIR` and `WORDLISTS_DIR` are set to the directories for your rules and wordlists respectively. I have a folder called data at the root of my repo (that is in the `.gitignore`) that I download such things to, but it can be anywhere you want.

If everything went well, then running `./scripts/dev.sh` should start the bot and hot reload on any changes.

# Project Structure

The bot is divided into two sections (each a docker container):

* `slackbot`: This handles taking commands from the user in slack. It saves all hashes, results, configurations, etc to a sqlite database.
* `worker`: This is responsible for running hashcat through an internal HTTP api. The worker can only run one hashcat instance at a time, given to it by the `slackbot`.

For adding new commands, first use `slackbot` and then implement any needed functionality on the `worker`.