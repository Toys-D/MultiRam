# MultiRam History: guia do usuário

[English](../en/HELP.md) · [Русский](../ru/HELP.md) · [Español](../es/HELP.md) · [Français](../fr/HELP.md) · [Deutsch](../de/HELP.md) · **Português** · [简体中文](../zh-Hans/HELP.md) · [繁體中文](../zh-Hant/HELP.md) · [Українська](../uk/HELP.md)

O MultiRam History lembra do que você copia no Mac: textos, links, código, imagens e arquivos. Depois, você abre o histórico com um atalho, encontra o que precisa e cola onde está trabalhando. Este guia trata da versão 1.9.14. ← [Voltar à página principal](../../README.pt-BR.md)

## Sumário

1. [Instalação e primeira abertura](#1-instalação-e-primeira-abertura)
2. [Permita que o MultiRam cole](#2-permita-que-o-multiram-cole)
3. [Abrir o histórico](#3-abrir-o-histórico)
4. [Colar um item](#4-colar-um-item)
5. [Busca](#5-busca)
6. [Filtros](#6-filtros)
7. [Ver um item no painel lateral](#7-ver-um-item-no-painel-lateral)
8. [Notas](#8-notas)
9. [Texto de uma imagem](#9-texto-de-uma-imagem)
10. [Itens fixados](#10-itens-fixados)
11. [Vários itens de uma vez](#11-vários-itens-de-uma-vez)
12. [Apagar itens e limpar o histórico](#12-apagar-itens-e-limpar-o-histórico)
13. [Pausar a gravação e deixar coisas fora do histórico](#13-pausar-a-gravação-e-deixar-coisas-fora-do-histórico)
14. [O ícone da barra de menus](#14-o-ícone-da-barra-de-menus)
15. [Ajustes, seção por seção](#15-ajustes-seção-por-seção)
16. [Atualizações](#16-atualizações)
17. [Atalhos de teclado](#17-atalhos-de-teclado)
18. [Perguntas e respostas](#18-perguntas-e-respostas)

## 1. Instalação e primeira abertura

1. Baixe o [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg).
2. Abra-o e arraste o **MultiRam** para a pasta **Aplicativos**.
3. Abra o MultiRam a partir de Aplicativos. O ícone do MultiRam aparece na barra de menus, no alto da tela; não há ícone no Dock nem janela principal.

**Se o macOS disser que não consegue verificar o app.** O MultiRam não está na Mac App Store, então a Apple não o notarizou, e o macOS o bloqueia na primeira abertura. Isso não diz nada de ruim sobre o app. Permita uma vez:

1. No aviso, clique em **OK** (não em “Mover para o Lixo”).
2. Abra **Ajustes do Sistema ▸ Privacidade e Segurança** e role até **Segurança**.
3. Ao lado da mensagem sobre o MultiRam, clique em **Abrir Mesmo Assim**. O botão fica lá por cerca de uma hora depois da tentativa.
4. Confirme com a sua senha ou com o Touch ID e clique em **Abrir Mesmo Assim** mais uma vez.

Ou, no Terminal, execute `xattr -dr com.apple.quarantine "/Applications/MultiRam.app"`. O macOS lembra da escolha, e as atualizações a mantêm.

**Para abrir o MultiRam junto com o Mac**, ative **Iniciar no login** em Ajustes ▸ Geral.

## 2. Permita que o MultiRam cole

O MultiRam cola pressionando ⌘V por você no app em que você estava trabalhando. O macOS só permite isso aos apps que você incluiu em uma seção especial de privacidade. Sem essa permissão, o MultiRam ainda copia o item, e você mesmo o cola com ⌘V.

1. Abra **Ajustes ▸ Geral** do MultiRam. O primeiro cartão, **Colar nos aplicativos**, mostra **Permitido** ou **Não permitido**.
2. Clique em **Permitir…**. O MultiRam abre o lugar certo nos Ajustes do Sistema:
   - macOS 27: **Ajustes do Sistema ▸ Privacidade e Segurança ▸ Controle do Dispositivo e Acesso a Dados**;
   - macOS 14–26: **Ajustes do Sistema ▸ Privacidade e Segurança ▸ Acessibilidade**.
3. Ative a chave ao lado do **MultiRam**. Se ele não estiver na lista, clique em **+**, escolha o **MultiRam** em Aplicativos e ative-o.
4. O MultiRam reinicia sozinho e começa a colar. Se o cartão mostrar **Reinício necessário**, clique em **Reiniciar**.

<img src="../../images/en/settings-general.jpg" alt="Ajustes ▸ Geral: Colar nos aplicativos, Iniciar no login, Idioma, comportamento e modo de busca" width="800">

**Depois de uma atualização a chave está ativada, mas o app não cola?** Selecione o MultiRam na lista, remova-o com **−**, adicione-o de novo com **+** e ative-o. Isso raramente é necessário: as atualizações são assinadas da mesma forma e mantêm a permissão.

## 3. Abrir o histórico

- Pressione **Option + V** (⌥V). A janela do histórico abre junto ao cursor.
- Em um **campo de senha**, o macOS bloqueia atalhos que usam só Option. Neles, pressione **Control + Option + V** (⌃⌥V). Enquanto o ⌥V está bloqueado, um pequeno cadeado aparece no ícone da barra de menus e, por alguns segundos, um aviso abaixo dele diz qual app ativou a entrada segura.
- Ou clique no **ícone do MultiRam** na barra de menus e escolha **Mostrar Histórico**.
- **Escolha rápida:** mantenha Option pressionada e aperte V várias vezes para descer pela lista; solte Option para colar o item selecionado.

Os dois atalhos podem ser alterados em Ajustes ▸ Atalhos. O lugar onde a janela abre (junto ao cursor, junto ao ícone da barra de menus, no centro da janela ou da tela, ou onde você a deixou) é escolhido em Ajustes ▸ Janela do Histórico. A janela nunca sai da tela.

<img src="../../images/en/popup.jpg" alt="A janela do histórico: campo de busca e filtros no alto, itens fixados e depois as cópias mais recentes" width="700">

O que você vê, de cima para baixo:

- o **campo de busca** e o botão da **lixeira**, que limpa o histórico;
- os **filtros**: Tudo, Texto, Imagens, Arquivos;
- os itens **fixados**, com um leve tom de cor;
- todo o resto, com a cópia mais recente no topo. Os textos mostram até quatro linhas; as imagens, uma miniatura; os arquivos, o caminho deles.

À direita de cada linha ficam os botões dela: **texto da imagem** (só para imagens), o botão de **fixar** e a **seta ▸**, que abre o painel lateral. Um item com nota também tem **ⓘ**.

Para fechar a janela, pressione **Esc** ou clique em qualquer lugar fora dela.

## 4. Colar um item

1. Abra o histórico.
2. Clique no item ou selecione-o com ↑/↓ e pressione **Return**.
3. A janela fecha, e o item é colado no app em que você estava trabalhando.

Com teclas modificadoras:

- **⌥ + clique ou ⌥Return** só copia o item; cole-o você mesmo com ⌘V.
- **⇧⌘ + clique ou ⇧⌘Return** cola o item **sem formatação** (texto simples, sem fontes nem cores).
- **⌘ + a letra de um item fixado** cola esse item na hora (veja [Itens fixados](#10-itens-fixados)).

Você pode inverter esses papéis em Ajustes ▸ Geral ▸ Comportamento: desative **Colar automaticamente** para que um clique só copie, ou ative **Colar sem formatação** para colar sempre texto simples.

Se nada for colado, veja [Permita que o MultiRam cole](#2-permita-que-o-multiram-cole).

## 5. Busca

É só começar a digitar assim que a janela abrir: o texto vai para o campo de busca, e a lista fica só com os itens correspondentes.

<img src="../../images/en/search.jpg" alt="Busca: as correspondências ficam destacadas nos itens encontrados" width="700">

- A busca percorre o **texto inteiro** de cada item (até 100.000 caracteres), não só as linhas visíveis. Se a palavra estiver mais abaixo do que a linha mostra, o item é encontrado sem destaque.
- Ela também percorre as **notas**.
- Maiúsculas e minúsculas não fazem diferença e, em russo, «ё» e «е» contam como a mesma letra.
- O texto reconhecido em imagens também entra na busca, então uma captura de tela pode ser encontrada pelas palavras que aparecem nela.
- Para limpar a busca, apague o texto dela. **Esc** fecha a janela.

**Modos de busca** (Ajustes ▸ Geral ▸ Busca):

| Modo | O que encontra |
|---|---|
| **Exata** | o texto exatamente como foi digitado, em qualquer parte do item. É o padrão. |
| **Aproximada** | resultados parecidos, mesmo com um erro de digitação ou letras faltando. Neste modo, as notas não entram na busca. |
| **Expressões regulares** | um padrão, por exemplo `^https?://` para links ou `\d{4}` para quatro dígitos seguidos. |
| **Mista** | primeiro a exata, depois as expressões regulares e por fim a aproximada, até encontrar algo. |

O jeito de destacar as correspondências (negrito, cor, itálico ou sublinhado) é escolhido em Ajustes ▸ Janela do Histórico.

## 6. Filtros

Os botões acima da lista mostram só um tipo de item:

- **Tudo**: tudo;
- **Texto**: textos, links e código;
- **Imagens**: imagens e capturas de tela;
- **Arquivos**: arquivos copiados no Finder.

<img src="../../images/en/images.jpg" alt="O filtro Imagens: só as imagens aparecem na lista" width="700">

Os filtros valem também para os itens fixados e funcionam junto com a busca. Quando a janela fecha, o filtro volta para Tudo.

Se ainda não houver nada daquele tipo, o filtro avisa, por exemplo: **Ainda não há arquivos no histórico**. A janela mantém o tamanho enquanto você troca de filtro, então o cabeçalho e os botões continuam sob o mouse.

<img src="../../images/en/empty-filter.jpg" alt="Um filtro vazio: Ainda não há arquivos no histórico" width="700">

## 7. Ver um item no painel lateral

Na lista, textos longos são cortados em quatro linhas e as imagens ficam pequenas. Para ver o item inteiro:

- pressione **Espaço** (com o campo de busca vazio) ou **⌘Y**, ou
- clique na **seta ▸** na borda direita da linha.

O painel lateral abre ao lado da lista, com o texto inteiro ou a imagem no tamanho original. Pressione Espaço, ⌘Y ou a seta (agora ◂) de novo para fechá-lo.

<img src="../../images/en/preview.jpg" alt="O painel lateral com uma imagem e os botões dos apps que podem abri-la" width="900">

- **O painel acompanha a seleção.** Mova-se com ↑/↓, Home/End ou Shift+setas, e ele mostra cada item a que você chega. Quando você digita uma busca, ele pula para o primeiro resultado.
- **O mouse não muda o que ele mostra.** Passar o ponteiro por outras linhas deixa o painel como está, então você chega até ele sem problemas.
- **A janela fica estável.** O painel mantém a largura com que abriu; cada item se ajusta a ela.

**Abrir uma imagem em outro app.** Abaixo de uma imagem há botões para os editores e visualizadores encontrados no seu Mac: primeiro o seu app padrão, depois os que você usou recentemente (Pré-Visualização, Photoshop, Illustrator e outros). O menu **Mais** lista os outros editores, todos os apps adequados, **Outro Aplicativo…** para escolher qualquer app e **Mostrar no Finder**. O app recebe uma cópia da imagem só para leitura, com os bytes originais; a cópia é apagada depois de um dia e quando o histórico é limpo.

## 8. Notas

Uma nota é um texto seu ligado a um item: por que você o guardou, de onde ele veio, o que fazer com ele. Ela é útil para senhas de redes Wi-Fi, comandos, endereços e capturas de tela que depois ficam difíceis de distinguir.

**Escrever uma nota**

1. Abra o item no painel lateral (Espaço, ⌘Y ou a seta ▸). Todo item tem a seta, até um curto, de uma linha só.
2. Clique no campo **Nota…**, na parte de baixo do painel.
3. Digite. A nota se salva sozinha enquanto você digita.
4. Pressione **Return** ou **Esc** para terminar. A janela continua aberta e nada é colado. Para uma nova linha na nota, pressione **⇧Return**.

<img src="../../images/en/note.jpg" alt="Uma nota digitada no campo Nota… abaixo de uma lista de tarefas" width="900">

**Ler uma nota**

Um item com nota mostra **ⓘ** na linha. Clique nele ou deixe o ponteiro sobre ele: a nota aparece em um pequeno balão, sem abrir o painel lateral. Afaste o ponteiro, e o balão some.

<img src="../../images/en/note-popover.jpg" alt="O ⓘ na linha mostra a nota em um balão" width="700">

**É bom saber**

- A busca encontra os itens pelas notas (em todos os modos, menos no aproximado).
- A nota **não é colada** com o item: você recebe exatamente o que copiou.
- Se você copiar o mesmo texto de novo, o item mantém a nota.
- Para mudar uma nota, abra o painel e edite-a; para removê-la, apague o texto dela. Quando um item é apagado, a nota vai junto.

## 9. Texto de uma imagem

O MultiRam consegue ler o texto de uma imagem: uma captura de tela de um erro, a foto de um documento, uma linha de um terminal.

1. Encontre a imagem no histórico (o filtro **Imagens** ajuda).
2. Clique no **botão de texto**, à esquerda do botão de fixar, na linha dela.
3. Quando aparecer uma **marca de seleção**, o texto já está na Área de Transferência e no histórico, como um novo item. Cole-o onde quiser com ⌘V.

<img src="../../images/en/ocr.jpg" alt="O texto reconhecido é copiado e aparece como um novo item no topo" width="700">

O que o botão mostra:

| Ícone | Significado |
|---|---|
| um indicador girando | o texto está sendo reconhecido |
| uma marca de seleção | pronto: o texto foi copiado |
| um ícone de texto com um pequeno x | nenhum texto encontrado na imagem |
| uma **ampulheta** | o macOS ainda está carregando os modelos de reconhecimento: veja abaixo |

**A ampulheta.** Depois de uma atualização do MultiRam ou do macOS, o sistema prepara uma vez os modelos de reconhecimento de texto; isso leva até um minuto depois que o MultiRam abre. Se você clicar no botão nesse período, ele mostra uma ampulheta com a dica *Carregando os modelos de reconhecimento…* e espera; quando os modelos ficam prontos, ele reconhece o texto sozinho. Depois disso, o reconhecimento leva uma fração de segundo. Se o macOS apagar os modelos do cache, o MultiRam os restaura da própria cópia, sem espera.

É bom saber:

- O reconhecimento acontece **no seu Mac**, sem internet. Nada é enviado para lugar nenhum.
- O idioma é identificado automaticamente: alfabeto latino, cirílico, chinês e outras escritas compatíveis com o macOS.
- As linhas saem na ordem de leitura, e símbolos como `@`, `/` ou `_` são mantidos como estão, então código e comandos de terminal continuam utilizáveis.
- Imagens pequenas e **estreitas**, como uma única linha copiada de um terminal, são ampliadas antes do reconhecimento, para que as letras pequenas sejam lidas com mais precisão.
- Combinações de letras sem sentido em uma fonte monoespaçada ainda podem sair com erros: confira uma senha antes de usá-la.

## 10. Itens fixados

Fixe o que você cola com frequência: um endereço, uma assinatura, uma resposta pronta. Os itens fixados ficam no topo (ou embaixo, se você preferir), nunca são apagados automaticamente e têm um leve tom de cor.

- **Fixar ou desafixar:** clique no botão de **fixar** na linha ou selecione o item e pressione **⌥P**.
- **Colar um item fixado na hora:** cada item fixado ganha uma letra; na janela do histórico, pressione **⌘ + essa letra**.
- **Mudar o título, a letra ou o texto:** Ajustes ▸ Itens fixados. Clique duas vezes em uma célula, digite o novo valor e pressione Return. Só texto simples pode ser editado; em imagens e arquivos, o conteúdo fica como está.

<img src="../../images/en/settings-pins.jpg" alt="Ajustes ▸ Itens fixados: a tecla, o título e o conteúdo de cada item fixado" width="800">

A posição dos itens fixados e a cor do tom deles são definidas em Ajustes ▸ Janela do Histórico.

## 11. Vários itens de uma vez

Vários itens de texto podem ser colados como um único bloco, um item por linha: por exemplo, um nome, um telefone e um endereço copiados separadamente.

**Selecionar um intervalo com Shift-clique**

1. Dê **Shift-clique** no primeiro item. Só esse item é selecionado; ele vira o ponto de partida.
2. Dê **Shift-clique** em outro item, acima ou abaixo. Tudo o que estiver entre eles é selecionado e numerado de cima para baixo.
3. Pressione **Return**: o texto deles é colado em um único bloco.

<img src="../../images/en/merge.jpg" alt="Três itens selecionados com Shift-clique, numerados 1, 2 e 3" width="700">

**Outras formas**

- **⌘-clique** adiciona ou remove itens avulsos, em qualquer ordem; os números mostram a ordem em que serão colados.
- **Shift + ↑/↓** amplia a seleção a partir do item atual.
- Um intervalo começado com ⌘-clique ou Shift+setas pode ser continuado com Shift-clique.

O Shift-clique não cola nem fecha a janela. Imagens e arquivos na seleção são ignorados ao colar.

## 12. Apagar itens e limpar o histórico

- **Apagar um item:** selecione-o e pressione **⌥⌫** (Option + Delete).
- **Limpar o histórico:** clique no botão da **lixeira** ao lado do campo de busca e confirme. Os itens fixados ficam. Mantenha **⇧** pressionada ao clicar para limpar tudo, inclusive os itens fixados.
- **Limpar automaticamente:** Ajustes ▸ Armazenamento ▸ **Manter itens**: Para sempre, 1 dia, 1 semana, 1 mês, 3 meses ou 1 ano. Os itens não fixados mais antigos são apagados ao abrir o app, a cada hora e quando você muda esse ajuste.
- **Limpar ao encerrar:** Ajustes ▸ Privacidade ▸ **Limpar histórico ao encerrar**. **Limpar também a Área de Transferência do sistema** esvazia também a Área de Transferência atual quando o histórico é limpo.

Não dá para desfazer a exclusão.

## 13. Pausar a gravação e deixar coisas fora do histórico

**Pausar.** Dê **⌥-clique** (Option-clique) no ícone do MultiRam na barra de menus: a gravação para até você dar ⌥-clique de novo. **⌥⇧-clique** ignora só a próxima cópia, o que é prático antes de copiar uma senha.

**Exceções** (Ajustes ▸ Ignorar), para o que nunca deve ser gravado:

- **Aplicativos:** as cópias feitas nos apps da lista são ignoradas. Ou ative **Ignorar todos os aplicativos exceto os listados**.
- **Tipos de cópia:** alguns apps, entre eles os gerenciadores de senhas, marcam as cópias deles com tipos especiais. Alguns já vêm na lista; você pode adicionar os seus ou clicar em **Redefinir**.
- **Expressões regulares:** textos que correspondem a um padrão não são gravados, por exemplo números de cartão.

**Escolha o que guardar** em Ajustes ▸ Armazenamento ▸ **Salvar**: Arquivos, Imagens, Texto.

Seu histórico fica guardado só no seu Mac e nunca é enviado para lugar nenhum.

## 14. O ícone da barra de menus

Clique no ícone do MultiRam na barra de menus para abrir o menu dele:

- **Mostrar Histórico**: abre a janela do histórico;
- **Ajustes…** (⌘,);
- **Ajuda** (⌘?): abre Ajustes ▸ Ajuda;
- **Buscar Atualizações…**: pergunta ao GitHub se há uma versão nova. Se houver, uma janela oferece **Atualizar**; se não houver, ela diz que você tem a versão mais recente;
- **Sobre**, **Encerrar**.

<img src="../../images/en/menu.jpg" alt="O menu do ícone do MultiRam na barra de menus" width="500">

O ⌥-clique pausa a gravação (veja acima). Um pequeno cadeado no ícone indica que a entrada segura está ativada e que o ⌥V está bloqueado; use ⌃⌥V ou clique no ícone. A aparência do ícone, ou a opção de escondê-lo, é definida em Ajustes ▸ Barra de Menus.

## 15. Ajustes, seção por seção

Abra os Ajustes com **⌘,** na janela do histórico ou pelo ícone da barra de menus ▸ **Ajustes…**. As seções ficam à esquerda; o campo de **busca** acima delas encontra uma seção pelo nome de qualquer ajuste que ela tenha. As mudanças valem na hora.

### Geral

<img src="../../images/en/settings-general.jpg" alt="Ajustes ▸ Geral" width="800">

- **Colar nos aplicativos:** se o MultiRam pode colar, com um botão para permitir ([detalhes](#2-permita-que-o-multiram-cole)).
- **Iniciar no login.**
- **Idioma:** Igual ao macOS ou um dos nove idiomas. O novo idioma vale depois de reiniciar o app; clique em **Reiniciar agora**.
- **Comportamento:** **Colar automaticamente** e **Colar sem formatação**. A nota abaixo deles mostra qual tecla modificadora copia, cola ou cola sem formatação.
- **Busca:** Exata, Aproximada, Expressões regulares ou Mista ([Busca](#5-busca)).
- **Notificações e sons:** abre os ajustes do macOS para as notificações do MultiRam.

### Atalhos

<img src="../../images/en/settings-shortcuts.jpg" alt="Ajustes ▸ Atalhos" width="800">

- **Abrir:** abre o histórico; ⌥V por padrão.
- **Alternativo:** um segundo atalho que funciona também em campos de senha; ⌃⌥V por padrão.
- **Fixar:** ⌥P. **Apagar:** ⌥⌫.

Clique em um campo e pressione a nova combinação. Um atalho só com ⌥ mostra um aviso, porque não vai funcionar em campos de senha.

### Janela do Histórico

<img src="../../images/en/settings.jpg" alt="Ajustes ▸ Janela do Histórico" width="800">

- **Pop-up em:** Cursor, Ícone do menu, Centro da janela, Centro da tela ou Última posição (com **Redefinir posição**), e em qual tela.
- **Fixar em:** Topo ou Final.
- **Altura da imagem:** a altura das miniaturas das imagens na lista.
- **Destacar resultados:** Negrito, Cor, Itálico ou Sublinhado.
- **Mostrar campo de busca:** Sempre ou só Durante a busca. **Mostrar título antes do campo de busca.**
- **Mostrar ícones de aplicativos:** o ícone do app de onde cada item foi copiado.
- **Mostrar símbolos especiais:** quebras de linha, tabulações e espaços no início e no fim aparecem como ⏎, ⇥ e ·.
- **Destacar itens fixados:** o tom das linhas fixadas; o botão de seta volta à cor do logotipo.

### Barra de Menus

<img src="../../images/en/settings-menu-bar.jpg" alt="Ajustes ▸ Barra de Menus" width="800">

- **Mostrar ícone do menu:** a aparência do ícone ou nenhum ícone. Com o ícone escondido, abra o histórico pelo atalho e os Ajustes com ⌘, dentro dele.
- **Mostrar cópia recente ao lado do ícone do menu.**

### Armazenamento

<img src="../../images/en/settings-storage.jpg" alt="Ajustes ▸ Armazenamento" width="800">

- **Salvar:** Arquivos, Imagens, Texto: que tipos de cópia guardar.
- **Tamanho:** quantos itens guardar e quanto espaço o histórico ocupa agora.
- **Ordenar por:** data da última cópia, data da primeira cópia ou número de cópias.
- **Manter itens:** Para sempre ou de 1 dia a 1 ano; os itens não fixados mais antigos são apagados automaticamente.
- **Economizar memória:** imagens e textos ficam no disco e são lidos quando necessário, então o MultiRam ocupa menos memória. Mais útil com centenas de itens. Desativado por padrão.

### Itens fixados

Uma tabela com os itens fixados: **Tecla** (a letra para ⌘ + letra), **Título** e **Conteúdo**. Clique duas vezes em uma célula para editá-la ([Itens fixados](#10-itens-fixados)).

### Ignorar

<img src="../../images/en/settings-ignore.jpg" alt="Ajustes ▸ Ignorar" width="800">

Três abas: **Aplicativos**, **Tipos de cópia**, **Expressões regulares** ([detalhes](#13-pausar-a-gravação-e-deixar-coisas-fora-do-histórico)).

### Privacidade

<img src="../../images/en/settings-privacy.jpg" alt="Ajustes ▸ Privacidade" width="800">

- **Desativar:** pausa a gravação. Os comandos abaixo fazem o mesmo a partir de um script: `defaults write local.multiram.MultiRam ignoreEvents true` pausa, `false` retoma; `ignoreOnlyNextEvent true` ignora uma cópia.
- **Limpar histórico ao encerrar** e **Limpar também a Área de Transferência do sistema.**

### Atualizações

<img src="../../images/en/settings-updates.jpg" alt="Ajustes ▸ Atualizações" width="800">

- A versão e o build instalados e **Última verificação** com a hora da última verificação. **Verificar agora** consulta o GitHub na hora.
- Quando sai uma nova versão: **MultiRam … disponível**, com **Novidades** (a página da versão) e **Atualizar**. Durante o processo, a seção mostra **Baixando… %**, **Verificando o download…** e **Instalando…**; depois, o MultiRam reinicia na nova versão.
- Se algo falhar: **A atualização não foi instalada**, o motivo e **Abrir a página da versão**. Se a nova versão já estiver no lugar, mas o MultiRam não tiver conseguido reiniciar: **Reiniciar o MultiRam**.
- **Verificar atualizações automaticamente:** uma vez por dia.
- **Instalar atualizações automaticamente** (ativado por padrão): depois da verificação diária, o MultiRam instala a nova versão sozinho, só enquanto a janela do histórico está fechada.

Mais em [Atualizações](#16-atualizações).

### Ajuda

Nove temas curtos sobre as tarefas principais; o ícone da barra de menus ▸ Ajuda (⌘?) abre esta seção.

<img src="../../images/en/help.jpg" alt="Ajustes ▸ Ajuda" width="800">

### Sobre

A versão, o desenvolvedor, a licença, links para o repositório e para as versões, contato e o cartão de apoio.

<img src="../../images/en/about.jpg" alt="Ajustes ▸ Sobre" width="800">

## 16. Atualizações

Uma vez por dia, o MultiRam consulta o GitHub para saber o número da versão mais recente. Só o número da versão é consultado; seu histórico nunca sai do seu Mac. Para verificar agora mesmo, clique no ícone do MultiRam na barra de menus e escolha **Buscar Atualizações…**, ou abra Ajustes ▸ Atualizações e clique em **Verificar agora**. Para parar a verificação diária, desative **Verificar atualizações automaticamente**.

**Instalar uma atualização.** Abra Ajustes ▸ Atualizações e clique em **Atualizar**. Quando a verificação diária encontra uma nova versão, uma janela também oferece **Atualizar**, **Mais Tarde** e **Ignorar Esta Versão**; **Atualizar** abre Ajustes ▸ Atualizações, onde você acompanha o progresso. O MultiRam baixa a nova versão, verifica-a, coloca-a no lugar da antiga e reinicia. O histórico, as notas, os ajustes e a permissão para colar são mantidos.

**Automaticamente.** Com **Instalar atualizações automaticamente** ativado (vem ativado por padrão), o MultiRam faz tudo isso sozinho depois da verificação diária. Ele espera até a janela do histórico ser fechada, então nunca reinicia enquanto você o está usando. Uma falha que só se repetiria (o MultiRam não consegue gravar na própria pasta, a nova versão tem outra assinatura, o build é o mesmo) fica registrada para aquela versão, e o MultiRam não a baixa de novo todo dia.

**Como o MultiRam verifica uma atualização.** Ele baixa `MultiRam-<versão>.app.zip` e `SHA256SUMS.txt` da versão no GitHub e compara a soma de verificação SHA-256. Depois, um pequeno auxiliar embutido no MultiRam, o `MultiRamUpdater`, só instala o novo app se ele estiver assinado com o mesmo certificado, tiver o mesmo identificador e um número de build maior. Ele substitui apenas o MultiRam.app do qual faz parte.

**À mão.** Se não for possível instalar uma atualização, Ajustes ▸ Atualizações explica o motivo e oferece **Abrir a página da versão**. Baixe o MultiRam.dmg lá, abra-o e arraste o MultiRam para Aplicativos, substituindo o antigo.

**Vindo da 1.9.7 ou de uma versão anterior.** Essas versões não conseguem se atualizar sozinhas: instale a 1.9.8 pelo DMG uma vez. Daí em diante, as atualizações chegam pelo próprio app.

## 17. Atalhos de teclado

**Em qualquer lugar do Mac**

| Teclas | Ação |
|---|---|
| ⌥V | abrir o histórico (pode ser alterado) |
| ⌃⌥V | abrir o histórico, também em campos de senha (pode ser alterado) |
| ⌥V e, mantendo ⌥ pressionada, V de novo | descer pela lista; solte ⌥ para colar |

**Na janela do histórico**

| Teclas | Ação |
|---|---|
| digitar | buscar |
| ↑ / ↓ | item anterior / seguinte |
| ⌘↑ / ⌘↓, Home / End | primeiro / último item |
| Return ou clique | colar |
| ⌥Return ou ⌥-clique | só copiar |
| ⇧⌘Return ou ⇧⌘-clique | colar sem formatação |
| ⌘ + letra | colar o item fixado com essa letra |
| Espaço (busca vazia) ou ⌘Y | abrir ou fechar o painel lateral |
| Shift + ↑ / ↓ | selecionar vários itens |
| Shift-clique, ⌘-clique | selecionar um intervalo, adicionar ou remover um item |
| ⌥P | fixar ou desafixar |
| ⌥⌫ | apagar o item |
| ⌘, | Ajustes |
| Esc | fechar a janela |

**Em uma nota:** Return ou Esc encerram a nota, ⇧Return começa uma nova linha.

**O ícone da barra de menus:** clique para abrir o menu, ⌥-clique para pausar ou retomar a gravação, ⌥⇧-clique para ignorar a próxima cópia.

## 18. Perguntas e respostas

**Option + V não abre o histórico.**
Se o cursor estiver em um campo de senha, o macOS bloqueia atalhos só com Option: use ⌃⌥V ou clique no ícone. Caso contrário, verifique se outro app não usa ⌥V e se o atalho está definido em Ajustes ▸ Atalhos.

**O item é selecionado, mas nada é colado.**
O MultiRam precisa da permissão para colar ([seção 2](#2-permita-que-o-multiram-cole)). Até lá, o item é copiado, e ⌘V o cola.

**Onde meu histórico fica guardado? Ele é enviado para algum lugar?**
Só no seu Mac, dentro do contêiner do próprio MultiRam. A única consulta pela rede é a verificação diária do número da versão mais recente no GitHub, e você pode desativá-la.

**Como deixar as senhas fora do histórico?**
A maioria dos gerenciadores de senhas marca as cópias, e o MultiRam as ignora (Ajustes ▸ Ignorar ▸ Tipos de cópia). Você também pode adicionar o app em Ajustes ▸ Ignorar ▸ Aplicativos ou dar ⌥⇧-clique no ícone antes de copiar, para ignorar uma cópia.

**O botão de texto mostra uma ampulheta.**
O macOS está preparando os modelos de reconhecimento; isso acontece uma vez depois de uma atualização do MultiRam ou do macOS e leva até um minuto. O reconhecimento continua sozinho.

**O texto reconhecido tem erros.**
Se puder, use uma imagem maior ou mais nítida. Combinações aleatórias de letras (senhas, chaves) em fonte monoespaçada são as mais difíceis; confira-as.

**Dá para colar a nota junto com o item?**
Não. A nota é só para você; o item é colado exatamente como foi copiado.

**Como mudar o idioma?**
Ajustes ▸ Geral ▸ Idioma e depois **Reiniciar agora**.

**Como remover o MultiRam?**
Encerre-o (ícone da barra de menus ▸ Encerrar) e mova o MultiRam de Aplicativos para o Lixo. Para remover também o histórico, apague a pasta `~/Library/Containers/local.multiram.MultiRam`.

**Encontrei um bug ou tenho uma ideia.**
Escreva para **[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)** ou abra uma [issue](https://github.com/Toys-D/MultiRam/issues).

---

O MultiRam History é gratuito. Se ele ajuda você, você pode [apoiá-lo via PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD). ← [Voltar à página principal](../../README.pt-BR.md)
