# Tutorial Web Layer

## Criação do código Hello World

### Passo 1

Crie uma directoria onde serão armazenados os seus ficheiros HTML, CSS, JavaScript e imagens. Adicione a seguinte informação ao seu primeiro ficheiro, de nome `index.html`:

```html
<!DOCTYPE html>
<html>
    <head></head>
    <body>
        <h2>Hello World!</h2>

        <script src="https://ajax.googleapis.com/ajax/libs/
                     jquery/1.6.4/jquery.min.js"></script>
        <script src="application.js"></script>
    </body>
</html>
```

Este ficheiro deve sempre consistir num documento HTML com as mesmas características que as páginas web normais. Pode fazer referência a conteúdo externo e incluir código escrito em linguagens de scripting interpretáveis, como JavaScript. Não é possível incluir linguagens para server-side scripting, como Python.

### Passo 2

Crie um ficheiro JavaScript `application.js` com o seguinte código:

```javascript
/* Get the map element */
var map = services.maps.getMap();

/* Set its center and zoom */
map.setCenter("Coimbra, Portugal");
map.setZoom(12);

/* Create a new marker and add it to the map */
var options = { position: map.getCenter() };
var marker = new services.maps.Marker(options);
map.addMarker(marker);

/* Create a window with the message 'Hello World' */
var infoWindow = new services.maps.InfoWindow({
   content:  "<strong>Hello World!</strong>",
   position: marker.getPosition()
});

/* Show window when the marker is clicked */
services.maps.event.addListener(marker.instanceID, 'click', function() {
   infoWindow.open();
});
```
    
## Testar na Sandbox

### Passo 1

Coloque a sua directoria numa localização que esteja acessível publicamente. Se não pretende hospedar para já a sua aplicação, pode limitar-se por utilizar um serviço que permita partilhar ficheiros como a [Dropbox](http://dropbox.com/) ou o [GE.TT](http://ge.tt/).

### Passo 2

Pode testar o código desenvolvido através da *Sandbox* acessível em `https://www.ost.pt/layers/sandbox?layer=<url>` substituindo `<url>` pelo URL do seu *Web Layer*. Por exemplo, assumindo que os seus ficheiros estão acessíveis em `http://myhost.com/hello-world/index.html`, o URL a aceder seria `https://www.ost.pt/layers/sandbox?layer=http://myhost.com/hello-world/index.html`.

Neste momento esta Sandbox permite experimentar as API’s JavaScript de geolocalização e mapas.


## Empacotamento do Web Layer

### Passo 1

Inclua um logótipo (de preferência JPEG, com extensão .jpg) para o seu *Web Layer*. Neste exemplo foi-lhe dado o nome icon.jpg.

### Passo 2

Crie um ficheiro de nome `config.xml` com a seguinte informação:

```xml
<?xml version="1.0" encoding="utf-8"?>
   <widget xmlns="http://www.w3.org/ns/widgets" version="1.0.0"
        id="http://widgets.tice.ipn.pt/hello-world">
   <name>Hello World</name>
   <content src="index.html" />
   <icon src="icon.jpg" />
</widget>
```

Este é um ficheiro de manifesto que possui as informações necessárias à inicialização do *Web Layer* e permite especificar:

- nome do *Web Layer*
- dimensões da aplicação
- autor e descrição da aplicação
- ícon representativo a ser exibida no *Marketplace* da *OST*
- acesso a recursos externos e funcionalidades da plataforma
- etc

O ID escolhido para o *Web Layer* foi hello-world. É importante que o prefixo seja sempre `http://widgets.tice.ipn.pt`.

### Passo 3

Crie um arquivo comprimido ZIP que contenha o conteúdo existente no interior da pasta (não inclua a pasta em si — apenas o seu conteúdo).

### Passo 4

Altere a extensão de `.zip` para `.wgt`. A este ficheiro comprimido é dado o nome de *widget* na especificação [Widgets 1.0 do W3C]((http://www.w3.org/TR/widgets/)).


## Publicação no Marketplace

### Passo 1

Entre no portal com a sua conta de developer. Aceda à zona “Web Layers”, ao separador “Desenvolvidas por si” (na língua inglesa, “Developed by you”) e clique no ícone “Mais”.

![add app](images/tutorials/web_layer/add_app.png)

### Passo 2

Faça upload do arquivo comprimido WGT.

![upload app](images/tutorials/web_layer/upload.png)

### Passo 3

Neste momento, a sua aplicação está criada mas não publicada para os outros utilizadores da plataforma. Para o fazer tem de ir à página de administração da sua aplicação e na *tab* “Publicar no Marketplace” (na língua inglesa, “Publish to Marketplace”) clicar no butão de publicação.

![publication](images/tutorials/hosted/publication.png)

O seu Web Layer ficou neste momento pendente para aprovação. Assim que este for aprovado será notificado para o email especificado na sua conta de developer. Pode ainda visioná-lo tal como os utilizadores poderão, assim que esta seja aprovada, em `https://www.ost.pt/app/hello-world`.
