---
sidebar_position: 3
title: Hosting Your Bot
---

# Hosting Your Bot on This Computer

In the desktop app, every project has a **Run** button. It starts your bot right on your computer, with a live console, and keeps it running while you carry on working.

It runs exactly what [Export](../Guide/running-your-bot.md) would give you, built by the same code, so a bot that works here works on any host.

## Before you start

Your project needs a **bot token** in its [project settings](../Guide/project-settings.md). The app runs your bot with it, the same way an exported `.env` does.

## Block editor projects

Click **Run**, beside **Export** in the editor's top bar.

![The Run button beside Export](media/desktop-editor-run-button.png)

The hosting panel opens over the editor. Click **Run bot**.

![The hosting panel in the block editor](media/desktop-run-panel.png)

DisFuse builds your **whole project**, every workspace, as it is on screen right now, and starts it.

Close the panel with the **×** or **Esc** whenever you like: the bot keeps running. While it runs, the Run button turns into a green **Running** button. If other bots are running too, the panel's title says how many, with a link to the [Hosting page](hosting-page.md).

## DisFuse Builder projects

On the project's dashboard, click **Run bot**, beside **Export bot**. It shows **Running** while the bot is online.

![The Run bot button on a Builder project's dashboard](media/desktop-builder-run-button.png)

It opens the project's **Hosting** page. Click **Run bot** there. Your changes are saved first, so what runs is always what's on your account.

![A Builder project's Hosting page](media/desktop-builder-hosting.png)

## Controls

![Controls, stats and options for a running bot](media/desktop-hosting-controls.png)

| Button | What it does |
| --- | --- |
| **Run bot** | Builds your bot from the project and starts it. After a crash it says **Start again**. |
| **Stop** | Stops the bot. It goes offline in Discord. |
| **Restart with changes** | Rebuilds the bot from your latest changes and restarts it. This is how you try out an edit. |
| **Files** | Opens the bot's folder on your computer: its code, its installed packages and the full log. |

:::tip
Changed something? Click **Restart with changes**. A running bot keeps running the code it started with until you do.
:::

## Status

The badge next to the bot's name says what it's doing.

| Status | Means |
| --- | --- |
| **Offline** | Not running. |
| **Preparing** | Setting up Node.js or writing the bot's files. |
| **Installing packages** | Installing the libraries your bot needs with npm. Only when they've changed. |
| **Starting** | The bot has started and is logging in to Discord. |
| **Online** | Logged in. The line under the name says which account and how many servers. |
| **Running** | Running, but it hasn't reported logging in to Discord (it took longer than 20 seconds, or doesn't use discord.js). |
| **Stopping** | Shutting down. |
| **Crashed** | Stopped on its own because of an error. The console says why. |

## Stats

While the bot runs, four numbers update live:

| Stat | |
| --- | --- |
| **Uptime** | How long it has been running since it last started. |
| **Memory** | How much memory the bot is using. |
| **CPU** | How much of one processor core it's using. |
| **Servers** | How many servers the bot is in. |

## Options

Two switches, saved for each bot:

| Option | |
| --- | --- |
| **Keep running after DisFuse closes** | Off by default. When on, quitting DisFuse leaves this bot online, and DisFuse stays in the menu bar or system tray to run it. See [Keeping bots online](keeping-bots-online.md). |
| **Restart if it crashes** | On by default. If the bot crashes, it starts again after a short wait, up to five times in a minute. After that it stays stopped so you can fix the error. |

## The console

Everything your bot prints appears here live, with colours, alongside messages from DisFuse itself (in blue) such as "Online as MyBot#1234 in 3 servers."

![The console](media/desktop-hosting-console.png)

| Control | |
| --- | --- |
| **Filter** | Shows only lines containing what you type. |
| **↓** | Follows new output. Scrolling up pauses it; scrolling back to the bottom resumes it. |
| **Copy** | Copies the lines shown, without colours, to paste into a support message. |
| **Eraser** | Clears the console. |

The console shows the last 2,000 lines. The full log is saved in the bot's folder as `disfuse-console.log`, so nothing is lost when you close the app.

## Things to check

When you run a bot, DisFuse checks it the same way Export does. If any part of it is unfinished, such as a block with an empty input or a Builder step with a missing value, a yellow **things to check** note appears. Click **Show** to list them; on a Builder project, each one links to where it is.

The bot runs anyway. Those parts may just not work as you built them.

## The first run downloads Node.js

Bots run on [Node.js](https://nodejs.org), the same thing you'd install to run an exported bot yourself. The first time you run any bot, DisFuse downloads the latest Node.js LTS from nodejs.org, checks it against the checksum nodejs.org publishes, and keeps it in its own folder. A progress bar shows while it downloads.

That only happens once, and every bot shares it. It isn't added to your system, and doesn't change any Node.js you already have installed.

The version in use is shown at the bottom of the [Hosting page](hosting-page.md#nodejs), where you can update it.

## Where your bots' files are

Each bot has a folder with the same files as an exported ZIP (`index.js`, `package.json` and `.env`), plus its installed packages and its log.

| | Folder |
| --- | --- |
| **macOS** | `~/Library/Application Support/DisFuse/bots/` |
| **Windows** | `%APPDATA%\DisFuse\bots\` |

Click **Files** to open a bot's folder directly.

If your bot uses the [Databases](../Blocks/Databases/simple.md) or [Files](../Blocks/files.md) blocks, its data is saved in this folder too, and stays there between runs.

:::danger
The `.env` file in a bot's folder is your bot token in plain text, just like an exported ZIP. Don't share the folder or upload it anywhere.
:::

## Good to know

- **Run each bot in one place at a time.** If the same bot is also running on a host, or on a collaborator's computer, both copies answer every command and you'll see double replies. Stop one.
- **The bot uses your computer and your internet.** It goes offline when your computer sleeps, shuts down or loses its connection. See [Keeping bots online](keeping-bots-online.md).
- **Hosting is always set up for Node.js and npm**, whatever your [Export settings](../Features/settings.md#export) say. Those settings only change downloaded ZIPs.
- **Collaborators** can run a shared project only if they can see its bot token. If the owner has hidden it, ask them to host it instead.

Something not working? See [Troubleshooting](troubleshooting.md).
