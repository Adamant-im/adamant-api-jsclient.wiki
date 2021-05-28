The library offers to create new ADAMANT account — a passPhrase, public key and private key, and ADM address. Read more [about ADAMANT account and key pair](https://github.com/Adamant-im/adamant/wiki/Generating-ADAMANT-account-and-key-pair).

* [createNewPassPhrase](#createNewPassPhrase)
* [makeKeypairFromHash](#makeKeypairFromHashhash)
* [createHashFromPassPhrase](#createHashFromPassPhrasepassPhrase)
* [createKeypairFromPassPhrase](#createKeypairFromPassPhrasepassPhrase)
* [createAddressFromPublicKey](#createAddressFromPublicKeypublicKey)

Refer to `keys` module to access these methods.

## createNewPassPhrase()

Creates new Mnemonic passPhrase with English words.

Parameters: none

Returns: new random passPhrase, string

## makeKeypairFromHash(hash)

Creates public and private keys with provided hash using Sodium (NaCl).

Parameters:

* `hash` — SHA-256 hash of passPhase to generate key pair. You can use [createHashFromPassPhrase](#createHashFromPassPhrasepassPhrase) to derive `hash`.

Returns:

* `publicKey` of key pair
* `privateKey` of key pair

## createHashFromPassPhrase(passPhrase)

Creates SHA-256 hash from provided passPhrase.

Parameters:

* `passPhrase` — 12 words Mnemonic passPhrase to generate hash, string

Returns: generated `hash` object using `crypto` library

## createKeypairFromPassPhrase(passPhrase)

Creates public and private keys with provided passPhrase using Sodium (NaCl).

Parameters:

* `passPhrase` — 12 words Mnemonic passPhrase to generate key pair, string

Returns:

* `publicKey` of key pair
* `privateKey` of key pair

Example:

``` js
let keyPair;
try {
  keyPair = keys.createKeypairFromPassPhrase(config.passPhrase);
} catch (e) {
  console.log(`Invalid passPhrase. Error: ` + e);
}
```

## createAddressFromPublicKey(publicKey)

Derives ADAMANT address from provided publicKey.

Parameters:

* `publicKey` — account's publicKey

Returns: ADAMANT address, string

Example:

``` js
const address = keys.createAddressFromPublicKey(keysPair.publicKey);
```
