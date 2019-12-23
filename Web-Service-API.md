# Web Service API    
Nossa plataforma oferece serviços RESTfull para acesso rápido, fácil e seguro aos dados da Aegon Gateway. Você pode usar estas API(s) para interagir e gerenciar conteúdos dentro do Aegon Gateway. 

### Solicitações/Requests    
Baseados em princípios simples de REST, nossos serviços de API recebem e retornam metadados em formato JSON.

Lista de endpoints disponíveis: `http://gateway-pub.mydomain.com/explorer` 

|Verb   |Description   |
|---|---|
|GET   |Usado para retornar dados   |
|POST   |Usado para criar dados   |  
|PUT   |Usado para modificar dados existentes   |
|DELETE   |Usado para apagar dados   |      

> **Assinatura de Request:** A comunicação com a API do Aegon Gateway utiliza uma assinatura criada por meio de um par de chaves secretas e de acesso, onde você irá calcular o ```payload``` e o Aegon Gateway fará o mesmo, garantindo que a mensagem/request enviada por você seja calculada e identificada pelo Aegon Gateway, evitando que algum indivíduo tente se passar por você.

> **Obs:** Se você está enviando dados via linha de comando (como curl, por exemplo), tenha certeza de enviar a string entre aspas simples.

### Respostas/Responses   
Todos os dados recebidos são do formato JSON. 

> **Obs:** Erro ```401``` normalmente indica um token expirado ou inválido. 

## Web Service API Reference    

| Recurso  | Descrição  | HTTPS Method  | Endpoint  |
|---|---|---|---|
|[Depositos](Deposit-api)   |API para manipulação de DEPÓSITOS   |GET   |/deposits   |
|[Saques](Withdrawal-API)   |API para manipulação de SAQUES   |GET   |/withdrawals   |

***

[API de depósito >>](Deposit-API)