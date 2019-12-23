[Guia do Usuário](User-Guide) | [Web Service API](Web-Service-API)
***

# Endpoints para API de Depositos
Disponibiliza métodos para manipulação de dados referentes a depósitos.

|Endpoint   |Método   |Descrição   |
|---|---|---|
|[/deposits/getnewaddress](#Novo-endereco-deposito)   |GET   |Solicita novo endereço   |
|[/deposits/gettransaction/{txid}](#retorna-dados-de-uma-transacao-por-id)   |GET  |Retorna dados de uma transação por ID   |   
|[/deposits/gettransactionbyaddress/{address}](#retorna-dados-de-uma-transacao-por-endereço-address)  |GET  |Retorna dados de uma transação por endereço   |   
|[/deposits/aegonpurchaseorder](#)   |GET   |Solicita novo endereço de depósito para adquirir Aegon Cash (créditos)   |

## Novo endereço depósito    
Solicita novo endereço depósito.     

**Resource URL**   
`/deposits/getnewaddress`

**Versão API**  
Todas     

**HTTP Methods**  
GET

**Parâmetros QueryString**   

|Nome   |Tipo   |Descrição   |Mandatório   |   
|---|---|---|---|
|ticker   |string   |Ticker da Moeda, ex: BTC   |Sim   |   
|email   |string   |Email da pessoa que está solicitando endereço   |Sim   |   
|fromMaster   |string   |Buscar novo endereco da conta master do Gateway   |Nao   |   
|customer   |json/string   |Informações detalhadas do cliente   |Nao   |   

**Exemplo de envio**
```http
http://gateway-pub.mydomain.fun/api/deposits/getnewaddress?ticker=BTC&email=test%40test.com&fromMaster=true&customer=%7B%20%22cid%22%3A%22123123123%22%2C%20%22name%22%3A%22nome%20cliente%22%2C%20%22lang%22%3A%22en%22%2C%20%22thumbnail%22%3A%22http%3A%2F%2Fimg.images.com%2Favatar.jpg%22%2C%20%22joker%22%3A%7B%7D%20%7D
```

**Exemplo de resposta**    

```json
{
  "address": "mmRsBDx4yUEj4qDMNY2qvMiQ344gXZtxf4",
  "destTag": "",
  "expired": 1576951456097
}
```

**Modelo de dados / Resposta**   

|Nome   |Tipo   |Descricao   |   
|---|---|---|
|address   |string   |Endereço do ticker solicitado   |   
|destTag   |string   |Flag para "Tag Destination", mercados futuros, retorno sempre vazio   |   
|expired   |string   |Timestamp de expiração do endereço   |   

***

## Retorna dados de uma transação por ID    
Retorna dados de uma transação por ID.    

**Resource URL**   
`/deposits/gettransaction/{txid}`

**Available Version**  
Todas     

**HTTP Methods**  
GET    

**Parâmetros do EndPoint**   

|Nome   |Tipo   |Descrição   |Mandatório   |   
|---|---|---|---|
|txid   |string   |Id da Transação   |Sim   |   

**Exemplo de envio**
```http
http://gateway-pub.mydomain.com/api/deposits/gettransaction/ee0e5bbb6f761f64c726cb891c28ffd5fbddf9a965c74dc671fd6ae2ed2b21b1
```

**Exemplo de resposta**    

```json
{
  "ticker": "btc",
  "type": "deposit",
  "status": "finished",
  "amount": 0.0001,
  "address": "mhQXSiDjNWue5AM58qrdbBC5ZUbNLi4tYb",
  "txid": "ee0e5bbb6f761f64c726cb891c28ffd5fbddf9a965c74dc671fd6ae2ed2b21b1",
  "confirmations": 1,
  "fee": 0,
  "approved": true,
  "auto": true,
  "created": 1576519822033,
  "finished": 1576520716660,
  "customer": {
    "email": "admin@aegonplatform.com",
    "lang": "en",
  }
}
```

**Modelo de dados / Resposta**   

|Nome   |Tipo   |Descricao   |   
|---|---|---|
|ticker   |string   |Ticker da Moeda, ex: BTC   |   
|type   |string   |Identifica o tipo de transacao   |   
|status   |string   |Indica a situação atual do registro: ```**blockchain** (transação esta em blockchain e nao confirmada ainda), **finished** (ja confirmada e finalizada)```   |   
|amount   |string   |Valor da transacao na blockchain (valor depositado de fato na blockchain)   |   
|address   |string   |Endereço associado a esta transação   |   
|txid   |string   |ID da transação   |   
|confirmations   |string   |Quantidade de confirmações na blockchain desta transação   |   
|fee   |string   |Taxa cobrada nesta transação.   |   
|approved   |string   |Indica se a transação foi aprovada manualmente dentro do gateway   |   
|auto   |string   |Indica se a transação foi aprovada automaticamente dentro do gateway   |   
|created   |string   |Timestamp da criação da transação no gateway   |   
|finished   |string   |Timestamp de quando a transação foi dada como finalizada no gateway   |   
|customer   |json/string   |Objeto JSON com os dados do cliente associados a esta transação.   |   

***

## Retorna dados de uma transacao por Endereço (address)    
Retorna dados de uma transacao por Endereço (address).    

**Resource URL**   
`/deposits/gettransactionbyaddress/{address}`

**Available Version**  
Todas     

**HTTP Methods**  
GET    

**Parametros do EndPoint**   

|Nome   |Tipo   |Descricao   |Mandatorio   |   
|---|---|---|---|
|address   |string   |Endereco que gerou a Transacao   |Sim   |   

**Exemplo de envio**
```http
http://gateway-pub.mydomain.com/api/deposits/gettransactionbyaddress/mhQXSiDjNWue5AM58qrdbBC5ZUbNLi4tYb
```

**Exemplo de resposta**    

```json
{
  "ticker": "btc",
  "type": "deposit",
  "status": "finished",
  "amount": 0.0001,
  "address": "mhQXSiDjNWue5AM58qrdbBC5ZUbNLi4tYb",
  "txid": "ee0e5bbb6f761f64c726cb891c28ffd5fbddf9a965c74dc671fd6ae2ed2b21b1",
  "confirmations": 1,
  "fee": 0,
  "approved": true,
  "auto": true,
  "created": 1576519822033,
  "finished": 1576520716660,
  "customer": {
    "email": "admin@aegonplatform.com",
    "lang": "en",
  }
}
```

**Modelo de dados / Resposta**   

|Nome   |Tipo   |Descricao   |   
|---|---|---|
|ticker   |string   |Ticker da Moeda, ex: BTC   |   
|type   |string   |Identifica o tipo de transacao   |   
|status   |string   |Indica a situação atual do registro: ```**blockchain** (transação esta em blockchain e nao confirmada ainda), **finished** (ja confirmada e finalizada)```   |   
|amount   |string   |Valor da transacao na blockchain (valor depositado de fato na blockchain)   |   
|address   |string   |Endereço associado a esta transação   |   
|txid   |string   |ID da transação   |   
|confirmations   |string   |Quantidade de confirmações na blockchain desta transação   |   
|fee   |string   |Taxa cobrada nesta transação.   |   
|approved   |string   |Indica se a transação foi aprovada manualmente dentro do gateway   |   
|auto   |string   |Indica se a transação foi aprovada automaticamente dentro do gateway   |   
|created   |string   |Timestamp da criação da transação no gateway   |   
|finished   |string   |Timestamp de quando a transação foi dada como finalizada no gateway   |   
|customer   |json/string   |Objeto JSON com os dados do cliente associados a esta transação.   |   

***

## Retorna dados para compra de Créditos AEGON    
Retorna dados para compra de Créditos AEGON (AEGON Cash).    

**Resource URL**   
`/deposits/aegonpurchaseorder`

**Available Version**  
Todas     

**HTTP Methods**  
GET    

**Parametros do QueryString**   

|Nome   |Tipo   |Descricao   |Mandatorio   |   
|---|---|---|---|
|ticker   |string   |Ticker em qual deseja pagar pelos créditos (use BTC)   |Sim   |   
|email   |string   |Email de quem esta solicitado os créditos    |Sim   |   

**Exemplo de envio**
```http
http://gateway-pub.mydomain.com/api/deposits/aegonpurchaseorder?ticker=btc&email=test%40test.com
```

**Exemplo de resposta**    

```json
{
  "address": "moCPV6dB7Yw45t1TE3SDtjNMgiUSYaKun5",
  "destTag": "",
  "expired": 1577029061684,
  "fee": 0.01
}
```

**Modelo de dados / Resposta**   

|Nome   |Tipo   |Descricao   |   
|---|---|---|
|address   |string   |Endereco BTC (ou ticker) para efetuar o deposito   |   
|destTag   |string   |Flag para "Tag Destination", mercados futuros, retorno sempre vazio   |   
|expired   |string   |Timestamp de expiracao do endereco   |   
|fee   |string   |Taxa negociada para utilização do gateway.   |   

***
