[Guia do Usuario](User-Guide) | [Web Service API](Web-Service-API)
***

# Endpoints para API de Depositos
Disponibiliza metodos para manipulacao de dados referentes a depositos.

|Endpoint   |Metodo   |Descricao   |
|---|---|---|
|[/deposits/getnewaddress](#Novo-endereco-deposito)   |GET   |Solicita novo endereco deposito   |
|[/deposits/getnewaegonaddress](#)   |GET   |Solicita novo endereco de deposito de Aegon Cash   |
|[/deposits/gettransaction/{txid}](#retorna-dados-de-uma-transacao-por-id)   |GET  |Retorna dados de uma transacao por ID   |   
|[/deposits/gettransactionbyaddress/{address}](#)  |GET  |Retorna dados de uma transacao por endereco de deposito   |   


## Novo endereco deposito    
Solicita novo endereco deposito.     

**Resource URL**   
`/deposits/getnewaddress`

**Versao API**  
Todas     

**HTTP Methods**  
GET

**Parametros QueryString**   

|Nome   |Tipo   |Descricao   |Mandatorio   |   
|---|---|---|---|
|ticker   |string   |Ticker da Moeda, ex: BTC   |Sim   |   
|email   |string   |Email da pessoa solicitando endereco   |Sim   |   
|fromMaster   |string   |Buscar novo endereco da conta master do Gateway   |Nao   |   
|customer   |json/string   |Informações detalhadas do cliente   |Nao   |   

**Exemplo de envio**
```http
http://saturn-gateway-pub.aegonplatform.fun/api/deposits/getnewaddress?ticker=BTC&email=test%40test.com&fromMaster=true&customer=%7B%20%22cid%22%3A%22123123123%22%2C%20%22name%22%3A%22nome%20cliente%22%2C%20%22lang%22%3A%22en%22%2C%20%22thumbnail%22%3A%22http%3A%2F%2Fimg.images.com%2Favatar.jpg%22%2C%20%22joker%22%3A%7B%7D%20%7D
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
|address   |string   |Endereco do ticker solicitado   |   
|destTag   |string   |Flag para "Tag Destination", mercados futuros, retorno sempre vazio   |   
|expired   |string   |Timestamp de expiracao do endereco   |   

***

## Retorna dados de uma transacao por ID    
Retorna dados de uma transacao por ID.    

**Resource URL**   
`/deposits/gettransaction/{txid}`

**Available Version**  
Todas     

**HTTP Methods**  
GET    

**Parametros QueryString**   

|Nome   |Tipo   |Descricao   |Mandatorio   |   
|---|---|---|---|
|txid   |string   |Id da Transacao   |Sim   |   

**Exemplo de resposta**    

```json
{
  "ticker": "btc",
  "type": "deposit",
  "status": "finished",
  "amount": 0.0001,
  "address": "mzopGdUJQieVt2kFP3jUKHnKWcRkCJHuJD",
  "txid": "2e1c357e41321ff12d73305a2e700e581cc0a48fcb9f8b3e2c0fb582d5f6adc5",
  "confirmations": 1,
  "fee": 0,
  "approved": true,
  "source": "mind7-coin",
  "created": 1571688438343,
  "email": "email@hosting.com",
  "transactionId": "5dae0ff782f33a51fa320a94",
  "id": "5dae0ff682f33a51fa320a93",
  "finished": 1571688497486
}
```

**Modelo de dados / Resposta**   

|Nome   |Tipo   |Descricao   |   
|---|---|---|
|ticker   |string   |Ticker da Moeda, ex: BTC   |   
|type   |string   |Identifica o tipo de transacao   |   
|status   |string   |Indica a situacao atual do registro   |   
|status   |string   |Indica a situacao atual do registro   |   
|status   |string   |Indica a situacao atual do registro   |   
|status   |string   |Indica a situacao atual do registro   |   
|status   |string   |Indica a situacao atual do registro   |   
|status   |string   |Indica a situacao atual do registro   |   
|status   |string   |Indica a situacao atual do registro   |   
|status   |string   |Indica a situacao atual do registro   |   
|status   |string   |Indica a situacao atual do registro   |   
|status   |string   |Indica a situacao atual do registro   |   

***
