# Overview
Simple Open & Light HSM (solHSM) is a Open Source project provide a light and
very simple approach of Hardware Security module (HSM). The main goals of this project are:
* Create RSA keys
* Manage easily RSA keys
* Store private RSA key into HSM
* Using Openssl API
* Doesn't use PKCS#11
* Provide a simple [Openssl ENGINE](https://www.openssl.org/docs/manmaster/crypto/engine.html) on the client side
* Provide a simple demo whereas the HSM is connected to a SSL proxy (Stunnel)
* Communication between the HSM and client is conducted by [ZeroMQ](https://github.com/zeromq/libzmq)

The whole project is dispatched into four repositories:
* **[solHSM-core](https://github.com/jjungo/solhsm-core)** is the HSM. From the networking and cryptographic point of view it's
the server side. It encrypt that are coming from the Openssl-ENGINE, create,
manage and store keys. Today solHSM-core provide only four RSA methods (`pub_enc`,
`pub_dec`, `priv_enc`, `priv_dec`). RSA keys are create by solHSM-mgmt.
* **[solHSM-ENGINE](https://github.com/jjungo/solhsm-engine)** is the OpenSSL ENGINE (HSM client). It provide a cryptographic
delegation to the HSM.
* **[solHSM-mgmt](https://github.com/jjungo/solhsm-mgmt)** is a python script on the HSM side which facilitates keys
management. All keys are store in a sqlite db.
* **solHSM-demo** just a full working demo running on Docker.

# Authors
Titouan Mesot: solhsm-ENGINE

Joël Jungo: solhsm-core/mgmt, GitHub documentation

# Warning
This project was create from scratch during our graduate at Hight School of
Engineering and Architecture of Fribourg. It's absolutely not a professional
solution but just a simple approach of the problem: *Create a lightweight and
open HSM which isn't use PKCS#11 and that can running on a Linux embedded system*.
We're not  security experts but just some enthusiast geeks who's thinking this
project may be "cool". So this project contains probably some security lacks.
Feel free to read the code, make some issues and PR.

During this project development we were very frustrating because of the poor
Openssl ENGINE documentation and we didn't find any full working example of our
main idea so this is why this appears on GitHub.
