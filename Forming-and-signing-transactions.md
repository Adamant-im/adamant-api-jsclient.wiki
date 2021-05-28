Allows to create and sign transactions, which you can then broadcast to ADAMANT network, using `transactionFormer` module of the library.

* [createTransaction](#createtransactiontype-data)

Further reading:

* [AIP 10: General transaction structure for API calls](https://aips.adamant.im/AIPS/aip-10)
* [Transaction Types](https://github.com/Adamant-im/adamant/wiki/Transaction-Types)
* [Signing Transactions](https://github.com/Adamant-im/adamant/wiki/Signing-Transactions)

## createTransaction(type, data)

Forms and signs transaction of provided type with data.

Parameters:

* `type` — type of transaction, integer
* `data` — object which includes transaction's fields. Specific for transaction type.

Returns formed transaction object with signature, ready for broadcasting to ADAMANT network.

Example for Token Transfer Transaction:

``` js
const data = {
  keyPair,
  recipientId: address,
  amount: amountInSat
};

const transaction = api.transactionFormer.createTransaction(constants.transactionTypes.SEND, data);
```
