[Guia do Usuario](User-Guide) | [Web Service API](Web-Service-API)
***

# Endpoints para API de Webhooks
Disponibiliza metodos para manipulacao de dados referentes a webhooks.

|Endpoint   |Metodo   |Descricao   |
|---|---|---|
|[/webhooks/notify](#)   |GET   |XXXXXXX   |


## Nova solicitacao de webhook    
Cria nova solicitacao de webhook.     

**Resource URL**   
`/webhooks/notify`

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
