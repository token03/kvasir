# Kvasir

Android launcher, forked from [Kvaesitso](https://github.com/MM2-0/Kvaesitso). `origin` is token03/kvasir, `upstream` is MM2-0/Kvaesitso; merge upstream with `git pull upstream main`.

The application ID is `io.github.token03.kvasir`. The Kotlin package stays `de.mm20.launcher2` so upstream merges stay clean: never rename it, and keep plugin actions and the `application/vnd.de.mm20.launcher2.*` MIME types so Kvaesitso plugins, themes and backups keep working.

## Layout

- `app/ui`: all Compose UI. Launcher screen in `ui/launcher`, theming in `ui/theme`, settings in `ui/settings`.
- `app/app`: application module, flavors (`default`, `fdroid`) and build types.
- `core`, `data`, `services`, `libs`: non-UI modules (search sources, preferences, icons, widgets).

## Dev loop on the phone

Requires Java 17 and the Android SDK (`ANDROID_HOME`), both provided by the global mise config. The phone is paired for wireless adb on the LAN; check with `adb devices`. If it is missing, ask the user for the IP:port on the phone's Wireless debugging screen and run `adb connect <ip:port>`.

```sh
./gradlew :app:app:installDefaultDebug                              # build and install (~15s incremental)
adb shell am start -n io.github.token03.kvasir.debug/de.mm20.launcher2.ui.launcher.LauncherActivity
adb exec-out screencap -p > <scratch>/screen.png                    # then view the PNG
adb exec-out uiautomator dump /dev/tty                              # view hierarchy as XML, for tap coordinates
adb shell input tap <x> <y>                                         # also: input swipe, input text, input keyevent
adb logcat --pid=$(adb shell pidof io.github.token03.kvasir.debug)  # app logs and crashes
```

After a UI change, install, launch, screenshot and check the result yourself before reporting it done.
