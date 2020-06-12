To simplify day to day task, we have built some automated tools to simplify our lives.

* **Project Board** can be found here: https://github.com/orgs/sexxi-goose/projects/1
* **Sexxi-sync** can be found here: https://github.com/sexxi-goose/sexxi-sync (Cron job to sync the repo)
* **Sexxi-webhook** can be found here: https://github.com/sexxi-goose/sexxi-webhook (Webhook server)

# Sexxi-Webhook

A CI job server built using Rust that runs rust-lang test suite using CSC machines. It runs on the caffeine node since it is the only CSC machines exposed to the network. It then use other CSC machines to run build/test jobs.

The job server caches build log file in a public static file server and the job queue information can be accessed through /jobs endpoint.

Caffeine is a shared machine so we can't do whatever we want, this is why build/test jobs are being run on another machine.

The project is making some assumptions:
* We are using scratch file system because we have a limit of 4GB per user.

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

## Setup

You should ssh on caffeine `ssh [userid]@caffeine.csclub.uwaterloo.ca`

If `cargo build` does not work, this means you need to install rust and cargo. You can do so using `curl https://sh.rustup.rs -sSf | sh`

https://github.com/sexxi-goose/sexxi-webhook/blob/master/README.md

### Log files

If you don't have one yet, add a `build-logs` directory under your `www` directory

### Scratch

If you don't have a scratch folder yet, make one `mkdir /scratch/[userid]`

Add a symbolic link to your directory `ln -s /scratch/[userid] $HOME/scratch`

#### Option 1: SSH

Clone the `sexxi-goose/rust` repo using SSH

Run `git remote add upstream git@github.com:rust-lang/rust.git`

You will also need to add your ssh key to the ssh-agent:

```sh
$ eval $(ssh-agent -s)
$ ssh-add -k ~/.ssh/id_rsa
```

You can now confirm everything works by running `ssh git@github.com`. If there are no error messages, you are all good!

#### Option 2: HTTPS

**THIS IS BAD!!!! DON'T DO THIS UNLESS YOU HAVE TO. KILL YOUR TOKEN WHEN DONE!!!**

Add the following to your `~/.bashrc`: `curl -u sexxi-bot:[token] https://api.github.com/user`

Clone the `sexxi-goose/rust` repo using HTTPS

Run:
```
git remote add upstream https://github.com/rust-lang/rust.git
git remote remove origin
git remote add origin https://sexxi-bot:[token]@github.com/sexxi-goose/rust.git
```






