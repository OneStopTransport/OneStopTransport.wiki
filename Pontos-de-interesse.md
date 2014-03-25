A plataforma *One.Stop.Transport* disponibiliza através da sua *API* um conjunto considerável de pontos interesse que abrange todo o território português. Infelizmente, a qualidade geral dos dados não é elevada, no entanto, a equipa OST está a desenvolver esforços no sentido de inverter esta situação, tendo já neste momento dados oficiais sobre Eventos e Pontos de Interesse do Município do Porto.

A *API* de pontos de interesse oferece um conjunto de serviços úteis para o *developer*, entre os quais:

* Obter os POI de um dado município:

> https://api.ost.pt/pois?key=key&municipality=municipality_id

* Obter os POI dentro de uma determinada área:

> https://api.ost.pt/pois?key=key&center=-8.0,40.0&range=10

> https://api.ost.pt/pois?key=key&corner1=-8.0,40.0&corner2=-9.0,41.0


É igualmente possível obter conteúdos internacionalizados em diferentes línguas, recorrendo ao *header* `accept-language` do pedido. Os valores admissíveis para este header são:

- `pt_PT`: português de Portugal (*default*).
- `en_GB`: inglês Britânico.
- `es_ES`: castelhano de Espanha.

---

Explore as capacidades da nossa API de dados:

- [pontos de interesse](https://developer.ost.pt/api-explorer/#!/pois)
- [categorias](https://developer.ost.pt/api-explorer/#!/categories)

Não se esqueça de criar uma chave do tipo *browser* na sua [_Developer dashboard_](https://www.ost.pt/dashboard/api-access), para fazer uso total da [API explorer](https://developer.ost.pt/api-explorer).
