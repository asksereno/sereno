---
description: Sets up Sereno to watch this project's scheduled jobs, so a missed or failed run sends an alert. Use when someone says "watch my jobs", asks to monitor their cron jobs or scheduled tasks, or wants to hear when one fails or doesn't run. Not for writing a new scheduled job, or for watching something that is running once now, like a build, a deploy or a script, or a log or a file.
---

1. Call `whats_failing` on the Sereno connection. Ask for the list of all checks and leave the project out, so you see the jobs already watched anywhere in the account. If the answer has something to tell the owner, pass it on.
2. Follow the steps it returns for setting up checks, in order. They say where to look for jobs, when to stop for the person's yes, and how to add each report line and test it.
3. If Sereno refuses a job, for example because the account is at its limit, tell the person what Sereno said and which jobs are still not watched.

If you can't find `whats_failing`, or it asks for a sign-in, tell the person to type `/mcp`, pick the Sereno connection (its address is asksereno.com/mcp), sign in and press Allow, then ask again.
