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

O modo em uso aparece no cabeçalho, no rodapé da barra lateral e em **Configurações › Banco de dados**.

---

## Telas

A navegação segue o padrão de uma aplicação web:

- **Barra lateral fixa:** pode ser recolhida só com ícones, e se recolhe sozinha em telas com menos de 1440 px de largura.
- **Cabeçalho com trilha de navegação clicável**, por exemplo *Portfólio / RT de Dados / Squad Obras / Verificador / Alavancas*.
- **Busca rápida** (`Ctrl+K`).
- **Menu do usuário.**
- **Avisos no canto da tela:** confirmam exclusões, importações, login e erros de salvamento.

No celular (largura menor que 760 px), a barra lateral vira um menu aberto pelo botão ☰.

### Início
- Saudação com o nome e a foto do usuário.
- Visão geral do portfólio:
  - número de projetos, RTs e squads;
  - hard money projetado por ano;
  - capacidade em FTE;
  - realizado acumulado, com o % do projetado no mesmo período.
- Os 4 projetos atualizados mais recentemente.
- Atalhos para o portfólio, para criar um projeto e para as configurações.
- **Portfólio ranqueado**, logo abaixo (botão "Ver portfólio ranqueado ↓"), no estilo do slide de ranking do deck DataCraft:
  - **Ranquear por:** Hard money (R$ por ano), Soft money (FTE por ano) ou Hard + soft. Neste último, o índice vai de 0 a 100: metade vem do hard money e metade do FTE, cada um relativo ao maior projeto do portfólio.
  - **Ranking:** posição colorida pela squad, hard money, FTE, VPL, realizado e a barra do critério escolhido. Nos modos hard e soft, a última coluna mostra a parte do total do portfólio.
  - **Matriz hard × soft money:** eixos em escala logarítmica, quadrantes cortados na mediana (Valor duplo, Foco em hard money, Foco em soft money, A evoluir) e o número de cada ponto igual à posição no ranking.
  - **Filtros:** por squad e por quadrante (clicando nos cartões de baixo), que apagam o que fica de fora.
  - **Clique num projeto:** abre o resumo com o botão Abrir projeto.

### Portfólio
- **Totais** do portfólio ou do filtro escolhido.
- **RTs e squads:**
  - "+ RT" cadastra um RT, e o "+" ao lado do RT cria uma squad;
  - clicar num RT ou numa squad filtra a lista;
  - ✎ renomeia e × exclui;
  - não é possível excluir um RT ou squad que ainda tenha projetos.
- **Lista de projetos:** cada linha mostra os selos de governança (OKR, MRM, Wave), o hard money por ano, a capacidade, o VPL e o realizado com barra de %. Também mostra a data de atualização quando a tela é larga.
- **Ordenação:** clique no título de qualquer coluna (Projeto, Governança, Hard/ano, Capacidade, VPL, Realizado, Atualizado). Clicar de novo inverte a ordem.
- **Filtros:** OKR, MRM e Wave ID (Sim, Não, Não informado), Governança (com pendência ou completa) e Realizado (com ou sem lançamentos), com contador "x de y projetos" e Limpar filtros.
- **Maximizar (⤢):** abre a tabela ocupando a tela, com todas as colunas, incluindo Horas/ano e Memória (alavancas com memória de cálculo). Esc ou o mesmo botão restauram.
- **Ações:** Abrir, Duplicar (copia só o projetado) e Excluir.
- **Busca:** por nome, RT, squad, ID do MRM ou Wave ID.
- **"+ Novo projeto":** pede nome, RT, squad e o ponto de partida. As opções são em branco, projeto exemplo ou um dos modelos: Verificador Inteligente, Atest.AI e PCP + PO.

### Projeto (10 seções)
Dentro de um projeto, o conteúdo aparece como um deck de 10 slides. A navegação é pela barra lateral, pelo paginador ou pelas setas do teclado. Tudo se salva sozinho cerca de 1 segundo depois de cada alteração, e o status aparece no cabeçalho.

| # | Seção | O que tem |
|---|---|---|
| 1 | Capa | Nome do projeto, roteiro das seções e números principais |
| 2 | Ficha | Nome, RT, squad, objetivo, governança e checklist do que falta preencher |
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

### Configurações
A tela é protegida (veja [Acesso às configurações](#acesso-às-configurações)) e dividida em quatro abas:

- **Perfil**
  - Foto: do Microsoft 365 no SharePoint; no Claude, a foto da conta.
  - Também dá para usar uma foto aleatória ou enviar uma imagem, que fica guardada só no navegador.
- **Preferências**
  - Abrir o sistema no Início ou no Portfólio.
  - Tema claro ou escuro.
  - Mostrar os tours de novo.
  - Exportar ou importar o portfólio inteiro em JSON.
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
| `squads` | Squads e o RT de cada uma |
| `projetos` | Ficha, projetado (`params`), realizado (`real`) e um `resumo` com os números para a lista |
| `versoes` | Versões salvas de cada projeto |
| `config` | Usuário e senha das configurações (hash) |
| `admins` | E-mails de administradores (SharePoint) |
| `editores` | E-mails de editores (SharePoint) |

### Listas do SharePoint
O botão **Criar listas no SharePoint** cria (ou completa) estas listas, com o prefixo configurável `ValorDados`:

| Lista | Guarda |
|---|---|
| `ValorDados_RTs` | RTs cadastrados |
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
- **Colunas legíveis na lista de projetos:** RT, Squad, OKR, MRM, ID do MRM, Wave, Wave ID, Hard money por ano, Horas por ano, FTE, VPL e Realizado acumulado. Servem para filtros, exportação e Power BI, e são regravadas a cada salvamento.
- **Atualização:** o sistema relê as listas a cada 30 segundos enquanto a aba está aberta.
- **Permissão:** para criar as listas, é preciso ser proprietário do site ou ter a permissão Gerenciar listas.

---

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
- **Senha:** é guardada como hash SHA-256, não em texto.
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
| Configurações | Importar JSON; trocar de banco; copiar dados para as listas; trocar usuário e senha; adicionar ou remover administradores e editores |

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
    "squads":   { "<id>": { "nome": "Squad Obras", "timeId": "<id do RT>" } },
    "projetos": { "<id>": { "nome": "…", "timeId": "…", "squadId": "…", "okr": "sim", "mrm": "sim", "mrmId": "40211", "wave": "sim", "waveId": "7781", "params": {}, "real": { "lanc": {}, "obs": {} }, "resumo": {} } }
  }
  ```
- **Exemplo pronto:** `portfolio-exemplo.json` traz 1 RT, 5 squads e 12 projetos. Os números do Verificador, do Atest.AI e do PCP + PO são os reais dos decks; os outros projetos e todo o realizado são **fictícios**, só para demonstração. O arquivo é gerado por `gen_exemplo.js`.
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
| 11/12/2026 | Ordenação, filtros e tabela maximizada no portfólio; papéis de leitor, editor e administrador no SharePoint; portfólio ranqueado por hard, soft ou hard + soft money na tela inicial |
