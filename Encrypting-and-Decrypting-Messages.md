[Messages](https://github.com/Adamant-im/adamant/wiki/Message-Types) and [KVS records](https://github.com/Adamant-im/adamant/wiki/Storing-Data-in-KVS) are encrypted using Curve25519, Salsa20, and Poly1305 [NaCl box](https://nacl.cr.yp.to/box.html) and [NaCL.secretbox](https://nacl.cr.yp.to/secretbox.html) cipher algorithms respectively, then packed in transactions, which are [signed](https://github.com/Adamant-im/adamant-api-jsclient/wiki/Forming-and-signing-transactions) and broadcasted to ADAMANT network.

The library offers the following methods to encrypt and decrypt messages and KVS records.

* [decodeMessage](#decodeMessage)
* [encodeMessage](#encodeMessage)

Further reading:

* [Encrypting and Decrypting Messages — details](https://github.com/Adamant-im/adamant/wiki/Encrypting-and-Decrypting-Messages)
* [Encryption overview in ADAMANT Messenger](https://medium.com/adamant-im/encryption-overview-in-adamant-messenger-878ecec1ff78)

## `decodeMessage()`

Decrypts a message or KVS record, retrieved from ADAMANT blockchain.

- **Typing**

  ```ts
  function decodeMessage(
    message: string,
    senderPublicKey: Uint8Array | string,
    keyPairOrPassphrase: string | KeyPair,
    nonce: string
  ): string;
  ```

- **Parameters**

  * `message` — message to decrypt
  * `senderPublicKey` — sender's public key
  * `passPhrase` — recipient's 12 words mnemonic ADAMANT passphrase
  * `nonce` — nonce

- **Returns**

  Decrypted message, string. Or empty string, if unable to decrypt.

- **Throws**

  Error when passed invalid parameter.

- **Example**

  ``` js
  import { decodeMessage } from 'adamant-api'

  import { config } from './config.js'
  import { api } from './api.js'

  const response = await api.getTransaction('12154642911137703318', {
    returnAsset: 1
  })

  if (response.success) {
    const { asset, senderPublicKey } = response.data.transaction
    const { message, own_message } = asset.chat

    if (chat) {
      const decodedMessage = decodeMessage(
        message,
        senderPublicKey,
        config.passphrase,
        own_message
      )

      console.log(decodedMessage)
    }
  }
  ```

## `encodeMessage()`

Encodes a message or KVS record.

> [!NOTE]
> You do NOT need to encrypt a message when using [`sendMessage()`](https://github.com/Adamant-im/adamant-api-jsclient/wiki/API-Specification#sendMessage), it encrypts a message by default.

- **Typing**

  ```ts
  function encodeMessage(
    message: string,
    keypair: KeyPair,
    recipientPublicKey: Uint8Array | string
  ): { message: string, own_message: string };
  ```

- **Parameters**

  * `message` — message to encrypt
  * `keypair` — sender's public and private keys
  * `recipientPublicKey` — recipient's public key

- **Returns**

  Object with strings of encrypted `message` and nonce `own_message`.

- **Example**

  ```js
  import {
    encodeMessage,
    createNewPassphrase,
    createKeypairFromPassphrase
  } from 'adamant-api'
  import { api } from './api.js'

  const passphrase = createNewPassphrase()
  const keypair = createKeypairFromPassphrase(passphrase)

  const recipientPublicKey = await api.getPublicKey('U1234...')

  const encodedMessage = encodeMessage('Hello, world!', keypair, recipientPublicKey)
  console.log(encodedMessage)
  ```
