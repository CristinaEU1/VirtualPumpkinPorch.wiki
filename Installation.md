# Installation

Virtual Pumpkin Porch is built on your own Mac from its source code. It takes a few minutes the first time and needs no Apple developer account.

## 1. Download

1. Open the [repository](https://github.com/CristinaEU1/VirtualPumpkinPorch).
2. Click **Code → Download ZIP** and unzip it (double-click the file).
3. Inside you'll find the **Virtual Pumpkin Porch v3** folder with `VirtualPumpkinPorch.swift`, `build.sh`, `AppIcon.png`, `README.md`, `LICENSE` and `faces-preview.png`.

## 2. Install Apple's Command Line Tools (first time only)

Open **Terminal** (Applications → Utilities), then run:

```
xcode-select --install
```

Click **Install** in the window that appears and wait for it to finish. If it says the tools are already installed, you're set.

## 3. Build

1. In Terminal, type `cd ` (with a space after it).
2. Drag the **Virtual Pumpkin Porch v3** folder from Finder into the Terminal window and press **Enter**.
3. Run:

   ```
   bash build.sh
   ```

You'll see "🎃 Carving pumpkins..." and then "✅ Done!".

## 4. Start it

Double-click **Virtual Pumpkin Porch.app**, which now sits in the same folder. A 🎃 appears in your menu bar, and the pumpkins settle in.

On first launch, a short note explains the optional data tracking and asks whether to turn it on. See [[Privacy and Stats]].

Click the 🎃 to open the control panel. See [[Using Virtual Pumpkin Porch]].

Optional, but needed for *Start at login*: move the app into your **Applications** folder.

## Start automatically at login

Move the app into **Applications**, then switch on **Start at login** in the panel's **Behaviour** section (macOS 13 or later). If macOS asks, allow it in **System Settings → General → Login Items**.

On macOS 12, add it by hand: **System Settings → General → Login Items → +**, then choose **Virtual Pumpkin Porch.app**.

## Update to a newer version

1. Quit the running app from the 🎃 (from 3.0 on, **Quit** is at the bottom of the panel; in earlier versions, it's in the menu). Do this before rebuilding: the app saves your stats every 30 seconds and when you quit, so quitting properly keeps the last few seconds too.
2. Replace the old files (`VirtualPumpkinPorch.swift`, `build.sh`, `AppIcon.png`) with the new ones.
3. Run `bash build.sh` again and reopen the app.

### Your stats are kept

Your stats live in their own folder, separate from the app:

```
~/Library/Application Support/Virtual Pumpkin Porch/
```

Rebuilding only replaces the app, never these files, and the new version reads them, so your counts carry on where they left off.

**Optional safety copy:** before updating, open the panel → **Your data → Open data folder** and copy the files somewhere safe, such as your Desktop. If anything goes wrong, quit the app, put the copies back in the same folder, and reopen it.

The only things that clear your stats are **Delete my data** in the panel and deleting the `Virtual Pumpkin Porch` folder above.

**Coming from the old name, "Pumpkin Porch":** the app is now called **Virtual Pumpkin Porch.app**. Your stats and choices move over automatically the first time it starts. Delete the old **Pumpkin Porch.app**, and if you used *Start at login*, switch it on again in the panel.

**Updating to 3.0 from 2.1 or earlier:** your totals carry over. Version 3.0 asks once whether to turn data tracking on; choose **Turn on data tracking** to keep counting. See [[Privacy and Stats]].

## Uninstall

1. Switch off **Start at login** in the panel, or remove it from Login Items.
2. Click **Quit** at the bottom of the panel.
3. Delete **Virtual Pumpkin Porch.app**.
4. Optional: delete your data folder, `~/Library/Application Support/Virtual Pumpkin Porch`.
