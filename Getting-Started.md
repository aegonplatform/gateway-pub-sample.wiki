[<< Início](Home) | [Entendendo o fluxo >>](Flow)

***

## Do que preciso?
1. [VPS para seus cripto-ativos e gateway](#1-vps-para-seus-cripto-ativos-e-gateway)
2. [Apontar seus DNS(s) para a VPS do gateway](#2-apontar-seus-dnss-para-a-vps-do-gateway)
3. [Instalar gateway na VPS](#3-instalar-gateway-na-vps)
4. [Implementar depósito/saque em sua plataforma](#4-implementar-depósitosaque-em-sua-plataforma)
5. [Implementar página de recebimento de resposta do status das transações em sua plataforma](#5-implementar-página-de-recebimento-de-resposta-do-status-das-transações-em-sua-plataforma)

### 1. VPS para seus cripto-ativos e gateway
Você vai precisar de uma VPS atuando como um [full node](https://bitcoin.org/en/full-node) das carteiras que queira trabalhar, que no caso do BTC requer em torno de 300GB de disco, bem como uma VPS (de preferência a mesma que esteja com suas carteiras) para que a plataforma do nosso gateway seja instalada.

Estando no mesmo VPC/VPS, traz muito mais segurança ao seus cripto-ativos, pois removemos acessos de terceiros e não há exposição a internet da comunicação entre gateway/carteiras, evitando qualquer tipo de intervenção, phishing ou roubo de informação.

> Fornecemos VPS com tudo isso configurado, caso tenha interesse, entre em contato.

### 2. Apontar seus DNS(s) para a VPS do gateway

Necessitamos de 2 apontamentos de seu domínio a sua VPS em que ficará o sistema do gateway, são eles:
* ```gateway-app:``` Aplicação para gerenciamento da plataforma do gateway;
* ```gateway-pub:``` Middleware que faz a ponte entre o servidor do gateway e sua aplicação.

Um exemplo seria apontar os seguintes subdomínios da minha empresa ```mycompany.com``` para os IPs públicos de sua VPSs:
* ```app.mycompany.com``` com ```A record``` para ```X.X.X.X```
* ```pub.mycompany.com``` com ```A record``` para ```X.X.X.X```

### 3. Instalar gateway na VPS

É de nossa responsabilidade a instalação e configuração do gateway onde você deseja colocá-la em sua VPS.

Entre em contato conosco, faremos as configurações necessárias para isso.

### 4. Implementar depósito/saque em sua plataforma

Nossas API(s) são extremamente simples de serem utilizadas, você apenas necessita de 1(uma) chamada RESTfull (JSON) para depósito e 1(uma) para saque passando o mínimo de informação possível.

Saiba mais em [Restfull Service API](Web-Service-API).

### 5. Implementar página de recebimento de resposta do status das transações em sua plataforma

Você receberá algumas notificações referentes ao status das transações de seus cripto-ativos de forma ativa pelo seu gateway em `real-time`.

Para que isso seja possível, é necessário implementar em sua plataforma uma página de recebimento de resposta do status das transações.

Saiba mais em [Webhook](Webhook).

***

[<< Início](Home) | [Entendendo o fluxo >>](Flow)