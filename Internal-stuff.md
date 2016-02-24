`/etc/init.d/hsm-core`: hsm core daemon, provide `start` and `stop` commands.

`/etc/hsm/server/`: contains certificates.  Example:

    /etc/hsm/server/
    ├── pub_key
    │ │
    │ └── client.cert
    ├── server.cert
    └── server.cert_secret

`/data/db/key.db` contains the sqlite database
