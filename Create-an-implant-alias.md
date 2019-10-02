Invoking `docker run` can be tedious, so create an `implant` alias. First make sure you have [generated your keys](https://github.com/abaker/implant/wiki/Generate-your-keys)

### macOS

* Mount your `release.keystore`

Add the following alias to your shell:

```
alias implant=docker run \
  --rm \
  -v $HOME/.implant/keys/release.keystore:/root/.android/release.keystore \
  bakerba/implant
```  

### Linux

* Mount your Android device with `--privileged -v /dev/bus/usb`
* Mount your `release.keystore`
* Mount `adbkey` and `adbkey.pub` to re-use your debug authorization across containers

Add the following alias to your shell:

```
alias implant=docker run \
  --rm \
  --privileged \
  -v /dev/bus/usb \
  -v $HOME/.implant/keys/release.keystore:/root/.android/release.keystore \
  -v $HOME/.implant/keys/adbkey:/root/.android/adbkey \
  -v $HOME/.implant/keys/adbkey.pub:/root/.android/adbkey.pub \
  bakerba/implant
```  

### Windows

:construction: