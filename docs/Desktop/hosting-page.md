---
sidebar_position: 4
title: The Hosting Page
---

# The Hosting Page

**Hosting**, in the sidebar, lists every bot that has run on this computer, from every project. It's the one place to see and control all of them at once.

The number next to **Hosting** in the sidebar is how many bots are running right now. You can also open the page with **Ctrl+2** (**Cmd+2** on a Mac).

![Hosting in the sidebar, with one bot running](media/desktop-sidebar-hosting.png)

![The Hosting page](media/desktop-hosting-page.png)

## The list

The left column lists your bots, running ones first. Each shows its avatar, name and status, and either how long it has been running and how much memory it's using, or when it last ran.

![A bot in the list](media/desktop-hosting-list.png)

A bot appears here the first time you run it from its project. Click one to see it on the right.

## Controlling a bot

The right side is the same hosting view as in the project: **Run bot**, **Stop**, **Restart**, **Files**, the stats, the options and the console. See [Hosting your bot](hosting.md) for what each one does.

There's one difference: starting a bot from this page runs **the code it last ran with**. To run your latest changes, start it from its project instead, with **Run bot** or **Restart with changes**. **Open project** takes you there.

When more than one bot is running, **Stop all** at the top stops all of them.

## Removing a bot

**Remove from this computer** (shown while the bot is stopped) deletes its folder: its files, its installed packages and its log. The project on your account isn't touched, and you can run it again any time.

:::warning
If your bot keeps data with the [Databases](../Blocks/Databases/simple.md) or [Files](../Blocks/files.md) blocks, that data is in this folder too, and removing the bot deletes it. Click **Files** and copy anything you want to keep first.
:::

## Node.js

The bottom of the page shows the version of Node.js your bots run on.

![The Node.js version and the update link](media/desktop-hosting-footer.png)

**Update to the latest LTS** downloads the newest long-term-support release from nodejs.org and switches every bot to it. Stop your bots first; the link is greyed out while any are running. Each bot reinstalls its packages the next time it starts.
