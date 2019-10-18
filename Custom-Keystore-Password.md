To change your keystore password
```
docker run --rm -i -v $HOME/implant:root/.implant/output bakerba/implant passwd
```
Provide your custom password with the `KSPASS` environment variable. For example
```
KSPASS='your-password' docker run -e KSPASS ...
```
If you use a custom password you will definitely want to [set up an implant alias](https://github.com/abaker/implant/wiki/Create-an-implant-alias)