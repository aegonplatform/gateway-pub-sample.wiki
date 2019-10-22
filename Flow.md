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


![Withdraw Flow](https://raw.githubusercontent.com/wiki/aegonplatform/gateway-pub-sample/images/withdraw-system.png)

***

## Withdraw Flow (via GatewayApp) / Fluxo de saque (via GatewayApp)

![Withdraw Flow](https://raw.githubusercontent.com/wiki/aegonplatform/gateway-pub-sample/images/withdraw-gateway.png)