Implant needs a `-v` volume mount to persist some files between use. You can make your life easier by creating an `implant` alias

### TL;DR
This alias should serve for most use-cases by storing keys and compiled apps in `$HOME/implant`
```
alias implant="docker run --rm -v $HOME/implant:root/.implant/output bakerba/implant"
```

### Installing apps over USB from Linux

You need to mount your Android device in the container

Add `--privileged` and `-v /dev/bus/usb` to your alias

### Custom keystore password

If you have a [custom keystore password](https://github.com/abaker/implant/wiki/Custom-Keystore-Password) you need to pass this to the container
```
alias implant="KSPASS='your-password' docker run -e KSPASS ..."
```

### Do not save compiled apps

If you do not want to save compiled apps on your hard drive then mount your signing key only

Use `-v $HOME/implant.keystore:root/.implant/output/implant.keystore` in your alias

**Linux users** should also add `-v $HOME/adbkey:root/.implant/output/adbkey` to prevent debug authorization pop-ups
