The library allows to send and retrieve transactions/messages, get other blockchain data, and decode messages.

* [get(type, input)](#gettype-input)
* [syncGet(uri, isUrl, isNoJson)](#syncgeturi-isurl-isnojson)
* [Send information](#Send-information)
* [Decode information](#Decode-information)


## get(type, input)

Performs request to ADAMANT blockchain [endpoints](https://github.com/Adamant-im/adamant/wiki/API-Specification).

Parameters:

* `type` — endpoint name
* `input` — [filters and options][filters] for request

Supported endpoints (values of `type` parameters):

| `type` | API Request | `input` | Result |
| ------------- | ------------- |------------- |------------- |
| `account` | `/api/accounts?address=` + `[input]` | ADAMANT address | [Account's information][account] |
| `account_delegates` | `/api/accounts/delegates?address=` + `[input]` | ADAMANT address | [Votes of specific ADAMANT account][account_delegates] — list of delegates. Returned `delegates` field of result. |
| `block` | `/api/blocks/get?id=` + `[input]` | Block's id | [Full information about specific block][block] |
| `blocks` | `/api/blocks` + `[input]` | [Filter conditions][blocks] | [List of blocks][blocks] filtered by `input`. Returned `blocks` field of result. |
| `states` | `/api/states/get` + `[input]` | [Filter conditions][filters] | [Fetch data from KVS][state] |
| `delegate` | `/api/delegates/get?username=` + `[input]` | Delegate's name | [Information for delegete by username][delegate] |
| `delegate_voters` | `/api/delegates/voters?publicKey=` + `[input]` | Delegate's publicKey | [List of delegete's voters][delegate_voters] |
| `delegate_forged` | `/api/delegates/forging/getForgedByAccount?generatorPublicKey=` + `[input]` | Delegate's publicKey | [Forging stats of delegate][delegate_forged] |
| `transaction` | `/api/transactions/get?id=` + `[input]` | Tx ID | [Transaction with specific ID][transaction] |
| `transactions` | `/api/transactions?` + `[input]` | [Filter conditions][filters] | [List of transactions][transactions] filtered by `input` |

Examples:

``const txTrx = (await api.get(`transactions`, `fromHeight=` + (Store.lastHeight - 5) + `&and:recipientId=` + Store.user.ADM.address + `&and:type=0`)).transactions;``

Any other ADAMANT endpoint can be requested — set `type` to `uri` and `input` to [full endpoint with parameters](https://github.com/Adamant-im/adamant/wiki/Transactions-Query-Language).

Example:

``const txChat = (await api.get(`uri`, `chats/get/?recipientId=` + Store.user.ADM.address + `&orderBy=timestamp:desc&fromHeight=` + (Store.lastHeight - 5))).transactions;``

## syncGet(uri, isUrl, isNoJson)

Performs request to ADAMANT blockchain [endpoints](https://github.com/Adamant-im/adamant/wiki/API-Specification) or custom URL using Promise.

Parameters:

* `uri` — endpoint name or full custom url
* `isUrl` — specify if `uri` is a custom URL. Default is `false` and `uri` refers to endpoint name.
* `isNoJson` — set to `true` to get full response body. Default is `false` and JSON object returned.

Returns results of a request — JSON object or full response body depending on `isNoJson` parameter.

Examples:

``const data = await api.syncGet(config.infoservice + `/get`, true);``

``const resp = await api.syncGet(`/api/states/get?senderId=${admAddress}&key=${coin.toLowerCase()}:address`);``

## send(passPhrase, address, payload, type, isEncode, amount_comment)

Creates Token Transfer or Chat transaction, signs it, and broadcasts to ADAMANT network. Supports Basic, Rich and Signal [Message Types](https://github.com/Adamant-im/adamant/wiki/Message-Types#message-types).

Parameters:

* `passPhrase` — sender's passPhrase. Mandatory.
* `address` — recepient's ADM address. Mandatory.
* `payload` — amount to send for Token Transfer or message contents for Chat transaction. Amount is in ADM tokens. Message will be [encrypted](https://github.com/Adamant-im/adamant/wiki/Encrypting-and-Decrypting-Messages). Mandatory.
* `type` — type of `payload`: `tokens` (default) for Token Transfer or `message` / `rich` / `signal` for Chat transaction. Optional.
* `isEncode` — set to `true` in case you don't need to broadcast a formed transaction — function will return transaction object. Default is `false` and transaction will be broadcasted and its results are returned.
* `amount_comment` — amount of ADM tokens to send with message. For Chat transactions only. Optional.

Returns results of proccessing a transaction or formed transaction object depending on `isEncode` parameter.

Examples:

``` js

let address = senderKvsOutAddress;
let value = outAmount;
let comment = '';

if (add_comment) {
	comment = `Hey, you are lucky! Waiting for new bets!`;
}

let res;
if (comment){
	res = api.send(User.passPhrase, address, comment, `message`, null, value);
} else {
	res = api.send(User.passPhrase, address, value);
}

console.log(`Send results: `, res);

if (!res) {
	return {
		success: false
	};
}
return {
	success: res.success,
	hash: res.transactionId
};
```

``` js
sendAdmMsg(address, msg, type = `message`) {
	try {
		let msg_markdown = msg.replace(/[^\*]\*[^\*]/g, `**`);
		return api.send(config.passPhrase, address, msg_markdown, type).success || false;
	} catch (e) {
		return false;
	}
}
```

## Decode information

To decode information from ADAMANT blockchain transaction you can use [`decodeMsg.js`](https://github.com/Adamant-im/adamant-api-jsclient/blob/master/groups/decodeMsg.js) module. Reed more about Encrypting and Decrypting Messages at [this page](https://github.com/Adamant-im/adamant/wiki/Encrypting-and-Decrypting-Messages)

### Mode: synchronous

### Module format

`api.decodeMsg(msg, senderPublicKey, passPhrase, nonce)`:

* `msg` — message you need to decrypt; mandatory 
* `senderPublicKey` — senders' public key; mandatory
* `passPhrase` — private recipint's passphrase; mandatory
* `nonce` — nonce

### Code examples:

1. ``const chat = tx.asset.chat;
	if (chat){
		msg = api.decodeMsg(chat.message, tx.senderPublicKey, config.passPhrase, chat.own_message).trim();
	}``


[account]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-Account-Information-from-Address
[account_delegates]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-Vote-Data-for-Account
[block]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-Block-by-Id
[blocks]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-Blocks
[state]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-States
[delegate]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Search-for-Delegates
[delegate_voters]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-Voters
[delegate_forged]: https://github.com/Adamant-im/adamant/wiki/API-Specification#get-delegate-stats
[transaction]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-Transaction-by-Id
[transactions]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-List-of-Transactions

[filters]: https://github.com/Adamant-im/adamant/wiki/Transactions-Query-Language