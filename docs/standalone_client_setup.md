# Standalone Client Setup

This document guides user in deploying Proteus as a standalone client that
exposes a local SOCKS proxy.

- This assumes a [standalone proxy server](standalone_proxy_setup.md)
  is running at `xx.xx.xx.xx:443`.
- Following this guide, the client will listen for localhost SOCKS connections
  on port `1080`, but users can pick any unused port.

---

## Procedure

1. Install Proteus using the [Installation Guide](install.md).

2. Start the Proteus in client mode and choose a local listening address.

```
[~/bridge/proteus] $ ./target/release/proteus client --listen 127.0.0.1:1080 --connect xx.xx.xx.xx:443 /path/to/file.psf
```

2. Verify the use of proxy.

```
[~/] $ curl --socks5-hostname 127.0.0.1:1080 https://www.torproject.org/
```

(or any other website of choice)

3. Applications that support proxy settings can be configured with:

```
SOCKS5 proxy: 127.0.0.1
SOCKS5 port: 1080
```

This completes the standalone Proteus client setup.

---
