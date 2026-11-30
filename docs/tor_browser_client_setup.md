# Tor Browser Client Setup

This document guides users in deploying Proteus as a Tor client that will be
launched and managed directly by the Tor process running in Tor Browser.

---

## Procedure

First, we assume that user is at `/home/user/` directory.

1. Create a directory (optional, recommended) and enter it.

```
[~/] $ mkdir -p bridge
[~/] $ cd bridge
```

2. Install Proteus inside the bridge directory. See 
[`Installation Guide`](install.md) for help.

3. Find the `torrc` file of Tor browser

```
[~/bridge] find ~ -iname "torrc" 2>/dev/null
```

Note that the `torrc` file of Tor browser is different from `/etc/tor/torrc`

4. Add Proteus client usage to the `torrc` file

```
ClientTransportPlugin proteus exec /home/user/bridge/proteus/target/release/proteus pt
```

5. Get a PSF and put it in bridge directory, e.g., at the path `/home/user/bridge/file.psf`

6. Go to Tor browser and enter details manually for the specific proteus bridge server
   that you want your client to connect to.

```
proteus <ip_address>:<port> <psf_fingerprint> psf=/home/user/bridge/file.psf
```

Connect to Tor and visit any site.

This completes the Tor Browser client setup.

---
