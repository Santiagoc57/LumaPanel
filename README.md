# Luma Control

Group notifications and tune screen brightness.

**[Get started](#build)** · [Español](docs/README.es.md) · [Contact](https://github.com/Santiagoc57/LumaPanel/issues/new?title=Contact%20%7C%20Luma%20Control) · [![CI](https://github.com/Santiagoc57/LumaPanel/actions/workflows/build.yml/badge.svg)](https://github.com/Santiagoc57/LumaPanel/actions/workflows/build.yml)

**Try it.** Install the Android app and review the permissions for each feature. Try grouping test notifications before granting access on your everyday phone.

<img src="docs/assets/social-preview.png" width="480" alt="Luma Control · Android · Notifications">

Android's notification shade is crowded and the same on every phone; its adaptive brightness learns slowly and keeps
changing its mind. **Luma Panel** replaces the shade with a cleaner one that groups notifications, lets you reply,
snooze and hide them, and puts music, brightness and toggles a swipe away. **Luma Control** follows a brightness
curve you draw once. Both live in the same APK (package `com.lumacontrol.android`).

> [!NOTE]
> Made for a Motorola edge+ 2022 on Android 14; it works on other phones, but some panel tricks lean on that skin.
> The interface is in Spanish. This app is also part of the [Luma monorepo](https://github.com/Santiagoc57/LumaBright).

## Features

### Luma Panel (notifications)

| Feature | Description |
| --- | --- |
| **A shade of its own** | Pull down from the top strip and the panel follows your finger. It replaces the system shade only when that shade is really open, so heads-up notifications are left alone. |
| **New and Earlier** | Notifications split into *New* and *Earlier*, stacked by bursts, with an "ongoing" pill for calls and timers. |
| **Swipe gestures** | Short swipe → options (snooze, mute, hide, settings); long swipe → dismiss. |
| **Smart replies** | Android's suggestions, then the app's own choices, then Spanish rules. |
| **Remind me later** | Brings a notification back at the time you choose. |
| **Clear everything** | Notifications that can't be cleared are hidden inside Luma instead. |
| **Quick toggles** | Wi‑Fi, Bluetooth, data, location, airplane, flashlight, wallet and profiles in sliding pages; instant with Shizuku, through Settings otherwise. |
| **Music card** | Big card with blurred artwork and large buttons; for YouTube, a playback-speed row. |
| **Widgets and tiles** | *Luma Eventos* (up to three glass cards with music and speed controls), a panel widget and Quick Settings tiles. |
| **Notes** | "📌 Pin to Luma" from any text selection or Share: the note stays in the panel and on the widget until you dismiss it. |
| **Screenshots** | Three-finger swipe down (Shizuku), then a card to crop, share or send to the trash. |
| **Night dimmer** | A black or amber layer for when the minimum brightness is still too bright. |
| **Bank mode** | Switches the panel's accessibility service off for 10 minutes so banking apps open, then turns it back on by itself. Without the adb permission, a notification asks you to do it. |

### Luma Control (brightness)

| Feature | Description |
| --- | --- |
| **Your own lux curve** | Light is filtered and turned into brightness with logarithmic interpolation, a speed limit and a dead band, so it never flickers. |
| **Automatic or fixed** | Follow the light, or keep a percentage inside your limits. Profiles for **sleep** (Do Not Disturb + 5 %) and **cinema** (vibrate + 9 %). |
| **Safe stop** | Stopping restores the previous brightness mode; *Recuperar brillo automático* fixes it if Android killed the app. |
| **Welcome and help** | An animated first-run tour, how to use the app, what happens to your data, a way to share the app, and a button to erase everything. |

### Luma Audio

| Feature | Description |
| --- | --- |
| **Softer or louder** | A global gain from −30 to +12 dB in front of all audio, by default only with Bluetooth headphones, so the lowest volume step is finally quiet enough. A limiter keeps boosts from clipping. |
| **Remembers** | The headphone volume you leave is restored next time; tune it live from its notification. |

## How it works

```mermaid
flowchart LR
  subgraph app["Luma Control APK"]
    panel["PanelService<br/>(accessibility service)<br/>top strip · panel window · toggles"]
    notif["NotifListener<br/>history · stacks · replies"]
    bright["BrightnessService<br/>light sensor → curve"]
    audio["BtVolume<br/>DynamicsProcessing on session 0"]
  end
  notif --> panel
  sh["Shizuku (optional)<br/>adb-level toggles · 3-finger screenshot"] --> panel
  clima["Luma Clima<br/>WeatherProvider (same signature)"] --> panel
  panel --> widget["Widgets · tiles"]
  bright --> sys["Settings.System<br/>SCREEN_BRIGHTNESS"]
```

The accessibility service is used only to draw the panel and press the switches you tap. The brightness control
needs no internet and no root. It only connects to check for a new version.

## Build

You need JDK 21, the Android SDK 34 and Gradle 8.7.

```bash
git clone https://github.com/Santiagoc57/LumaPanel.git
cd LumaPanel
gradle :app:assembleDebug
```

The APK ends up in `app/build/outputs/apk/debug/app-debug.apk`. Every push is built in GitHub Actions (artifact
`LumaPanel-APK`). To always sign with the same key, set the secrets `LUMA_KEYSTORE_B64` and `LUMA_KEYSTORE_PASSWORD`;
without them the debug key is used. The key is **never** stored in the repository.

## First run

1. Grant *Modify system settings*, tap **Activar control** and pick Automatic or Fixed.
2. For the panel, turn on *Luma Panel* in Settings › Accessibility, and allow notification access.
3. Optional: install [Shizuku](https://shizuku.rikka.app) for instant toggles and the three-finger screenshot.
4. On phones that stop background apps: Settings › Apps › Luma Control › Battery › *Unrestricted*.

## Project structure

```text
app/src/main/java/com/lumacontrol/android/
  PanelService            the panel: windows, toggles, music, notifications, YouTube speed
  NotifListener           notification history and auto-cleanup
  PanelSettingsActivity   settings with search and sections
  EventsWidget, PanelWidget, LumaWidget, *Tile   widgets and Quick Settings tiles
  BrightnessService, Curve, MainActivity        brightness control
  BtVolume, AudioActivity                       Luma Audio
  Extras, ThreeFinger, Shot*Activity            night dimmer and screenshots
  PinActivity, ReminderReceiver                 notes and reminders
  Sh                                            Shizuku commands
  BankMode                                      bank mode
  WelcomeActivity, HelpActivity                 welcome, help and sharing
```

## Credits

The *New / Earlier* split, stacks and the "ongoing" pill are inspired by
[Chronotif](https://github.com/nagarete/chronotif) by nagarete (GPL-3.0). No code was copied.
[Shizuku](https://github.com/RikkaApps/Shizuku) API (Apache 2.0). Code license: [MIT](LICENSE).

## Contact and contributions

Interested in Luma Control or a collaboration? [Feel free to contact me on GitHub](https://github.com/Santiagoc57/LumaPanel/issues/new?title=Contact%20%7C%20Luma%20Control).

[Report a bug](https://github.com/Santiagoc57/LumaPanel/issues/new?template=bug.md) or [suggest a feature](https://github.com/Santiagoc57/LumaPanel/issues/new?template=feature.md). For a first contribution, try the setup guide and send a correction for any step that was unclear.

Issues are public. Leave out personal data and credentials. If this helped, consider a star or [explore my other projects](https://github.com/Santiagoc57?tab=repositories).
