[User Guide | Guia Usuario](User-Guide)
***

## Deposit Flow / Fluxo de deposito

Para cada deposito, o gateway criara um novo endereo unico para deposito e o monitorara por um determinado periodo, periodo este configurado dentro da plataforma, na busca de transacoes efetivadas neste endereco. 

Ao encontrar a transacao na blockchain, o gateway notificara o seu sistema ate que a transacao seja concluida, isso sendo o numero de transacoes, tambem configurado na plataforma, que seja considerada irreversivel na blockchain.

Eh utilizado a tecnologia de webhooks que entrega ao seu sistema parametros que identiicam a transacao bem como o valor enviado.

**Importante:** O valor depositado pode ser diferente do que o cliente deveria ter enviado, ou seja, seu sistema devera tratar caso o valor na moeda (BTC ou outra) seja maior ou menor do que o esperado.

Gateway tambem fornece API para que o seu sistema faca chamadas REST para verificacao de um endereco ou transacao caso necessario.

![Deposit flow](https://raw.githubusercontent.com/wiki/aegonplatform/gateway-pub-sample/images/deposit_flow.png)

***
## Withdraw Flow (via your system) / Fluxo de saque (via seu sistema)

Assim que o seu sistema faz uma solicitacao de saque para o gateway, esta passa por algumas verificacoes de seguranca, como prevencao de fraude bem como limites de saque, este limite configurado na plataforma, caso as verificacoes passem sem problemas, a solicitacao entra agendada para a proxima janela de pagamento sem necessidade de alguma intervencao.

Caso seja necessario aprovacao, seja por limite, ou valor muito alto, o gateway solicita aprovacao da solicitacao de saque, que deve ser aprovado por 2 ou mais aprovadores, uma vez aprovados, **serao pagos na proxima janela**.

Eh utilizado a tecnologia de webhooks que entrega ao seu sistema parametros que identiicam a transacao bem como os dados da transacao.

Gateway tambem fornece API para que o seu sistema faca chamadas REST para verificacao de um endereco ou transacao caso necessario.

![Withdraw Flow](https://raw.githubusercontent.com/wiki/aegonplatform/gateway-pub-sample/images/withdraw-system.png)

***

## Withdraw Flow (via GatewayApp) / Fluxo de saque (via GatewayApp)

Quando uma solicitacao de saque feita pelo proprio Gateway, por exemplo, saque da sua carteira gateway para a sua ledger, sera **obrigatoriamente** solicitado aprovacao de 2 ou mais usuarios, uma vez aprovados, serao **pagos imediatamente**.

![Withdraw Flow](https://raw.githubusercontent.com/wiki/aegonplatform/gateway-pub-sample/images/withdraw-gateway.png)