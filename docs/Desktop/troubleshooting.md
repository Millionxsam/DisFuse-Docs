---
sidebar_position: 7
title: Troubleshooting
---

# Troubleshooting the Desktop App

When a bot won't run, the hosting panel shows a red note saying why, and the console underneath usually shows the details. Find the message below.

## "Couldn't run the bot"

These appear before the bot starts.

| Message | Fix |
| --- | --- |
| **This bot has no token yet.** | Add your bot's token in the project's [settings](../Guide/project-settings.md), then click **Run bot** again. |
| **You can't see this bot's token, so it can't run on your computer.** | The project is shared with you and its owner has hidden the token. Ask the owner to host it, or to let you see the token. |
| **The editor is still loading.** / **The project is still loading.** | Wait for the project to finish opening, then try again. If the editor shows a "Project Setup Incomplete" message, add the bot token in project settings first. |
| **This bot's files are missing. Start it from its project instead.** | The bot's folder was deleted. Open the project and run it from there, which rebuilds the files. |

## The bot stopped

When a bot stops by itself, its status turns to **Crashed** and the note says **The bot stopped**. Scroll the console up to the first red lines: that's the error.

| In the console | Means |
| --- | --- |
| `An invalid token was provided` | The token in project settings is wrong or was reset. Paste the current one from the Discord Developer Portal, then **Run bot**. |
| `Used disallowed intents` | Privileged intents are off in the Discord Developer Portal. See [Creating a bot](../Guide/creating-a-bot.md). |
| `npm install failed` | A package couldn't be installed. The lines above it say which one. Check your internet connection and run it again. |
| `It crashed 5 times in a minute, so it won't be restarted automatically.` | The bot keeps failing on the same error. Fix the error shown above it, then start it again. |
| `The bot exited with code 0` | The bot ended by itself without an error. It isn't restarted automatically. |

For errors from your bot's own blocks, see the general [Troubleshooting](../Help/troubleshooting.md) page.

## Node.js won't download

The first run downloads Node.js from nodejs.org.

| Message | Fix |
| --- | --- |
| **Couldn't download Node.js** or **Couldn't find a Node.js release** | nodejs.org couldn't be reached. Check your internet connection, and that a firewall, VPN or school/work network isn't blocking nodejs.org. |
| **The Node.js download didn't match its published checksum, so it wasn't used.** | The download was damaged or altered on the way. Try again, ideally on another network. |
| **Stop your running bots before updating Node.js.** | Stop every bot, then click **Update to the latest LTS** again. |

## Common problems

**The bot says Running, not Online.** It hasn't reported logging in after 20 seconds. Usually it's still connecting, or the token or intents are wrong; check the console.

**Every command answers twice.** The same bot is running somewhere else too: on a host, in another copy of DisFuse, or on a collaborator's computer. Stop one of them.

**My changes aren't showing up in Discord.** A running bot keeps the code it started with. Click **Restart with changes** in the project. Starting it from the Hosting page or the tray menu runs the code it last ran with.

**The bot went offline by itself.** Your computer slept, lost its internet connection, or DisFuse was quit. See [Keeping bots online](keeping-bots-online.md).

**The app shows "You're offline".** DisFuse needs the internet to open and save projects. It reconnects by itself when your connection is back, and bots already running keep running meanwhile.

**macOS says DisFuse can't be opened, or Windows says it protected your PC.** See [Opening it for the first time](installing.md#opening-it-for-the-first-time).

**Sign-in was cancelled.** The Discord window was closed before signing in finished. Click **Sign in with Discord** again.

## Getting help

[Join the DisFuse Discord server](https://dsc.gg/disfuse) and post in the support channel. Say you're using the desktop app, which system you're on (macOS or Windows), and paste the error: the console's **Copy** button copies what it shows, and the full log is `disfuse-console.log` in the bot's folder (click **Files**).
