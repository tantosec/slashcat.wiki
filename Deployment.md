For deployment, you will first need to have a Slack Application or Discord bot as described [here](https://github.com/tantosec/slashcat/wiki/Setting-up-a-new-Slack-Application-or-Discord-bot).

1. Clone the repo on the deployment machine.
1. Copy `prod.example.env` to `prod.env` and fill in the relevant fields the same way as in [the development setup](https://github.com/tantosec/slashcat/wiki/Development).
1. Install docker and docker compose.
1. Install the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).
1. Enable docker daemon on startup (`systemctl enable docker`)
1. Start the app in detached mode: `docker compose -f compose.prod.yaml up -d `

Now check that it works (and inevitably debug it when it doesn't)

You probably also want to run a job and check the `@Crackbox status` command to check it is using the GPU of your device properly.