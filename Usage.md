# API List

* [mhc_send](https://github.com/metahashorg/node_proxy/wiki/Usage#mhc_send)
* [getinfo](https://github.com/metahashorg/node_proxy/wiki/Usage#getinfo)


# API Reference

## mhc_send
This method allows to send transaction in accordance with specified params.
### Parameters
`to` - recipient wallet address in HEX format

`value` - amount of transfer

`fee` - commission fee

`nonce` - number of outgoing transactions from the address at the time of this transaction, i.e. = count_spent + 1

`data` - data attached to transaction

`pubkey` - sender’s public key

`sign` - transaction signature

### Returns
`hash` - transaction hash
### Example
```shell
// Request
'{
      "jsonrpc": "2.0",
      "method": "mhc_send",
      "params": {
        "to": "'$send_to'",
        "value": "'$amount'",
        "fee": "'$fee'",
        "nonce": "'$nonce'",
        "data": "'$dataHex'",
        "pubkey": "'$pubkey_der_16'",
        "sign": "'$signed'"
    }
 }'

// Result
{
	"hash": "27853659f2...5f35cce655dcb6ef420"
}
```

## getinfo
This method returns current info on proxy node.
### Parameters
none
### Returns
`version` - proxy node version 

`address` - proxy node address

### Example
```shell
// Request
'{
      "jsonrpc": "2.0",
      "method": "getinfo"
 }'

// Result
{
      "version": "...",
      "address": "..."
}
```