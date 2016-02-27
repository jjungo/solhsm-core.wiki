## Architecture overview
The global architecture (see image below) shows two main parts:

![architecture overview](https://github.com/jjungo/solhsm-core/wiki/img/architecture_overview.png)

* Web Server/HSM client: That contains an SSL/TLS proxy (stunnel), http
server (Apache 2.4), OpenSSL and our software embedded as ENGINE. ENGINE
implements Openssl's hooks and the communication parts that use [CZMQ](http://czmq.zeromq.org/).

* HSM: Contains two principal modules, the management tool and the HSM core.
The management module provides a lightweight tool for the RSA keys management.
The HSM core module listens to a TCP socket and performs RSA operations (through
the OpenSSL'API) on demand.
All RSA keys are stored into a SQLite database. Note that the firewall isn't
installed automatically, but we provide an ideal example.

### Simple workflow:

1. The web client tries to open a new TLS session with the web server. A
negotiation is performed between both parts.
2. During the server authentication, it performs a Diffie-Hellman exchange
and needs a private key for signing this exchange with the web client. So the
server establishes a secure connection with the HSM an delegates this signature.
3. HSM performs the signature with the private key and delivers the response
to the web server.
4. The web server can continue the TLS establishment.

If you don't know SSL/TLS, please refer to RFCs.


## Security

### Key storage
At the moment, all RSA keys are stored in the database in plain text (note that during the
development of the project we worked on an encrypted files system with [LUKS](https://gitlab.com/cryptsetup/cryptsetup/blob/master/README.md)).
We're working on securely encrypting each sensible payload in the database.

### Communication process
We use the libzmq library, and specially the CZMQ binding, which provides a way to
authenticate client and server and encrypt the communication. We use a pair of
certificates whose keys are on 256 bits (ECC with Curve25519).


## Communication protocol
Our protocol is based on containers and type of messages.

### Container layer
The containers provide these headers:

![network protocol container](https://github.com/jjungo/solhsm-core/wiki/img/net_container.png)

* **Version** of the protocol.
* **Payload type** is the type of payload encapsulated based on OpenSSL hooks:
    * 0 : RSA STD
    * 1 : RSA MOD EXP
    * 2 : RSA KEY
    * 3 : DSA STD
    * 4 : DSA MOD EXP
    * 5 : DSA PRE-COMPUTE
    * 6 : DSA KEY
    * 7 : ECDH COMPUTE KEY
    * 8 : ECDSA STD
    * 9 : ECDSA SIGN SETUP
    * 10 : ECDSA KEY
    * 11 : DH GEN
    * 12 : DH COMPUTE SHARED KEY
    * 13 : DH MOD EXP
    * 14 : DH KEY
    * 15 : RAND SEED
    * 16 : RAND BYTES
    * 17 : RAND CLEANUP
    * 18 : RAND ADD
    * 19 : RAND PSEUDO-RANDOM
    * 20 : RAND STATUS

    At the moment, only RSA hooks are implemented.

* **Payload Size** of the payload field
* **Payload** the next payload

### Type of payload

#### RSA STD
This payload contains these headers:

![network protocol rsa std](https://github.com/jjungo/solhsm-core/wiki/img/net_rsa_std.png)

* **Data Length** in bytes
* **KEY ID** in database
* **Padding Type** for the data field
    * 0 PKS1v1.5
    * 1 RSA OAEP
* **Op Code**
    * 0: RSA_STD_ERROR indicates that an error has occurred, more info in the data
    fields
    * 1: PRIV_ENC encrypt with private key
    * 2: PRIV_DEC decrypt with private key
    * 3: PUB_ENC encrypt with public key
    * 4: PUB_DEC decrypt with public key
* **Data** is the final payload

#### RSA MOD EXP
No longer used

#### RSA KEY
This payload provides a way of exchanging [dummy keys](https://github.com/jjungo/solhsm-core/wiki/Well-know-security-issues)
and contains these layers:

![network protocol rsa key](https://github.com/jjungo/solhsm-core/wiki/img/net_rsa_key.png)

* **Key Size** of the key data
* **Key ID** of key in the database
* **Key Type**
    * 0: RSA_KEY indicates that an error has occurred, more info in the data
    fields
    * 1: public RSA key
    * 2: Dummy private RSA key
* **Key Format**
    * 0: PEM
* **Key Data** is the payload

## Database
The SQLite database is located at /data/db/keys.db. The scheme is very simple:

    PRIVKEY(ID, LABEL, LEN, TYPE, TIMESTAMP, KEY_PRIV, KEY_PUB, KEY_DUMM_PRIV, KEY_DUMM_PUB)
