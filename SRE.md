To simplify day to day task, we have built some automated tools to simplify our lives.

* **Project Board** can be found here: https://github.com/orgs/sexxi-goose/projects/1
* **Sexxi-sync** can be found here: https://github.com/sexxi-goose/sexxi-sync (Cron job to sync the repo)
* **Sexxi-webhook** can be found here: https://github.com/sexxi-goose/sexxi-webhook (Webhook server)

# Sexxi-Webhook

It is suppose to be run on caffeine. It receives the request for job on caffeine and complete the job on another machine. It is a shared machine so we can't do whatever we want. Caffeine is the only machine that can be accessed outside.

The project is making some assumptions.
We are using scratch file system because we have a limit of 4GB per user.

## Workflow:

1. listen to the webhook
2. if the event is review requested
3. and if the reviewer being requested is sexxi-bot
4. checkout the branch of the PR
5. rebase it against upstream
6. run the test
7. if suceed, it will update the PR, and push the branch to a new branch with 'bot-*'
8. else it just post a failed comment

Two big components: **server** and **job_runner**.







