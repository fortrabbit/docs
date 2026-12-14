---
created: 2026-06-12
updated: 2026-12-14
reviewed: 2026-12-14
reviewer: fl
ai: co-authored
title: Deploy PHP with a git push
description: 'Deploy a PHP app with git push, from a local project folder to a live website. Commit, push, and the build and release run on their own.'
naviTitle: Git push deploy
navigation.excerpt: From a local folder to a live website with git push
lead: Deploy a PHP app with git push, from a local project folder to a live website. Commit code, push it, and the deployment runs on its own.
figure:
  emoji: 📤
  text: Push code, go live.
  color: rgb(45, 55, 110)
  textColor: rgb(200, 215, 250)
links:
  - title: Git intro
    route: /dev/learn/git-intro
    property: docs
  - title: Deployment intro
    route: /platform/deployment/intro
    property: docs
  - title: The fortrabbit GitHub App
    route: /platform/deployment/github-app
    property: docs
head:
  meta:
    - name: 'keywords'
      content: 'deploy php with git, git push deploy, continuous deployment, php hosting'
topics:
  - git
  - deployment
---

## About git push deployment

Git push deployment means that the same `git push` that sends commits to a Git repo also updates the live PHP website. Git is not only a version control system here, but also part of deployment. New to Git? The [Git intro](/3.dev/15.learn/git-intro.md) covers what Git is, how to install it, and where to learn the basics.

Git transfers only the changed objects, and every deployment points to a commit, so the deployed state is versioned. fortrabbit deploys from GitHub; see [Git providers](/4.integrations/03.git-providers/01.intro.md) for GitLab, Bitbucket and custom pipelines.

## From git push to live website

There is no special `fortrabbit` Git remote: pushes go to GitHub as usual. The [fortrabbit GitHub App](/1.platform/06.deployment/02.github-app.md) listens for new commits on the branch that is connected to an [environment](/1.platform/10.objects/02.environment.md). Each push triggers a deployment pipeline:

1. The GitHub App gets notified about the push and pulls the latest code into a build container.
2. The [build commands](/1.platform/06.deployment/03.build-commands.md) run, for example `composer install`.
3. The build result is synced into the web space of the environment with rsync, which transfers only the changed files.

The [deployment intro](/1.platform/06.deployment/01.intro.md) covers the pipeline in more detail.

## Get ready

- Have [Git installed](/3.dev/15.learn/git-intro.md) on the local machine.
- Have a [GitHub](https://github.com) account.
- Have a PHP project: plain PHP, a framework or a CMS.
- Have a fortrabbit account, the :ContentLink{href="/sign-in" text="free trial" prefix="dash"} is enough.

## Step 1: Put the project in a Git repo

Skip ahead if the project is already under version control. Otherwise, open a terminal in the project folder:

```shell
git init
git add .
git commit -m "Initial commit"
```

Before the first commit, add a `.gitignore` file so generated files and secrets stay out of the repo:

```raw
/vendor/
.env
```

The `vendor` folder does not belong in Git, the deployment installs the dependencies. See the [Composer article](/3.dev/15.learn/02.composer.md) for the reasoning.

## Step 2: Push it to GitHub

Create a new repository on GitHub, then connect it to the local repo and push:

```shell
git remote add origin git@github.com:{{user}}/{{repo}}.git
git push -u origin main
```

This also works the other way around: when creating an app on fortrabbit, the GitHub App can create a fresh empty repo.

## Step 3: Connect the repo to fortrabbit

1. Sign up or log in with GitHub.
2. Install the [fortrabbit GitHub App](/1.platform/06.deployment/02.github-app.md) on the account or organization that owns the repo.
3. On fortrabbit, create an [app](/1.platform/10.objects/01.app.md).
4. Pick the repository and branch:

- The Git repo maps to the app.
- The Git branch maps to the environment: `main` for production, other branches for [staging](/3.dev/15.learn/03.staging-environments.md).

During setup, fortrabbit inspects the repo and preconfigures the deployment: when it finds a `composer.json`, the [build commands](/1.platform/06.deployment/03.build-commands.md) will include `composer install`.

## Step 4: Deploy with a git push

That was the one-time setup. From now on, deployment is part of the normal Git routine:

```shell
git commit -am "Update homepage"
git push
```

Push to deploy is the default [deployment trigger](/1.platform/06.deployment/05.trigger.md): every push to the connected branch starts a deployment automatically. Follow the progress in the [deployment logs](/1.platform/06.deployment/17.logs.md) in the dashboard, then open the app URL in the browser to see the change live.

## What gets deployed

Git only moves code: PHP classes, templates, themes, CSS, JS. Uploads, the database, and other runtime data are not part of the deployment and stay untouched on the environment. Git deployment only goes up: changes on the environment never flow back into the repository. The [deployment intro](/1.platform/06.deployment/01.intro.md) explains this separation of code and content.

## Where to go next

- Follow a framework-specific [install guide](/2.guides/index.md) for Laravel, Craft CMS, Kirby, Statamic, or WordPress.
- Run database migrations or clear caches after each deployment with [post-deploy commands](/1.platform/06.deployment/04.post-deploy-commands.md).
- Set up a [staging environment](/3.dev/15.learn/03.staging-environments.md) on a second branch.
- Something not working? See [deployment troubleshooting](/1.platform/06.deployment/20.troubleshooting.md) or :ContactUs{text="contact us"}.
