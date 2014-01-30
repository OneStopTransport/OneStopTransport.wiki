Use o nosso [API explorer](https://developer.ost.pt/api-explorer) para testar e conhecer os nossos serviços de uma maneira fácil e intuitiva. É só preciso de criar uma chave do tipo browser para fazer uso total desta funcionalidade.

De momento, a plataforma disponibiliza somente os seguintes *datasets*:

- Dados estáticos dos SMTUC (Serviços Municipalizados de Transportes Urbanos de Coimbra)

É esperado no entanto que essa lista venha a aumentar brevemente com dados (estáticos e/ou tempo-real) de outras agências de transporte nacionais.

### Segurança e autenticação

As APIs disponibilizadas pela plataforma One.Stop.Transport são protegidas por um de dois mecanismos possíveis:

- [Autenticação por chave](Autenticação-por-chave)
- [OAuth](OAuth2)

### Dados protegidos por chave

- [Dados estáticos de transportes públicos](Dados-estáticos-de-transportes-públicos)
  - Serviços Municipalizados de Transportes Urbanos de Coimbra (SMTUC)
  - MoveAveiro - Empresa Municipal de Mobilidade, E.M.
  - CP Comboios de Portugal
- [Pontos de interesse](Pontos-de-interesse)
  - Dados do Município do Porto
- [Divisões administrativas de Portugal](Divisões-administrativas)
- [Planeador multimodal](Planeador-multimodal)
  - Integração com serviço [bike emotion](http://www.bikeemotion.com)
- [Cálculo de rotas](Cálculo-de-rotas)

### Dados protegidos por OAuth

- [Dados do utilizador](User)
- [Acitivity Stream](Activity-stream)

### Outros recursos

- [API JavaScript](https://developer.ost.pt/js-api/template.html#comm-api/en) - De forma a garantir a interacção inter-aplicação e com o próprio portal, foram desenvolvidas API `JavaScript` que os *developers* podem utilizar nas suas aplicações. Cada tipo de aplicação (*hosted* ou *packaged*) tem as suas especificidades técnicas e, por isso, a cada uma estão associados contentores, *scripts* implementados de forma a garantir o acesso correcto às API. Isto é transparente para os *developers*, excepto nas *hosted apps* em que é necessário importar o contentor (ficheiro `JavaScript`) manualmente. Exemplo de utilização destas API a partir do *web inspector* do browser (de notar que tem que se escolher a *frame* correcta para o fazer):

   ![Exemplo de chamadas às JS API a partir de uma packaged app](https://raw.github.com/wiki/OneStopTransport/OneStopTransport/images/js-api-example.png)

- [Style guides](https://developer.ost.pt/docs/front-end-style-guides/) - este guia de estilos permite definir directrizes e princípios que são essenciais para produzir um design visual uniforme com a OST.

- Existe uma API com o objectivo de melhorar o sinal GPS segundo o algoritmo NTrip. Mais detalhes [**aqui**](Melhoramento do Sinal GPS).