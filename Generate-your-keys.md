:rotating_light:**If you lose `release.keystore` or the password you will not be able to update your apps**:rotating_light:

Run the `keygen` command to generate adb, debug, and release keys. In this example the keys will be saved in `$HOME/.implant/keys`

```
mkdir $HOME/.implant
docker run \
  --rm \
  --interactive \
  --tty \
  -v $HOME/.implant/keys:/root/.implant/output \
  bakerba/implant keygen
```

Once you have generated your keys you should create an [`implant` alias](https://github.com/abaker/implant/wiki/Create-an-implant-alias)