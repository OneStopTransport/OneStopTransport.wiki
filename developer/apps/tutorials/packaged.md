# Tutorial Packaged App

## Criação da aplicação "Hello World"

### Passo 1

Crie uma directoria onde serão armazenados os seus ficheiros HTML, CSS, JavaScript e imagens. Adicione a seguinte informação ao seu primeiro ficheiro, de nome `index.html`:

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Hello World!</title>
    </head>
    <body>
        Hello World!
    </body>
</html>
```

Este ficheiro deve consistir num documento HTML com as mesmas características que as páginas web usuais. Pode fazer referência a conteúdo externo e permite incluir e executar linguagens de _scripting_ interpretáveis, como JavaScript

### Passo 2

Inclua uma imagem (de preferência do tipo JPEG, com a extensão `.jpg`) que represente o logótipo da sua aplicação. Neste exemplo foi-lhe dada o nome `icon.jpg`.

### Passo 3

Crie um ficheiro de nome `config.xml` com a seguinte informação:

```xml
<?xml version="1.0" encoding="utf-8"?>
<widget xmlns="http://www.w3.org/ns/widgets" id="http://widgets.tice.ipn.pt/hello-world" version="1.0.0">
   <name>Hello World</name>
   <content src="index.html" />
   <icon src="icon.jpg" />
</widget>
```

Este é um ficheiro de manifesto que possui as informações necessárias à inicialização da aplicação. Permite especificar o nome da aplicação, as suas dimensões, bem como informações adicionais como o autor, descrição, acesso a recursos externos, acesso a funcionalidades da plataforma, entre outros.

O ID escolhido para a aplicação foi `hello-world`. É importante que o prefixo seja sempre `http://widgets.tice.ipn.pt`.

### Passo 4

Crie um arquivo comprimido ZIP que contenha o conteúdo existente no interior da pasta (não inclua a pasta em si, mas apenas o seu conteúdo)

### Passo 5

Altere a extensão de `.zip` para `.wgt`. A este ficheiro comprimido é dado o nome de **widget** na especificação [*Widgets* 1.0 do W3C](http://www.w3.org/TR/widgets/).

## Adicionar ao portal

### Passo 1

Entre no portal com a sua conta de developer. 

Aceda à zona “Aplicações Web” (na língua inglesa, “Web Apps”), ao separador “Desenvolvidas por si” (na língua inglesa, “Developed by you”) e clique no ícone “Mais”.

![add app](images/tutorials/hosted/add_app.png)

### Passo 2

Carregue em “Criar uma nova aplicação packaged” (na língua inglesa, “Create a Web Packaged App”).

![create app](images/tutorials/packaged/create_app.png)

### Passo 3

Faça upload do arquivo comprimido WGT.

![upload app](images/tutorials/packaged/upload_app.png)

### Passo 4

Neste momento, a sua aplicação está criada mas não publicada para os outros utilizadores da plataforma. Para o fazer tem de ir à página de administração da sua aplicação e na *tab* “Publicar no Marketplace” (na língua inglesa, “Publish to Marketplace”) clicar no butão de publicação.

![publication](images/tutorials/hosted/publication.png)

A sua aplicação ficou neste momento pendente para aprovação. Assim que esta for aprovada será notificado para o email especificado na sua conta de developer. Pode ainda visioná-la tal como os utilizadores poderão, assim que esta seja aprovada, em `https://www.ost.pt/app/hello-world`.
