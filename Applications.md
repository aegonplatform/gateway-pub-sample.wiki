# Aplicações

O gateway suporta várias aplicações conectadas, estas aplicacões se conectam através do **Gateway Pub**.

Para conectar uma nova aplicação acesse o item de menu *Aplicações* no menu do usuário.

[[images/applications-user-menu.png|width=300px|border=1px solid #ececec]]

### Gateway Pub

O Gateway Pub é a aplicação responsável por realizar as conexões externas do gateway. As aplicações adicionadas devem usar o endpoint informado nessa sessão com suas respectivas ```Key``` e ```Secret``` para registrar transações.

[[images/applications-gateway-pub-endpoint.png]]

> Cada Gateway tem o seu próprio **Gateway Pub**.

### Aplicações

A sessão *Aplicações* permite adicionar as assinaturas para as aplicações que se conectarão ao seu **Gateway Pub**, sem essa assinatura não é possível registrar as transações.

[[images/applications-applications.png]]

Para adicionar uma nova aplicação clique no botão ```[Adicionar aplicação]```. Opcionalmente informe a **Key** e a **Secret** da asua aplicação, caso não seja informado o Gateway irá gera uma automáticamente. Use esses dados de acesso para poder conectar ao Gateway Pub.

<table>
  <tr>
    <td rowspan="5">
      [[images/applications-application-form.png|width=400px]]
    </td>
    <td>
      <strong>Apelido</strong>: O nome que identifica a aplicação;
    </td>
  </tr>
  <tr><td><strong>Email</strong>: Email do responsável pela aaplicacão;</td></tr>
  <tr><td><strong>Key</strong>: Chava da aplicação. Caso fique em branco é gerada automáticamente;</td></tr>
  <tr><td><strong>Secret</strong>: Chave Secreta da aplicação. Caso fique em branco é gerada automáticamente;</td></tr>
  <tr><td><strong>Dashboard</strong>: Caso habilitado permite visualizar o dashbord da aplicação.</td></tr>
</table>




Existem dois tipos de aplicação, **Master** e **Slave**. 

- **Master**: A aplicação Master já vem cadastrada por padrão, ela é resposável por se conectar com o Gateway Pub da Aegon para solicitar créditos. 
- **Slave**: As aplicações do tipo Slave solicitam créditos diretamente da master.

> **Importante!**: Não altere a ```Key``` e ```Secret``` da aplicacão **Master** sem o concentimento da equipe da Aegon, isso pode parar os serviços de integração entre os gateways.


