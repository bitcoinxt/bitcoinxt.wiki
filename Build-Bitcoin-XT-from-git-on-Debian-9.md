This is a quick guide to build latest master branch of Bitcoin XT on Debian 9. This is **latest unsable version**. For more details, including build customization, see our [build-unix](https://github.com/bitcoinxt/bitcoinxt/blob/master/doc/build-unix.md) document.

# Install tools and libraries.
`sudo apt-get install git ccache build-essential libtool autotools-dev autoconf pkg-config libssl-dev libcurl4-openssl-dev libevent-dev libboost-all-dev`

For QT build, also install:

`sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler`

```
git clone https://github.com/bitcoinxt/bitcoinxt.git
cd bitcoinxt
./autogen.sh
```

Install db4.8 for wallet support:

```
./contrib/install_db4.sh `pwd`
```

The db4.8 installer will tell you the next step. It should look something like this:
```
export BDB_PREFIX='/home/<username>/bitcoinxt/db4'
./configure BDB_LIBS="-L${BDB_PREFIX}/lib -ldb_cxx-4.8" BDB_CFLAGS="-I${BDB_PREFIX}/include" ...
```

Build

`make`

Test!

`make check`
