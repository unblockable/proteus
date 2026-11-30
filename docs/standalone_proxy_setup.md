# Standalone Proxy Setup

This document guides users in deploying a standalone Proteus proxy server.

- This setup is useful when testing Proteus without Tor Browser.
- Once the proxy server is running, you can connect to it using a
  [standalone proteus client](standalone_client_setup.md).
- Following this guide, the server will listen for proteus client connections on
  port `443`, but users can pick any unused port.

---

## Procedure

1. First, install Proteus using the [Installation Guide](install.md) file.

2. Start Proteus in server mode using a protocol specification file (PSF) and an
   address at which it will listen for connections from standalone proteus
   clients.

```
[~/bridge/proteus] $ ./target/release/proteus server --listen 0.0.0.0:443 /home/user/bridge/file.psf
```

Operators can also change the logging level if they want logs:

```
[~/bridge/proteus] $ ./target/release/proteus --log-level debug server --listen 0.0.0.0:443 /home/user/bridge/file.psf 
```

This completes the standalone Proteus proxy server setup.

---
