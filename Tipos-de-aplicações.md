A plataforma *One.Stop.Transport* permite a publicação de aplicações *web* em dois formatos: 

- [Hosted](Hosted-apps)
- [Packaged](Packaged-apps)

A necessidade de suportar dois tipos de aplicações deve-se ao facto de, embora as aplicações *Packaged* sejam mais “responsivas”, rápidas, e interactivas, estas envolvem um modelo de programação distinto. Para além disso, o facto de serem escritas inteiramente em `JavaScript` pode ser limitativo em certos contextos. No entanto, para o utilizador final, esta distinção deve ser imperceptível.

A plataforma também suporta o registo de aplicações móveis (para os sistemas operativos *iOS*, *Android* e *Windows Phone*), desde que estas estejam disponíveis na respectiva *store* oficial. Pode consultar mais informação na seguinte página: 

- [Mobile](Mobile-apps)


### Que tipo de aplicação (*web*) devo criar?

Se a sua aplicação está intrinsecamente ligada a um servidor aplicacional (isto acontece particularmente nalgumas *frameworks*, em que o servidor gera código que é executado do lado do cliente), aconselha-se a criação de uma aplicação *Hosted*.

Se a sua página possui muitas vistas distintas e os templates associados a essas vistas têm de ser necessariamente gerados do lado do servidor, aconselha-se a criação de uma aplicação *Hosted*.

Se a sua aplicação é do tipo SPA (*Single Page Application*), ou possui poucas vistas, e requer grande interactividade e responsividade (as acções do utilizador devem ter efeito imediato, sem ser necessário recarregar a página), aconselha-se a criação de uma aplicação *Packaged*.

Se pretende uma solução que não envolva *deployment* para servidores geridos por si, pode fazer sentido criar uma aplicação do tipo *Packaged*.


### Vantagens e desvantagens

A tabela que segue resume os prós e contras dos dois tipos de aplicações no âmbito da plataforma:

<table border="1">
    <tr>
        <th>Critério</th>
        <th>Hosted Apps</th>
        <th>Packaged Apps</th>
    </tr>
    <tr>
        <td><b>Alojamento</b></td>
        <td>A cargo do <em>developer</em></td>
        <td>Na plataforma OST</td>
    </tr>
    <tr>
        <td><b>Paradigma tecnológico</b></td>
        <td>Qualquer tecnologia</td>
        <td><em>JavaScript</em> que é executado no <em>browser</em></td>
    </tr>
    <tr>
        <td><b>Componente servidor</b></td>
        <td>Obrigatória (alojamento tem de existir)</td>
        <td>Opcional</td>
    </tr>
    <tr>
        <td><b>Comunicação com portal</b></td>
        <td>Limitada a número restrito de comandos e a <em>browsers</em> recentes</td>
        <td>Acesso a várias <em>API JavaScript</em></td>
    </tr>
    <tr>
        <td><b>Comunicação com outras aplicações</b></td>
        <td>Não suportado</td>
        <td>Poderá vir a ser suportado</td>
    </tr>
</table>
