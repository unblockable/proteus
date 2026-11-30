# Tor Bridge Setup

This document guides user in deploying Proteus as a Tor bridge.

---

## Procedure

First, we assume that user is at `/home/user/` directory.

1. Create a directory (optional, recommended) and enter it.

```
[~/] $ mkdir -p bridge
[~/] $ cd bridge
```

2. Install the Proteus inside the bridge directory.  
Use the [`Installation Guide`](install.md) for help.

3. Add binding permissions to Proteus and Tor.  
(required if you're going to listen on ports <1024)

```
[~/bridge/proteus] $ sudo setcap cap_net_bind_service=+eip target/release/proteus
[~/bridge/proteus] $ sudo setcap cap_net_bind_service=+eip /usr/bin/tor
```

4. Go to the bridge directory and create a new directory for data, then change
   the directory permissions. We name it data for convenience, but users can
   pick any name.

```
[~/bridge/proteus] $ cd ..
[~/bridge] $ mkdir -p data
[~/bridge] $ chmod 700 ~/bridge/data
```

5. Create a `torrc` file and fill the details

```
[~/bridge] $ nano torrc
```

The details for the `torrc` are given in the [tor_bridge_torrc.md](tor_bridge_torrc.md) file.

6. After writing the `torrc`, run it using 

```
/usr/bin/tor -f ~/bridge/torrc
```

This completes the setup of Proteus as tor bridge.

---

## To Get the Bridge Fingerprint

To view the fingerprint 

```
cat ~/bridge/data/fingerprint
```

---

## To Run the Bridge

After setup, operators can just run their bridge using one command only.

```
/usr/bin/tor -f ~/bridge/torrc
```

---

## To Stop the Bridge

To stop the bridge, either press Ctrl+C or kill the process

```
pkill -f "tor -f ~/bridge/torrc"
```

---
