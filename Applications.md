# Aplicações

O gateway suporta várias aplicações conectadas, estas aplicacões se conectam através do **Gateway Pub**.

Para conectar uma nova aplicação acesse o item de menu *Aplicações* no menu do usuário.

[[images/applications-user-menu.png]]

### Gateway Pub

O Gateway Pub é a aplicação responsável por realizar as conexões externas do gateway. As aplicações adicionadas devem usar o endpoint informado nessa sessão com suas respectivas ```Key``` e ```Secret``` para registrar transações.

[[images/applications-gateway-pub-endpoint.png]]

> Cada Gateway tem o seu próprio **Gateway Pub**.

#### Gateway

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

A sessão *Aplicações* permite adicionar as assinaturas para as aplicações que iram se conectar ao **Gateway Pub**, sem essa assinatura não é possível registrar as transações.

[[images/applications-applications.png]]
