# Overview
Simple Open & Light HSM (solHSM) is an Open Source project providing a light and
very simple approach of a Hardware Security Module (HSM). The main goals of this project are:
* Creating RSA keys
* Easily managing RSA keys
* Storing private RSA keys in HSM
* Using Openssl API
* Not using PKCS#11
* Providing a simple [Openssl ENGINE](https://www.openssl.org/docs/manmaster/crypto/engine.html) on the client side
* Providing a simple demo where the HSM is connected to a SSL proxy (Stunnel)
* Communication between the HSM and client is conducted by [ZeroMQ](https://github.com/zeromq/libzmq)

The whole project is dispatched into four repositories:
* **[solHSM-core](https://github.com/jjungo/solhsm-core)** is the HSM. From the networking and cryptographic point of view it's
the server side. It encrypts what comes from the Openssl-ENGINE, creates,
manages and stores keys. Today solHSM-core provides only four RSA methods (`pub_enc`,
`pub_dec`, `priv_enc`, `priv_dec`). RSA keys are created by solHSM-mgmt.
* **[solHSM-ENGINE](https://github.com/jjungo/solhsm-engine)** is the OpenSSL ENGINE (HSM client). It provides a cryptographic
delegation to the HSM.
* **[solHSM-mgmt](https://github.com/jjungo/solhsm-mgmt)** is a python script on the HSM side which facilitates keys
management. All keys are stored in a sqlite db.
* **[solHSM-demo](https://github.com/jjungo/solhsm-demo)** is just a full working demo running on Docker.

# Authors
Titouan Mesot: solhsm-ENGINE

Joël Jungo: solhsm-core/mgmt, GitHub documentation

# Warning
This project was created from scratch during our studies at HEIA-FR (School of Engineering and Architecture of Fribourg, Switzerland). It's absolutely not a professional
solution but a simple approach of the problem: *Create a lightweight and
open HSM which doesn't use PKCS#11 and that can run on a Linux embedded system*.
We're not security experts, just some enthusiast geeks who thought this
project may be "cool". So this project probably contains some security lacks.
Feel free to read the code, make some issues and PR.

During the development of this project we were very frustrated because of the poor
Openssl ENGINE documentation and we didn't find any full working example of our
main idea: this is why this appears on GitHub.
