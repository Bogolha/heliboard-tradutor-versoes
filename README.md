# HeliBoard Tradutor — versões

Canal público de versões do **HeliBoard Tradutor**, um fork pessoal do
[HeliBoard](https://github.com/HeliBorg/HeliBoard) com um botão **Traduzir**
incorporado no teclado: escreves, tocas em Traduzir e o texto é substituído
pela tradução antes de enviares. Pressão longa no botão inverte a direção
(PT → EN ⇄ EN → PT).

A tradução é feita **no próprio telemóvel** com o ML Kit da Google: o texto
não é enviado para traduzir. Na primeira utilização são descarregados os
modelos de língua (cerca de 30 MB cada); depois funciona offline. O ML Kit
pode enviar à Google métricas de diagnóstico/utilização, sem o conteúdo.

Instala **ao lado** do HeliBoard oficial, sem o substituir. As definições
podem ser importadas do oficial por cópia de segurança/restauro.

## Descarregar

A versão mais recente está em [`releases/`](releases/) e o ficheiro
[`version.json`](version.json) indica a versão atual — é o que a verificação
de atualizações dentro da app lê (Definições > Sobre).

## Código-fonte e licença

O HeliBoard é software livre (GPL-3.0). Junto a cada APK em `releases/`
está o código-fonte correspondente dessa versão (`*-source.zip`).
