The library offers to create new ADAMANT account — a passphrase, key pair (public key & private key), and ADAMANT address. Read more [about ADAMANT account and key pair](https://github.com/Adamant-im/adamant/wiki/Generating-ADAMANT-account-and-key-pair).

* [`createNewPassphrase()`](#createNewPassphrase)
* [`makeKeypairFromHash()`](#makeKeypairFromHashhash)
* [`createHashFromPassphrase()`](#createHashFromPassPhrasepassPhrase)
* [`createKeypairFromPassphrase()`](#createKeypairFromPassPhrasepassPhrase)
* [`createAddressFromPublicKey()`](#createAddressFromPublicKeypublicKey)

## `createNewPassphrase()`

Generates a new mnemonic passphrase consisting of English words.

- **Typing**

  ```ts
  function createNewPassphrase(): string;
  ```

- **Parameters**

  None.

- **Returns**

  A new, randomly generated passphrase, string.

- **Example**

  ```js
  import { createNewPassphrase } from 'adamant-api'

  const passphrase = createNewPassphrase()
  console.log(passphrase) // 'apple banana...'
  ```

## `makeKeypairFromHash()`

Creates a pair of public and private keys from the provided hash, using Sodium (NaCl).

- **Typing**

  ```ts
  function makeKeypairFromHash(hash: Buffer): {
    publicKey: Buffer,
    privateKey: Buffer
  };
  ```

- **Parameters**

  * `hash` — SHA-256 hash of passphrase, used to generate key pair. Use [`createHashFromPassphrase`](#createHashFromPassphrase) to obtain `hash`.

- **Returns**

  An object containing `publicKey` and `privateKey` of the key pair.

- **Example**

  ```js
  import { createHashFromPassphrase, makeKeypairFromHash } from 'adamant-api'

  const hash = createHashFromPassphrase('apple banana...')
  const keypair = makeKeypairFromHash(hash)

  console.log('The key pair:')
  console.log(keypair)
  ```

## `createHashFromPassphrase()`

Generates an SHA-256 hash from a given passphrase.

- **Typing**

  ```ts
  function createHashFromPassphrase(passphrase: string): Buffer;
  ```

- **Parameters**

  * `passphrase` — A 12-word mnemonic passphrase, string.

- **Returns**

  The generated `hash` using the [`crypto`](https://nodejs.org/api/crypto.html) library, Buffer.

- **Example**

  ```js
  import { createNewPassphrase, createHashFromPassphrase } from 'adamant-api'

  const passphrase = createNewPassphrase()
  const hash = createHashFromPassphrase(passphrase)

  console.log(`hash: ${hash.toString('hex')}`)
  ```

## `createKeypairFromPassphrase()`

Creates public and private keys based on a provided passphrase using Sodium (NaCl).

- **Typing**

  ```ts
  function createKeypairFromPassphrase(passphrase: string): {
    publicKey: string,
    privateKey: string
  };
  ```

- **Parameters**

  * `passphrase` — A 12-word mnemonic passphrase, string.

- **Returns**

  An object containing the `publicKey` and `privateKey` of the key pair.

- **Example**

  ```js
  import { createKeypairFromPassphrase } from 'adamant-api'

  let keyPair

  try {
    keyPair = createKeypairFromPassphrase(process.env.PASSPHRASE)
  } catch (error) {
    console.log(`❌ Invalid passphrase. Error: ${error}`)
    process.exit(-1)
  }

  console.log('✅ The given passphrase is valid')
  ```

## `createAddressFromPublicKey()`

Derives an ADAMANT address from the given public key.

- **Typing**

  ```ts
  function createAddressFromPublicKey(publicKey: Buffer | string): `U${string}`;
  ```

- **Parameters**

  * `publicKey` — The public key of an account.

- **Returns**

  The derived ADAMANT address, string in format `U123...`.

- **Example**

  ```js
  import { createKeypairFromPassphrase, createAddressFromPublicKey } from 'adamant-api'

  const { publicKey } = createKeypairFromPassphrase(process.env.PASSPHRASE)
  const address = keys.createAddressFromPublicKey(publicKey)

  console.log(`Your ADAMANT address: ${address}`)
  ```
