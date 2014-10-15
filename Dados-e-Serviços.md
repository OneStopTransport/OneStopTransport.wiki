Use o nosso [API explorer](https://developer.ost.pt/api-explorer) para testar e conhecer os nossos serviços de uma maneira fácil e intuitiva. É só preciso de criar uma chave do tipo browser para fazer uso total desta funcionalidade. Alternativamente, poderá usar serviços como o [Postman](http://www.getpostman.com/) ou o [hurl](http://www.hurl.it/).

De momento, a plataforma disponibiliza somente os seguintes *datasets*:

- Dados estáticos de transporte dos SMTUC (Serviços Municipalizados de Transportes Urbanos de Coimbra), da CP (Comboios de Portugal) e da MoveAveiro;

    ![Dados estáticos de transporte no API Explorer](images/api_explorer_gtfs.png)

- Pontos de Interesse do Município do Porto;
- Eventos do Município do Porto;

    ![Eventos e POI no API Explorer](images/api_explorer_pois.png)

- Dados geográficos das divisões administrativas de Portugal;

    ![Dados geográficos no API Explorer](images/api_explorer_caop.png)


É esperado no entanto que essa lista venha a aumentar brevemente com dados (estáticos e/ou tempo-real) de outras agências de transporte nacionais.

### Segurança e autenticação

As API disponibilizadas pela plataforma One.Stop.Transport são protegidas por um de dois mecanismos possíveis:

- [Autenticação por chave](Autenticac%CC%A7a%CC%83o-por-chave)
- [OAuth](OAuth2)

### Dados protegidos por chave

- [Dados estáticos de transportes públicos](Dados-esta%CC%81ticos-de-transportes-pu%CC%81blicos)
  - Serviços Municipalizados de Transportes Urbanos de Coimbra (SMTUC)
  - MoveAveiro - Empresa Municipal de Mobilidade, E.M.
  - CP - Comboios de Portugal
  - Transdev
- [Pontos de interesse](Pontos-de-interesse)
  - Dados do Município do Porto
- [Eventos](Eventos)
  - Dados do Município do Porto
- [Divisões administrativas de Portugal](Diviso%CC%83es-administrativas)
- [Planeador multimodal](Planeador-multimodal)
  - Integração com serviço [bike emotion](http://www.bikeemotion.com)
- [Cálculo de rotas](C%C3%A1lculo-de-rotas)


### Dados protegidos por OAuth

- [Dados do utilizador](User)
- [Activity Stream](Activity-stream)


### Abrangência dos Dados

#### Transportes Públicos

Data Provider | Routes | Stoptimes | Stops | Shapes
--- | --- | --- | --- | --- 
SMTUC | √ | √ | √ | √ <sup>1</sup>
MoveAveiro | √ | √ | √ | √ <sup>2</sup>
CP | √ | √ | √ | X

<pre>
√ <sup>1</sup> - Shapes fornecidas pela operadora com qualidade razoável.
√ <sup>2</sup> - Shapes não fornecidas pela operadora.
</pre>


#### Turismo

Data Provider | POIs | Events | Circuits | Categories
--- | --- | --- | --- | ---
PortoDigital | √ | √ | X | √


#### Geografia

Data Provider | Streets | Parishes | Municipalities | Districts
--- | --- | --- | --- | ---
CAOP | X | √ | √ | √


#### Serviços

API | Description
--- | ---
Distance | Calculates distance between two POIs and/or between two stops.
Whereat | Gets the administrative data of a given point (longitude, latitude).
Trip planning | Calculates the best (intermodal) public trasport plan between two locations.

---

### Outros recursos

- [API JavaScript](https://developer.ost.pt/js-api/template.html#comm-api/en) - De forma a garantir a interacção inter-aplicação e com o próprio portal, foram desenvolvidas API `JavaScript` que os *developers* podem utilizar nas suas aplicações. Cada tipo de aplicação (*hosted* ou *packaged*) tem as suas especificidades técnicas e, por isso, a cada uma estão associados contentores, *scripts* implementados de forma a garantir o acesso correcto às API. Isto é transparente para os *developers*, excepto nas *hosted apps* em que é necessário importar o contentor (ficheiro `JavaScript`) manualmente. Exemplo de utilização destas API a partir do *web inspector* do browser (de notar que tem que se escolher a *frame* correcta para o fazer):

   ![Exemplo de chamadas às JS API a partir de uma packaged app](https://raw.github.com/wiki/OneStopTransport/OneStopTransport/images/js-api-example.png)

- [Style guides](https://developer.ost.pt/docs/front-end-style-guides/) - este guia de estilos permite definir directrizes e princípios que são essenciais para produzir um design visual uniforme com a OST.

- Existe uma API com o objectivo de melhorar o sinal GPS segundo o algoritmo NTrip. Mais detalhes [**aqui**](Melhoramento do Sinal GPS).