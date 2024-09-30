# Getting help

Slashcat can mostly be used like a linux command line program. The first word of any query should be pinging the bot.
For example, `@Crackbox --help` will show the help page for the bot.

# Example commands

| Task      | Command     |
| --------- | ----------- |
| Display help | `@Crackbox --help` |
| Display help for `add` subcommand | `@Crackbox add --help` |
| Identify a hash | `@Crackbox identify 49f68a5c8493ec2c0bf489821c21fc3b` |
| List wordlists | `@Crackbox wordlists` |
| List rules | `@Crackbox rules` |
| Crack a hash | `@Crackbox add 49f68a5c8493ec2c0bf489821c21fc3b` |
| Crack a hash with a wordlist | `@Crackbox add -w rockyou.txt 49f68a5c8493ec2c0bf489821c21fc3b` |
| Crack a hash bruteforcing ASCII characters up to 8 characters long | `@Crackbox add -i -b ?a?a?a?a?a?a?a?a 49f68a5c8493ec2c0bf489821c21fc3b` |
| Crack hashes from a file | `@Crackbox add ATTACHED` (send this command with the attached file being the hash file) |
| Get status of current job | `@Crackbox status` |
| Get job queue | `@Crackbox list` |
| Pause/resume job | `@Crackbox pause` and `@Crackbox start` |
| Start job with ID 1 | `@Crackbox start 1` |
| Cancel the current job | `@Crackbox cancel` |
| Cancel the job with ID 1 | `@Crackbox cancel 1` |
| Change the priority of a job 1 to 95 (ie. reorder it in the queue) | `@Crackbox changepriority 1 95` |
| Forcefully clear any running job to reset state | `@Crackbox kill` (Use in case bot breaks) |

# Mechanisms

## Job queue

Each job gets automatically assigned a priority unless it is specifically given on creation. This priority can be changed with the `@Crackbox changepriority` command. Once the current job is finished, the job with the highest priority will be automatically started. If jobs have equal priority, either may be chosen.

Jobs can also be explicitly told to run out of order. To achieve this, first pause or cancel the current job. Then explicitly start another job using `@Crackbox start <job>`. Once this job is finished, the queue will continue from the start.

## Pausing

A paused job will resume at the most recent restore point. This means that hashcat may move backwards in the wordlist slightly when resuming a job, computing the same hashes twice.