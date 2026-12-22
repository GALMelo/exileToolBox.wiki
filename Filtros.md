# Filtros

> English: [Filters](Filters)

Personalize seus filtros de itens do **[FilterBlade](https://www.filterblade.xyz)** / **NeverSink** sem sair do app:
deixe um item mais evidente, mude cores, sons e ícones, ou esconda o que não interessa.

## Seu filtro original nunca é alterado

O app **nunca mexe no arquivo original**. Para guardar suas mudanças, use **Salvar como cópia…**, escolha um nome,
e o app cria um novo `.filter` na mesma pasta. A cópia aparece na lista de filtros do jogo com esse nome.
Depois disso, **Salvar** atualiza só a sua cópia, e o app guarda um backup da versão anterior (as últimas 30).

## Começando

1. **Pasta dos filtros:** o app já abre na pasta do jogo (`Documentos\My Games\Path of Exile` no Windows; no Linux,
   dentro do Steam/Proton ou do Wine). Se seus filtros estão em outro lugar, troque a pasta.
2. A tela inicial lista **Suas cópias** e **Filtros originais**. Baixou um filtro novo com o app aberto? Clique em
   **Atualizar lista**.
3. Escolha um filtro e clique em **Customizar**.

## Editando

- **Menu da esquerda:** as seções do filtro, agrupadas por categoria (ex.: Currency, Uniques). Clique numa categoria
  para abrir ou fechar. **Buscar item ou seção…** acha rápido o que você procura.
- **Cada regra** mostra uma prévia de como o item aparece no chão e permite:
  - **Mostrar** ou **Esconder** o item, e desligar a regra (**Regra ativada**);
  - **Tamanho** do texto;
  - cores de **Texto**, **Borda** e **Fundo** (com opacidade);
  - **Som** (com volume e opção posicional);
  - **Feixe de luz** (com a opção **Só ao cair**);
  - **Ícone no mapa** (tamanho, cor e forma);
  - **Desfazer** volta a regra ao que era.
- **Condições da regra** mostra as condições originais (classe, base, raridade...), só para leitura.

## Destaques

Em **★ Destaques** você deixa um item específico bem visível: digite o nome do item (em inglês, como no jogo),
escolha um estilo pronto (**Máximo**, **Alto** ou **Médio**) e clique em **Destacar**. O app cria uma regra só para
esse item no topo do filtro, que vale antes de todas as outras. Dá para ajustar o estilo depois ou **Remover**.

## Salvando e usando no jogo

- O contador mostra quantas alterações ainda não foram salvas. **Descartar** desfaz tudo.
- Num filtro original: **Salvar como cópia…** → nome → **Criar cópia**.
- Numa cópia sua: **Salvar**.
- No jogo: **Esc → Opções → Interface → Filtro de itens**, escolha o filtro (ou clique em recarregar, se já estiver
  usando).

## Filtros online: seguir e atualizar

Usa um filtro do site (escolhido no jogo em **Opções → Interface → Filtro de itens**, vindo do pathofexile.com ou
do FilterBlade)? O jogo guarda esses filtros na pasta `OnlineFilters` e o app mostra todos em **Filtros online**.

### Dois filtros: a base e o seu

No app, o botão **?** ao lado de "Filtros online" (e do selo **Online** no editor) abre um balão com esta explicação.
Na primeira vez ele já aparece aberto; depois de **Entendi, fechar**, só abre quando você clicar no **?**.

Exemplo com um filtro online chamado **Teste**:

| | **Teste** (filtro do site) | **ExileToolbox** (filtro gerado pelo app) |
|---|---|---|
| O que é | O filtro do jeito que o NeverSink/FilterBlade fez: **a base** | **Teste + as suas mudanças** |
| Onde fica | Pasta `OnlineFilters` (o jogo baixa) | `ExileToolbox.filter` na pasta do jogo |
| Quem muda | Só o jogo, ao baixar a versão nova. O app só lê | O app, a cada **Aplicar no jogo** |
| Tem as suas mudanças? | Não | Sim: **é com ele que você joga** |

O app nunca mexe no filtro do site porque o jogo sobrescreve esse arquivo a cada versão nova, e as suas mudanças
se perderiam. Por isso elas ficam guardadas no app e são reaplicadas por cima de cada versão nova.

### Passo a passo

1. Clique em **Customizar** no filtro online e faça suas mudanças (mesmo editor de sempre, com Destaques).
2. Clique em **Aplicar no jogo**. O app gera `ExileToolbox.filter` na pasta do jogo = filtro online + suas
   mudanças, e manda `/itemfilter ExileToolbox` no chat do jogo para ele passar a usar esse filtro.
3. Quando o filtro online ganhar uma **versão nova**, a aba Filtros fica com um ponto vermelho e aparece o aviso.
   Abra o filtro e clique em **Aplicar no jogo**: o app gera o filtro com a versão nova **e as suas mudanças**, sem
   você refazer nada.

### Comandos do chat

O editor mostra dois comandos, cada um com **Enviar ao jogo** e **Copiar**:

| Comando | Para que serve |
|---|---|
| **Buscar atualização**: `/itemfilter Teste` | Faz o jogo baixar a versão nova da base. **Atenção:** o jogo também passa a usar o Teste puro, sem as suas mudanças. Quando aparecer o aviso de versão nova, clique em **Aplicar no jogo** para voltar ao ExileToolbox. |
| **Usar o filtro com as suas mudanças**: `/itemfilter ExileToolbox` | Faz o jogo usar o filtro com as suas mudanças. O **Aplicar no jogo** já manda esse comando sozinho; use se o jogo estiver com outro filtro. |

Ciclo de uma atualização: **Buscar atualização** → aparece o aviso de versão nova → **Aplicar no jogo** (o jogo
volta para o ExileToolbox, agora com a versão nova e as suas mudanças).

- **Enviar ao jogo** traz a janela do jogo para a frente e digita o comando no chat (Enter, Ctrl+V, Enter): um clique
  manda uma mensagem só, e um clique repetido em menos de 2 s é ignorado. Se o jogo não estiver aberto ou não ganhar
  o foco, nada é digitado e o comando fica copiado para você colar com **Ctrl+V**. **Copiar** só copia. O envio
  automático é só no Windows.

### Detalhes

- As mudanças ficam guardadas no app, por filtro. Se uma regra sumir numa versão nova do filtro (o NeverSink mudou o
  nome dela), o app avisa quais mudanças não entraram; elas continuam guardadas e voltam se a regra voltar.
- Antes de regerar, o app guarda um backup do `ExileToolbox.filter` anterior. Ele nunca sobrescreve um
  `ExileToolbox.filter` que não foi criado pelo app.
- O app segue um filtro online por vez (o último que você aplicou).

## Dúvidas

- **"O arquivo mudou fora do app":** você (ou o FilterBlade) alterou o arquivo depois de abrir no app. Descarte e
  abra de novo.
- **Atualizei o filtro no FilterBlade:** se ele é um filtro online, use **Filtros online** (acima): é só aplicar
  de novo. Se é um arquivo baixado, baixe de novo e crie uma cópia nova a partir dele.
- O app usa as marcações do NeverSink para organizar as seções; outros filtros também abrem, mas podem ficar menos
  organizados.
