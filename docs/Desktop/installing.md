---
sidebar_position: 2
title: Installing the App
---

# Installing the App

## Download

Download DisFuse from **[disfuse.xyz/app](https://disfuse.xyz/app)**. The page picks the right download for your computer, and lists the others underneath.

| Computer | Download |
| --- | --- |
| Mac with Apple Silicon (M1 and newer) | **macOS (Apple Silicon)**, a `.dmg` |
| Mac with an Intel processor | **macOS (Intel)**, a `.dmg` |
| Most Windows PCs (Intel or AMD) | **Windows x64**, a `.exe` |
| Windows on ARM (Snapdragon) | **Windows ARM**, a `.exe` |

Not sure which Mac you have? Open the Apple menu → **About This Mac**. "Chip: Apple M…" means Apple Silicon; "Processor: Intel" means Intel.

## Install it

### macOS

1. Open the `.dmg` you downloaded.
2. Drag **DisFuse** onto the **Applications** folder.
3. Open DisFuse from Applications or Launchpad.

### Windows

1. Run the `.exe` you downloaded.
2. Follow the installer. You can choose where to install it, and it does not need administrator rights.
3. DisFuse opens when it finishes, and adds shortcuts to the desktop and Start menu.

## Opening it for the first time

DisFuse isn't signed with a paid Apple or Microsoft developer certificate yet, so the first time you open it, your computer warns you that it doesn't recognise the developer. This is expected, and you only have to do it once.

### macOS

macOS says DisFuse "cannot be opened" or "could not be verified", and offers only **Done** or **Move to Trash**. Click **Done**, then:

1. Open **System Settings → Privacy & Security**.
2. Scroll down to the **Security** section. You'll see a message about DisFuse being blocked.
3. Click **Open Anyway** next to DisFuse.
4. Confirm with your password or Touch ID, and click **Open Anyway** again if asked.

DisFuse opens, and macOS remembers your choice from then on.

### Windows

Windows SmartScreen shows a blue **"Windows protected your PC"** window when you run the installer.

1. Click **More info**.
2. Click **Run anyway**.

The installer then runs normally.

:::warning
Only do this for DisFuse downloaded from [disfuse.xyz/app](https://disfuse.xyz/app) or the official [GitHub releases](https://github.com/millionxsam/DisFuse-Desktop/releases). Never bypass these warnings for a copy someone sent you.
:::

## Signing in

The app opens on a **Welcome to DisFuse** screen. Click **Sign in with Discord** and a Discord window opens to sign you in, the same as on the website. When it's done, you land on your projects.

Signing out (the arrow next to your name, bottom left) also forgets the Discord sign-in, so someone else can sign in with their own account.

## Updates

DisFuse checks for updates when it opens and every few hours. Updates download in the background, and are installed the next time you quit DisFuse, or straight away if you choose **Restart to update**. A running bot is never restarted behind your back. See [Updates](settings.md#updates).

## Uninstalling

- **macOS:** quit DisFuse (from the menu bar icon, choose **Quit DisFuse and stop all bots**), then drag DisFuse from Applications to the Trash.
- **Windows:** **Settings → Apps → Installed apps**, find DisFuse, and choose **Uninstall**.

Uninstalling keeps the app's data folder, with any bots it hosted. To remove it too, delete the folder listed in [Where your bots' files are](hosting.md#where-your-bots-files-are). Your projects are on your account, so they aren't affected either way.
