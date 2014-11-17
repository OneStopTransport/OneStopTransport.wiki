A plataforma *One.Stop.Transport* disponibiliza ao *developer* o serviço de planeador multimodal de rotas de transportes públicos. Este permite obter o melhor plano de deslocação entre dois pontos, usando transportes públicos. Por exemplo:

* Obter plano entre dois pontos dada uma data e hora:

> https://api.ost.pt/trips/plan?key=key&fromPlace=40.0,-8.0&toPlace=41.0,-9.0&date=2012-12-21&time=11:11am


### Descodificar Encoded Polylines

As geometrias da rota calculada estão **codificadas**. Para as descodificar estas *Encoded Polylines* pode usar a [API fornecida pela Google](https://developers.google.com/maps/documentation/utilities/polylineutility).

<!-- `klltFhqkr@RDUf@CFq@tA` -->

Para mais informações:

- [Encoding Polylines for Google Maps](https://web.archive.org/web/20131122011459/http://facstaff.unca.edu/mcmcclur/GoogleMaps/EncodePolyline/)
- [Encoded Polyline Algorithm Format](https://developers.google.com/maps/documentation/utilities/polylinealgorithm)


---

Explore as capacidades da nossa API:

* [Planeador multimodal](https://developer.ost.pt/api-explorer/#!/trips/plan_get)

Não se esqueça de criar uma chave do tipo browser na sua [_Developer dashboard_](https://www.ost.pt/dashboard/api-access), para fazer uso total da [API explorer](https://developer.ost.pt/api-explorer).
