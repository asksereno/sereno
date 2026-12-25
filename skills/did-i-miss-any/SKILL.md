---
description: Compares this project's scheduled jobs with the ones Sereno watches, and lists those nobody is watching. Use when someone asks "did I miss any?" about their jobs, which cron jobs or scheduled tasks aren't monitored, or whether everything is watched. Not for a run that was missed or failed, and not for anything else they may have forgotten.
---

1. Call `whats_failing` on the Sereno connection. Ask for the list of all checks and leave the project out, so you see the jobs already watched anywhere in the account. If the answer has something to tell the owner, pass it on.
2. Find the scheduled jobs the way its steps for setting up checks say, and leave out the ones already watched.
3. List only the jobs that aren't watched: what each does, when it runs and where. Include a job whose check is paused or retired, and say which it is. If there are none, say so. Then name any watched job that Sereno says doesn't alert, and why.
4. Name the places you looked, and any you couldn't look in. Change nothing. If the person then wants a job watched, follow the rest of those steps.

If you can't find `whats_failing`, or it asks for a sign-in, tell the person to type `/mcp`, pick the Sereno connection (its address is asksereno.com/mcp), sign in and press Allow, then ask again.
