[<< API de depósito](Deposit-API) | [Resposta com Webhook >>](WebHook)

***

# Endpoints para API de Saques
Disponibiliza metodos para manipulacao de dados referentes a saques.

|Endpoint   |Metodo   |Descricao   |
|---|---|---|
|[/withdrawals/createwithdrawal](#nova-solicitacao-de-saque)   |GET   |Cria nova solicitacao de saque   |
|[/withdrawals/gettransaction/{txid}](#retorna-dados-de-uma-transacao-por-id)   |GET  |Retorna dados de uma transacao por ID   |   
|[/withdrawals/gettransactionbyaddress/{address}](#retorna-dados-de-uma-transacao-por-endereço-address)  |GET  |Retorna dados de uma transacao por endereco de deposito   |   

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
|email   |string   |Email da pessoa solicitando o saque   | Sim   |   
|address   |string   |Endereco do ticker da moeda que recebera o montante   |Sim   |   
|amount   |string   |Valor na moeda (ex: BTC) solicitado.   |Sim   |   
|destTag   |string   |DestTag caso o destino possua e exija esta informação   | Nao   |   
|note   |string   |Anotacoes    |Nao   |   
|customer   |json/string   |Objeto JSON com os dados do cliente associados a esta transação.   |   

**Exemplo de resposta**    

```json
{
  "ticker": "btc",
  "type": "withdrawal",
  "status": "finished",
  "amount": 0.001,
  "address": "2NGZrVvZG92qGYqzTLjCAewvPZ7JE8S8VxE",
  "txid": "ba235cae02835d060555d2fb95fea7e5ae428ca095cabb1ea5e2cdf60397d452",
  "confirmations": 1,
  "fee": -0.00000368,
  "approved": true,
  "auto": true,
  "joker": {},
  "scheduling": 1576593706069,
  "created": 1576593706070,
  "finished": 1576595061245,
  "customer": {
    "email": "test@test.com",
    "name": "Test",
    "lang": "en",
    "created": 1576598468137
  }
}
```

**Modelo de dados / Resposta**   

|Nome   |Tipo   |Descricao   |   
|---|---|---|
|ticker   |string   |Ticker da Moeda, ex: BTC   |   
|type   |string   |Identifica o tipo de transacao   |   
|status   |string   |Indica a situação atual do registro: ```**scheduled** (saque agendado para pagamento no gateway), **rejected** (saque rejeitado no gateway), **no-funds** (saque aguardando fundos para pagamento), **blockchain** (saque enviado para blockchain), **finished** (saque finalizado)```   |   
|amount   |string   |Valor da transacao na blockchain (valor depositado de fato na blockchain)   |   
|address   |string   |Endereço associado a esta transação   |   
|txid   |string   |ID da transação   |   
|confirmations   |string   |Quantidade de confirmações na blockchain desta transação   |   
|fee   |string   |Taxa cobrada nesta transação.   |   
|approved   |string   |Indica se a transação foi aprovada manualmente dentro do gateway   |   
|auto   |string   |Indica se a transação foi aprovada automaticamente dentro do gateway   |   
|scheduling   |string   |Timestamp agendado para pagamento pelo gateway   |   
|created   |string   |Timestamp da criação da transação no gateway   |   
|finished   |string   |Timestamp de quando a transação foi dada como finalizada no gateway   |   
|customer   |json/string   |Objeto JSON com os dados do cliente associados a esta transação.   |   

***

## Retorna dados de uma transacao por ID    
Retorna dados de uma transacao por ID.    

**Resource URL**   
`/withdrawals/gettransaction/{txid}`

**Available Version**  
Todas     

**HTTP Methods**  
GET    

**Parametros do EndPoint**   

|Nome   |Tipo   |Descricao   |Mandatorio   |   
|---|---|---|---|
|txid   |string   |Id da Transacao   |Sim   |   

**Exemplo de envio**
```http
http://saturn-gateway-pub.aegonplatform.fun/api/withdrawals/gettransaction/ee0e5bbb6f761f64c726cb891c28ffd5fbddf9a965c74dc671fd6ae2ed2b21b1
```

**Exemplo de resposta**    

```json
{
  "ticker": "btc",
  "type": "withdrawal",
  "status": "finished",
  "amount": 0.001,
  "address": "2NGZrVvZG92qGYqzTLjCAewvPZ7JE8S8VxE",
  "txid": "ba235cae02835d060555d2fb95fea7e5ae428ca095cabb1ea5e2cdf60397d452",
  "confirmations": 1,
  "fee": -0.00000368,
  "approved": true,
  "auto": true,
  "joker": {},
  "scheduling": 1576593706069,
  "created": 1576593706070,
  "finished": 1576595061245,
  "customer": {
    "email": "test@test.com",
    "name": "Test",
    "lang": "en",
    "created": 1576598468137
  }
}
```

**Modelo de dados / Resposta**   

|Nome   |Tipo   |Descricao   |   
|---|---|---|
|ticker   |string   |Ticker da Moeda, ex: BTC   |   
|type   |string   |Identifica o tipo de transacao   |   
|status   |string   |Indica a situação atual do registro: ```**scheduled** (saque agendado para pagamento no gateway), **rejected** (saque rejeitado no gateway), **no-funds** (saque aguardando fundos para pagamento), **blockchain** (saque enviado para blockchain), **finished** (saque finalizado)```   |   
|amount   |string   |Valor da transacao na blockchain (valor depositado de fato na blockchain)   |   
|address   |string   |Endereço associado a esta transação   |   
|txid   |string   |ID da transação   |   
|confirmations   |string   |Quantidade de confirmações na blockchain desta transação   |   
|fee   |string   |Taxa cobrada nesta transação.   |   
|approved   |string   |Indica se a transação foi aprovada manualmente dentro do gateway   |   
|auto   |string   |Indica se a transação foi aprovada automaticamente dentro do gateway   |   
|scheduling   |string   |Timestamp agendado para pagamento pelo gateway   |   
|created   |string   |Timestamp da criação da transação no gateway   |   
|finished   |string   |Timestamp de quando a transação foi dada como finalizada no gateway   |   
|customer   |json/string   |Objeto JSON com os dados do cliente associados a esta transação.   |   

***

## Retorna dados de uma transacao por Endereço (address)    
Retorna dados de uma transacao por Endereço (address).    

**Resource URL**   
`/withdrawals/gettransactionbyaddress/{address}`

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
http://saturn-gateway-pub.aegonplatform.fun/api/withdrawals/gettransactionbyaddress/mhQXSiDjNWue5AM58qrdbBC5ZUbNLi4tYb
```

**Exemplo de resposta**    

```json
{
  "ticker": "btc",
  "type": "withdrawal",
  "status": "finished",
  "amount": 0.001,
  "address": "2NGZrVvZG92qGYqzTLjCAewvPZ7JE8S8VxE",
  "txid": "ba235cae02835d060555d2fb95fea7e5ae428ca095cabb1ea5e2cdf60397d452",
  "confirmations": 1,
  "fee": -0.00000368,
  "approved": true,
  "auto": true,
  "joker": {},
  "scheduling": 1576593706069,
  "created": 1576593706070,
  "finished": 1576595061245,
  "customer": {
    "email": "test@test.com",
    "name": "Test",
    "lang": "en",
    "created": 1576598468137
  }
}
```

**Modelo de dados / Resposta**   

|Nome   |Tipo   |Descricao   |   
|---|---|---|
|ticker   |string   |Ticker da Moeda, ex: BTC   |   
|type   |string   |Identifica o tipo de transacao   |   
|status   |string   |Indica a situação atual do registro: ```**scheduled** (saque agendado para pagamento no gateway), **rejected** (saque rejeitado no gateway), **no-funds** (saque aguardando fundos para pagamento), **blockchain** (saque enviado para blockchain), **finished** (saque finalizado)```   |   
|amount   |string   |Valor da transacao na blockchain (valor depositado de fato na blockchain)   |   
|address   |string   |Endereço associado a esta transação   |   
|txid   |string   |ID da transação   |   
|confirmations   |string   |Quantidade de confirmações na blockchain desta transação   |   
|fee   |string   |Taxa cobrada nesta transação.   |   
|approved   |string   |Indica se a transação foi aprovada manualmente dentro do gateway   |   
|auto   |string   |Indica se a transação foi aprovada automaticamente dentro do gateway   |   
|scheduling   |string   |Timestamp agendado para pagamento pelo gateway   |   
|created   |string   |Timestamp da criação da transação no gateway   |   
|finished   |string   |Timestamp de quando a transação foi dada como finalizada no gateway   |   
|customer   |json/string   |Objeto JSON com os dados do cliente associados a esta transação.   |   

***

[<< Depósitos](Deposit-API) | [Resposta com Webhook >>]()