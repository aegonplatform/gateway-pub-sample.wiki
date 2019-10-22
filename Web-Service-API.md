[User Guide](User-Guide)
***

# Web Service API    
Nossa plataforma oferece servicos RESTful para acesso rapido, facil e seguro aos dados da Aegon Gateway. Voce pode usar estas APIs para interagir e gerenciar conteudos dentro do Aegon Gateway. 

### Solicitacoes/Requests    
Baseados em principios simples de REST, nossos servicoes de API recebem e retornam metadados em formato JSON.

Lista de endpoints disponiveis: `http://<base_url>/explorer` 


|Verb   |Description   |
|---|---|
|GET   |Usado para retornar dados   |
|POST   |Usado para criar dados   |  
|PUT   |Usado para modificar dados existentes   |
|DELETE   |Usado para apagar dados   |      

> **Assinatura de Request:** A comunicacao com a API do AegonGateway utiliza uma assinatura criada por meio de um par de chaves secretas e de acesso, onde voce ira calcular o ```payload``` e o GatewayPlatform fara o mesmo, garantindo que a mensagem/request enviada por voce seja calculada e identica ao que o Gateway calculara, evitando que algum individuo tente se passar por voce.

> **Obs:** Se voce esta enviando data via linha de comando (como curl, por exemplo), tenha certeza de enviar a string entre aspas simples.


### Respostas/Responses   
Todos os dados recebidos sao do formato JSON. 

> **Obs:** Erro ```401``` normalmente indica um token expirado ou invalido. 

## Web Service API Reference    

| Recurso  | Descricao  | HTTPS Method  | Endpoint  |
|---|---|---|---|
|[Novo endereco deposito por Moeda](deposits-getnewaddress)   |Solicita novo endereco deposito   |GET   |/deposits/getnewaddress   |
|[Novo endereco Compra AegonCash](deposits-getnewaegonaddress)   |Solicita novo endereco de deposito de Aegon Cash   |GET   |/deposits/getnewaegonaddress   |
|[Busca detalhe de transacao](deposits-gettransaction)   |Busca dados de uma transacao por ID   |GET   |/deposits/gettransaction/{txid}   |
|[Busca depositos por endereco](deposits-gettransactionbyaddress)   |Busca transacoes associadas a um endereco   |GET   |/deposits/gettransactionbyaddress/{address}   |
|[Novo solicitacao de saque](withdrawals-createwithdrawal)   |Cria nova solicitacao de saque   |GET   |/withdrawals/createwithdrawal   |
|[Busca detalhe de transacao](withdrawals-gettransaction)   |Busca dados de uma transacao de saque por ID   |GET   |/withdrawals/gettransaction/{txid}   |
|[Busca saques por endereco](withdrawals-gettransactionbyaddress)   |Busca transacoes associadas a um endereco   |GET   |/withdrawals/gettransactionbyaddress/{address}   |
|[Lista Taxas por moeda](fees-list)   |Lista taxas por moeda   |GET   |/fees/list   |
|[Notificacao por webhook](webhooks-notify)   |Notificacao por webhook   |GET   |/webhooks/notify   |

