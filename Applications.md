# Aplicações

O gateway suporta várias aplicações conectadas, estas aplicacões se conectam através do **Gateway Pub**.

Para conectar uma nova aplicação acesse o item de menu *Aplicações* no menu do usuário.

[[images/applications-user-menu.png|width=600px]]

### Gateway Pub

O Gateway Pub é a aplicação responsável por realizar as conexões externas do gateway. As aplicações adicionadas devem usar o endpoint informado nessa sessão com suas respectivas ```Key``` e ```Secret``` para registrar transações.

[[images/applications-gateway-pub-endpoint.png]]

> Cada Gateway tem o seu próprio **Gateway Pub**.

#### Fluxo do Gateway

```     
            +-----------------------+  +---------------------+
            |     Acesso Privado    |  |    Acesso Público   |
            +-----------------------+  +---------------------+
            |                       |  |                     |
            |  +-----------------+  |  |                     |
            |  |                 |  |  |                     |
            |  |   Gateway App   |  |  |                     |
            |  |                 |  |  | +-----------------+ |
            |  +-----------------+  |  | |                 | |
 Aegon      |           |           |  | | Gateway Publico +<-----+
 Gateway    |           v           |  | |                 | |    |
            |  +-----------------+  |  | +-----------------+ |    |
            |  |                 |  |  |          |          |    |
            |  |   Gateway API   +<---------------+          |    |
            |  |                 |  |  |                     |    |
            |  +-----------------+  |  |                     |    |
            |           |           |  |                     |    |
            +-----------------------+  +---------------------+    |
                        |                                         |
                        +---------------------------------------------+
                                                                  |   |
            +-----------------------+  +---------------------+    |   |
            |     Acesso Privado    |  |    Acesso Público   |    |   |
            +-----------------------+  +---------------------+    |   |
            |                       |  |                     |    |   |
            |  +-----------------+  |  |                     |    |   |
            |  |                 |  |  |                     |    |   |
            |  |   Gateway App   |  |  |                     |    |   |
            |  |                 |  |  | +-----------------+ |    |   |
            |  +-----------------+  |  | |                 +------+   |
 Cliente    |           |           |  | | Gateway Publico | |        |
 Gateway    |           v           |  | |                 +<---------+
            |  +-----------------+  |  | +-----------------+ |
            |  |                 |  |  |           ^         |
            |  |   Gateway API   +-----------------+         |
            |  |                 |  |  |                     |
            |  +-----------------+  |  |                     |
            |                       |  |                     |
            +-----------------------+  +---------------------+
```

### Aplicações

A sessão *Aplicações* permite adicionar as assinaturas para as aplicações que se conectarão ao gateway através do **Gateway Pub**, sem essa assinatura não é possível registrar as transações.

[[images/applications-applications.png]]

Para adicionar uma nova aplicação clique no botão ```[Adicionar aplicação]```. Opcionalmente informe a **Key** e a **Secret** da asua aplicação, caso não seja informado o Gateway irá gera uma automáticamente. Use esses dados de acesso para poder conectar ao Gateway Pub.

[[images/applications-application-form.png|width=300px]]

Existem dois tipos de aplicação, **Master** e **Slave**. 

- **Master**: A aplicação Master já vem cadastrada por padrão, ela é resposável por se conectar com o Gateway Pub da Aegon para solicitar créditos. 
- **Slave**: As aplicações do tipo Slave se conectam apenas com a aplicacão Master, toda solicitação de crédito é feita diretamente para Master.

> **Importante!**: Não altere a ```Key``` e ```Secret``` da aplicacão **Master** sem o concentimento da equipe da Aegon, isso pode parar os serviços de integração entre os gateways.

```bash
    +----------------------------+
    | Nome da     | Assinaturas  |
    | Applicação  | (key/secret) |
    +----------------------------+       A assinatura da aplicacão Master é usada
    |             |              |       para conectar a aplicacão ao gateway e
    | App Master  | xxxxx/zzzzzz |       conectar o gateway ao gateway da Aegon.
    | App Slave   | yyyyy/wwwwww |
    |             |              |
    +----------------------------+


     +--------------+      (xxxxx/zzzzzz)
     |  App Master  +------------+
     +--------------+            |
            ^                    v
            |             +--------------+  (xxxxx/zzzzzz)  +---------------+
  Webhook   +-------------+  Gateway Pub +----------------->+ Gateway Aegon |
            |             +--------------+                  +---------------+
            v                    ^   ^                             |
     +--------------+            |   +-----------------------------+
     |  App Slaver  +------------+                Webhook
     +--------------+      (yyyyy/wwwwww)
```
