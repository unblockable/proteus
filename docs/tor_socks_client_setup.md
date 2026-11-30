# Tor SOCKS Client Setup

This document guides users in setting up Proteus as a pluggable transport for a
Tor client directly via CLI. Afterwords, users can send requests through the Tor
SOCKS proxy, which will send traffic over the Proteus transport to a Proteus
bridge server.

This mode is useful if you use Tor without Tor Browser, and for testing Proteus.

## Procedure

We assume the user is at `/home/user` directory.

1. Create a directory and enter it (optional, recommended)

```
[~/] $ mkdir -p bridge
[~/] $ cd bridge
```

2. Install Proteus using the [`Installation Guide`](install.md) in the bridge
   directory.

3. Create a `torrc` file. Note that we don't use the system-wide `torrc` file,
   because it can cause problems due to file permission issues. 

```
[~/bridge] $ touch torrc
[~/bridge] $ nano torrc
```

4. In the `torrc` file, add Proteus as a Tor pluggable transport and also add
the bridge line for a proteus bridge server. Choose a SocksPort that is not
already in use on your system.

```
ClientTransportPlugin proteus exec /home/user/bridge/proteus/target/release/proteus pt
Bridge proteus xx.xx.xx.xx:yyyy psf=/path/to/file.psf
SocksPort 127.0.0.1:9150
```

5. Start the tor client process and keep it running.

```
[~/] $ tor -f ~/bridge/torrc
```

6. In a new tab, test the connection with `torsocks`. For that, we first need to
   set the tor SOCKS port, then test loading a website.

```
[~/bridge] $ export TORSOCKS_TOR_PORT=9150
[~/bridge] $ torsocks curl https://www.torproject.org/
```

This completes the Tor SOCKS client setup.

---
