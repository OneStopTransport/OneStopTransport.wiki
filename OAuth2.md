Serviços com dados sensíveis do utilizador do portal requerem um tipo de acesso pelo protocolo [OAuth2](http://oauth.net/2/). Este protocolo garante que os dados do utilizador são partilhados com as aplicações que os requisitem, se e só se dada autorização pelo próprio utilizador. 

Assim que um utilizador autoriza uma aplicação a aceder a resources da plataforma, o utilizador passa a estar "autenticado" na aplicação. No entanto, o utilizador não passa a estar automaticamente autenticado em todas as restantes aplicações assentes na plataforma. O OAuth é sobretudo um protocolo que visa a protecção de dados, nomeadamente através da gestão de acessos por parte de *third party apps*.

Este mecanismo é semelhante ao mecanismo de autorização usado pelo Facebook, Twitter, entre outros [players da web](http://wiki.oauth.net/w/page/12238551/ServiceProviders).

### Flow de autorização

O [*flow* de autorização](http://tools.ietf.org/html/draft-ietf-oauth-v2-16#section-1.2) do OAuth2 é simples de usar e consiste, regra geral, nos dois passos seguintes:

- Obter autorização do utilizador.

> https://auth.ost.pt/v2/authorize

- Obter *token* de acesso a dados do utilizador. 

> https://auth.ost.pt/v2/token

A sua especificação oferece diferentes *flows* para diferentes tipos clientes:

- [Aplicações *web server-side*](http://tools.ietf.org/html/draft-ietf-oauth-v2-16#section-4.1)
- [Aplicações *client-side* (`JavaScript`)](http://tools.ietf.org/html/draft-ietf-oauth-v2-16#section-4.2)
- [Aplicações nativas (*desktop* e *mobile*)](http://tools.ietf.org/html/draft-ietf-oauth-v2-16#section-9)


### *Frameworks & Libraries*

* **rauth** - https://github.com/litl/rauth - A Python library for OAuth 1.0/a, 2.0

* **django-oauth-toolkit** - https://github.com/evonove/django-oauth-toolkit - OAuth2 goodies for the Djangonauts

* **oauth.io** - https://oauth.io / https://github.com/oauth-io/oauthd - Integrate 80+ OAuth providers in minutes