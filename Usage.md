# API List

* [mhc_send](https://github.com/metahashorg/node_proxy/wiki/Usage#mhc_send)
* [getinfo](https://github.com/metahashorg/node_proxy/wiki/Usage#getinfo)


# API Reference

## mhc_send
Метод позволяет отправить транзакция в соответствии с указанными параметрами
### Parameters
        "to": "'$send_to'",
        "value": "'$amount'",
        "fee": "'$fee'",
        "nonce": "'$nonce'",
        "data": "'$dataHex'",
        "pubkey": "'$pubkey_der_16'",
        "sign": "'$signed'"
### Returns
`hash` - hash транзакции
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
	"hash": "0c2e3659f2...5f35cce655dcb6ef420"
}
```

## getinfo
Метод возвращает текущую информацию о ноде
### Parameters
none
### Returns


### Example
```shell
// Request
'{
      "jsonrpc": "2.0",
      "method": "getinfo"
 }'

// Result
{
	
}
```