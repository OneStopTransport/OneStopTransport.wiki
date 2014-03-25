A plataforma *One.Stop.Transport* disponibiliza Eventos do Municipio do Porto. Apesar de logicamente um Evento ser um Ponto de Interesse com limites temporais, achou-se que era útil para o *developer* ter um recurso diferente, por forma a não ter que filtrar, programaticamente, os Eventos de outros Pontos de Interesse da respectiva categoria (e.g. agências turísticas ou de organização de eventos).

A *API* de Eventos oferece um conjunto de serviços úteis para o *developer*, entre os quais:

* Obter os Eventos de um dado município:

> https://api.ost.pt/events?key=key&municipality=municipality_id

* Obter os Eventos dentro de uma determinada área:

> https://api.ost.pt/events?key=key&center=-8.0,40.0&range=10

> https://api.ost.pt/events?key=key&corner1=-8.0,40.0&corner2=-9.0,41.0

* E, claro, obter os eventos a partir de uma determinada data:

> https://api.ost.pt/events?key=key&start_date=2013-11-30

É igualmente possível obter conteúdos internacionalizados em diferentes línguas, recorrendo ao *header* `accept-language` do pedido. Os valores admissíveis para este *header* são:

- `pt_PT`: português de Portugal (*default*).
- `en_GB`: inglês Británico.
- `es_ES`: castelhano de Espanha.

---

Explore as capacidades da nossa API de dados:

- [eventos](https://developer.ost.pt/api-explorer/#!/events)
- [pontos de interesse](https://developer.ost.pt/api-explorer/#!/pois)
- [categorias](https://developer.ost.pt/api-explorer/#!/categories)

Não se esqueça de criar uma chave do tipo *browser* na sua [_Developer dashboard_](https://www.ost.pt/dashboard/api-access), para fazer uso total da [API explorer](https://developer.ost.pt/api-explorer).
