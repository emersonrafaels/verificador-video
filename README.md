# Portfólio de valor · projetos de dados

**DataCraft • BT de Governança • RT de Dados**

Sistema para valorar os projetos de dados do Itaú Unibanco. Ele registra o valor **projetado** de cada projeto, acompanha o **realizado** mês a mês e guarda a **governança** (OKR, MRM e Wave ID). Tudo fica organizado por RT e squad.

É uma página HTML única. Ela abre no Claude, num site do SharePoint ou direto do computador, e guarda os dados no banco disponível em cada caso.

> Versão de 11 de dezembro de 2026.

---

## Sumário

1. [Onde o sistema roda](#onde-o-sistema-roda)
2. [Telas](#telas)
3. [Como o valor é calculado](#como-o-valor-é-calculado)
4. [Realizado](#realizado)
5. [Banco de dados](#banco-de-dados)
6. [Acesso às configurações](#acesso-às-configurações)
7. [Confirmação de alterações](#confirmação-de-alterações)
8. [Importar, exportar e versões](#importar-exportar-e-versões)
9. [Publicar no SharePoint](#publicar-no-sharepoint)
10. [Atalhos](#atalhos)
11. [Estrutura do código](#estrutura-do-código)
12. [Limitações conhecidas](#limitações-conhecidas)
13. [Histórico](#histórico)

---

## Onde o sistema roda

| Onde | Banco usado | Quem vê os mesmos dados |
|---|---|---|
| **Claude** (página publicada) | Banco compartilhado da própria página | Todos que abrem a página. Para editar, é preciso acesso de Contributor ou acima |
| **SharePoint** (arquivo `.aspx` no site) | Listas do site | Todos com acesso às listas |
| **Arquivo aberto no computador** | `localStorage` do navegador | Só aquele navegador |

O modo em uso aparece no rodapé da barra lateral e em **Configurações › Banco de dados**.

---

## Telas

A navegação segue o padrão de uma aplicação web:

- **Barra lateral fixa,** em três grupos:
  - **Geral:** Início, Portfólio e Novo projeto;
  - **Analytics:** Gestão de valor e Portfólio ranqueado;
  - **Sistema:** Configurações.

  Ela pode ser recolhida só com ícones, e se recolhe sozinha em telas com menos de 1440 px de largura.
- **Cabeçalho com trilha de navegação clicável**, por exemplo *Portfólio / RT de Dados / Gerência de Engenharia / Squad Obras / Verificador / Alavancas*.
- **Busca rápida** (`Ctrl+K`).
- **Rolagem:** trocar de tela pela barra lateral, pela trilha ou pela busca volta sempre ao topo da página.
- **Online agora:** ao lado do menu do usuário, as fotos de quem está com o sistema aberto e o total. Um clique mostra a lista com a tela de cada pessoa.
- **Menu do usuário.**
- **Avisos no canto da tela:** confirmam exclusões, importações, login e erros de salvamento.

No celular (largura menor que 760 px), a barra lateral vira um menu aberto pelo botão ☰.

### Início
Organizado em três faixas:
- **Abertura:** título, atalhos (Abrir portfólio, + Novo projeto, Gestão de valor), saudação com nome, foto e data, e o cartão **Realizado do mês anterior**: quantos projetos com status Gerando valor já lançaram o realizado daquele mês (sem status cadastrados, conta os projetos que já têm algum realizado). O clique abre o portfólio com esses projetos.
- **Visão geral do portfólio:** quatro cartões lado a lado:
  - número de projetos, RTs, gerências e squads;
  - hard money projetado por ano;
  - capacidade em FTE;
  - realizado acumulado, com o % do projetado no mesmo período.
- **Três painéis:**
  - **Atualizados recentemente:** os 5 últimos projetos alterados, com o status e o hard money por ano.
  - **Projetos por status:** quantos projetos há em cada status, em barras. Clicar numa linha abre o portfólio já filtrado por aquele status.
  - **Pendências de cadastro:** quantos projetos estão sem status, sem ponto focal, com governança incompleta ou sem realizado lançado. Clicar numa linha abre o portfólio filtrado para completar.

Quem está online aparece só no cabeçalho (veja [Quem está online](#quem-está-online)).

O portfólio ranqueado não fica mais no Início: ele é uma tela própria, no grupo Analytics.

### Portfólio ranqueado (Analytics)
Tela própria no menu lateral (Analytics › Portfólio ranqueado), no estilo do slide de ranking do deck DataCraft:
- **Ranquear por:** Hard money (R$ por ano), Soft money (FTE por ano) ou Hard + soft. Neste último, o índice vai de 0 a 100: metade vem do hard money e metade do FTE, cada um relativo ao maior projeto do portfólio. O botão **i** ao lado de "Índice" explica a conta com o 1º projeto do ranking atual como exemplo. A coluna Realizado também tem o seu **i**: ela mostra quanto do hard money previsto já foi realizado.
- **Ranking:** posição colorida pela squad, hard money, FTE, VPL, realizado e a barra do critério escolhido. Nos modos hard e soft, a última coluna mostra a parte do total do portfólio.
- **Matriz hard × soft money:** eixos em escala logarítmica, quadrantes cortados na mediana (Valor duplo, Foco em hard money, Foco em soft money, A evoluir) e o número de cada ponto igual à posição no ranking.
- **Base:** os projetos cadastrados no portfólio, atualizados na hora em que um projeto é criado, editado ou excluído.
- **Filtros por RT, gerência e squad:** refazem o ranking, a matriz e as medianas só com os projetos selecionados (as opções mostram quantos projetos cada um tem). Os cartões dos quadrantes apagam o que fica de fora, sem tirar do ranking.
- **Clique num projeto:** abre o resumo com o botão Abrir projeto.

### Portfólio
- **Totais** do portfólio ou do filtro escolhido.
- **Organização (RT › gerência › squad):**
  - "+ RT" cadastra um RT;
  - o "+" ao lado de um RT cria uma **gerência** ou uma **squad** (há uma chave Gerência | Squad no formulário);
  - o "+" ao lado de uma gerência cria uma squad dentro dela;
  - a gerência é **opcional**: uma squad pode ficar direto no RT, e quem não usa gerência continua vendo RT › squad;
  - clicar em qualquer nível filtra a lista;
  - ✎ renomeia (e, numa squad, troca o RT e a gerência dela) e × exclui;
  - não é possível excluir um RT, gerência ou squad que ainda tenha squads ou projetos.
- **Lista de projetos:** por padrão, cada linha mostra o **status** (selo colorido), o **ponto focal** (coluna própria, opcional), os selos de governança (OKR, MRM, Wave), o hard money por ano, a capacidade, o VPL e o realizado com barra de %. Também mostra a data de atualização quando a tela é larga.
- **Colunas configuráveis:** o botão de colunas (ao lado do maximizar) abre a lista de colunas. Marque ou desmarque para adicionar ou remover e use ↑ ↓ para mudar a ordem. "Mostrar todas" e "Restaurar padrão" ficam no rodapé. A escolha fica salva neste navegador.
  - Padrão: Status, Ponto focal, Governança, Hard/ano, Capacidade, VPL, Realizado e Atualizado.
  - Opcionais: RT, Gerência, Squad, Horas/ano, Memória, Alavancas, Ano 0 e Criado em.
  - A coluna Projeto e as ações ficam sempre. Com muitas colunas, a tabela rola na horizontal.
- **Ordenação:** clique no título de qualquer coluna (Projeto, Status, Governança, Hard/ano, Capacidade, VPL, Realizado, Atualizado). Clicar de novo inverte a ordem.
- **Filtros:** **Status**, **Ponto focal** (lista das pessoas já cadastradas, mais "Sem ponto focal"), OKR, MRM e Wave ID (Sim, Não, Não informado), Governança (com pendência ou completa) e Realizado (com ou sem lançamentos), com contador "x de y projetos" e Limpar filtros.
- **Maximizar (⤢):** abre a tabela ocupando a tela, com as colunas escolhidas. Esc ou o mesmo botão restauram.
- **Ações:** Abrir, Duplicar (copia só o projetado) e Excluir.
- **Busca:** por nome, RT, gerência, squad, ponto focal, status, ID do MRM ou Wave ID.
- **"+ Novo projeto":** pede nome, RT, gerência, squad, status (padrão Backlog), ponto focal e o ponto de partida. As opções são em branco, projeto exemplo ou um dos modelos: Verificador Inteligente, Atest.AI e PCP + PO.

### Status e ponto focal
- **Status** de cada projeto: Backlog, Em desenvolvimento, Em piloto, Gerando valor, Pausado ou Encerrado. Escolhido na ficha (ou no novo projeto) e mostrado como selo colorido na tabela, no resumo do ranking e na busca rápida.
- **Ponto focal:** nome, e-mail ou "Nome <email>". O campo sugere quem já é ponto focal em outros projetos e, no SharePoint, as pessoas do diretório. O filtro agrupa pelo e-mail quando ele existe; senão, pelo nome.
- Os dois entram no checklist de preenchimento da ficha.

### Projeto (10 seções)
Dentro de um projeto, o conteúdo aparece como um deck de 10 slides. A navegação é pela barra lateral, pelo paginador ou pelas setas do teclado. Tudo se salva sozinho cerca de 1 segundo depois de cada alteração, e o status aparece no cabeçalho.

| # | Seção | O que tem |
|---|---|---|
| 1 | Capa | Nome do projeto, roteiro das seções e números principais |
| 2 | Ficha | Nome, RT, gerência, squad, status, ponto focal, objetivo, governança e checklist do que falta preencher |
| 3 | Régua | Como o valor é classificado: hard money, soft money e o que não entra na conta |
| 4 | Alavancas | Calculadora de cada alavanca, por cenário, com memória de cálculo e painel de FTE ao vivo |
| 5 | Premissas | Ano 0, horizonte, taxa de desconto, crescimento, rampa de captura, custos e conversão de soft money |
| 6 | Resultado | Hard money, horas e FTE por ano, com a composição por alavanca |
| 7 | VPL | Fluxo ano a ano, fator de desconto e valor presente |
| 8 | Realizado | Lançamentos mensais por alavanca, comparação com o projetado, gráfico e observações |
| 9 | Como provar | Origem de cada número, memória de cálculo e "como validar" de cada alavanca |
| 10 | Fechamento | Resumo para apresentação |

Nos slides 6, 7 e 8 dá para escolher qual cenário os números mostram. O padrão é o **base**.

Cada slide tem um **tour guiado** e botões **i** com explicações. O tour das Alavancas abre sozinho na primeira visita; os demais ficam no botão Tour.

### Analytics (Gestão de valor)
Tela no menu lateral que consolida os resultados dos projetos cadastrados, no cenário base.

O botão **Tour**, no canto superior direito, faz um passo a passo em 6 etapas: filtros, cartões do ano, composição do portfólio e os dois gráficos de previsto × realizado.

- **Parâmetros:**
  - **Ano.**
  - **RT**, **gerência** e **squad**, como filtros (o filtro de gerência só aparece quando há gerências cadastradas).
  - **Agrupar por:** projeto, squad, gerência ou RT. Clicar numa linha desce um nível: RT → gerências (ou squads, se o RT não tiver gerência) → squads → projetos.
  - **Mostrar:** os 6 maiores, os 10 maiores ou todos. O restante é somado em "Demais".
  - **Previsto:** ano inteiro, ou proporcional ao YTD (de janeiro até o último mês com lançamento), para comparar períodos iguais.
- **Benefício financeiro / ano:** hard money previsto no ano, com o número de cases, ao lado do realizado YTD, também com o número de cases.
- **Horas desoneradas / ano:** o mesmo para as horas (soft money).
- **Composição do portfólio:** em que estágio está a valoração de cada projeto, olhando o valor em regime da sua calculadora. São três cartões:
  - **Geram hard money:** quantos cases, quanto R$ e quantas horas por ano somam;
  - **Só soft money:** quantos cases, quantas horas e o equivalente em FTE;
  - **Em valoração:** projetos ainda sem valor calculado.

  Embaixo aparece quantos cases já têm realizado lançado no ano. Clicar num cartão filtra a tela inteira por aquele tipo.
- **Previsto × realizado YTD:** dois gráficos, um em R$ e outro em horas. Cada linha (projeto, squad ou RT) mostra a barra do previsto, a do realizado e o % atingido: verde a partir de 100%, vermelho abaixo de 60%. A linha de Total fecha o gráfico.
- **Clicar numa linha:**
  - num projeto, abre o resumo dele;
  - numa squad, mostra os projetos dela;
  - num RT, mostra as squads dele.
- **Como os números são calculados:**
  - o previsto do ano é o projetado do projeto naquele ano-calendário (respeitando o ano 0 e a rampa de cada um);
  - o realizado YTD soma os lançamentos do ano: alavancas de hard money em R$ e alavancas de soft money em horas.

### Configurações
A tela é protegida (veja [Acesso às configurações](#acesso-às-configurações)) e dividida em quatro abas:

- **Perfil**
  - Foto: do Microsoft 365 no SharePoint; no Claude, a foto da conta.
  - Também dá para usar uma foto aleatória ou enviar uma imagem, que fica guardada só no navegador.
- **Preferências**
  - Abrir o sistema no Início ou no Portfólio.
  - Tema claro ou escuro.
  - Zoom da interface: Automático (padrão), 80%, 90%, 100% ou 110%.
  - Mostrar os tours de novo.
  - Exportar ou importar o portfólio inteiro em JSON.
  - Importar projetos de uma planilha Excel ou CSV, com mapeamento de colunas (veja [Importar, exportar e versões](#importar-exportar-e-versões)).
- **Banco de dados**
  - Modo em uso.
  - Criação e verificação das listas do SharePoint.
  - Troca entre as listas e o navegador.
  - Cópia dos dados do navegador para as listas.
  - Download do HTML para publicar no SharePoint.
- **Acesso e permissões**
  - E-mails de administradores e de editores (SharePoint).
  - Troca de usuário e senha.
  - Botão Bloquear.

---

## Como o valor é calculado

### Alavancas
Cada projeto soma **alavancas de valor**. Cada uma usa uma das 7 fórmulas, agrupadas em 4 tipos de conta:

| Conta | Fórmula | Pergunta que responde |
|---|---|---|
| **Hard money · economia evitada** | Pelo montante em R$ | Quanto dinheiro passa pelo processo, quanto tem problema e quanto o produto evita? |
| | Por casos × valor médio | Quantos casos existem, quanto vale cada um e quantos o produto pega? |
| **Hard money · valor conhecido** | Valor em R$ já conhecido | A área já mediu ou estimou o ganho em reais? |
| **Soft money · produtividade** | Tempo por tarefa | Quanto tempo cada tarefa leva hoje e quanto menos vai levar? |
| | Volume da equipe | Quanto a mesma equipe passa a fazer a mais? Por exemplo: analisavam 20 operações e passam a analisar 40 |
| | Pessoas necessárias | Quantas pessoas são necessárias para o mesmo volume, sem e com o produto? |
| **Soft money · horas conhecidas** | Horas já conhecidas | A área já sabe quantas horas o produto libera? |

Cada alavanca também tem:
- **% de atribuição:** a parte do ganho que é do produto;
- **origem do número:** premissa, medido ou backtest;
- **memória de cálculo:** texto livre explicando como se chegou ao racional;
- **como validar:** como provar o número depois.

### Cenários
Conservador, base e otimista guardam **valores independentes**: alterar um cenário não muda os outros. Dá para copiar o cenário em edição para os outros, ou recriar o conservador e o otimista a partir do base.

### Premissas e VPL
- **Horizonte:** do ano 0 até N anos, com uma **rampa de captura** em % para cada ano.
- **Custos:**
  - **construção** no ano 0;
  - **operação** do ano 1 ao ano N.
- **Desconto:** o fluxo do ano 0 entra sem desconto, e os anos 1 a N são descontados pela taxa. O padrão é 25% ao ano.
- **O que entra no VPL:** só hard money, ou hard money mais a parte do soft money convertida em R$ pelo custo da hora.
- **FTE:** calculado a partir das horas liberadas e da jornada definida nas premissas.

Os modelos reproduzem os números dos decks originais. O VPL do Verificador Inteligente, por exemplo, dá R$ 58,6 MM.

---

## Realizado

- **Tabela:** uma por ano, com as alavancas nas linhas e os meses de janeiro a dezembro nas colunas. Hard money é lançado em R$ e soft money em horas.
- **Por alavanca:** total do ano, projetado do ano e % atingido.
- **Indicadores:** do ano e do **acumulado**. O acumulado vai do primeiro ao último mês com lançamento, para não comparar o realizado com meses ainda sem lançamento.
- **Gráfico:** realizado contra o projetado, mês a mês.
- **Observações:** um campo por ano.
- **Base da comparação:** o cenário escolhido no topo.

---

## Banco de dados

### Coleções
| Coleção | Conteúdo |
|---|---|
| `times` | RTs (o nome interno foi mantido por compatibilidade) |
| `gerencias` | Gerências e o RT de cada uma (opcional) |
| `squads` | Squads, o RT e a gerência de cada uma (`gerenciaId`, opcional) |
| `projetos` | Ficha (inclui `gerenciaId`, `status` e `focal`), projetado (`params`), realizado (`real`) e um `resumo` com os números para a lista |
| `versoes` | Versões salvas de cada projeto |
| `config` | Usuário e senha das configurações (hash) |
| `admins` | E-mails de administradores (SharePoint) |
| `editores` | E-mails de editores (SharePoint) |

### Listas do SharePoint
O botão **Criar listas no SharePoint** cria (ou completa) estas listas, com o prefixo configurável `ValorDados`:

| Lista | Guarda |
|---|---|
| `ValorDados_Presenca` | Quem está com o sistema aberto (renovado a cada 25 s) |
| `ValorDados_RTs` | RTs cadastrados |
| `ValorDados_Gerencias` | Gerências de cada RT |
| `ValorDados_Squads` | Squads de cada RT |
| `ValorDados_Projetos` | Projetado, realizado e governança |
| `ValorDados_Versoes` | Versões salvas dos projetos |
| `ValorDados_Admins` | E-mails que abrem as configurações sem senha |
| `ValorDados_Editores` | E-mails que podem criar e editar projetos |
| `ValorDados_Config` | Usuário e senha das configurações |

- **Colunas que guardam o registro:**
  - `DocId` é o ID do registro e é indexada;
  - `Dados` a `Dados4` guardam o registro completo em JSON, dividido em partes de até 60 mil caracteres;
  - essas colunas **não devem ser alteradas à mão**.
- **Colunas legíveis na lista de projetos:** RT, Gerência, Squad, Status, Ponto focal, OKR, MRM, ID do MRM, Wave, Wave ID, Hard money por ano, Horas por ano, FTE, VPL e Realizado acumulado. Servem para filtros, exportação e Power BI, e são regravadas a cada salvamento.
- **Sites criados antes da gerência:** continuam funcionando. O sistema só grava nas colunas que existem; para usar gerências e ver Status/Ponto focal na lista, um administrador clica em **Conferir e completar as listas** (Configurações › Banco de dados), que cria a lista `ValorDados_Gerencias` e as colunas novas.
- **Atualização:** o sistema relê as listas a cada 30 segundos enquanto a aba está aberta.
- **Permissão:** para criar as listas, é preciso ser proprietário do site ou ter a permissão Gerenciar listas.

---

## Quem está online
- **Onde aparece:** só no cabeçalho, em todas as telas: fotos e total, com a lista num clique.
- **O que mostra:** nome, foto e a tela em que cada pessoa está (Início, Portfólio, Gestão de valor, Portfólio ranqueado, Configurações ou "Projeto · nome do projeto"). Quem tem o sistema aberto em mais de uma aba aparece uma vez, com o número de abas.
- **SharePoint:** cada pessoa grava um item na lista `ValorDados_Presenca` a cada 25 segundos (colunas E-mail, Tela e Visto em). Conta como online quem foi visto há menos de 75 segundos; quem fecha o sistema some em cerca de 1 minuto. A lista é criada em Configurações › Banco de dados › Conferir e completar as listas. Quem não tem permissão de edição na lista continua vendo os outros, mas não aparece para eles.
- **Compartilhado pelo Claude:** presença ao vivo pelo recurso de sala da página (capability `room`): quem abre ou fecha aparece ou some na hora. Os nomes e as fotos vêm do perfil da conta.
- **Modo local:** aparece só você.
- **O que é compartilhado:** só nome, foto e o nome da tela ou do projeto aberto. Nada do que é digitado vai para a presença.

## Ajuda dentro do sistema

Os botões **i** abrem caixas de explicação, e passar o mouse sobre controles mostra dicas curtas. Eles cobrem:
- os slides do projeto;
- a lista de projetos (ordenar, filtrar, maximizar);
- a visão geral do Início, o ranking e a matriz hard × soft;
- o analytics: como ler a tela, previsto e realizado, composição e previsto × realizado;
- as abas de Configurações: perfil, preferências, banco de dados, acesso e permissões.

## Papéis: administrador, editor e leitor

No SharePoint, **todo mundo entra como leitor**. O papel de cada pessoa vem das listas:

| Papel | Quem | O que pode |
|---|---|---|
| Administrador | E-mail em `ValorDados_Admins`, ou quem entrou nas configurações com usuário e senha (até fechar a aba) | Tudo, inclusive as configurações |
| Editor | E-mail em `ValorDados_Editores` | Criar e editar RTs, squads e projetos (projetado e realizado) |
| Leitor | Todos os demais | Ver o portfólio, o ranking, os projetos e baixar o PDF |

- **Modo leitura:** o sistema avisa uma vez, mostra "Somente leitura" no cabeçalho, esconde os botões de criar, duplicar e excluir, deixa os campos dos projetos só para leitura e não grava nada.
- **Editores:** são incluídos e removidos em **Configurações › Acesso e permissões**, com confirmação.
- **Fora do SharePoint:** no Claude, quem edita é definido no menu Compartilhar (Contributor ou acima). Num arquivo aberto no computador, quem abre edita.
- **Permissões do site:** o modo leitura é uma regra da tela. Para impedir de fato a gravação, ajuste também as permissões das listas: leitura para todos e edição só para editores e administradores.

## Acesso às configurações

A tela de Configurações só abre para administradores:

1. **No SharePoint:** quem tem o e-mail na lista `ValorDados_Admins` entra direto. Quem cria as listas entra nela automaticamente.
2. **Nos demais casos:** a entrada é com **usuário e senha**. Os valores padrão são:
   - usuário: `portfolio_valoracao@`
   - senha: `portfolio_valoracao@`

   Troque em **Configurações › Acesso** antes de compartilhar. Enquanto a senha padrão estiver em uso, o sistema mostra um aviso.

Outras regras:
- **Duração do acesso:** depois do login, vale até fechar a aba ou clicar em **Bloquear**.
- **Tentativas erradas:** depois de 5, o login espera 30 segundos.
- **Senha:** é guardada como hash SHA-256, não em texto. Todos os campos de senha têm o botão de olho para mostrar ou ocultar o que foi digitado.
- **Busca de e-mails:** nos campos de administradores, editores e usuário, o sistema sugere pessoas enquanto você digita (a partir de 2 letras). No SharePoint, usa o seletor de pessoas do Microsoft 365, ou os usuários do site como alternativa. Fora dele, sugere só os e-mails já cadastrados.
- **Onde ficam as credenciais:** na lista `ValorDados_Config` (SharePoint), no banco compartilhado (Claude) ou no navegador (modo local).

> **Importante:** isso controla quem vê a tela de configurações, não quem acessa os dados. Como a página roda no navegador, alguém com conhecimento técnico consegue contornar o login. A proteção real dos dados é a permissão do site e das listas do SharePoint. Deixe `ValorDados_Config` e `ValorDados_Admins` editáveis só pelos administradores.

---

## Confirmação de alterações

Mudanças em informações já registradas abrem uma janela com **antes e depois**, e com os botões **Salvar alteração** e **Cancelar**. Esc e o clique fora da janela também cancelam.

| Onde | O que pede confirmação |
|---|---|
| Ficha | Trocar OKR, MRM ou Wave entre Sim e Não (avisa qual ID será apagado); editar ou apagar um ID já salvo; mover o projeto de RT ou squad |
| Alavancas | Excluir uma alavanca; trocar a fórmula ou passar entre hard e soft money; copiar ou recriar cenários; aplicar um modelo |
| Premissas | Mudar o ano 0; reduzir o horizonte |
| Realizado | Corrigir ou apagar um mês que já tinha valor |
| Versões | Substituir o projeto aberto por uma versão ou arquivo; excluir uma versão |
| Portfólio | Excluir um projeto, RT ou squad |
| Configurações | Importar JSON ou Excel; trocar de banco; copiar dados para as listas; trocar usuário e senha; adicionar ou remover administradores e editores |

O primeiro preenchimento de um campo vazio e os ajustes do dia a dia (valores, textos, outras premissas) salvam direto, sem confirmação.

---

## Importar, exportar e versões

- **Portfólio inteiro:** em Configurações › Preferências.
  - **Exportar JSON** gera `portfolio-de-valor-AAAAMMDD.json`.
  - **Importar JSON** grava no banco em uso. Registros com o mesmo ID são substituídos.
  - É o caminho para levar os dados do Claude para o SharePoint ou de um site para outro.
- **Formato do arquivo:**
  ```json
  {
    "formato": "valoracao-portfolio",
    "versao": 1,
    "exportadoEm": "2026-12-08T03:00:00.000Z",
    "times":    { "<id>": { "nome": "RT de Dados" } },
    "gerencias":{ "<id>": { "nome": "Gerência de Engenharia", "timeId": "<id do RT>" } },
    "squads":   { "<id>": { "nome": "Squad Obras", "timeId": "<id do RT>", "gerenciaId": "<id da gerência ou vazio>" } },
    "projetos": { "<id>": { "nome": "…", "timeId": "…", "gerenciaId": "…", "squadId": "…", "status": "valor", "focal": "Ana Ribeiro", "okr": "sim", "mrm": "sim", "mrmId": "40211", "wave": "sim", "waveId": "7781", "params": {}, "real": { "lanc": {}, "obs": {} }, "resumo": {} } }
  }
  ```
- **Planilha Excel ou CSV:** em Configurações › Preferências › Importar Excel.
  - Aceita `.xlsx`, `.xls`, `.xlsm` e `.csv` (separado por `;`, `,` ou tabulação).
  - Abre uma tabela de mapeamento: para cada campo do sistema você escolhe a coluna da planilha. O sistema já sugere o mapeamento pelos títulos, por exemplo "Release Train" → RT e "Benefício Financeiro/ano" → hard money.
  - Também dá para escolher a aba, a linha dos títulos, o ano 0 padrão e o que fazer quando o projeto já existe.
  - Campos: nome (obrigatório), RT, gerência, squad, status, ponto focal, descrição, OKR, ID do MRM, Wave ID, ano 0, hard money por ano, horas desoneradas por ano, investimento inicial, custo anual e memória de cálculo.
  - RTs, gerências e squads que ainda não existem são criados pelo nome. O status aceita termos parecidos ("em produção" vira Gerando valor, "POC" vira Em piloto, "discovery" vira Backlog); o que não for reconhecido fica em branco e é avisado no resumo.
  - **Projeto já existente** é o de mesmo nome no mesmo RT. Por padrão, só os campos da ficha que vêm preenchidos na planilha são atualizados; os demais campos, as alavancas e o realizado ficam como estão. As outras opções são criar um novo ou ignorar a linha.
  - Em projeto novo, o hard money vira uma alavanca "valor em R$ já conhecido" e as horas viram uma alavanca "horas já conhecidas". Depois dá para detalhar na calculadora.
  - Linhas sem nome são ignoradas. O realizado não vem da planilha: ele continua sendo lançado no projeto.
  - Números aceitam formato brasileiro ou americano e sufixos como "1,5 MM" ou "800 mil".
  - **Baixar modelo** gera uma planilha com os títulos já reconhecidos.
  - O leitor de Excel (SheetJS) é carregado do cdnjs na primeira importação, como as bibliotecas do PDF. Sem acesso ao cdnjs, o `.csv` continua funcionando.
- **Sincronismo com um Excel do SharePoint:** ao clicar em Importar Excel, o sistema pergunta se você quer manter o sincronismo.
  - **Não, só importar uma vez:** abre o seletor de arquivo do computador (fluxo descrito acima).
  - **Sim:** disponível quando o sistema roda no SharePoint. Escolha a planilha (.xlsx ou .xlsm) numa biblioteca do mesmo site, pela lista ou colando o link (Compartilhar › Copiar link). Depois vêm a mesma tabela de mapeamento e a escolha do **sentido**:
    - **Nos dois sentidos (app ↔ Excel):** os campos da ficha (nome, RT, gerência, squad, status, ponto focal, descrição, OKR, MRM e Wave) vão e voltam. Linhas novas no Excel viram projetos; projetos novos no app viram linhas no fim da planilha. Hard money, horas, investimento e custo são calculados pelo app e escritos no Excel (mudar esses números no Excel não altera as alavancas). Uma coluna **ID portfólio** é criada para ligar cada linha ao projeto.
    - **Só do Excel para o app:** o Excel manda e o arquivo nunca é alterado. Uma edição feita no app fica até aquele campo mudar no Excel.
  - **Quando roda:** ao abrir o sistema, a cada 2 minutos e alguns segundos depois de um projeto ser salvo. Roda no navegador de editores e administradores, um de cada vez (trava de 90 s na lista Config). O arquivo é gravado com ETag: se alguém alterou o Excel no meio do caminho, nada é aplicado e o ciclo se repete em seguida.
  - **Conflitos:** se o mesmo campo mudou nos dois lados entre duas sincronizações, vale o app, e o conflito fica no histórico.
  - **Nada é excluído:** projeto excluído no app mantém a linha no Excel (ela passa a ser ignorada); linha apagada no Excel não exclui o projeto.
  - **Células com fórmula** nunca são sobrescritas.
  - **Estado e histórico:** no quadro verde abaixo de "Planilha Excel", com Sincronizar agora e Parar sincronismo. A configuração e o retrato da última sincronização ficam na lista Config (documento `excelSync`).
  - **Atenção:** no sentido app → Excel, o sistema regrava o arquivo. Valores e fórmulas ficam, mas formatação (cores, bordas, tabelas formatadas, formatação condicional) pode se perder. Prefira uma planilha dedicada; o histórico de versões da biblioteca guarda as versões anteriores.
- **Exemplo pronto:** `portfolio-exemplo.json` traz 1 RT, 2 gerências, 5 squads (uma delas direto no RT) e 12 projetos, com status e ponto focal (pessoas fictícias). Os números do Verificador, do Atest.AI e do PCP + PO são os reais dos decks; os outros projetos e todo o realizado são **fictícios**, só para demonstração. O arquivo é gerado por `gen_exemplo.js`.
- **Versões de um projeto:**
  - **Salvar versão** guarda uma cópia do projetado;
  - **Importar** traz de volta uma versão ou um arquivo JSON de projeto. Isso substitui alavancas e premissas, mas mantém a ficha e o realizado.
- **PDF:** o botão de download no cabeçalho gera um PDF com os 10 slides do projeto.

---

## Publicar no SharePoint

1. Baixe o HTML em **Configurações › Banco de dados › Baixar HTML para o SharePoint**, ou use o arquivo `portfolio-de-valor.html`.
2. Renomeie para **`.aspx`** e suba na biblioteca **Ativos do Site** (Site Assets).
   > O site precisa permitir **scripts personalizados**, e só o administrador do SharePoint libera isso. Sem isso, o SharePoint baixa o arquivo em vez de abri-lo.
3. Abra o arquivo pelo SharePoint e entre em Configurações com o usuário e a senha padrão.
4. Na aba **Banco de dados**, clique em **Criar listas no SharePoint**.
5. Se houver dados no Claude ou em outro lugar: exporte o JSON lá e importe aqui.
6. Na aba **Acesso**, cadastre os e-mails dos administradores e **troque a senha padrão**.

O nome e a foto do usuário vêm do perfil do Microsoft 365. As bibliotecas de PDF (html2canvas 1.4.1 e jsPDF 2.5.1) são carregadas do cdnjs.

---

## Atalhos

| Tecla | Ação |
|---|---|
| `Ctrl+K` / `⌘K` | Busca rápida: projetos, RTs, squads, MRM, Wave, ações e seções do projeto aberto |
| `←` `→` | Seção anterior ou seguinte dentro do projeto |
| `Esc` | Fecha janelas, menus e a busca. Numa confirmação, cancela |
| `Enter` | Na tabela do realizado, vai para o próximo mês |

---

## Estrutura do código

A página publicada é um único `index.html`, montado por `build.py` a partir destas partes:

| Arquivo | Papel |
|---|---|
| `base.css` | Base visual DataCraft (tokens, tipografia, componentes) |
| `app.css` | Estilos do sistema: shell, portfólio, ficha, realizado, configurações, confirmação, busca, avisos |
| `body.html` | Marcação: barra lateral, cabeçalho, os 10 slides, as telas do sistema, janelas |
| `model.js` | Modelo de cálculo: fórmulas (`MET`), grupos (`GRP`), modelos (`PRESETS`), `normalize`, `calc` |
| `ui.js` | Interface e sistema: render, cenários, tours, versões, store (Claude, SharePoint e local), acesso, shell |
| `build.py` | Junta tudo em `index.html` e embute uma cópia compactada do próprio HTML, usada pelo botão de download |
| `gen_exemplo.js` | Gera `portfolio-exemplo.json` usando o mesmo `model.js` |

Para gerar a página e o exemplo:

```bash
python3 build.py        # gera index.html
node gen_exemplo.js     # gera portfolio-exemplo.json
```

Os testes ponta a ponta usam Playwright com o Chrome:

| Teste | Cobre |
|---|---|
| `sys_t.py` | Fluxo local: RT, squad, projeto, ficha, realizado, recarregar e reabrir |
| `db_t.py` | Banco compartilhado (simulado) |
| `sp_t.py` | SharePoint com a API REST simulada: criação das listas, gravação, cópia, administradores e login |
| `acc_t.py` | Login, troca de senha, bloqueio |
| `cfm_t.py` | Confirmações de alteração |
| `t2.py` | Tours, PDF e celular |
| `shell_t.py` | Barra lateral, busca rápida, menu do usuário, celular |
| `tbl_t.py` | Ordenação, filtros e tabela maximizada |
| `sprole_t.py` | Papéis no SharePoint: leitor por padrão, editor incluído pelo administrador |
| `rk_t.py` | Portfólio ranqueado: modos hard, soft e hard + soft, filtros e resumo |
| `rkf_t.py` | Ranking filtrado por RT e squad |
| `an_t.py` | Analytics: totais, ano, resumo do projeto, celular |
| `info_t.py` | Menu em grupos, composição do portfólio e caixas de explicação |
| `an2_t.py` | Analytics: previsto × realizado por projeto, squad e RT, base YTD, navegação por clique |
| `ger_t.py` | Gerência: árvore, filtros, criação pela chave Gerência/Squad, novo projeto, ficha, status, ponto focal, ranking e analytics |
| `xls2_t.py` | Excel com gerência, status e ponto focal; atualização que preserva a governança |
| `spold_t.py` | SharePoint criado antes da gerência: gravação sem as colunas novas e criação da lista de gerências |
| `cols_t.py` | Colunas da tabela: adicionar, remover, reordenar, ordenar por coluna nova, salvar ao recarregar e restaurar |
| `cv3_t.py` | Início: presença só no cabeçalho, atalhos das pendências e do realizado do mês |
| `xsync_t.py` | Sincronismo com Excel do SharePoint: escolha do arquivo, link inválido, importação e ID, Excel → app, app → Excel, projeto novo vira linha, conflito, ETag 412 com nova tentativa, parar |
| `pres_t.py` | Presença no Claude com sala simulada: três pessoas, duas abas da mesma pessoa, convidado, nome com HTML, saída |
| `sppres_t.py` | Presença no SharePoint: item próprio gravado, colega ativo aparece, registro antigo some |
| `xls_t.py` | Importar Excel: mapeamento automático, criação de RTs e squads, atualização de projeto existente, linha sem nome, modelo |
| `z_t.py` | Zoom automático em telas de 1280 a 1920 px |
| `rkal_t.py` | Alinhamento das colunas do portfólio ranqueado |
| `rktour_t.py` | Explicação do índice e do realizado; tour da gestão de valor no computador e no celular |
| `pp_t.py` | Mostrar senha e busca de e-mails no SharePoint (seletor de pessoas simulado) |

---

## Limitações conhecidas

- **Edição ao mesmo tempo:** se duas pessoas editarem o mesmo projeto ao mesmo tempo, vale a última gravação.
- **Login das configurações:** é uma barreira de interface, não de segurança (veja acima).
- **SharePoint:**
  - o fluxo foi testado com a API REST simulada, então vale um teste num site real antes de levar ao time;
  - as alterações de outras pessoas aparecem em até 30 segundos;
  - cada registro comporta até cerca de 240 mil caracteres de JSON.
- **Foto do Microsoft 365:** só aparece no SharePoint. No Claude, a foto vem da conta Claude, quando existir.
- **Lançamentos órfãos:** os lançamentos de uma alavanca excluída ficam guardados no projeto, mas não aparecem mais.
- **Zoom:** no automático, telas pequenas ou com zoom alto do navegador recebem uma interface menor (mínimo 72%). Se ficar pequeno demais, escolha um valor fixo em Preferências.
- **Sincronismo com Excel:** o arquivo precisa estar no mesmo site do sistema; com o Excel aberto no aplicativo do computador em modo exclusivo (ou com check-out), a gravação falha e é tentada de novo depois. O sincronismo roda só enquanto alguém com permissão de edição está com o sistema aberto.
- **Presença no SharePoint:** depende do relógio de cada computador; uma diferença de mais de um minuto pode esconder alguém que está online.
- **Miniatura na galeria:** a página publicada no Claude não tem miniatura automática, porque usa banco de dados.

---

## Histórico

| Data | Mudança |
|---|---|
| nov/2026 | Calculadora universal a partir dos decks do Verificador, Atest.AI e PCP + PO: fórmulas em linguagem simples, tooltips, tours, PDF, alavanca de capacidade da esteira |
| nov/2026 | Cenários independentes, escolha de cenário nos slides de resultado, painel de FTE, um único VPL |
| 07/12/2026 | Portfólio de RTs, squads e projetos; ficha com OKR, MRM e Wave ID; memória de cálculo por alavanca; realizado mensal; salvamento automático |
| 08/12/2026 | Capa do sistema, menu, foto do usuário, configurações com listas do SharePoint, exemplo com 12 projetos |
| 09/12/2026 | Confirmação de alterações importantes; acesso às configurações por lista de administradores ou usuário e senha; visual de aplicação com barra lateral, trilha, busca rápida e avisos |
| 11/12/2026 | Ordenação, filtros e tabela maximizada no portfólio; papéis de leitor, editor e administrador no SharePoint; portfólio ranqueado por hard, soft ou hard + soft money na tela inicial, com filtros por RT e squad; tela de Analytics (Gestão de valor) com previsto × realizado agrupável por projeto, squad ou RT; mostrar senha; busca de e-mails; rolagem ao topo na troca de telas |
| 11/12/2026 | Zoom automático ao abrir, com opção fixa em Preferências; importação de projetos por Excel ou CSV com tabela de mapeamento de colunas e planilha modelo |
| 11/12/2026 | Portfólio ranqueado: coluna Realizado centralizada e separada da barra; explicações do Índice e do Realizado. Tour da Gestão de valor |
| 11/12/2026 | Nível de gerência (RT › gerência › squad, opcional) na árvore, filtros, ranking, analytics, Excel e SharePoint; status e ponto focal em cada projeto, com coluna e filtros na tabela |
| 11/12/2026 | Ponto focal em coluna própria (opcional); escolha de colunas da tabela de projetos, com ordem e 16 colunas disponíveis |
| 12/12/2026 | Início reorganizado (abertura, visão geral, recentes, status e online); portfólio ranqueado virou tela própria em Analytics; presença de quem está online (SharePoint e Claude) |
| 12/12/2026 | Início: presença só no cabeçalho; cartão do realizado do mês anterior e painel de pendências de cadastro no lugar |
| 12/12/2026 | Importar Excel pergunta se quer manter sincronismo; sincronismo com Excel do SharePoint, nos dois sentidos ou só do Excel para o app |
