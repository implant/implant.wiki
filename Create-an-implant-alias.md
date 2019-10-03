You can make your life easier by creating an `implant` alias. However first you should [generate a signing key](https://github.com/abaker/implant/wiki/Generate-your-keys). Without a signing key Implant will generate unsigned APKs, which have to be manually signed before they can be installed on a device

### macOS

Add your keystore password to your keychain
```
security add-generic-password -a $USER -s implant -w
```

Add the following alias to your shell:

```
alias implant="KSPASS=$(security find-generic-password -s implant -w) docker run \
  --rm \
  -it \
  -e KSPASS \
  -v $HOME/.implant/keys/release.keystore:/root/.android/release.keystore \
  bakerba/implant"
```  

### Linux

* Mount your Android device with `--privileged -v /dev/bus/usb`
* Mount your `release.keystore`
* Mount `adbkey` and `adbkey.pub` to re-use your debug authorization across containers
* Provide your keystore password in a KSPASS environment variable

Add the following alias to your shell:

```
alias implant="KSPASS=<your-keystore-password> docker run \
  --rm \
  -it \
  -e KSPASS \
  --privileged \
  -v /dev/bus/usb \
  -v $HOME/.implant/keys/release.keystore:/root/.android/release.keystore \
  -v $HOME/.implant/keys/adbkey:/root/.android/adbkey \
  -v $HOME/.implant/keys/adbkey.pub:/root/.android/adbkey.pub \
  bakerba/implant"
```  

### Windows

:construction: