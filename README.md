# Sereno for Claude Code

Sereno watches your scheduled jobs: cron lines, GitHub Actions schedules, Vercel crons and Supabase cron jobs. Each job reports to Sereno when it runs. If a run fails or never comes, Sereno sends you an alert.

This plugin connects Claude Code to Sereno, so you can set that up and ask about it in your own words.

## Install

Run this in a terminal:

```sh
claude plugin install sereno --marketplace asksereno/sereno
```

It needs Claude Code 2.1.292 or later.

Then start a new Claude Code session, type `/mcp`, pick Sereno and choose Authenticate. Your browser opens on Sereno. Sign in with your email (a new email makes your account) and press Allow. Leave "Set up and change checks" and "Silence, pause or loosen alerts" ticked, because Claude needs both to set up jobs.

If you already added Sereno to Claude Code, keep it. The plugin uses that connection, so you don't sign in twice. If it isn't signed in, sign in to it from `/mcp`.

## What to ask

- "Watch my jobs" finds the scheduled jobs in your project and asks which ones to watch. After your yes, Claude adds a report line to each and sends a test.
- "What's failing?" tells you which jobs broke and why, and proposes a fix. Claude waits for your yes before it changes your code or re-runs a job.
- "Did I miss any?" lists the scheduled jobs that Sereno isn't watching yet.

You can also type `/sereno:watch-my-jobs`, `/sereno:whats-failing` or `/sereno:did-i-miss-any`.

## What it costs

The plugin is free. Sereno's free plan covers 10 jobs, with alerts by email and in Slack and Discord, and 3 fixes a month. A fix is when Sereno starts Claude because a job failed. You turn that on in Sereno, and it needs a paid Claude plan with scheduled tasks and a GitHub repository. Asking "what's failing?" yourself doesn't use one.

## What it adds

The plugin is a few text files: the address of Sereno (`https://asksereno.com/mcp`) and instructions for the three questions. It has no programs and collects nothing itself. Sereno's [privacy page](https://asksereno.com/privacy) says what Sereno keeps about your jobs.

## Update or remove

Claude Code doesn't update this plugin by itself unless you turn that on. To get the latest version, run both lines, then start a new session:

```sh
claude plugin marketplace update sereno
claude plugin update sereno@sereno
```

If `/mcp` then says Sereno needs authentication, sign in again. If you saved permission rules for Sereno's tools, check them too: an update can change the tools' names.

To remove it:

```sh
claude plugin uninstall sereno@sereno
claude plugin marketplace remove sereno
```

Your jobs keep reporting to Sereno after you remove the plugin.

## Help

Write to contact@asksereno.com, or read the [docs](https://asksereno.com/docs).
