ADAMANT offers an opportunity [to store and send in-Chat other cryptocurrencies](https://github.com/Adamant-im/adamant/wiki/Storing-Data-in-KVS), Ethereum for example. Their addresses and private keys are derived from account's ADM key pair. The library provides modules to get coin's key pairs.

See also: [Working with ADM key pairs](https://github.com/Adamant-im/adamant-api-jsclient/wiki/Working-with-ADM-key-pairs).

# Generating ETH key pair

Refer to `eth` module of the library.

## keys(passPhrase)

Generates Ether address and private keys with provided passPhrase of ADM account.

Parameters:

* `passPhrase` — 12 words Mnemonic ADM passPhrase to generate Ether's key pair, string

Returns:

* `address` — Ether address, bound to ADM account of provided passPhrase
* `privateKey` — Ether account's privateKey

Example:

``` js
const ethPrivateKey = api.eth.keys(config.passPhrase).privateKey;
```
