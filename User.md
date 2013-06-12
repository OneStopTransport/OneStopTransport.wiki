# Dados do utilizador

A plataforma *One.Stop.Transport* possibilita que aplicações possam obter dados sensíveis do utilizador que a esteja a usar, **se e só se o utilizador o permitir**.

É então possível aceder à API de utilizadores a fim de obter nome, e-mail entre outros dados relacionados.

> https://api.ost.pt/users

Importante frisar que esta API **requer autenticação via OAuth** pelo que será necessário:

- criar um *consumer* OAuth na sua [_developer dashboard_](https://www.ost.pt/dashboard/api-access).
- usar o parâmetro *scope* com o valor `user` no *flow* OAuth para aceder aos dados do utilizador.

