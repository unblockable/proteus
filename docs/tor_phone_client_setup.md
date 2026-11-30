# Tor Phone Client Setup via Termux

This document helps users run Proteus on their mobile phones via termux. We
assume the user starts the below procedure from the home directory (~).

---

## Procedure 

1. First install the prerequisites

```
[~/] $ pkg install tor torsocks curl
```

2. Create a directory and enter (optional, recommended)

```
[~/] $ mkdir -p bridge
[~/] $ cd bridge
```

3. Install Proteus. Please use the following steps instead of installation guide.

```
[~/bridge] $ pkg install git clang lld rust make pkg-config openssl
[~/bridge] $ git clone https://github.com/unblockable/proteus.git
[~/bridge] $ cd proteus
[~/bridge/proteus] $ cargo build --release
```

4. Go back to the bridge directory and create a `torrc` file

```
[~/bridge/proteus] $ cd ..
[~/bridge] $ nano torrc
```

5. Edit the `torrc` file to add the info:

```
ClientTransportPlugin proteus exec /data/data/com.termux/files/home/bridge/proteus/target/release/proteus pt
Bridge proteus xx.xx.xx.xx:yyyy psf=/data/data/com.termux/files/home/path/to/file.psf
SocksPort 127.0.0.1:9150
DataDirectory /data/data/com.termux/files/home/bridge/data
```

Note that using "~" instead of `/data/data/com.termux/files/home/` will return
errors while running with the `torrc`. So, write the full address instead of
using ~ only.

6. Create the data directory and edit permissions

```
[~/bridge] $ mkdir -p data
[~/bridge] $ chmod 700 data
```

7. Run tor using the prepared `torrc` file

```
tor -f torrc
```

8. Keep it running and test the connection in a new tab

```
export TORSOCKS_TOR_PORT=9150
torsocks curl https://www.torproject.org/
```

or

```
curl --socks5-hostname 127.0.0.1:9150 https://www.torproject.org/
```

This completes the procedure.

---
