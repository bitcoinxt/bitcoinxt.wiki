CPU mining is pointless on mainnet and main testnet. However, they are useful when forking testnet to test new features.

## Getting address to mine to

[cpuminer](https://github.com/pooler/cpuminer) does not support cashaddr, so disable it by adding `usecashaddr=0` to `~/.bitcoin/bitcoin.conf`

Get an address to mine to by calling `./bitcoin-cli getnewaddress`

## Installing CPU miner

```
git clone https://github.com/pooler/cpuminer.git
cd cpuminer
./autogen
./nomacro.pl
./configure CFLAGS="-O3"
make
```

## Running CPU miner

Look up the rpc username and password in `~/.bitcoin/bitcoin.conf`.

Run:
```
./minerd --algo=sha256d --coinbase-addr=bitcoinaddress --url=http://localhost:18332 --userpass=rpcuser:rpcpassword
```

## Mining using Docker
If you prefer a docker image, wernight's cpuminer-multi also works.

```
docker run --rm wernight/cpuminer-multi cpuminer --url http://localhost:18332 --userpass rpcuser:rpcpassword --coinbase-addr=n4eEDYuBMtnsxErW4FTSiNaX6vzy3Ku342 --threads=1 --algo=sha256d
```
