<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Git Learning Log

**Author:** karlobob
**Email:** karlo.jagape@gmail.com

**Projects:**
- [Project 1: Learn Git Fundamentals](https://nextwork.ai/projects/8bf3bcb5-a70d-418a-9c76-251365f69028)
- [Project 2: Git Pull Requests and Merging](https://nextwork.ai/projects/3ac00a14-cbfc-476a-9a2f-2d9b678880b9)

---

This repository documents two sequential NextWork Git learning projects. The first project focused on local Git fundamentals—commits, branches, merge conflicts, and pushing to GitHub. The second project built on that foundation to practice GitHub collaboration with Issues, Pull Requests, and merge strategies. Related files in this repo include [`learning-log.md`](learning-log.md) and [`.github/pull_request_template.md`](.github/pull_request_template.md).

## Table of Contents

- [Project 1: Learn Git Fundamentals](#project-1-learn-git-fundamentals)
- [Project 2: Git Pull Requests and Merging](#project-2-git-pull-requests-and-merging)
- [Reflections and Key Takeaways](#reflections-and-key-takeaways)

# Project 1: Learn Git Fundamentals

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_l5jsusg6)

## Project Overview: Learning Git Version Control

### Goals and objectives

In this project, I'm building a Git repository so that I can manage version control on this project.

## Setting Up the Development Environment

### Installing Git and Cursor

In this step, I'm setting up Git, code editor and a GitHub account so that I can start using Git and start my project.

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_ryyzlsf8)

## Configuring Git and Creating the Learning Log

### Setting up Git identity and project file

In this step, I'm setting up git identity and created a project folder so that I can write down my first markdown file.

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_d6lm2bxt)

### Understanding global Git configuration

The --global flag means it sets your identity for all git repository. Without it, you would need to configure your name and email inside every new project. Use the same email you plan to use for your GitHub account later. This links your local commits to your GitHub profile. I used a specific email because it will link for later use.

## Initializing a Repository and Making Commits

### Creating the first commits

In this step, I'm setting up a Git repository and making initial commits so that I can start tracking my changes.

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_blkivqea)

### Understanding git add vs git commit

git add prepares specific changes to be saved by staging them, while git commit permanently saves those staged changes into your repository's history.

## Branching and Working in Parallel

### Creating and switching branches

In this step, I am creating a new branch, committing changes, and initiating a merge to replicate a standard main-and-feature branch integration.

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_drz4zcda)

### Why merge conflicts occur

A merge conflict happens when two branches have different commits modifying the exact same lines of code.

## Merging Branches and Resolving Conflicts

### Merging feature branches into main

In this step, I'm merging the main and branch so that I can resolve the conflict and comple the merge commit.

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_0e34g9cu)

### Interpreting Git conflict markers

The conflict markers show me the main and the branch. The HEAD section contains the first two which are 
- Git is like a time machine for your files
- Every commit is a snapshot you can go back to 
The other section contains the following:
- Git tracks changes to files over time
- Branches let you experiment without affecting the main project
- You can merge branches back together when ready

## Publishing to GitHub

### Creating a remote repository

In this step, I'm setting up a public repository so that I can push my local repository to GitHub and verify that my commit history and branches are visible online.

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_l5jsusg6)

### Pushing local commits to GitHub

I ran git push to push my local changes to the remote repository. I needed to set a remote so Git knows where the remote repository is located.

## Bonus: Building a GitHub Profile README

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/8bf3bcb5-a70d-418a-9c76-251365f69028_5y2qcn3e)

### Commands used to publish the Profile README

In this project extension, I used the commands git push to push my README.md to the remote repository.

# Project 2: Git Pull Requests and Merging

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_hh6gr5ka)

## Project Overview: Collaborating with Pull Requests

### What this project is about

In this project, I'm using git to collaborate on the repo and I will be creating pull request and merging update into the existing repo.

## Planning Work with GitHub Issues

### Syncing the repo and creating an Issue

In this step, I'm syncing all the changes from remote repo and creating GitHub issue so that I can assign the issue to myself and understand how it works.

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_uqfpmygx)

### Issue number and planned feature

My Issue number is #1 and it plans to add a section with helpful Git learning resources including links to documentation and tutorials.

## Building a Feature Branch and Opening a Pull Request

### Creating the branch and PR

In this step, I'm creating a feature branch named after my Issue. Add a Resources section to your learning log, then commit and push. Open a Pull Request that links back to your Issue.

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_680ahudm)

### Linking the PR to the Issue

I added resource section to my PR body.

## Merging with a Merge Commit and Syncing Locally

### Merging and pulling changes

In this step, I'm merging Pull Request on GitHub and watch Issue #1 auto-close. I will also can sync my local main branch with the remote so your machine is up to date and delete the feature branch locally and on GitHub to keep things tidy.

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_hh6gr5ka)

### Merge strategy and auto-closing the Issue

I merged using git merge --no-ff behind the scenes. It creates a special merge commit that ties the feature branch history into main.

The benefit is full traceability. Anyone reading the log can see exactly which commits came from which branch. After that merge Issue #1 was automatically closed.

## Squash Merging a Second Feature Branch

### Creating the second Issue and branch

In this step, I'm creating a second GitHub Issue for your next feature, build a feature branch with multiple small commits and open a Pull Request, squash merge it, and observe the difference in your git log.

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_lwk6giz0)

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_0vuuamlc)

## Adding a Pull Request Template for Every Future PR

![Image](https://nextwork.ai/heartfelt_purple_agile_spider/uploads/3ac00a14-cbfc-476a-9a2f-2d9b678880b9_03nvz0yg)

### Why the template must live on the default branch

In this project extension, I learned that the template must be on the default branch because GitHub only scans the default branch to automatically load and render PR templates when a new Pull Request is opened.

# Reflections and Key Takeaways

## Project 1

### Tools and concepts mastered

The key tools I used include Cursor and GitHub. Key concepts I learned include navigating an AI-powered IDE, managing version control, and streamlining development workflows.

### Time and challenges

This project took me approximately 30 minutes. The most challenging part was resolving the merge conflict but I was able to manage it by removing the header and the symbols and combined both changes.

### Looking ahead

I did this project today to learn how to track a real file over time using commit, create a branch, resolve merge conflict, and push local repository to a remote GitHub. Another skills I want to learn are undo, recovery and debugging.

## Project 2

### Tools and concepts learned

The key tools I used include Git and Cursor. Key concepts I learnt include feature branches, Pull Requests, issue linking, branch deletion and pull request templates.

### Time and challenges

This project took me approximately 45mins. The most challenging part was the adding the features branches and then along the way I was able to get familiar with the git checkout command that would make it easy to check.

### Final thoughts

I did this project today to learn how to collaborate safely on code using feature branches and pull requests, while automating issue tracking on GitHub. Another skill I want to learn is Git Branching and Rebasing.

---

*Built with [NextWork](https://nextwork.ai) — [Project 1: Learn Git Fundamentals](https://nextwork.ai/projects/8bf3bcb5-a70d-418a-9c76-251365f69028) · [Project 2: Git Pull Requests and Merging](https://nextwork.ai/projects/3ac00a14-cbfc-476a-9a2f-2d9b678880b9)*
