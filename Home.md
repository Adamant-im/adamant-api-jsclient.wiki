Welcome to the ADAMANT JavaScript library API specification.
See [general description and usage instructions](https://github.com/Adamant-im/adamant-api-jsclient) of ADAMANT JS lib.

ADAMANT JavaScript library API is convenient way to interact with ADAMANT blockchain for Node.js developers. Also [ADAMANT Console](https://github.com/Adamant-im/adamant-console/wiki) and [ADAMANT node Direct API](https://github.com/Adamant-im/adamant/wiki/) available. See other [documentation for developers](https://adamant.im/devs/).

ADAMANT JS API has internal Health Check for ADAMANT nodes. This system ping all nodes in the list using `status` endpoint, and connect to node with actual height.

ADAMANT JS API does also encryption and decryption work for transactions and messages, generates crypto addresses and keys for current ADM account.

* [[Library Initialization]]
* [[API Specification]]
* [[Working with ADM key pairs]]
* [[Forming and signing transactions]]
* [Generating addresses & keys for In-Wallet cryptocurrencies](https://github.com/Adamant-im/adamant-api-jsclient/wiki/Generating-addresses-&-keys-for-In-Wallet-cryptocurrencies)

For Transactions Query Language, Transactions Types, Messages Types, Working with Contact List and Storing Data in KVS see [ADAMANT node Direct API Specification](https://github.com/Adamant-im/adamant/wiki/).
