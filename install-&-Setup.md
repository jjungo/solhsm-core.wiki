## Requirements

    libsodium
    libzmq
    czmq
    g++
    libpgm-dev
    cmake
    automake
    libtool
    pkg-config
    libsqlite3-dev
    sqlite3
    libssl-dev
    rsyslog

Theses packages can be installed by the `install_dep.sh` script, just run it.

## Install

    chmod +x autogen.sh
    ./autogen.sh
    ./configure && make
    sudo make install

## Setup
Create your curve certificates:

    cd tools
    make
    ./generate_cert server

`./generate_cert cert_name will` create public (*.cert) and private
(*.cert_secret) certificate. Keys are generate on 256 bits (ECC with
Curve25519).

Theses certificates MUST be in `/etc/hsm/server/`

Then you need to share your public certificate (server.cert) with your 
[solhsm-engine](https://github.com/jjungo/solhsm-engine) client
and import the public certificate of your client in the
`/etc/hsm/server/pub_key` directory. Example:

    /etc/hsm/server/
    ├── pub_key
    │ │
    │ └── client.cert
    ├── server.cert
    └── server.cert_secret

The next step is to create a pair of RSA keys with the [management tool](https://github.com/jjungo/solhsm-mgmt).

## Run

    sudo /etc/init.d/hsm-core start

Now you can run the [solhsm-mgmt](https://github.com/jjungo/solhsm-mgmt) tool
and manage your keys!

### [Troubleshooting] (https://github.com/jjungo/solhsm-core/wiki/Troubleshooting)
Read the log in `/var/log/syslog`


