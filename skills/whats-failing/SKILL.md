---
description: Asks Sereno which scheduled jobs are failing or didn't run, finds out why, and proposes a fix. Use when someone asks "what's failing?" about their jobs, whether a cron job, backup or scheduled task ran, or why one failed or sent an alert. Not for failing tests, builds, type checks or pull request checks, or for an error in code that isn't a scheduled job.
---

1. Call `whats_failing` on the Sereno connection. Ask for the list of all checks too. If the answer has something to tell the owner, pass it on. If Sereno says its own check has stopped, say that first.
2. If the list is empty, or the person asked about a job that isn't in it, call `whats_failing` again without a project. If that doesn't find it and nothing was left out of the list, say that Sereno isn't watching that job, or any jobs yet, and offer to set it up. Don't say that nothing is failing. If the list was cut short, ask again with that job's project, and if it still isn't there, say you couldn't see every job. If the list has jobs but none from this project, say that Sereno isn't watching any of this project's jobs and offer to set that up, then go on.
3. If the person asked about a job in the list, use `check_details` to say when it last ran and how it went.
4. If no job is failing now, say so in a sentence. Add any job that failed and recovered, any failure in another project, and any problem Sereno reports with itself.
5. If a job is failing, follow the steps it returns for fixing a failed job as far as the plan. Tell the person in plain words what broke, since when and why, and what you would change. The person only asked a question, so wait for their yes before you change or re-run anything. If Sereno woke you and nobody is there, follow its steps for that instead.
6. After the yes, follow the rest of those steps.

If you can't find `whats_failing`, or it asks for a sign-in, tell the person to type `/mcp`, pick the Sereno connection (its address is asksereno.com/mcp), sign in and press Allow, then ask again.
