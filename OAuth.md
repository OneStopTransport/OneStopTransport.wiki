Serviços com dados sensíveis do utilizador do portal requerem um tipo de acesso pelo protocolo [OAuth1](http://oauth.net/) ou [OAuth2](http://oauth.net/2/). Estes protocolos garantem que os dados do utilizador são partilhados com as aplicações que os requisitem, se e só se dada autorização pelo próprio utilizador. 

Assim que um utilizador autoriza uma aplicação a aceder a resources da plataforma, o utilizador passa a estar "autenticado" na aplicação. No entanto, o utilizador não passa a estar automaticamente autenticado em todas as restantes aplicações assentes na plataforma. O OAuth é sobretudo um protocolo que visa a protecção de dados, nomeadamente através da gestão de acessos por parte de *third party apps*.

Este mecanismo é semelhante ao mecanismo de autorização usado pelo Facebook, Twitter, entre outros [players da web](http://wiki.oauth.net/w/page/12238551/ServiceProviders).


### OAuth2

Este protocolo é a evolução do OAuth1, centrada num [*flow* de autorização](http://tools.ietf.org/html/draft-ietf-oauth-v2-16#section-1.2) mais simples de utilizar:

- Obter autorização do utilizador.

> https://auth.ost.pt/v2/authorize

- Obter *token* de acesso a dados do utilizador. 

> https://auth.ost.pt/v2/token

A sua especificação oferece diferentes *flows* para diferentes tipos clientes:

- [Aplicações web server-side](http://tools.ietf.org/html/draft-ietf-oauth-v2-16#section-4.1)
- [Aplicações client-side(javascript)](http://tools.ietf.org/html/draft-ietf-oauth-v2-16#section-4.2)
- [Aplicações nativas (desktop e mobile)](http://tools.ietf.org/html/draft-ietf-oauth-v2-16#section-4.2)

Pelas características acima mencionadas, é **recomendado** o uso deste protocolo para obter autorização do utilizador para aceder aos seus dados.

### OAuth1

Embora tenha o mesmo propósito, o seu *flow* de autorização é mais complexo que o do seu sucessor:

![*flow* OAuth1](http://oauth.net/core/diagram.png)

- Obter *request token*.

> https://auth.ost.pt/v1/request_token

- Obter autorização do utilizador.

> https://auth.ost.pt/v1/authorize

- Obter *token* de acesso a dados do utilizador.

> https://auth.ost.pt/v1/access_token

Além da complexidade acrescida, este foi só concebido de raíz para clientes do tipo web, não oferecendo mecanismos seguros alternativos para outro tipo de aplicações.

A manutenção deste protocolo na plataforma OST, deve-se unicamente ao facto de actualmente existir um maior suporte a nível aplicacional para aplicações web, por parte da comunidade Open Source. Uma vez alterada esta realidade é de prever a sua **descontinuação**.


### Frameworks & Libraries

* **rauth** - https://github.com/litl/rauth - A Python library for OAuth 1.0/a, 2.0

* **django-oauth-toolkit** - https://github.com/evonove/django-oauth-toolkit - OAuth2 goodies for the Djangonauts

* **oauth.io** - https://oauth.io / https://github.com/oauth-io/oauthd - Integrate 80+ OAuth providers in minutes