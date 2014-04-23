### Versão 1.11.0

**Data da release:** 23 de Abril de 2014

#### API

* [ _feature_ ] O [API Explorer](https://developer.ost.pt/api-explorer) da OST agora permite obter dados referentes aos Eventos, Pontos de Interesse e respectivas Categorias em várias línguas, possibilitando o utilizador de escolher em que língua pretende obter os dados:

   ![accept language](https://raw.github.com/wiki/OneStopTransport/OneStopTransport/images/accept_language.png)

* [ _enhancement_ ] A API referente aos [Eventos](https://developer.ost.pt/api-explorer/#!/events) devolve o Ponto de Interesse associado ao mesmo, no campo `parent_poi`.

* [ _enhancement_ ] A API de [Eventos](https://developer.ost.pt/api-explorer/#!/events) consegue devolver os eventos que **ainda** estão a decorrer numa determinada data, através do parâmetro `ongoing`. Por exemplo, para obter os eventos que estão a decorrer no dia 25 de Abril:

      ```
      https://api.ost.pt/events?ongoing=2014-04-25
      ```

---

### Versão 1.10.0

**Data da release:** 20 de Março de 2014

#### API

* [ _feature_ ] As API referentes aos [Eventos](https://developer.ost.pt/api-explorer/#!/events), [Pontos de Interesse](https://developer.ost.pt/api-explorer/#!/pois) e respectivas [Categorias](https://developer.ost.pt/api-explorer/#!/categories), oferecem agora a internacionalização (`i18n`) dos seus dados. Utilizando o _HTTP Header_ `Accept-Language`, é possível obter os dados em castelhano (passando o valor `es` ou `es_ES`) e em inglês (passando o valor `en` ou `en_GB`). Tal como documentado [aqui](Recursos), pode-se utilizar as ferramentas [Postman](http://www.getpostman.com/) ou [hurl](http://www.hurl.it/) para testar esta funcionalidade.

* [ _enhancement_ ] O recurso `pois` agora devolve também as _Tags_ associadas a cada Ponto de Interesse. Estes dados também estão disponíveis com internacionalização.

* [ _enhancement_ ] No recurso `agencies` os objectos devolvidos estão agora ordenados por `agency_name`.

#### Resource Versioning

* [ _feature_ ] O recurso `routes` tem uma nova versão (`v2`). Nesta versão o parâmetro de query `agency` é obrigatório. 

* [ _feature_ ] O recurso `trips` tem uma nova versão (`v2`). Nesta versão o parâmetro de query `route` é obrigatório.

* [ _feature_ ] O recurso `stops` tem uma nova versão (`v2`). Nesta versão é obrigatório o uso de um dos seguintes parâmetros de query: `agency`, `route` ou `trip`.

* [ _feature_ ] O recurso `pois` tem uma nova versão (`v2`). Nesta versão, o JSON devolvido não contemplam as chaves `start_time` e  `end_time`. 

Para obter as novas versões dos recursos (e.g. das `routes`), basta usar o parâmetro `version` no URL, como se pode ver no [API Explorer](https://developer.ost.pt/api-explorer/#!/routes/findRoutes_get_0).

De salientar também que as novas versões dos recursos acima apresentadas, serão futuramente as versões *default* dos respectivos recursos. A equipa da OST aconselha os developers a migrarem as suas aplicações de acordo com essas alterações.

#### API Explorer

* [ _feature_ ] Já é possível utilizar as API com autenticação por OAuth ([users](https://developer.ost.pt/api-explorer/#!/users) e [activitystream](https://developer.ost.pt/api-explorer/#!/activitystream)). Saiba mais sobre como usar o protocolo OAuth [aqui](OAuth2).

---

### Versão 1.9.0

**Data da release:** 06 de Março de 2014

#### API: Events

* [ _feature_ ] Nova API que retorna os [eventos](https://developer.ost.pt/api-explorer/#!/events) existentes na base de dados da OST. Tem um funcionamento em tudo semelhante à dos [Pontos de Interesse](https://developer.ost.pt/api-explorer/#!/pois), mas permite também a procura por eventos que ocorrem depois de uma determinada data (campo `start_date`).

#### Support Forum

* [ _enhancement_ ] Já não é possível submeter *feedback* anonimamente, para evitar que o autor não receba notificações das respostas.

---

### Versão 1.8.1

**Data da release:** 27 de Janeiro de 2014

#### API: Category has parent?

* [ _feature_ ] A API de categorias de Pontos de Interesse agora possui um atributto (*boolean*) de nome `has_parent` que permite filtrar as categorias pelo facto de terem uma categoria-pai ou não.

---

### Versão 1.8.0

**Data da release:** 17 de Janeiro de 2014

#### E-mail confirmation

* [ _enhancement_ ] Quando um utilizador se regista na plataforma, é-lhe enviado um e-mail com um link para activar a sua conta, só podendo autenticar-se em www.ost.pt depois de proceder a essa activação.

#### OAuth 1.0 

* [ _feature_ ] Foi descontinuado o protocolo de autorização `OAuth 1.0`, tal como havia sido [publicado](http://blog.ost.pt/post/72651694715/descontinuacao-do-oauth-1-0 "Descontinuação do OAuth 1.0"), e foram removidos alguns _legacy URL_ (descontinuados).

#### Internacionalização

* [ _enhancement_ ] Foram melhoradas algumas traduções para português.

---

### Versão 1.7.0

**Data da release:** 22 de Outubro de 2013

#### Search Apps

* [ _feature_ ] É possível agora pesquisar pelas aplicações existentes no catálogo de aplicações.

    ![search](https://raw.github.com/wiki/OneStopTransport/OneStopTransport/images/search_apps.png)

#### Unpublish Apps

* [ _feature_ ] Depois de publicada uma aplicação, só era possível removê-la do catálogo de aplicações, agora já é possível fazer *unpublish* dessa *app*.

#### Design do Portal

* [ _feature_ ] As aplicações podem ser associadas a uma iniciativa, por exemplo um determinado concurso de aplicações, o que permite catalogar com mais detalhe as *apps* presentes no portal e as que serão submetidas no futuro.

* [ _enhancement_ ] Foram actualizados os [*styleguides*](https://developer.ost.pt/docs/front-end-style-guides/) para a mais recente versão do *Bootstrap*.

#### Campo `last_modified` do *resource* POI

* [ _enhancement_ ] O campo `last_modified` do *resource* POI reflecte agora eventuais actualizações à categoria à qual pertence ou às *tags* que lhe estejam associadas.

---

### Versão 1.6.0

**Data da release:** 13 de Março de 2013

#### Postos de Carregamento MOBI.E 

* [ _feature_ ] A plataforma One.Stop.Transport já disponibiliza dados sobre os Postos de Carregamento MOBI.E, para veículos eléctricos, na categoria 422 de Pontos de Interesse:

	```
	https://api.ost.pt/pois?category=422
	``` 
 
 
#### Modelo POI com atributo *metadata*

* [ _enhancement_ ] Os Pontos de Interesse agora têm um atributo de metadados, já utilizado pelos Postos de Carregamento para informação como o número de tomadas. Este atributo poderá no futuro vir a ser utilizado para dados de acessibilidade, por exemplo.

Exemplo:

```
Objects: [
    {       
        resource_uri: "/pois/83880",
        id: 83880,
        categories: [
        {
            id: 422,
            name: "Postos MOBI.E",
            resource_uri: "/pois/categories/422"
        }
        ],
        metadata: {
            tipo_tomadas: "Normal",
            num_tomadas: 2
        },
        (…)
    },
    (…)
]
```


#### APIs

* [ _feature_ ] Nova API que devolve, dado um conjunto de coordenadas, quais as divisões administrativas a que o ponto pertence: freguesia, munícipio e distrito.

Exemplo: `https://api.ost.pt/whereat?coords=-8.40,40.2`

```
{
    parish: {
        name: "Santo António dos Olivais",
        resource_uri: "/parishes/5760"
    },
    municipality: {
        name: "Coimbra",
        resource_uri: "/municipalities/379"
    },
    district: {
        name: "Coimbra",
        resource_uri: "/districts/35"
    }
}
```

* [ _enhancement_ ] As APIs de distritos, munícipios e freguesias quando chamadas com os parâmetros `center` e `range`, devolvem as regiões ordenadas crescentemente por distância.

---

### Versão 1.5.0

**Data da release:** 21 de Fevereiro de 2013

#### Social Sign-in

* [ _feature_ ] É agora possível registar e fazer sign-in no One.Stop.Transport a partir do *Facebook* e *Twitter*.
 

#### Hypermedia API

As API's da One.Stop.Transport são agora [hypermedia](http://en.wikipedia.org/wiki/HATEOAS), de modo a facilitar o trabalho a *webcrawlers*.

* [ _enhancement_ ] Cada *resource* devolvido em lista contem agora na sua representação JSON o atributo *resource_uri*. Este indica *URI* correcto para aceder ao *resource* em causa.

* [ _enhancement_ ] Os metadados que acompanham a resposta contêm agora o *URI* correspondente à página seguinte e anterior (*nex_page* e *previous_page* respectivamente) dos *resources* em causa.

Exemplo:

	{
		Objects: [{
			… 
			resource_uri: "/stops/xxxx"
			},
			… 
		],
		Meta: {
			validated_parameters: {
				results: 25,
				offset: 0
			},
			next_page: "/stops/?key=key&offset=50",
			previous_page: "/stops/?key=key&offset=0",
			… 
		}
	}


#### Dev Challenge

* [ _enhancement_ ] O site do concurso *Dev Challenge* tem agora um novo e melhorado design.

* [ _bugfix_ ] Corrigido *bug* na submissão de aplicações a concurso a partir de *browsers* *IE*.

* O prazo de submissão de aplicações a concurso foi extendido de modo a abranger o segundo semestre do ano escolar 2012-2013. A data limite ainda está em discussão.


#### OAuth

* [ _bugfix_ ] Foi corrigido um *bug* na implementação OAuth1.0 para suportar o fluxo para aplicações móveis nativas.

---

### Versão 1.4.1

**Data da release:** 22 de Janeiro de 2013

#### API NextRoutes

* A API que devolve as próximas `trips`, que passam por uma determinada paragem, agrupadas por `route`, mudou o endereço de `https://api.ost.pt/stops/{stop_id}/routes/next` para `https://api.ost.pt/routes/next`, sendo que o recurso `stop_id` é agora passado como parâmetro no endereço (`?stop_id=…`)

#### Explorador da API

* Os recursos `NextRoutes` e `Headsigns` foram agregados no recurso **Routes**, estando agora as suas APIs nesse [recurso](https://developer.ost.pt/api-explorer/#!/routes)

* A nova versão do Explorador das APIs agora indica, para cada uma das APIs, os códigos de erro que estas podem devolver

* Esta nova versão mostra também modelos (em pseudo-código ou em esquema JSON) para as respostas devolvidas por cada API

---

### Versão 1.4.0

**Data da release:** 18 de Dezembro de 2012

#### OAuth.1

* **Authorize** passou de `https://ost.pt/appbase/auth/` para `https://auth.ost.pt/v1/authorize/`

* **Request token** passou de `http://auth.mobility.tice.ipn.pt/oauth/request_token/` para `https://auth.ost.pt/v1/request_token/`

* **Access token** passou de `http://auth.mobility.tice.ipn.pt/oauth/access_token/` para `https://auth.ost.pt/v1/access_token/`

#### OAuth.2

* **Authorize** passou de `https://ost.pt/appbase/auth/` para `https://auth.ost.pt/v2/authorize/`

* **Token** passou de `http://auth.mobility.tice.ipn.pt/oauth2/v16/token/` para `https://auth.ost.pt/v2/token/`

#### API de dados

Todas as *APIs* disponibilizadas encontram-se agora no sub-domínio `api.ost.pt` perdendo a path `/rest/` do seu *URI*. Por exemplo:

`https://ost.pt/rest/agencies` passou para `https://api.ost.pt/agencies` 

#### Outros

* **Explorador da API** passou de `https://www.ost.pt/developers/api-explorer` para `https://developer.ost.pt/api-explorer`

* **Documentação** passou de `https://www.ost.pt/developers/docs` para `https://developer.ost.pt/docs`

* **Concurso de aplicações** passou de `https://www.ost.pt/challenge` para `https://challenge.ost.pt`

* **Fórum de suporte** passou de `https://www.ost.pt/support` para `https://support.ost.pt`

---

### Versão 1.3.1

**Data da release:** 5 de Novembro de 2012

* [ _enhancement_ ] Revisão das respostas de erro na submissão de _packaged apps_ e _hosted apps_
* [ _bugfix_ ] Corrigido um _bug_ no funcionamento do OAuth 2.0 _desktop flow_
* [ _bugfix_ ] _Web layers_ já funcionam com HTTPS
* [ _enhancement_ ] Melhorias ao nível do _sandboxing_ de _packaged apps_

---

### Versão 1.3.0

**Data da release:** 2 de Novembro de 2012

* [ _feature_ ] Cálculo de rotas intermodal (disponível via [API](https://developer.ost.pt/api-explorer/#!/trips/plan_get) e através de uma [aplicação de demonstração](https://www.ost.pt/app/opentripplanner))

---

### Versão 1.2.0

**Data da release:** 26 de Outubro de 2012

* [ _feature_ ] Suporte a aplicações móveis
* [ _feature_ ] Login via e-mail
* [ _feature_ ] Recuperação da password
* [ _feature_ ] HTTPS obrigatório em todo o site. As aplicações de demonstração (_packaged_) foram igualmente migradas.
* [ _enhancement_ ] Na API de ``trips`` foi removido o parâmetro ``with_stops``
* [ _enhancement_ ] Na API de ``trips`` os parâmetros ``date`` e ``time`` encontram-se agora separados
* [ _bugfix_ ] Corrigido um _bug_ na API ``next_routes``
* [ _enhancement_ ] Nas APIs de ``trips`` e ``stoptimes`` os campos ``arrival_time`` e ``departure_time`` passaram para a sua forma plural: ``arrival_times`` e ``departure_times``, respectivamente
* [ _bugfix_ ] Corrigido _bug_ no contentor de aplicações _Hosted_ e _Packaged_ que impedia a utilização de algumas APIs JavaScript (nomeadamente a de internacionalização)

---

### Versão 1.1.1

**Data de release:** 10 de Outubro de 2012

* [ *Bugfix* ] É agora possível obter a fronteira geográfica dos distritos e ilhas de Portugal usando a API de [*districts*](https://developer.ost.pt/api-explorer/#!/districts);
* [ *Enhancement* ] O *JSON* devolvido nas APIs agora é *single-line* e sem *whitespaces*, o que permite que as respostas sejam mais leves;
* [ *Enhancement* ] Na *API* de horários (*[stoptimes](https://developer.ost.pt/api-explorer/#!/stoptimes)*), os campos *arrival_time* e *departure_time* podem agora ser de três tipos: *null*, *hora* ou *lista de horas*. Segue um exemplo de uma lista de horas devolvida:

```      
	"departure_time": [
        "07:15:00",
        "07:35:00",
        "09:05:00",
        "09:35:00",
        "10:05:00",
        "10:35:00",
        "11:05:00",
        "11:35:00",
        "12:05:00",
        ...
      ],
```

* [ *Enhancement* ] A *API* de *[stops](https://developer.ost.pt/api-explorer/#!/stops)* sofreu alterações ao nível da resposta, apresentando o campo *parent_station* de forma diferente. Antes devolveria:

```      
	"parent_station": {
		"id": 1234
	}
```
E agora devolve:

```      
	"parent_station_id": 1234
```
* [ *Enhancement* ] A *API* de *[trips](https://developer.ost.pt/api-explorer/#!/trips)* sofreu alterações ao nível da resposta no que toca aos campos *shape* e *route*. Antes devolveria:

```      
	"shape": {
		"id": 1234
	},
	"route": {
		"id": 1235
	}
```
E agora devolve:

```      
	"shape_id": 1234,
	"route_id": 1235
```

---

### Versão 1.1.0

**Data de release**: 4 de Outubro de 2012

- Inscrições no *Dev Challenge* disponíveis: [https://challenge.ost.pt/](https://challenge.ost.pt/)