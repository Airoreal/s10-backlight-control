# S10 Backlight Control

A small Android app for the Samsung Galaxy S10, S10+ and S10 5G. It lets you switch the LEDs on the back of the phone on and off by hand, each one on its own, in steady, blinking or SOS mode.

The look follows Material Design from Android 5 to 8: a colored app bar, cards with shadows and a round action button. There is a dark mode.

> **Status:** the app builds and the APK is signed, but it has not been tested on a real device by its author. Treat version 1.0 as a first release and please report what works.

## What it does

- **Flashlight:** the white LED next to the cameras (steady, blinking, SOS).
- **Sensor LEDs:** the red light of the heart rate sensor, and any other LED mode of that sensor that the phone exposes. Each one gets its own card with its own switch.
- **Modes:** steady, blinking and SOS (Morse code), with a speed slider on each card.
- **Turn everything off:** the round button at the bottom right.
- **Settings:** the gear icon at the top right opens dark mode and an About card with the version and the owner.
- The screen stays on while a LED is on. All LEDs switch off when you leave the app.

## How the sensor LEDs work

Android has no public way to control the red LED directly. The app starts the heart rate sensor, and the phone lights the LED by itself while the sensor is running. Because of that:

- the LED may react with a delay or blink unevenly,
- brightness cannot be adjusted,
- the LED only works while the app is open,
- some cards may not light any visible LED. If a card does nothing, try the others.

The infrared LED of the sensor is deliberately left out, because it is invisible.

Readings from the sensor are never read or stored. The app only needs the *Body sensors* permission to start it.

## Requirements

- Samsung Galaxy S10, S10+ or S10 5G. Other phones may work if they have a flashlight or a heart rate sensor with an LED.
- Android 6.0 or newer (the S10 shipped with Android 9).

## Install

1. Download `S10-Backlight-Control.apk` to the phone and open it.
2. Allow installs from unknown sources. Play Protect may show a warning, because the app is not from the Play Store.
3. The first time you turn on a sensor LED, grant the *Body sensors* permission.

## Build from source

The project uses plain Android tools, with no Gradle. On Ubuntu or Debian:

```bash
sudo apt install default-jdk aapt apksigner zipalign dalvik-exchange android-sdk-platform-23
./build.sh
```

The signed APK appears in `build/S10-Backlight-Control.apk`. The script creates a throwaway `release.keystore` on the first run. Do not commit it, and sign your own releases with your own key.

Source layout:

| Path | Contents |
| --- | --- |
| `src/pl/s10backlight/control/MainActivity.java` | cards, LED control, permission |
| `src/pl/s10backlight/control/Blinker.java` | steady, blink and SOS patterns |
| `src/pl/s10backlight/control/SettingsActivity.java` | dark mode and About |
| `res/` | layouts, styles and icons |

## Safety

Fast blinking light can trigger seizures in people with photosensitive epilepsy. Do not point the flashlight at eyes, and keep the blink speed slow around other people.

## License

No license has been chosen yet. Add one (for example MIT) before publishing if you want others to reuse the code.

## Credits

Owner: Airo.
