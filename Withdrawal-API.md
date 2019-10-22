[Guia do Usuario](User-Guide) | [Web Service API](Web-Service-API)
***

# Endpoints para API de Saques
Disponibiliza metodos para manipulacao de dados referentes a saques.

|Endpoint   |Metodo   |Descricao   |
|---|---|---|
|[/withdrawals/createwithdrawal](##nova-solicitacao-de-saque)   |GET   |Cria nova solicitacao de saque   |
|[/withdrawals/gettransaction/{txid}](#retorna-dados-de-uma-transacao-por-id)   |GET  |Retorna dados de uma transacao por ID   |   
|[/withdrawals/gettransactionbyaddress/{address}](#)  |GET  |Retorna dados de uma transacao por endereco de deposito   |   

## Nova solicitacao de saque    
Cria nova solicitacao de saque.     

**Resource URL**   
`/withdrawals/createwithdrawal`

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
  "type": "withdrawal",
  "status": "finished",
  "amount": 0.001,
  "address": "2NGZrVvZG92qGYqzTLjCAewvPZ7JE8S8VxE",
  "confirmations": 1,
  "fee": -0.00000221,
  "approved": true,
  "source": "my-app",
  "joker": {},
  "scheduling": 1571144319149,
  "created": 1571144319149,
  "email": "test@test.com",
  "transactionId": "5da5c27f8f6d920072ae6170",
  "id": "5da5c27f8f6d920072ae616f",
  "txid": "3ae5224aba1aa351bdec3559251c514d74303d0b17b20ddf44298e14eeb88f43",
  "finished": 1571144774669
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
