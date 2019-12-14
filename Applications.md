# Aplicações

O Gateway foi desenvolvido com o intuito de permitir o gerênciamento de várias aplicações pelo cliente. Nosso objeto é trazer mais flexibilidade para os nossos clientes trabalhar da forma que melhor o atenda.


#### Como as aplicações se comunicão com o gateway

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