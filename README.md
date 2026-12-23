# 🎆 Réveillon 2027

Acompanhe a contagem regressiva até a meia-noite de **1º de janeiro de 2027** no seu horário local. Enquanto espera a virada, clique no céu para soltar fogos e escolha três metas para o ano novo.

## Como testar

1. Abra o [código do site](./index.html) no GitHub e clique em **Download raw file** para baixar o arquivo.
2. Abra o `index.html` no navegador. Você também pode usar o **Live Server** no VS Code.
3. Clique no **alto-falante** ao lado de “Horário local”. O som começa desligado.
4. Clique ou toque em uma área livre do céu. Experimente lançar fogos de lados diferentes da tela e ouvir a subida e a explosão de cada foguete.

## Três metas para 2027

Escreva uma meta em cada campo. Quando cumprir uma delas, toque no círculo ao lado do texto para marcar a conquista. Toque de novo para desmarcar.

As metas e as marcações ficam no `localStorage` do navegador. Para voltar à sua lista, use o mesmo navegador, dispositivo e endereço. Se você limpar os dados do site, a lista será apagada.

## Como funciona

Todo o projeto está em um único arquivo HTML, com CSS e JavaScript incorporados. Você pode abrir a página offline, sem instalar pacotes ou configurar uma chave de API.

| Recurso | Tecnologia |
| --- | --- |
| Contagem regressiva no horário local | JavaScript e Date |
| Foguetes, explosões e partículas | Canvas 2D |
| Assobios, explosões e estalos | Web Audio API |
| Metas e marcações salvas | localStorage |

## Sobre o projeto

Criei este site durante uma gravação para o meu canal, **Vitor Menoli**, usando o **DeepSeek V4.1 Flash 1214 Free** pelo **OpenCode** no terminal integrado do VS Code. Primeiro vieram o contador, os fogos e a lista de metas. Depois, pedi ao modelo que adicionasse o som e a opção de marcar cada meta como concluída.

[Mais projetos no GitHub](https://github.com/vitormenoli) · [Meu site](https://vitormenoli.com)
