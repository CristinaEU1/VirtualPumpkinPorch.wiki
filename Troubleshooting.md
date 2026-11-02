# Troubleshooting

## `bash: build.sh: No such file or directory`

Terminal isn't in the folder that holds `build.sh`. Run `ls` to see what's there:

- **You see `build.sh.txt` or `build (1).sh`:** your browser renamed it. Rename it to `build.sh` in Finder, or run it by its real name in quotes, for example `bash "build (1).sh"`.
- **You don't see `build.sh` at all:** type `cd `, drag the **Virtual Pumpkin Porch v3** folder into Terminal, press **Enter**, then run `bash build.sh` again.

## `xcrun: error: invalid active developer path` or `swiftc: command not found`

Apple's Command Line Tools aren't installed. Run `xcode-select --install`, finish the install, and build again.

## The build stops with an error

Copy the full error text and [open an issue](https://github.com/CristinaEU1/VirtualPumpkinPorch/issues).

## "Virtual Pumpkin Porch can't be opened"

This happens with a copy you received from someone else. Right-click the app → **Open → Open**, or **System Settings → Privacy & Security → Open Anyway**. An app you built yourself opens normally.

## "You can't open the application because it isn't supported on this type of Mac"

The app was built on a different kind of Mac (Apple Silicon vs Intel). Build it yourself from the source, see [[Installation]].

## I can't see any pumpkins

- Open the panel (🎃): **Pause** may be on.
- You may be in a full-screen app. Switch off **Hide in full-screen apps** if you want them there too.
- With the Dock hidden, the porch sits right at the bottom edge of the screen.

## The little pumpkins won't sit on my window

- Check that **Sit on windows** is on in the panel.
- If the window fills the screen, there's no space above it, so they wait until there is.
- Very small windows are skipped.

## How do I stop it starting at login?

Switch off **Start at login** in the panel, or go to **System Settings → General → Login Items**, select **Virtual Pumpkin Porch** and click **−**.

## Start at login won't switch on

Move **Virtual Pumpkin Porch.app** into your **Applications** folder and try again. If macOS asks, allow it in **System Settings → General → Login Items**. The switch needs macOS 13 or later.

## My settings reset every time

Switch on **Remember my choices** in the panel's **Behaviour** section.

## The panel disappeared

Click the 🎃 in the menu bar to open it again.
