Implant is intended for use with Docker, however, if you really, really, *really* want to, you can run `implant.sh` on a Debian-based distro. `implant.sh` may run on additional platforms in the future.

### Setup

*This will probably be automated at some point*

* `sudo apt-get install -y git wget unzip less openjdk-8-jdk`
* yq must be on your path, e.g.
    ```
    mkdir $HOME/bin
    wget -O $HOME/bin/yq https://github.com/mikefarah/yq/releases/download/2.4.0/yq_linux_amd64
    chmod +x $HOME/bin/yq
    source ~/.profile
    ```
* Set up Android SDK, e.g.
    ```
    mkdir -p $HOME/Android/Sdk
    wget https://dl.google.com/android/repository/sdk-tools-linux-4333796.zip
    unzip sdk-tools-linux-4333796.zip -d $HOME/Android/Sdk
    yes | $HOME/Android/Sdk/tools/bin/sdkmanager --licenses
    $HOME/Android/Sdk/tools/bin/sdkmanager "platform-tools"
    ```
