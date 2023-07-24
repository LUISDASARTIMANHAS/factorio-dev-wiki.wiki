Como vimos anteriormente e como voce aprendeu.O arquivo "info.json" é usado para fornecer informações sobre o mod e suas características para o jogo.

"name": O nome do mod.

"title": O título do mod que será exibido no jogo.

"author": O autor ou autores do mod.

"version": A versão do mod.

"factorio_version": A versão do Factorio para a qual o mod é compatível.

"dependencies": Lista de outros mods nos quais esse mod depende para funcionar corretamente.

"description": Uma descrição detalhada do mod, explicando o que ele faz e quais mudanças ou adições ele traz ao jogo.

"homepage": Um link para a página do mod, caso haja mais informações disponíveis na web.

"contact": Informações de contato do autor, como e-mail ou outros canais de comunicação.

"license": A licença que governa o uso e distribuição do mod.

"thumbnail": Uma imagem em miniatura que representa visualmente o mod no jogo e em plataformas de distribuição.

"dependencies": Lista de outros mods necessários para que este mod funcione corretamente.

***

## Estrutura do info.json

```

{
  "name": "meu-mod_0.0.1",
  "title": "Título do Mod",
  "author": "Nome do Autor",
  "version": "0.0.1",
  "factorio_version": "1.1",
  "dependencies": [
    "base >= 1.1.70",
   ],
  "description": "Descrição do Mod",
  "homepage": "https://www.exemplo.com/mod",
  "contact": "email_do_autor@exemplo.com",
  "license": "Licença do Mod (por exemplo: MIT, GPLv3, etc.)",
  "thumbnail": "thumbnail.png"
}

```

[Criador automático de info.json](https://pingobras-factorio-mod-creator.glitch.me/criar-info-json.html)

Esse arquivo ajuda o jogo a entender as informações relevantes sobre o mod, permitindo sua exibição na lista de mods disponíveis e garantindo que os mods estejam de acordo com as versões corretas do jogo e quaisquer dependências necessárias.

Lembre-se de que as informações podem variar ligeiramente com o tempo e as atualizações do jogo, mas essa é uma explicação geral do arquivo "info.json" e sua importância no contexto do jogo Factorio e sua comunidade de modding.

***

**Proxima página:**

[Graficos, estilos e imagens do mod](https://github.com/LUISDASARTIMANHAS/factorio-dev-wiki/wiki/Gr%C3%A1ficos,-estilos-e-imagens-do-mod)