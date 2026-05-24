# Tesla Fleet API public-key host

Static HTTPS host for the EC P256 public key Tesla Fleet API checks during partner-app registration.

Public key URL:

```
https://charannyk06.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
```

Use this domain during Tesla partner registration:

```
charannyk06.github.io
```

The matching private key is **not** in this repo. It stays on this Mac at `~/.tesla/tesla-fleet-key-host-private.pem` with mode `0600`.
