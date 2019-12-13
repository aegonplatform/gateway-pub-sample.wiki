[<< Como começar](Getting-Started) | [Guia do Usuário >>](User-Guide)

***
## Fluxos
* [Deposit Flow / Fluxo de déposito](#deposit-flow--fluxo-de-déposito)
* [Withdraw Flow (via your platform) / Fluxo de saque (via sua plataforma)](#withdraw-flow-via-your-platform--fluxo-de-saque-via-sua-plataforma)
* [Withdraw Flow (via GatewayApp) / Fluxo de saque (via GatewayApp)](#withdraw-flow-via-gatewayapp--fluxo-de-saque-via-gatewayapp)

### Deposit Flow / Fluxo de déposito

Para cada depósito, o gateway cria um novo endereço único. Este endereço será monitorado por um determinado período (Configurável via UI do gateway) ou até encontrar uma transação iniciada com este endereço na blockchain. 

Identificada uma transação associada ao endereço, é possível visualizá-la na UI do gateway e sua plataforma será notificada via [webhook](Webhook) (Configurável via UI do gateway).

Essa notificação ocorrerá em dois momentos:
1. Ao identificar que uma transação está associada ao endereço;
2. Ao alcançar o número de confirmações necessárias (Configurável via UI do gateway).

    > O número de confirmações definem o quanto a transação é irreversível, quanto mais confirmações, mais improvável reverter.

**Importante:** O valor depositado pode ser diferente do que o cliente deveria ter enviado, ou seja, seu sistema deverá considerar que o valor na moeda (BTC ou outra) seja maior ou menor do que o esperado.

O gateway fornece em sua API chamadas REST para verificação de um endereço ou uma transação na blockchain caso seja necessário.

Saiba mais em [API de depósito](Deposit-API).

![Deposit flow](https://raw.githubusercontent.com/wiki/aegonplatform/gateway-pub-sample/images/deposit_flow.png)

***

### Withdraw Flow (via your platform) / Fluxo de saque (via sua plataforma)

Assim que sua plataforma faz uma solicitação de saque para o gateway (Por intermédio do middleware gateway-pub), esta passa por algumas verificações de segurança, para prevenir fraude:
* Limite de segurança que bloqueia saque de valores exorbitantes;
* Limite de saque (Configurável via UI do gateway), que torna a transação sujeita a aprovação prêvia pelo administrador do gateway;
* 

este limite configurado na plataforma, caso as verificacoes passem sem problemas, a solicitacao entra agendada para a proxima janela de pagamento sem necessidade de alguma intervencao.

Caso seja necessario aprovacao, seja por limite, ou valor muito alto, o gateway solicita aprovacao da solicitacao de saque, que deve ser aprovado por 2 ou mais aprovadores, uma vez aprovados, **serao pagos na proxima janela**.

Eh utilizado a tecnologia de webhooks que entrega ao seu sistema parametros que identiicam a transacao bem como os dados da transacao.

Gateway tambem fornece API para que o seu sistema faca chamadas REST para verificacao de um endereco ou transacao caso necessario.

![Withdraw Flow](https://raw.githubusercontent.com/wiki/aegonplatform/gateway-pub-sample/images/withdraw-system.png)

***

### Withdraw Flow (via GatewayApp) / Fluxo de saque (via GatewayApp)

Quando uma solicitacao de saque feita pelo proprio Gateway, por exemplo, saque da sua carteira gateway para a sua ledger, sera **obrigatoriamente** solicitado aprovacao de 2 ou mais usuarios, uma vez aprovados, serao **pagos imediatamente**.

![Withdraw Flow](https://raw.githubusercontent.com/wiki/aegonplatform/gateway-pub-sample/images/withdraw-gateway.png)

***
[<< Como começar](Getting-Started) | [Guia do Usuário >>](User-Guide)