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

| Resource  | Description  | Supported HTTPS Method  | Endpoint  |
|---|---|---|---|
|[Alerts](Alerts-Resource)   |Provide methods to manipulate alerts   |PUT, POST, GET, DELETE   |/alerts   |
|[Audit](Audit-Resource)   |Provides methods to examine audit history information for data objects    |GET   |/audit   |
|[Authentication](Authentication-Resource)   |Provides methods to authenticate users   |POST, GET   |/auth   |
|[Annotation](Annotation-Resource)   |Provides methods to query annotations   |GET   |/annotations   |
|[Batches](Batches-Resource)   |Provides methods to manipulate batches   |GET, DELETE   |/batches   |
|[Collection](Collection-Resource)   |Provides methods to collect annotation events and metric data   |PUT, POST, GET, DELETE   |/collection   |
|[Dashboards](Dashboard-Resource)   |Provides methods to manipulate dashboards   |PUT, POST, GET, DELETE   |/dashboards   |
|[Discover](Discover-Resource)   |Provides methods to discovery resources   |GET   |/discover   |
|[History](History-Resource)      |Provides methods to examine object history details   |GET   |/history   |
|[Management](Management-Resource)   |Provides methods to manage the services   |PUT, GET   |/management   |
|[Metrics](Metrics-Resource)   |Provides methods to query and transform metrics   |GET   |/metrics   |
|[Namespaces](Namespace-Resource)   |Provides methods to manipulate namespaces   |PUT, POST, GET   |/namespaces   |
|[Users](Users-Resource)   |Provides methods to manipulate users   |PUT, POST, GET   |/users   |


