# Dados estáticos de transportes públicos

A plataforma *One.Stop.Transport* disponibiliza através da sua *API* dadas estáticos de transportes públicos de funcionamento previsível tais como operadoras de transporte de autocarros, metro, entre outros. Dados em tempo real ou time-sensitive não são aqui contemplados.

A representção destes dados é baseada no [General transit Feed Specification (GTFS)](https://developers.google.com/transit/gtfs/reference):

<table border="1">
    <tr>
        <th>Entidade</th>
        <th>Descrição</th>
    </tr>
    <tr>
        <td>Agency</td>
        <td>Representa uma agência de trânsito ou uma operadora</td>
    </tr>
    <tr>
        <td>Routes</td>
        <td>Entidade que representa uma rota completa. O termo correcto em Português é linha</td>
    </tr>
    <tr>
        <td>Trip</td>
        <td>Representa uma viagem, que consiste numa instância de uma rota</td>
    </tr>
    <tr>
        <td>Stop</td>
        <td>Entidade que representa um ponto de paragem geo-referenciado (independente da linha)</td>
    </tr>
    <tr>
        <td>Stop time</td>
        <td>Entidade que relaciona uma viagem com os pontos de paragem, formando o conceito de horário dessa mesma viagem</td>
    </tr>
    <tr>
        <td>Shape</td>
        <td>Representação gráfica, composta por uma sequência ordenada de pontos geo-referenciados</td>
    </tr>
</table>


# API

A plataforma *One.Stop.Transporte* disponibiliza na sua *API* de dados estáticos de transportes públicos, um conjunto de serviços úteis para o _developer_, como por exemplo:

* Obter as rotas (routes) que passam numa dada paragem:

> https://api.ost.pt/routes?key=key&stop=stop_id

* Obter as viagens (trips) que passam numa dada paragem depois de um dada hora:

> https://api.ost.pt/trips?key=key&stop=stop_id&time=13:00:00

Atenção, este último exemplo é falível para viagens que tenham somente hora de início e fim, não tendo definido horário por paragem.

---

Explore as capacidades da nossa API de dados:

* [Agencies](https://developer.ost.pt/api-explorer/#!/agencies)
* [Routes](https://developer.ost.pt/api-explorer/#!/routes)
* [Trips](https://developer.ost.pt/api-explorer/#!/trips)
* [Stops](https://developer.ost.pt/api-explorer/#!/stops)
* [Stoptimes](https://developer.ost.pt/api-explorer/#!/stoptimes)
* [Shapes](https://developer.ost.pt/api-explorer/#!/shapes)

Não se esqueça de criar uma chave do tipo browser na sua [_developer dashboard_](https://www.ost.pt/dashboard/api-access), para fazer uso total da [API explorer](https://developer.ost.pt/api-explorer).
