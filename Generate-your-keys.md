Run the `keygen` command to generate adb, debug, and release keys. Your keys will be saved in `$HOME/.implant/keys`

:rotating_light:**If you lose `release.keystore` or forget the password you will not be able to update your apps!**:rotating_light:

```
mkdir $HOME/.implant
docker run \
  --rm \
  --interactive \
  --tty \
  -v $HOME/.implant/keys:/root/.implant/output \
  bakerba/implant keygen
```