
# Working with ADM 


ADAMANT's blockchain gives you an opportunity [to work with wallets of other cryptocurrencies](https://github.com/Adamant-im/adamant/wiki/Storing-Data-in-KVS), Etherium for example. To start you have to generate with help of [`eth.js`](https://github.com/Adamant-im/adamant-api-jsclient/blob/master/groups/eth.js) pair `key`:`value`, where 

* `key` — address of Ethirium wallet
* `value` —  private key to access Ethirium wallet

### Data format

`input data`: passPhrase of user's ADAMANT wallet

`output data`: 
   * `account` —  address of Ethirium wallet
   * `privateKey` — encripted private key to access Ethirium wallet


### Code examples:

