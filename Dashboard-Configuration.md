A interface do gateway trabalha por contexto de aplicacão, isso quer dizer que as abas sempre vão estar relacionadas a aplicação selecionada no momento. Você não precisa clicar em um botão para salvar as as alterações feitas na aba configuração, elas serão salvas automaticamente ao concluir a edição.

> Importante! Confirme a aplicação selecionada antes de iniciar qualquer alteração nas configurações.

Para editar as configurações selecione a aba **Configurações** da aplicação selecionada.

### TRANSAÇÕES

Na sessão transações estão todas as conigurações voltadas para as transações de saque e depósito feitas pelas aplicação conectada ao gateway.

#### Taxas de Blockchain

Caso habilitado indica que a taxa de transação de blockchain será cobrada do cliente (destinatário). A taxa de blockchain é uma taxa de transação de criptomoeda que é cobrada dos usuários ao realizar transações de criptografia, está taxa é cobrada para processar a transação na rede.

### Confirmações de Blockchain

Define o número de confirmações para que uma transação seja considerada totalmente válida e irreversível.

### Agendamento

O agendamento permite configurar quando as **Transacões aprovadas** seram executadas.

### Janelas de pagamento

Identifica em qual momento as transações aprovadas serão executadas. Essa configuraçõa pode ser feito para Dia do mês/Horário e Dia da Semana/Horário.

### Limite de saque

Quando habilitado as trasações que excederem o valor definido como limite serão adicionadas na lista de **Aguardando aprovação**. Esta é uma medida de segurança que permite o gestor do sistema controla o fluxo de saída do caixa do gateway.

### Total de token para aprovação

O limite de saque e o token de aprovação trabalham em conjunto para tornar o processo mais seguro. Ao informar a quantidade de token para aprovação você esta informado ao gateway que todas as transações que excederem o limite de saque devem ser aprovadas pelos tokens enviado.

> As transações manuais não se enquadram nesta regra, elas devem sempre ser aprovadas manualmente na aba **Financiero**.

## CONFIGURAÇÃO DE EXPIRAÇÃO

Todos os recursos da aplicação que precisam ser expirados vão estar nesta sessão.

### Endereço de depósito

Define a quantidade de dias para que o endereço de depósito seja inutilizável.

## GATEWAY

Configurações do gateway de pagamento

### Webhooks

Webhooks permitem que serviços externos sejam notificados quando certos eventos acontecem. Quando os eventos especificados acontecerem, enviaremos uma solicitação GET para cada um dos URLs que você fornecer.

