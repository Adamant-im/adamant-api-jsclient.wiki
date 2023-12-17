The following methods allow to create and sign transactions, which you can then broadcast to ADAMANT network:

- [createSendTransaction](#createsendtransaction)
- [createStateTransaction](#createstatetransaction)
- [createChatTransaction](#createchattransaction)
- [createDelegateTransaction](#createdelegatetransaction)
- [createVoteTransaction](#createvotetransaction)

Further reading:

- [AIP 10: General transaction structure for API calls](https://aips.adamant.im/AIPS/aip-10)
- [Transaction Types](https://github.com/Adamant-im/adamant/wiki/Transaction-Types)
- [Signing Transactions](https://github.com/Adamant-im/adamant/wiki/Signing-Transactions)

## `TransactionType`

`TransactionType` is an enum with values representing [Transaction Types](https://github.com/Adamant-im/adamant/wiki/Transaction-Types).

- **Typing**

  ```ts
  export enum TransactionType {
    SEND,
    SIGNATURE,
    DELEGATE,
    VOTE,
    MULTI,
    DAPP,
    IN_TRANSFER,
    OUT_TRANSFER,
    CHAT_MESSAGE,
    STATE,
  }
  ```

- **Example**

  ```ts
  import {WebSocketClient, TransactionType} from 'adamant-api';

  const ws = new WebSocketClient();

  ws.on(TransactionType.SEND, tx => {
    console.log('Got a Token Transfer!');
  });

  export {ws};
  ```

  _See [WebSocket connections](https://github.com/Adamant-im/adamant-api-jsclient/wiki/WebSocket-Connections)._

## `createSendTransaction()`

Forms and signs transaction of type `0` ([Token Transfer Transaction](https://github.com/Adamant-im/adamant/wiki/Transaction-Types#type-0-token-transfer-transaction)) with a given data.

- **Typing**

  ```ts
  type SendTransactionData = {
    keyPair: {
      publicKey: Buffer;
      privateKey: Buffer;
    };
    recipientId: string;
    amount: number;
  };

  function createSendTransaction(data: SendTransactionData): {
    signature: string;
    recipientId: string;
    amount: number;
    asset: {}; // empty asset
    type: TransactionType.SEND;
    timestamp: number;
    senderPublicKey: string;
    senderId: `U${string}`;
  };
  ```

- **Returns**

  Formed **send** transaction object with signature, ready for broadcasting to ADAMANT network.

- **Example**

  ```ts
  import {
    createSendTransaction,
    createKeypairFromPassphrase,
  } from 'adamant-api';

  const keyPair = createKeypairFromPassphrase('apple banana...');

  createSendTransaction({
    keyPair,
    recipientId: 'U123...',
    amount: 1000000, // amount in SAT
  });
  ```

  - **See**

  adamant-api: [`sendTokens()`](https://github.com/Adamant-im/adamant-api-jsclient/wiki/API-Specification#sendtokens)

  ADAMANT Node API: [Token Transfer & Message transactions](https://github.com/Adamant-im/adamant/wiki/API-Specification#register-token-transfer-transaction)

## `createStateTransaction()`

Forms and signs transaction of type `9` ([Store data in KVS Transaction](https://github.com/Adamant-im/adamant/wiki/Transaction-Types#type-9-store-data-in-kvs-transaction)) with a given data.

- **Typing**

  ```ts
  type StateTransactionData = {
    keyPair: {
      publicKey: Buffer;
      privateKey: Buffer;
    };
    key: string;
    value: string;
  };

  function createStateTransaction(data: StateTransactionData): {
    signature: string;
    recipientId: null; // No recipient
    asset: {
      state: {
        key: string;
        value: string;
        type: 0;
      };
    };
    type: TransactionType.STATE;
    timestamp: number;
    amount: number;
    senderPublicKey: string;
    senderId: `U${string}`;
  };
  ```

- **Returns**

  Formed **state** transaction object with signature, ready for broadcasting to ADAMANT network.

- **Example**

  ```ts
  import {
    createStateTransaction,
    createKeypairFromPassphrase,
  } from 'adamant-api';

  const keyPair = createKeypairFromPassphrase('apple banana...');

  createStateTransaction({
    keyPair,
    key: 'hello',
    value: 'world',
  });
  ```

- **See**

  ADAMANT Node API: [Storing Data in KVS](https://github.com/Adamant-im/adamant/wiki/Storing-Data-in-KVS)

## `createChatTransaction()`

Forms and signs transaction of type `8` ([Chat Message Transaction](https://github.com/Adamant-im/adamant/wiki/Transaction-Types#type-8-chatmessage-transaction)) with a given data.

- **Typing**

  ```ts
  enum MessageType {
    Chat = 1,
    Rich = 2,
    Signal = 3,
  }

  type ChatTransactionData = {
    keyPair: {
      publicKey: Buffer;
      privateKey: Buffer;
    };
    recipientId: `U${string}`;
    message_type: MessageType;
    amount?: number;
    message: string;
    own_message: string;
  };

  function createChatTransaction(data: ChatTransactionData): {
    signature: string;
    recipientId: `U${string}`;
    amount: number;
    asset: {
      chat: {
        message: string;
        own_message: string;
        type: MessageType;
      };
    };
    type: TransactionType.CHAT_MESSAGE;
    timestamp: number;
    senderPublicKey: string;
    senderId: `U${string}`;
  };
  ```

- **Returns**

  Formed **chat message** transaction object with signature, ready for broadcasting to ADAMANT network.

- **Example**

  ```ts
  import {
    createChatTransaction,
    createKeypairFromPassphrase,
    MessageType,
  } from 'adamant-api';

  const keyPair = createKeypairFromPassphrase('apple banana...');

  createChatTransaction({
    keyPair,
    recipientId: 'U123...',
    message_type: MessageType.Chat,
    message: 'Hello, world!',
    own_message: '1',
  });
  ```

- **See**

  adamant-api: [`sendMessage()`](https://github.com/Adamant-im/adamant-api-jsclient/wiki/API-Specification#sendmessage)

  ADAMANT Node API: [Token Transfer & Message transactions](https://github.com/Adamant-im/adamant/wiki/API-Specification#register-token-transfer-transaction)

## `createDelegateTransaction()`

Forms and signs transaction of type `2` ([Delegate Registration Transaction](https://github.com/Adamant-im/adamant/wiki/Transaction-Types#type-2-delegate-registration-transaction)) with a given data.

- **Typing**

  ```ts
  type DelegateTransactionData = {
    keyPair: {
      publicKey: Buffer;
      privateKey: Buffer;
    };
    username: string;
  };

  function createDelegateTransaction(data: DelegateTransactionData): {
    signature: string;
    recipientId: null;
    asset: {
      delegate: {
        username: string;
        publicKey: string;
      };
    };
    type: TransactionType.DELEGATE;
    timestamp: number;
    amount: number;
    senderPublicKey: string;
    senderId: `U${string}`;
  };
  ```

- **Returns**

  Formed **delegate registration** transaction object with signature, ready for broadcasting to ADAMANT network.

- **Example**

  ```ts
  import {
    createDelegateTransaction,
    createKeypairFromPassphrase,
  } from 'adamant-api';

  const keyPair = createKeypairFromPassphrase('apple banana...');

  createDelegateTransaction({
    keyPair,
    username: 'my_unique_username',
  });
  ```

- **See**

  adamant-api: [`newDelegate()`](https://github.com/Adamant-im/adamant-api-jsclient/wiki/API-Specification#newdelegate)

  ADAMANT Node API: [Register Delegate](https://github.com/Adamant-im/adamant/wiki/API-Specification#register-delegate-transaction)

## `createVoteTransaction()`

Forms and signs transaction of type `3` ([Vote For Delegate Transaction](https://github.com/Adamant-im/adamant/wiki/Transaction-Types#type-3-vote-for-delegate-transaction)) with a given data.

- **Typing**

  ```ts
  type VoteTransactionData = {
    keyPair: {
      publicKey: Buffer;
      privateKey: Buffer;
    };
    votes: string[];
  };

  function createVoteTransaction(data: VoteTransactionData): {
    signature: string;
    recipientId: `U${string}`;
    asset: {
      votes: string[];
    };
    type: TransactionType.VOTE;
    timestamp: number;
    amount: number;
    senderPublicKey: string;
    senderId: `U${string}`;
  };
  ```

- **Returns**

  Formed **vote for delegate** transaction object with signature, ready for broadcasting to ADAMANT network.

- **Example**

  ```ts
  import {
    createVoteTransaction,
    createKeypairFromPassphrase,
  } from 'adamant-api';

  const keyPair = createKeypairFromPassphrase('apple banana...');

  createVoteTransaction({
    keyPair,
    votes: [
      '+b3d0c0b99f64d0960324089eb678e90d8bcbb3dd8c73ee748e026f8b9a5b5468',
      '-9ef1f6212ae871716cfa2d04e3dc5339e8fe75f89818be21ee1d75004983e2a8',
    ],
  });
  ```

- **See**

  adamant-api: [`voteForDelegate()`](https://github.com/Adamant-im/adamant-api-jsclient/wiki/API-Specification#votefordelegate)

  ADAMANT Node API: [Register Vote for Delegate](https://github.com/Adamant-im/adamant/wiki/API-Specification#register-vote-for-delegate-transaction)
