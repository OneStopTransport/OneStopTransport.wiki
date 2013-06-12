# Contentor de aplicações Hosted

As aplicações do tipo Hosted são carregadas no contexto da *OST* através de um contentor (designado por *Application Container*). Se está familiarizado com a criação de aplicações para Facebook, veja o contentor como sendo uma [Canvas Page](https://developers.facebook.com/docs/guides/canvas/#canvas). 

Este contentor inclui um pequeno *script* JavaScript (disponibilizado no passo final do processo de criação de aplicações deste tipo) que deve ser incluído na aplicação. Designado por *Application Container Client*, este permite uma contextualização mais transparente com a plataforma, nomeadamente no que diz respeito a:

- [Dimensões dinâmicas das canvas de visualização](wiki/container_canvas)
- [Modificações no endereço URL](wiki/container_url)
- [Invocação das APIs JavaScript](wiki/container_api_js)
- [Ambientes de execução de aplicações](wiki/container_env)
