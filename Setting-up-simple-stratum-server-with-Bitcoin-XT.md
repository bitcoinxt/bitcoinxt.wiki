This article shows how to set up CKPOOL with Bitcoin XT.

Disclaimer: This is not well tested. I don't know if CKPOOL can handle big blocks.

First build Bitcoin XT, see [[Build-Bitcoin-XT-from-git-on-Debian-9]]

# Build CKPOOL

This will build CKPOOL in standalone mode, without user database. In this mode, the stratum server will accept any username/password.

* sudo apt-get install build-essential yasm libpq-dev libgsl-dev autoconf automake libtool
* git clone https://bitbucket.org/ckolivas/ckpool.git
* cd ckpool
* ./autogen
* ./configure --without-ckdb
* make

# Configuration

In this example we're running on testnet and with custom ports.

Example `bitcoin.conf` file:
```
testnet=1
port=20000
rpcport=20001
prune=550
rpcuser=xtuser
rpcpassword=xtpassword
```

Example `ckpool.conf` file:
```
{
"btcd" :  [
        {
                "url" : "localhost:20001",
                "auth" : "xtuser",
                "pass" : "xtpassword",
                "notify" : false
        }
],
"btcaddress" : "mhUsSEnftqBzUHZnJSpGs4zR9BpYsLUeu5",
"btcsig" : "Bitcoin XT /BIP100/B64/EB32/",
"blockpoll" : 100,
"nonce1length" : 4,
"nonce2length" : 8,
"update_interval" : 30,
"version_mask" : "1fffe000",
"mindiff" : 1,
"startdiff" : 42,
"maxdiff" : 0,
"logdir" : "logs"
}
```
If you're XT node is done syncing, you should now be able to start `ckpool`. CKPOOL will listen on port 3333.

To mine with cgminer on your stratum server (you must replace IP):
`cgminer -o stratum+tcp://10.0.0.1:3333 -u whatever -p whatever`

# Renting hash from NiceHash

The above configuration is fine if you have some old and slow mining equipment laying around. However, NiceHash will refuse the stratum server due to low difficulty.

To mine with NiceHash, change `startdiff` to something much higher than 42. Setting `startdiff` to `100000` is known to work.