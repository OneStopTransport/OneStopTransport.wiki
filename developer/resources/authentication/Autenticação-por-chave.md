# Autenticação por chave

A maior parte dos serviços requerem uma simples chave de autenticação. 

Uma vez registado no portal, é necessário activar a opção developer na [_developer settings_](https://www.ost.pt/user/developer-settings)

![Developer settings](images/developer_settings.png)

As chaves podem ser geradas automaticamente na [_developer dashboard_](https://www.ost.pt/dashboard/api-access)

![Developer dashbboard](images/developer_dashboard.png)


## Tipos de chave:

- **Chave do tipo browser:** Esta chave só pode ser usada por aplicações _client-side_ (Javascript).
- **Chave do tipo server:** Esta chave só pode ser usada por aplicações _server-side_.

![Create keys](images/create_new_keys.png)

A One.Stop.Transport diferencia estes dois tipos de chave de forma análoga ao que faz a [Google](https://developers.google.com/console/help/#generatingdevkeys):

> Server-side keys can be restricted based on your servers' source IP address(es). Browser-side keys can be restricted based on HTTP referrer. Your project can therefore have both browser and server-side components without fear of compromising your server(s) if the browser key is compromised.
