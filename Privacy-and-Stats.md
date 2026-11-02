# Privacy and Stats

## The short version

- **Opt-in:** data tracking is **off** until you turn it on.
- **Local only:** everything stays on your Mac. Virtual Pumpkin Porch makes no network connections at all.
- **Anonymous:** records carry a random ID, not your name.
- **Your choice:** keep your data to yourself, or share an export with the app's author to support research on the app.

## Turning tracking on or off

On first launch, Virtual Pumpkin Porch explains what it records and asks whether to turn tracking on. You can change your mind anytime with the **Data tracking** switch in the panel's **Your data** section.

- **On:** the app records the events below and updates your totals.
- **Off:** all recording stops. What was already recorded stays on your Mac until you delete it.

## What is recorded (only while tracking is on)

| Event | When | Details |
|---|---|---|
| `session_start` | The app starts | macOS version, number of screens, all current settings |
| `session_end` | The app quits | How long the session lasted |
| `app_updated` | First start of a new version | From which version, to which |
| `setting_changed` | You change a setting | Which setting, from what, to what |
| `panel_open` / `panel_close` | You open or close the panel | How long it was open |
| `panel_minimize` / `panel_restore` | You minimise the panel to the Dock or bring it back | |
| `pause` / `resume` | You pause or resume | How long it was paused |
| `fright` | You point at a pumpkin | |
| `bat` | A bat flies past | |
| `hop` | A pumpkin hops onto a window | |
| `tracking_on` / `tracking_off` | You switch tracking | Settings at that moment |
| `data_exported` | You export your data | |

Every event has a timestamp **to the second**, in your local time with its UTC offset (for example `2026-11-01T00:49:12+02:00`), the app version and the random install ID.

**Running totals** (shown under **Pumpkin stats**): time running and paused, time with each face style, frights, bats, hops, panel opens and time open, how often each setting was changed, how many times the app started, and every app version seen.

## What is never recorded

- which apps, windows, websites or files you use
- window titles or contents. The app only looks at **where** the front window is, so the little pumpkins know where to sit
- your name, email, user name or anything from your accounts

The app needs no special macOS permissions (no Screen Recording, no Accessibility).

## Where it lives

```
~/Library/Application Support/Virtual Pumpkin Porch/
```

| File | What's in it |
|---|---|
| `events.jsonl` | The event log, one line per event |
| `stats.json` | Running totals |
| `settings.json` | Your choices (only if *Remember my choices* is on), the tracking switch and the random ID |

Open it with **Your data → Open data folder**.

## Exporting your data

**Export my data (CSV + JSON)** creates a folder on your Desktop with:

- `events.csv`: the event log, ready for Excel, SPSS or R
- `events.json`: the same events as JSON
- `totals.json`: your running totals
- `about-this-export.txt`: what each field means

Please look through it before sharing. Sharing is entirely your choice.

## Deleting your data

**Delete my data** permanently erases the event log and totals, and gives your installation a new random ID, so nothing you shared earlier can be linked to new data. Your choices are kept. Exports already saved elsewhere are not touched.

## Updating keeps your totals

Rebuilding or updating the app never touches this folder, so your totals carry on. See [[Installation]].
