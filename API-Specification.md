## [Get synch information](#Get-information-by-synchronous-request)
## [Get asynch information](#Get-information-by-asynchronous-request)
## [Send information](#Send-information)
## [Decode information](#Decode-information)


## Get information by synchronous request

To collect information from ADAMANT blockchain you need to use [`get.js`](https://github.com/Adamant-im/adamant-api-jsclient/blob/master/groups/get.js) module.

### Mode: synchronous

### Module format

`api.get(type, input)`:

* `type` — consists of endpoint or full url
* `input` — consists of [filters and options](https://github.com/Adamant-im/adamant/wiki/Transactions-Query-Language) (if available for endpont)

Type variants:

| Type | Url | returned_field or array |
| ------------- | ------------- |------------- |
| [`account`][account] | `/api/accounts?address=` | array |
| `full_account` | `https://explorer.adamant.im/api/getAccount?address=` | array |
| [`account_delegates`][account_delegates] | `/api/accounts/delegates?address=` | `delegates` |
| [`block`][block] | `/api/blocks/get?id=` | array |
| [`blocks`][blocks] | `/api/blocks` | `blocks` |
| [`state`][state] | `/api/states/get?id=` | array |
| [`delegate`][delegate] | `/api/delegates/get?username=` | `delegate` |
| [`delegate_voters`][delegate_voters] | `/api/delegates/voters?publicKey=` | `accounts` |
| [`delegate_forged`][delegate_forged] | `/api/delegates/forging/getForgedByAccount?generatorPublicKey=` | array | 
| [`transaction`][transaction] | `/api/transactions/get?id=` | array |
| [`transactions`][transactions] | `/api/transactions?` | array |
| `uri` | `/api/` | - |

### Error case:
 
* Response: `false`
* Log info: `ADM api Not implemented yet`

### Code examples:

1. ``const txChat = (await api.get(`uri`, `chats/get/?recipientId=` + Store.user.ADM.address + `&orderBy=timestamp:desc&fromHeight=` + (Store.lastHeight - 5))).transactions;``
2. ``const txTrx = (await api.get(`transactions`, `fromHeight=` + (Store.lastHeight - 5) + `&and:recipientId=` + Store.user.ADM.address + `&and:type=0`)).transactions;``
3. ``const lastBlock = (await api.get(`uri`, `blocks`)).blocks[0];``


## Get information by asynchronous request

To get information from ADAMANT blockchain without maintaining the connection you need to use [`syncGet.js`](https://github.com/Adamant-im/adamant-api-jsclient/blob/master/groups/syncGet.js) module.

### Mode: asynchronous

### Module format

`api.syncGet(uri, isUrl, isNoJson)`:

* `uri` — 
* `isUrl` — 
* `isNoJson` — 


### Code examples:

1. ``const data = await api.syncGet(config.infoservice + `/get`, true);``
2. ``const resp = await api.syncGet(`/api/states/get?senderId=${admAddress}&key=${coin.toLowerCase()}:address`);``


## Send information

To send information to ADAMANT blockchain you need to use [`send.js`](https://github.com/Adamant-im/adamant-api-jsclient/blob/master/groups/send.js) module.

### Mode: synchronous

### Module format

`api.send(passPhrase, address, payload, type = 'tokens', isEncode, amount_comment)`:

* `passPhrase` — 
* `address` — 
* `payload` — 
* `type = 'tokens'` — 
* `isEncode` — 
* `amount_comment` — 

### Error case:
 
* Response: `false`
* Log info: ``' Send ' + type + ': ' + e``

### Code examples:

1. ``const result = await $u[outCurrency].send({
			address: senderKvsOutAddress,
			value: outAmount,
			comment: `Hey, you are lucky! Waiting for new bets!` // if ADM
		});
		log.info(`Reward payment result: ${JSON.stringify(result, 0, 2)}.`);``
2. ``const {
				address,
				value,
				comment
			} = params;
			console.log(`Send ${value} ADM to ${address} with comment:`, comment);
			let res;
			if (comment){
				res = api.send(User.passPhrase, address, comment, `message`, null, value);
			} else {
				res = api.send(User.passPhrase, address, value, null, comment);
			}
			console.log(`Send result:`, res);
			if (!res) {
				return {
					success: false
				};
			}
			return {
				success: res.success,
				hash: res.transactionId
			};``

3. ``sendAdmMsg(address, msg, type = `message`) {
		if (msg && !config.isDev || true) {
			try {
				let msg_markdown = msg.replace(/[^\*]\*[^\*]/g, `**`);
				return api.send(config.passPhrase, address, msg_markdown, type).success || false;
			} catch (e) {
				return false;
			}
		}
	},``

## Decode information

To decode information from ADAMANT blockchain transaction you can to use [`decodeMsg.js`](https://github.com/Adamant-im/adamant-api-jsclient/blob/master/groups/decodeMsg.js) module.

### Mode: synchronous

### Module format

`api.decodeMsg(msg, senderPublicKey, passPhrase, nonce)`:

* `msg` — 
* `senderPublicKey` — 
* `passPhrase` — 
* `nonce` — 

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
[delegate_forged]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-Forged-Amount-by-Account
[transaction]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-Transaction-by-Id
[transactions]: https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-List-of-Transactions
