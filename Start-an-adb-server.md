### Linux

You don't need to start an adb server

### macOS/Windows

Implant cannot access your Android device from within a Docker container. To get around this you must run an Android Debug Bridge server outside of Docker

1. Download Android's [platform-tools](https://developer.android.com/studio/releases/platform-tools)
2. Unzip the platform-tools
3. Open a terminal and run `platform-tools/adb -a nodaemon server`
    * **`-a` is required**, otherwise Implant cannot connect to it
    * `nodaemon` is optional, but it prevents adb from stopping due to inactivity