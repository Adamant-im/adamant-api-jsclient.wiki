Allows to create and sign transactions in ADAMANT network.

Further reading:

* [AIP 10: General transaction structure for API calls](https://aips.adamant.im/AIPS/aip-10)
* [Transaction Types](https://github.com/Adamant-im/adamant/wiki/Transaction-Types)
* [Signing Transactions](https://github.com/Adamant-im/adamant/wiki/Signing-Transactions)

## createTransaction(type, data)

Forms and signs transaction of provided type with data.

Parameters:

* `type` — type of transaction, `Integer`
* `data` — object whch includes transaction's fields. Specific for transaction type.

Returns formed transaction with signature, ready for broadcasting to ADAMANT network.

Example for Token Transfer Transaction: 

``` js
const amount = parseInt(parseFloat(String(payload)) * SAT);
const data = {
    keyPair,
    recipientId,
    amount
};
const transaction = transactionFormer.createTransaction(constants.transactionTypes.SEND, data);
const res = JSON.parse(request('POST', hotNode() + '/api/transactions/process', {
    json: {
        transaction
    }
}).getBody().toString());

```
