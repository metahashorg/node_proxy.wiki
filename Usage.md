# API List

* [mhc_send](https://github.com/metahashorg/node_proxy/wiki/Usage#mhc_send)
* [getinfo](https://github.com/metahashorg/node_proxy/wiki/Usage#getinfo)


# API Reference

## mhc_send
Метод позволяет отправить транзакцию в соответствии с указанными параметрами
### Parameters
`to` - recipient wallet address in HEX format

`value` - amount of transfer

`fee` - комиссия

`nonce` - number of outgoing transactions from the address at the time of this transaction, i.e. = count_spent + 1

`data` - данные, прикрепленные к транзакции

`pubkey` - публичный ключ отправителя

`sign` - подпись транзакции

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
	"hash": "27853659f2...5f35cce655dcb6ef420"
}
```

## getinfo
Метод возвращает текущую информацию о прокси ноде
### Parameters
none
### Returns
`version` - версия прокси ноды

`address` - адрес прокси ноды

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