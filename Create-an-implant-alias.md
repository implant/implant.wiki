Invoking `docker run` can get tedious, so you should create an `implant` alias. But first make sure you've [saved your keys](https://github.com/abaker/implant/wiki/Don't-lose-your-keys!)!

### macOS

Add the following alias to your `.bashrc` or `.bash_aliases` file:

```
alias implant=docker run \
  --rm \
  -v $HOME/.implant/keys/debug.keystore:/root/.android/debug.keystore \
  bakerba/implant
```  

### Linux

Add the following alias to your `.bashrc` or `.bash_aliases` file:

```
alias implant=docker run \
  --rm \
  -v $HOME/.implant/keys/debug.keystore:/root/.android/debug.keystore \
  -v $HOME/.implant/keys/adbkey:/root/.android/adbkey \
  -v $HOME/.implant/keys/adbkey.pub:/root/.android/adbkey.pub \
  -v /dev/usb \
  --privileged \
  bakerba/implant
```  

### Windows

:construction: