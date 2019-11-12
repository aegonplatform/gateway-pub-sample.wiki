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

### Implementar deposito/saque usando nossas APIs

Nossas APIs sao extremamente simples de serem utilziadas, voce apenas necessita 1 chamada RESTfull (JSON) para deposito e 1 para saque passando o minimo de informacao possivel.

Voce recebera algumas notificacoes referentes as transacoes de seus criptoativos e pronto, esta integrado.

Aqui voce encontra todos os detalhes de nossa [Restful Service API](Web-Service-API).

### Apontar seus DNSs para a VPS do gateway

Necessitamos de 3 apontamentos de seu dominio a sua VPS em que ficara o sistema do gateway, sao elas:
* ```gateway-app:``` Aplicacao para gerenciamento da plataforma do gateway
* ```gateway-pub:``` Middleware que faz a ponte entre o servidor do gateway e sua aplicacao

Um exemplo seria apontar os seguintes subdominios da minha empresa ```mycompany.com``` para os IPs publicos de sua VPSs:

```app.mycompany.com``` com ```A record``` para ```X.X.X.X```

```pub.mycompany.com``` com ```A record``` para ```X.X.X.X```

# Configuracao

Eh de nossa responsabilidade a instalacao e configuracao da nossa plataforma onde voce deseja coloca-la, entre em contato que faremos as configuracoes necessarias para isso.
