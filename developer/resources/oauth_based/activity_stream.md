# Activity Stream

A plataforma *One.Stop.Transport* possibilita que aplicações possam publicar novas actividades do utilizador na plataform, assim como aceder à *activity stream* do utilizador, **se e só se o este o permitir**.

> https://api.ost.pt/activitystream

Importante frisar que esta API **requer autenticação via OAuth** pelo que será necessário:

- criar um *consumer* OAuth na sua [_developer dashboard_](https://www.ost.pt/dashboard/api-access).
- usar o parâmetro *scope* com o valor `activitystreams` para que a aplicação tenha permissões para aceder e publicar este tipo de dados.
