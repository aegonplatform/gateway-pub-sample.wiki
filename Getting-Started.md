[Home](Home)
***

Aegon Gateway é uma plataforma de pagamento/recebimento de cryptomoedas diretamente da sua carteira, ou seja, os seus crypto-ativos ficam em sua posse a todo momento, não havendo necessidade de enviar ou receber para intermediários, economizando em taxas de blockchain e trazendo segurança para você.

Nossa plataforma fica instalada em sua VPS/Datacenter e interage com o seu sistema em ambiente seguro.

Também pensamos no seu ```time to market``` para começar o trabalho e utilizar nossos serviços, ou seja, você não precisa de muito para iniciar os trabalhos, veja como é fácil.

# O que preciso?

Em poucas palavras você precisa:
1. VPS para seus cripto-ativos e gateway;
2. Implementar depósito/saque usando nossas APIs;
3. Apontar seus DNSs para a VPS do gateway.

### VPS para seus cripto-ativos e gateway
Você vai precisar de uma VPS atuando como um [full node](https://bitcoin.org/en/full-node) das carteiras que queira trabalhar, que no caso do BTC requer em torno de 300GB de disco, bem como uma VPS (de preferência a mesma que esteja com suas carteiras) para que a plataforma do nosso gateway seja instalada.

Estando no mesmo VPC/VPS, traz muito mais segurança ao seus cripto-ativos, pois removemos acessos a terceiros e não ha exposição a internet da comunicação entre gateway/carteiras, evitando qualquer tipo de intervenção, phishing ou roubo de informação.

_Fornecemos VPS com tudo isso configurado, caso tenha interesse, entre em contato._

### Implementar depósito/saque usando nossas APIs

Nossas APIs são extremamente simples de serem utilizadas, você apenas necessita de 1(uma) chamada RESTfull (JSON) para depósito e 1(uma) para saque passando o mínimo de informação possível.

Você receberá algumas notificações referentes as transações de seus cripto-ativos e pronto, esta integrado.

Aqui você encontra todos os detalhes de nossa [Restfull Service API](Web-Service-API).

### Apontar seus DNSs para a VPS do gateway

Necessitamos de 2 apontamentos de seu domínio a sua VPS em que ficará o sistema do gateway, são eles:
* ```gateway-app:``` Aplicação para gerenciamento da plataforma do gateway;
* ```gateway-pub:``` Middleware que faz a ponte entre o servidor do gateway e sua aplicação.

Um exemplo seria apontar os seguintes subdomínios da minha empresa ```mycompany.com``` para os IPs públicos de sua VPSs:
* ```app.mycompany.com``` com ```A record``` para ```X.X.X.X```
* ```pub.mycompany.com``` com ```A record``` para ```X.X.X.X```

# Configuração

É de nossa responsabilidade a instalação e configuração da nossa plataforma onde você deseja coloca-la, entre em contato que faremos as configurações necessárias para isso.
