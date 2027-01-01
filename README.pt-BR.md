# MultiRam History

[![Latest release](https://img.shields.io/github/v/release/Toys-D/MultiRam?label=release)](https://github.com/Toys-D/MultiRam/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-informational)
![Intel and Apple Silicon](https://img.shields.io/badge/Intel%20%26%20Apple%20Silicon-universal-informational)
[![Downloads](https://img.shields.io/github/downloads/Toys-D/MultiRam/total?color=informational)](https://github.com/Toys-D/MultiRam/releases)
[![License: freeware](https://img.shields.io/badge/license-freeware-green)](LICENSE)
[![Languages: 9](https://img.shields.io/badge/languages-9-informational)](#idiomas-disponíveis)

[English](README.md) · [Русский](README.md#по-русски) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md) · [Українська](README.uk.md)

Um gerenciador de histórico da Área de Transferência para macOS. O MultiRam guarda os textos, as imagens e os arquivos que você copia, encontra qualquer um deles em um segundo e cola de volta onde você está trabalhando.

**[Baixar MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)** · macOS 14 ou posterior · Intel e Apple Silicon · 9 idiomas · gratuito · **[Guia do usuário](docs/pt-BR/HELP.md)**

<img src="images/pt-BR/banner.jpg" alt="MultiRam History: seu histórico da área de transferência, sempre à mão">

<img src="images/en/popup.jpg" alt="A janela do histórico: itens fixados no topo; abaixo, texto, links, arquivos e imagens">

| | |
|:---:|:---:|
| <img src="images/en/images.jpg" alt="O filtro Imagens mostra só as imagens"> | <img src="images/en/preview.jpg" alt="O painel lateral mostra a imagem inteira, com botões para abri-la em outros apps"> |
| **Filtros:** só texto, só imagens ou só arquivos | **Pré-visualização:** Espaço ou ⌘Y mostra o item inteiro |
| <img src="images/en/note.jpg" alt="Uma nota digitada abaixo de uma lista de tarefas no painel lateral"> | <img src="images/en/note-popover.jpg" alt="O ⓘ em uma linha mostra a nota em um pequeno balão"> |
| **Notas:** escreva algumas palavras sobre qualquer item | **ⓘ** mostra a nota sem abrir o painel |
| <img src="images/en/ocr.jpg" alt="O texto reconhecido em uma imagem é copiado e aparece como um novo item"> | <img src="images/en/merge.jpg" alt="Três itens selecionados, numerados na ordem em que serão colados"> |
| **Texto de uma imagem:** um clique, sem internet | **Colar vários como um só:** Shift-clique, ⌘-clique ou Shift+↑/↓ |

## Sempre à mão

Pressione **Option + V** e o histórico abre bem ao lado do cursor. Digite para buscar, pressione **Return** para colar o item no app em que você estava trabalhando ou pressione **Espaço** para vê-lo por inteiro. Em um campo de senha, onde o macOS bloqueia os atalhos só com Option, **Control + Option + V** abre o histórico do mesmo jeito.

Primeira vez por aqui? O **[guia do usuário](docs/pt-BR/HELP.md)** explica tudo passo a passo, com imagens.

## Novidades da versão 1.9.14

- **Chega de saltos de memória ao copiar.** Toda vez que você copiava um texto, abria o histórico ou digitava na busca, o MultiRam ocupava de 250 a 280 MB a mais por um ou dois segundos. Agora são de 2 a 20 MB (medido em um Mac com M1 e macOS 27). No macOS 26, essa parte funciona como antes.
- **Uma cópia repetida não fica mais na memória.** Antes, tudo o que você copiava de novo ou colava do histórico ficava na memória até você encerrar o MultiRam. Uma imagem copiada de novo não é mais lida outra vez em busca de texto; uma imagem nova ainda ocupa cerca de 200 MB por um instante, enquanto o MultiRam lê o texto contido nela.

Na versão 1.9.13:

- **A janela de ajustes não é mais cortada à esquerda.** Em uma janela estreita, **Ajustes ▸ Ignorar** em russo empurrava a lista de seções para fora da janela. Agora todas as seções cabem.

Na versão 1.9.12:

- **O MultiRam ocupa menos memória.** Com um histórico de 56 itens: cerca de 40 MB em vez de 90 MB. A memória liberada volta para o macOS, os modelos de reconhecimento de texto só são carregados quando você clica no botão de texto, e a janela de ajustes é descarregada ao ser fechada.
- **Economizar memória.** Uma nova opção em **Ajustes ▸ Armazenamento** deixa imagens e textos só no disco e os lê quando necessário. Ajuda mais com um histórico de centenas de itens. Desativada por padrão.

Na versão 1.9.11:

- **Atualização pela barra de menus.** Clique no ícone do MultiRam na barra de menus e escolha **Buscar Atualizações…**. Se houver uma versão nova, uma janela oferece **Atualizar**; se não houver, ela diz que você tem a versão mais recente.
- **Chega de longa espera no reconhecimento de texto.** O macOS às vezes apaga o modelo de reconhecimento de texto já preparado. Agora o MultiRam guarda uma cópia reserva (cerca de 200 KB) e a restaura na hora, em vez de mostrar uma ampulheta por meio minuto.

Na versão 1.9.10:

- **O botão de texto se recupera sozinho.** Enquanto o MultiRam está aberto, o macOS às vezes apaga do cache o modelo de reconhecimento de texto já preparado. O botão então respondia que não havia texto em nenhuma imagem até o MultiRam ser reiniciado. Agora o MultiRam carrega o modelo de novo e lê o texto: o botão mostra uma ampulheta por até um minuto e, depois disso, o reconhecimento volta a ser instantâneo.

Nas versões 1.9.8 e 1.9.9:

A 1.9.9 não muda nada visível: é a primeira versão que a 1.9.8 instala pelo próprio app.

- **As atualizações são instaladas pelo próprio app.** A nova seção **Atualizações** dos Ajustes mostra a versão instalada e quando o MultiRam verificou pela última vez se havia uma nova. Quando sai uma nova versão, **Atualizar** baixa a versão, verifica-a e a coloca no lugar da antiga, e o MultiRam reinicia já na versão nova. O histórico, as notas, os ajustes e a permissão para colar são mantidos.
- **Instalação automática.** Com **Instalar atualizações automaticamente** ativado (vem ativado por padrão), o MultiRam instala a nova versão sozinho depois da verificação diária, mas só enquanto a janela do histórico está fechada, então ele nunca reinicia enquanto você o está usando.
- **Verificada antes de ser instalada.** O MultiRam baixa do GitHub o arquivo da versão e a soma de verificação SHA-256 dele e compara os dois. Depois, um pequeno auxiliar embutido só instala o novo app se ele estiver assinado com o mesmo certificado, tiver o mesmo identificador e um número de build maior, e substitui apenas o MultiRam.app do qual faz parte.
- **A 1.9.8 é a última versão a ser instalada à mão.** As versões 1.9.7 e anteriores não conseguem se atualizar sozinhas, então baixe o [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg) mais uma vez. A partir da 1.9.8, as novas versões chegam pelo próprio app.

Na versão 1.9.7:

- **Traduções revisadas.** As oito traduções foram revisadas com base no texto em inglês: erros de digitação, sentidos errados e termos misturados foram corrigidos, e os nomes seguem os do macOS em cada idioma.

Na versão 1.9.6:

- **A seta ▸ em todas as linhas.** Agora todo item do histórico tem a seta que abre o painel lateral, então até um item curto, de uma linha só, pode ganhar uma nota com um clique.

A versão 1.9.5 trouxe as notas:

- **Notas nos itens.** Na parte de baixo do painel lateral, todo item tem um campo **Nota…**. Escreva por que você o guardou, de onde ele veio ou o que fazer com ele. A nota se salva sozinha; **Return** ou **Esc** a encerram, **⇧Return** começa uma nova linha.
- **ⓘ na linha.** Um item com nota mostra **ⓘ** ao lado do botão de fixar. Clique nele ou deixe o ponteiro sobre ele, e a nota aparece em um pequeno balão; o painel lateral continua fechado.
- **A busca também encontra as notas** (em todos os modos, menos no aproximado). A nota nunca é colada com o item, continua lá quando você copia o mesmo texto de novo e é apagada junto com o item.
- **Uma pré-visualização mais estável.** Quando o painel lateral acompanha as setas do teclado, a janela mantém a largura, então o cabeçalho e os filtros ficam no lugar.

Antes, na 1.9.x:

- **A pré-visualização acompanha a seleção.** Com o painel lateral aberto, ↑/↓, Home/End e Shift+setas mostram cada item à medida que você chega nele; uma busca leva o painel ao primeiro resultado. Passar o mouse sobre outras linhas não muda o que ele mostra, então você chega ao painel sem problemas.
- **A janela não pula mais.** Um filtro não encolhe nem estica mais a janela enquanto ela está aberta. Um filtro sem nada dentro avisa: *Ainda não há arquivos no histórico* (e o mesmo vale para texto e imagens).
- **Uma ampulheta na primeira vez.** Por até um minuto depois de o app abrir, o macOS ainda está carregando os modelos de reconhecimento de texto. Nesse período, o botão de texto mostra uma ampulheta com uma dica e passa ao reconhecimento sozinho quando os modelos ficam prontos.
- **Texto de imagens estreitas.** Uma única linha copiada como imagem (de um terminal, por exemplo, com 1200 × 62 pixels) é ampliada antes do reconhecimento, para que letras pequenas, inclusive em cirílico, saiam certas.
- **Ajuda dentro do app:** Ajustes ▸ Ajuda ou o ícone da barra de menus ▸ Ajuda (⌘?).

Todas as versões e mudanças: [Releases](https://github.com/Toys-D/MultiRam/releases).

## O que ele faz

- **Lembra de tudo o que você copia:** texto, código, links, imagens e arquivos, até o número de itens que você escolher. Em Ajustes ▸ Armazenamento você escolhe quais deles guardar e por quanto tempo.
- **Cola por você.** Escolha um item e ele vai parar no app em que você estava trabalhando; a formatação pode ser removida no caminho.
- **Busca** no texto inteiro de cada item e na nota dele, sem diferenciar maiúsculas e minúsculas; em russo, «ё» e «е» contam como a mesma letra. Quatro modos de busca: exata, aproximada, expressões regulares e mista; as correspondências ficam destacadas.
- **Filtros** acima da lista: Tudo, Texto, Imagens, Arquivos. Eles valem também para os itens fixados e voltam para Tudo quando a janela fecha.
- **Pré-visualização.** Espaço ou ⌘Y abre o item em um painel lateral: o texto inteiro ou a imagem no tamanho original. O painel acompanha as setas do teclado.
- **Notas.** Um campo abaixo da pré-visualização guarda a sua nota sobre o item; o **ⓘ** na linha a mostra em um balão.
- **Abra imagens em outros apps.** Abaixo da imagem, no painel lateral, há botões para os editores encontrados no seu Mac: Pré-Visualização, Photoshop, Illustrator e outros, além de **Mais**, com todos os apps adequados e Mostrar no Finder.
- **Copie o texto de imagens.** O botão de texto ao lado do de fixar, na linha de uma imagem, reconhece o texto nela e o copia. O reconhecimento acontece no seu Mac, sem internet, e identifica o idioma sozinho.
- **Itens fixados.** Fixe o que você cola com frequência; as linhas fixadas ficam no topo, com um leve tom da cor que você escolher. Cada item fixado ganha uma letra: ⌘ + essa letra na janela do histórico cola o item. A letra, o título e o texto de um item fixado podem ser alterados em Ajustes ▸ Itens fixados.
- **Cole vários itens como um só.** Selecione-os com Shift-clique, ⌘-clique ou Shift+↑/↓ (os números mostram a ordem) e pressione Return: o texto deles é colado em um único bloco, um item por linha.
- **Faz a própria limpeza.** Itens com mais de um dia, uma semana, um mês, três meses ou um ano podem ser removidos automaticamente; os fixados ficam. O histórico também pode ser apagado quando você encerra o MultiRam.
- **Exceções.** Ignore apps, tipos de dados ou textos que correspondam a um padrão. ⌥-clique no ícone da barra de menus pausa a gravação; ⌥⇧-clique ignora só a próxima cópia.
- **Funciona em campos de senha.** Neles o macOS bloqueia atalhos só com Option, então o histórico abre com Control + Option + V. Um aviso abaixo do ícone da barra de menus diz qual app ativou a entrada segura.
- **Abre onde você quiser:** junto ao cursor, junto ao ícone da barra de menus, no centro da janela ou da tela, ou onde você o deixou. A janela nunca sai da tela.
- **Do seu jeito.** Ordem por última cópia, primeira cópia ou número de cópias; itens fixados no topo ou embaixo; a última cópia ao lado do ícone da barra de menus; ícones dos apps; tabulações, quebras de linha e espaços como símbolos; abrir ao iniciar sessão.
- **Atualiza-se sozinho.** Uma vez por dia, o MultiRam consulta o GitHub para saber qual é a versão mais recente. **Atualizar** em Ajustes ▸ Atualizações instala a versão e reinicia o MultiRam, ou o próprio MultiRam faz isso sozinho enquanto a janela do histórico está fechada. Seu histórico nunca sai do seu Mac.
- **Ajuda dentro do app.** Ajustes ▸ Ajuda explica, em nove temas curtos, como abrir o histórico, colar, buscar e ver itens, tirar o texto de uma imagem, fixar itens, colar vários de uma vez, pausar a gravação e atualizar o MultiRam.
- **No seu idioma:** inglês, espanhol, francês, alemão, português, chinês (simplificado e tradicional), russo e ucraniano.

## Idiomas disponíveis

O MultiRam e esta página estão totalmente traduzidos para nove idiomas:

| Idioma | Em português | Guia do usuário |
|---|---|---|
| [English](README.md) | Inglês | [Guide](docs/en/HELP.md) |
| [Español](README.es.md) | Espanhol | [Guía](docs/es/HELP.md) |
| [Français](README.fr.md) | Francês | [Guide](docs/fr/HELP.md) |
| [Deutsch](README.de.md) | Alemão | [Anleitung](docs/de/HELP.md) |
| Português (Brasil) | Português (Brasil) | [Guia](docs/pt-BR/HELP.md) |
| [简体中文](README.zh-Hans.md) | Chinês (simplificado) | [使用指南](docs/zh-Hans/HELP.md) |
| [繁體中文](README.zh-Hant.md) | Chinês (tradicional) | [使用指南](docs/zh-Hant/HELP.md) |
| [Русский](README.md#по-русски) | Russo | [Справка](docs/ru/HELP.md) |
| [Українська](README.uk.md) | Ucraniano | [Довідка](docs/uk/HELP.md) |

Ele segue o idioma do macOS ou o que você escolher em **Ajustes ▸ Geral ▸ Idioma**. Se o seu Mac usa um idioma que não está nesta lista, o MultiRam fica em inglês.

## Instalação

1. Baixe o [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg), abra-o e arraste o **MultiRam** para Aplicativos.
2. Abra o MultiRam. Na primeira vez, o macOS pede a sua permissão (veja abaixo). O ícone aparece na barra de menus.
3. Para que o MultiRam possa colar por você, ative-o em **Ajustes do Sistema ▸ Privacidade e Segurança ▸ Controle do Dispositivo e Acesso a Dados** (no macOS 14–26: **Acessibilidade**). O MultiRam reinicia sozinho assim que o acesso é ativado.

### Por que o macOS pede permissão na primeira abertura

Meus apps não estão na Mac App Store e eu não pago a taxa anual de desenvolvedor da Apple (US$ 99), por isso a Apple não os notariza. O macOS bloqueia qualquer app assim na primeira vez que ele é aberto; isso não diz nada de ruim sobre o app em si. Permita uma vez e, a partir daí, ele abre como qualquer outro app.

**macOS 15 e posterior:**

1. Clique duas vezes no **MultiRam** em Aplicativos. O macOS avisa que não consegue verificar o app: clique em **OK**, não em “Mover para o Lixo”.
2. Abra **Ajustes do Sistema ▸ Privacidade e Segurança**.
3. Role até **Segurança**. Ao lado da mensagem de que o MultiRam foi bloqueado, clique em **Abrir Mesmo Assim** (o botão fica lá por cerca de uma hora depois da tentativa).
4. Confirme com a sua senha ou com o Touch ID e clique em **Abrir Mesmo Assim** mais uma vez.

O macOS lembra da escolha. As atualizações são assinadas da mesma forma, então mantêm tanto essa escolha quanto a permissão para colar.

**Ou no Terminal**, em qualquer versão: `xattr -dr com.apple.quarantine "/Applications/MultiRam.app"` remove a marca de “baixado da internet”, e o MultiRam abre sem o aviso.

### Atualização

Abra **Ajustes ▸ Atualizações** e clique em **Atualizar**, ou deixe **Instalar atualizações automaticamente** ativado e o MultiRam se atualiza sozinho enquanto a janela do histórico está fechada. Se não for possível instalar uma atualização, a seção explica o motivo e oferece **Abrir a página da versão**: baixe o MultiRam.dmg lá e arraste o MultiRam para Aplicativos, substituindo o antigo.

As versões 1.9.7 e anteriores não conseguem se atualizar sozinhas: instale a 1.9.8 pelo DMG uma vez e, daí em diante, as atualizações chegam pelo próprio app.

## Como usar

Abaixo está a versão curta; o **[guia do usuário](docs/pt-BR/HELP.md)** traz cada passo com imagens, todos os ajustes e respostas para as dúvidas mais comuns.

- **Abrir:** Option + V, ou Control + Option + V em campos de senha, ou o ícone do MultiRam na barra de menus ▸ Mostrar Histórico. Mantenha Option pressionada e aperte V de novo para descer pela lista; solte Option para colar o item.
- **Colar:** clique em um item ou pressione Return. ⌥ copia sem colar; ⇧⌘ cola sem formatação.
- **Encontrar:** é só digitar. Os filtros acima da lista a restringem a texto, imagens ou arquivos.
- **Ver:** Espaço (com a busca vazia) ou ⌘Y, ou a seta na borda direita de uma linha. ↑/↓ levam a pré-visualização pela lista.
- **Anotar:** abra a pré-visualização e digite no campo **Nota…**, na parte de baixo. Return ou Esc encerram a nota.
- **Fixar:** o botão de fixar na linha ou ⌥P. Para apagar um item, ⌥⌫. ⌘ + a letra de um item fixado cola o item.
- **Vários de uma vez:** Shift-clique em um item e depois Shift-clique em outro seleciona tudo o que estiver entre eles; ou ⌘-clique, ou Shift+↑/↓. Depois, Return.
- **Texto de uma imagem:** o botão de texto ao lado do de fixar, na linha da imagem. Uma marca de seleção indica que o texto já está na Área de Transferência; uma ampulheta, que os modelos de reconhecimento ainda estão carregando.
- **Pausar a gravação:** ⌥-clique no ícone da barra de menus; ⌥⇧-clique ignora só a próxima cópia.
- **Ajuda:** o ícone da barra de menus ▸ Ajuda (⌘?), ou Ajustes ▸ Ajuda.
- **Ajustes:** ⌘, na janela do histórico ou o ícone na barra de menus ▸ Ajustes. Seções à esquerda: Geral, Atalhos, Janela do Histórico, Barra de Menus, Armazenamento, Itens fixados, Ignorar, Privacidade, Atualizações, Ajuda e Sobre.

| | |
|:---:|:---:|
| <img src="images/en/settings.jpg" alt="Ajustes com barra lateral e busca: a seção Janela do Histórico"> | <img src="images/en/help.jpg" alt="A seção Ajuda nos Ajustes: temas curtos sobre como usar o MultiRam"> |
| **Ajustes:** barra lateral com busca, mudanças na hora | **Ajuda** dentro do app, em nove temas |

<img src="images/en/about.jpg" alt="A seção Sobre nos Ajustes: desenvolvedor, contato e apoio">

## Apoie o projeto

O MultiRam History é gratuito. Eu o faço sozinho, no meu tempo livre, porque copiar e colar no Mac merece um histórico de verdade. Se ele for útil para você e você puder, apoie com qualquer valor: é isso que me permite dedicar mais do meu tempo a ele. Vou ficar muito grato.

[![Apoiar via PayPal](https://img.shields.io/badge/Apoiar-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge)](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)

**[Apoiar via PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)** · pixmap1981@gmail.com · O apoio é voluntário; nada no app depende dele.

## Fale comigo

Bugs, dúvidas, ideias: **[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)**, ou abra uma [issue](https://github.com/Toys-D/MultiRam/issues). Estou aberto a conversar e sempre fico feliz em saber como deixar o app melhor.

## Licença

O MultiRam History é gratuito: use em casa e no trabalho e compartilhe o DMG original. Não é permitido modificá-lo, fazer engenharia reversa nem vendê-lo. Partes dele são baseadas no [Maccy](https://github.com/p0deje/Maccy), de Alex Rodionov, usado sob a Licença MIT. Veja [LICENSE](LICENSE).

**Dmitry Kohan · Toys-D · Pixmap Labs**
