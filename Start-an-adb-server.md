Implant cannot access your Android device from Docker for Mac or Docker for Windows. To get around this you must run an Android Debug Bridge server outside of Docker.

### Linux

You don't need to start an adb server

### macOS/Windows Manual Setup

1. Download and unzip Android's [platform-tools](https://developer.android.com/studio/releases/platform-tools)
2. Open a terminal and run `platform-tools/adb -a nodaemon server`
    * **`-a` is required**, otherwise Implant cannot connect to it
    * `nodaemon` is optional, but it prevents adb from stopping due to inactivity

### macOS with Homebrew

```
brew cask install android-platform-tools
adb -a nodaemon server
```
