Invoking `docker run` can be tedious, so create an `implant` alias. But first make sure you've [saved your keys](https://github.com/abaker/implant/wiki/Don't-lose-your-keys!)!

### macOS

Add the following alias to your `.bashrc` or `.bash_aliases` file:

```
alias implant=docker run \
  --rm \
  -v $HOME/.implant/keys/debug.keystore:/root/.android/debug.keystore \
  bakerba/implant
```  

### Linux

Mount your Android device in your Docker container on Linux with `--privileged -v /dev/bus/usb`. Also mount `adbkey` and `adbkey.pub` so that you do not get a debug authorization pop-up every time you install an app.

Add the following alias to your `.bashrc` or `.bash_aliases` file:

```
alias implant=docker run \
  --rm \
  --privileged \
  -v /dev/bus/usb \
  -v $HOME/.implant/keys/debug.keystore:/root/.android/debug.keystore \
  -v $HOME/.implant/keys/adbkey:/root/.android/adbkey \
  -v $HOME/.implant/keys/adbkey.pub:/root/.android/adbkey.pub \
  bakerba/implant
```  

### Windows

:construction: