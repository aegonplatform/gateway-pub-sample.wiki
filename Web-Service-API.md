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
|[Depositos](deposit-api)   |API para manipulacao de DEPOSITOS   |GET   |/deposits   |
|[Saques](Withdrawal-API)   |API para manipulacao de SAQUES   |GET   |/withdrawals   |
|[WebHooks](webhook-api)   |API para manipulacao de WEBHOOKS   |GET   |/webhooks   |
|[Fee](fee-api)   |API para manipulacao de FEE   |GET   |/fees   |
