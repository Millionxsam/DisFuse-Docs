---
sidebar_position: 5
title: Keeping Bots Online
---

# Keeping Bots Online

A bot you run in the desktop app runs in its own process, separate from the window. Here's what keeps it running and what stops it.

## While DisFuse is open

Your bot keeps running whatever you do in the app: close its hosting panel, open another project, edit something else, or open a new window. Several bots can run at once.

## Closing the window

- **macOS:** closing the window doesn't quit DisFuse. It stays in the Dock, and your bots keep running. Click the Dock icon to open the window again.
- **Windows:** closing the last window quits DisFuse, as described below.

## Quitting DisFuse

When you quit (**Cmd+Q**, **Quit** from the Dock, or closing the last window on Windows):

- Bots **without** "Keep running after DisFuse closes" stop. If any are running, DisFuse asks first. Tick **Don't ask me again** to skip the question in future; turn it back on in [Desktop app settings](settings.md).
- Bots **with** "Keep running after DisFuse closes" stay online. DisFuse closes its windows and carries on in the background, in the menu bar (macOS) or the system tray (Windows), only to run them. A notification tells you it's still running.

If no bot is set to keep running, DisFuse quits completely.

## Keep running after DisFuse closes

Turn it on in the bot's hosting panel, or from the menu bar / tray menu. It's saved for each bot, so you choose which bots outlive the app.

![The Keep running and Restart if it crashes options](media/desktop-hosting-controls.png)

A bot set to keep running stops only when you:

- click **Stop**,
- choose **Quit DisFuse and stop all bots** from the menu bar or tray icon, or
- shut down, restart or log out of your computer.

## The menu bar and tray icon

While a bot is running, DisFuse shows its icon in the **menu bar** at the top of a Mac's screen, or in the **system tray** at the bottom right of a Windows taskbar. A green dot on it means at least one bot is running. Hover over it to see how many.

Click it (on Windows, click or right-click) to open its menu:

| Item | |
| --- | --- |
| *Each running bot* | Its status and uptime. Hover for **Open console**, **Open project**, **Restart**, **Stop**, and **Keep running after DisFuse closes**. |
| **Open DisFuse** | Opens the window. On Windows, double-clicking the icon does the same. |
| **Hosting** | Opens the [Hosting page](hosting-page.md). |
| **Stop all bots** | Stops every running bot. |
| **Quit DisFuse and stop all bots** | Quits completely. Every bot goes offline, including those set to keep running. |

**Restart** from this menu runs the code the bot last ran with, like the Hosting page. When an update is ready, the menu also offers **Restart to update**.

By default the icon only appears while a bot is running or DisFuse is in the background. To always show it, turn on **Always show DisFuse in the menu bar** (or **system tray**) in [Desktop app settings](settings.md).

:::tip Windows
Windows may tuck new tray icons behind the **^** arrow on the taskbar. Drag the DisFuse icon out onto the taskbar to keep it visible.
:::

## When it crashes

With **Restart if it crashes** on (the default), a bot that stops with an error starts again by itself after a few seconds. If it crashes more than five times in a minute, DisFuse stops trying and leaves it **Crashed**, because something in the bot needs fixing. The console says what went wrong.

DisFuse also shows a notification when a bot crashes. Click it to open that bot's console. You can turn this off, or turn on a notification for when a bot comes online, in [Desktop app settings](settings.md).

## Sleep, shutdown and your internet

A bot on your computer is only online while your computer is:

- **Awake.** When your computer sleeps, the bot goes offline. Turn on **Keep the computer awake while bots are running** in [Desktop app settings](settings.md) to stop it falling asleep by itself while a bot runs. The screen can still turn off. Closing a laptop's lid still puts it to sleep.
- **On.** Shutting down, restarting or logging out stops every bot. To get them back automatically, turn on **Open DisFuse when you log in to your computer**; then open DisFuse and run them again.
- **Connected.** Without internet, your bot can't reach Discord. discord.js reconnects by itself when the connection comes back.

## Updates

DisFuse never updates while you aren't looking. An update is installed when you quit, or when you choose **Restart to update**. If bots are running, DisFuse asks first, because every bot goes offline while it restarts. Start them again once it reopens.

## For bots that must always be online

Hosting on your computer is perfect for building, testing and bots you only need while your computer is on. If people depend on your bot around the clock, [export it](../Guide/running-your-bot.md) and run it on a dedicated host. See [Hosting your bot](../Help/hosting.md).
