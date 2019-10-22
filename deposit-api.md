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
|source   |string   |Nome do seu sistema   |Nao   |   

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
