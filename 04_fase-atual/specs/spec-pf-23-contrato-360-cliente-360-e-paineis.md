# SPEC-PF-23 — Contrato 360, Cliente 360 e painéis com indicadores

**Fase:** 2 a 5 (pacote final) — Onda 2 (Contrato)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (ciclo do contrato; item 7, visão gerencial), §6 (dado ausente nunca vira zero; fonte e "atualizado em"), §9 (privilégio mínimo), §10 (indicadores e medição); Emenda de 01/12/2026 (tarde)
**Degrau da solução:** extensão — o detalhe atual (`src/pages/ContratoDetalhe.tsx`, com abas e sub-rotas) vira uma página única em três colunas; a Visão Geral (`Index.tsx`) e as telas de cada área ganham a mesma faixa de indicadores clicáveis e gráficos simples, sobre os dados das SPECs PF-04 a PF-18.

## Resultado observável

Quem abre um contrato filho vê numa só página, sem trocar de rota: à esquerda a árvore cliente → mães → filhos, para pular entre contratos; no centro a etapa, o que falta, quatro indicadores e todas as seções do contrato; à direita, fixos, os detalhes, a reserva, as exceções abertas e a paralisação ativa. A mãe e o cliente têm a sua própria visão 360. Cada painel abre com uma faixa de indicadores coloridos; clicar num número abre a lista que o compõe. Quem não pode ver valores financeiros não os vê em lugar nenhum, nem na resposta do servidor. No celular, as três colunas viram uma.

## Limites e dependências

- **Inclui:**
  - **Contrato 360 (filho):** coluna esquerda com a árvore do cliente (mães do cliente e seus filhos, cada filho com a cor da etapa e o atual destacado); centro com cabeçalho de etiquetas (código, etapa, prazo, paralisação), ações da etapa (PF-06, PF-21), régua de etapas com percentual e "falta para avançar", quatro indicadores (volume, produzido, entregue, saldo) e as seções Produção e ROM, Documentação com trilha de origem, Exportação (Siscomex), Embarque (Santos Brasil), Faturamento (Omie) e Atividade (PF-22); coluna direita fixa com Detalhes (dados principais, responsável), Reserva, Exceções abertas do contrato e paralisação ativa;
  - **Contrato 360 (mãe):** indicadores contratado, desdobrado, entregue e saldo; barra dos filhos por etapa; lista de filhos; valores; Atividade;
  - **Cliente 360:** indicadores do cliente, contratos com barra por etapa, entregue por contrato, exceções e comentários agregados (PF-22);
  - **Painéis com faixa de indicadores coloridos clicáveis:** Painel, Contratos, Produção, Estoque, Exportação e embarque, Faturamento e Exceções;
  - Produção abre na visão com gráficos: produção por semana, contratado × produzido por contrato, necessidade por produto (PF-10); Estoque abre em Disponibilidade (PF-09);
  - gráficos simples com rótulo direto: área suave para séries no tempo; barras horizontais com marca de meta ou limite; rosca para composição;
  - "O que fazer agora": lista única na página inicial com itens do responsável (PF-21), menções (PF-22) e exceções do usuário (PF-16).
- **Fora de escopo:** montar painel livre pelo usuário; gráficos além dos três tipos; previsão estatística; exportação de imagem do gráfico (a exportação em planilha é da PF-18).
- **Entradas e pré-condições:** contrato e itens (PF-04, PF-05); etapas e histórico (PF-06); produção, estoque e necessidade (PF-08 a PF-10); documentos, LPCO, embarque e faturamento (PF-11 a PF-14); paralisação e exceções (PF-15, PF-16); fontes (PF-17); indicadores e fórmulas (PF-18); responsáveis e comentários (PF-21, PF-22); permissões (PF-02).
- **Saídas/artefatos:** página Contrato 360 (filho e mãe); página Cliente 360; faixa de indicadores e gráficos nos sete painéis; componente "O que fazer agora"; leitura no servidor que já devolve só os campos permitidos.
- **Dependências e responsáveis:** Champion constrói; Carol (Comercial/Contratos) valida o Contrato 360 e o Cliente 360; Produção, Logística e Financeiro validam os painéis das suas áreas; Direção Fortimber aprova os indicadores.
- **Risco e plano B:** se uma seção demorar a carregar, ela mostra "carregando" sem travar a página e, se falhar, "não foi possível consultar <fonte>" com nova tentativa; as outras seções continuam.
- **Rollback ou reversão:** o detalhe antigo fica acessível por um parâmetro "layout do contrato" (360 ou anterior, padrão 360) até o aceite da PF-20.

**Por que assim.** Hoje, para entender um contrato, a pessoa navega por abas e volta à lista para ver a mãe ou outro filho. Com tudo numa página e a árvore ao lado, a pergunta "como está este contrato e o que falta" é respondida de uma vez. A faixa de indicadores clicável mantém a regra do pacote de que todo número abre a lista que o compõe. Os três tipos de gráfico cobrem tempo, comparação com meta e composição, e o rótulo direto evita legenda que ninguém lê.

## Regras de negócio na tela

1. A árvore mostra só contratos que o usuário pode ver; cada filho com a cor da sua etapa (cor configurável por etapa, PF-06).
2. Etiquetas do cabeçalho: código, etapa, prazo (vermelho se vencido; amarelo dentro dos dias de alerta, PF-01) e "paralisação ativa: <motivo>" quando houver (PF-15).
3. A régua de etapas mostra o percentual de etapas concluídas sobre as ativas e o "falta para avançar" da PF-06 com os itens obrigatórios da PF-21.
4. Indicadores do filho: volume (contratado vigente), produzido (ROM confirmado), entregue (pelo marco do mercado, PF-01) e saldo; da mãe: contratado, desdobrado, entregue e saldo. Dado ausente aparece "sem dado", nunca zero; estimado aparece "estimado".
5. Cada indicador e cada seção mostram fonte e "atualizado em".
6. A coluna direita fica fixa ao rolar o centro na tela larga.
7. Cada número da faixa de indicadores dos painéis é clicável e abre a lista que o compõe, com a fórmula visível (PF-18). Indicador com parâmetro não aprovado mostra "aguardando definição".
8. Cores dos indicadores seguem o estado (normal, atenção, crítico) por limite configurável por indicador (PF-01).
9. Valores financeiros (preço, valor, faturado, recebido, margem) aparecem só para quem tem "ver valores financeiros"; o servidor não os devolve para os outros.
10. No celular (largura menor que a do parâmetro de layout), as três colunas viram uma: Detalhes e exceções primeiro, depois o centro, e a árvore num botão "Contratos do cliente".
11. "O que fazer agora" é a mesma lista em todas as páginas iniciais, ordenada por prazo; cada item diz o que fazer e abre o contrato no ponto certo.

## Fluxo e regras

1. O usuário abre um contrato pela lista, pela árvore, por um painel ou pelo "O que fazer agora".
2. O servidor devolve o contrato, a árvore do cliente e as seções, já filtrados pela permissão.
3. A página monta as três colunas; cada seção carrega de forma independente.
4. Ao clicar outro contrato na árvore, só o centro e a direita trocam; a árvore mantém a posição.
5. Nos painéis, a faixa de indicadores carrega primeiro; o clique num número abre a lista filtrada.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Filho em CoC com ROM e reserva | Três colunas; régua em CoC; "falta: anexar a CoC aprovada"; reserva na direita | — |
| Navegação | Clique na mãe pela árvore | Contrato 360 da mãe sem voltar à lista | — |
| Regra | Filho sem dado de produção | Indicador "produzido" = "sem dado" | — |
| Permissão | Leitor abre o filho | Seção Faturamento e valores ocultos; servidor não os devolve | — |
| Falha | Leitura do porto fora do ar | Seção Embarque "não foi possível consultar"; outras seções normais | Tentar de novo |
| Painel | Clique em "contratos com saldo" no Painel | Lista dos contratos que compõem o número, com a fórmula | — |
| Celular | Tela estreita | Uma coluna; árvore no botão | — |

## Checklist de execução

- [ ] Contrato 360 do filho em três colunas, sem sub-rotas, com todas as seções.
- [ ] Contrato 360 da mãe e Cliente 360.
- [ ] Faixa de indicadores clicáveis nos sete painéis; Produção e Estoque abrindo nas visões indicadas.
- [ ] Três tipos de gráfico com rótulo direto.
- [ ] "O que fazer agora" com responsável, menções e exceções.
- [ ] Permissão aplicada no servidor; layout de celular.

## Critérios de aceite

- [ ] **CA-PF-23-1:** o filho abre numa página única em três colunas com todas as seções listadas, sem sub-rotas; cada seção mostra fonte e "atualizado em".
- [ ] **CA-PF-23-2:** pela árvore, o usuário vai do filho à mãe e a outro filho do mesmo cliente sem voltar à lista; a árvore só mostra contratos que ele pode ver.
- [ ] **CA-PF-23-3:** a régua mostra a etapa, o percentual e o mesmo "falta para avançar" que bloqueia o botão (PF-06, PF-21).
- [ ] **CA-PF-23-4:** os quatro indicadores do filho e os da mãe batem com as SPECs de origem; dado ausente aparece "sem dado".
- [ ] **CA-PF-23-5:** o Cliente 360 mostra indicadores, contratos com barra por etapa, entregue por contrato, exceções e comentários.
- [ ] **CA-PF-23-6:** os sete painéis abrem com a faixa de indicadores; cada número abre a lista que o compõe; Produção abre nos gráficos e Estoque em Disponibilidade.
- [ ] **CA-PF-23-7:** usuário sem "ver valores financeiros" não vê valores em nenhuma das páginas, e a resposta do servidor não os contém.
- [ ] **CA-PF-23-8:** no celular, a página vira uma coluna sem rolagem lateral.
- [ ] **CA-PF-23-9:** "O que fazer agora" lista os itens do responsável, as menções e as exceções do usuário, e cada item abre o contrato no ponto certo.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido (decisão de 19/10/2026).

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Abrir um filho e ir à mãe e a outro filho | Abas e sub-rotas; é preciso voltar à lista | Captura |
| GREEN | CA-PF-23-1 a -9 | Abrir filhos em etapas diferentes, mãe e cliente com contas de Comercial, Financeiro e Leitor; clicar números dos painéis; abrir no celular | Conforme os critérios | Capturas e respostas do servidor por perfil |
| REFACTOR/REGRESSÃO | PF-18 | Comparar os números dos painéis com a Visão Geral | Mesmos valores e fórmulas | Planilha de comparação |

**Dados/fixtures:** um cliente de homologação com duas mães e cinco filhos em etapas diferentes, com produção, reserva, documento, LPCO, embarque, faturamento, exceção e paralisação; nenhum dado real.
**Caminhos de erro obrigatórios:** seção com fonte fora do ar, contrato sem permissão na árvore, indicador com parâmetro não aprovado, filho sem nenhum dado de produção.
**Evidência exigida:** capturas por perfil, respostas do servidor sem valores para o Leitor e comparação dos painéis com a PF-18.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T23.1 | Montar o Contrato 360 do filho em três colunas com árvore, régua, indicadores, seções e coluna direita fixa | Fábio Pimentel (Champion) | SPEC-PF-23 | Sem sub-rotas.<br>Seções independentes. | CA-PF-23-1, -2, -3 e -4 | A fazer |
| PF-T23.2 | Montar o Contrato 360 da mãe e o Cliente 360 | Fábio Pimentel (Champion) | SPEC-PF-23 | Barra por etapa.<br>Comentários agregados. | CA-PF-23-4 e -5 | A fazer |
| PF-T23.3 | Criar a faixa de indicadores clicáveis e os três tipos de gráfico nos sete painéis | Fábio Pimentel (Champion) | SPEC-PF-23 | Produção e Estoque nas visões indicadas.<br>Fórmula visível. | CA-PF-23-6 | A fazer |
| PF-T23.4 | Criar o "O que fazer agora" com responsável, menções e exceções | Fábio Pimentel (Champion) | SPEC-PF-23 | Mesma lista em todas as páginas iniciais. | CA-PF-23-9 | A fazer |
| PF-T23.5 | Aplicar a permissão de valores no servidor nas três páginas e o layout de celular | Fábio Pimentel (Champion) | SPEC-PF-23 | Resposta sem valores para quem não pode.<br>Uma coluna no celular. | CA-PF-23-7 e -8 | A fazer |
| PF-T23.6 | Validar Contrato 360, Cliente 360 e painéis com as áreas e aprovar os indicadores com a Direção | Carol (Comercial/Contratos) | SPEC-PF-23 | Painéis conferidos por Produção, Logística e Financeiro. | CA-PF-23-4, -5 e -6 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| 01/12/2026 | Decisão da consultora em 01/12/2026 (noite) | PF-T23.7 (nova) | Página "Meu dia" com todos os afazeres da pessoa |
| 01/12/2026 | Decisão da consultora em 01/12/2026 (noite) | PF-T23.8 (nova) | Manual de uso dentro do sistema, com "?" em cada tela |
| 01/12/2026 | Decisão da consultora em 01/12/2026 (noite) | PF-T23.9 (nova) | Tour guiado de boas-vindas |

**Emenda de 01/12/2026 (noite):** nova página **Meu dia**, logo abaixo do Painel no menu, para todos os grupos. Lista, numa página só, todos os afazeres da pessoa logada, agrupados em Atrasados, Hoje e Próximos dias: menções a ela (SPEC-PF-22), checklists em que ela é a responsável (SPEC-PF-21), aprovações e exceções do setor dela (SPEC-PF-16), navios perto do deadline para Logística e Direção (sem repetir o que já aparece como exceção) e tarefas pessoais que ela mesma anota ("Anotar uma tarefa para hoje"). Cada linha tem o tipo, o contrato, a ação que leva à tela certa e a marca "feito". Marcar como feito em "Meu dia" não resolve a exceção (isso continua em "Tratar"). Ao lado: progresso do dia (feitos/total) e contagem por tipo. A tarefa pessoal só é vista pela própria pessoa. No topo das páginas, a busca e o sino ficam lado a lado.

**CA-PF-23-10:** "Meu dia" mostra, para a pessoa logada, exatamente os itens das quatro origens acima mais as tarefas pessoais dela, sem duplicar o mesmo fato; marcar como feito não muda o estado da exceção.

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T23.7 | Construir a página "Meu dia" com os afazeres da pessoa, tarefas pessoais, progresso e contagem por tipo | Fábio Pimentel (Champion) | SPEC-PF-23 | Quatro origens + tarefas pessoais.<br>Sem duplicidade.<br>"Feito" não resolve exceção. | CA-PF-23-10 | A fazer |

**Emenda de 01/12/2026 (noite, 2):** nova área **Manual de uso** no menu (grupo Ajuda), para todos os grupos, com capítulos por tela e por tarefa (primeiros passos, painel, meu dia, assistente, contratos, cadastro, Contrato 360, desdobramento, etapas, responsável e checklist, comentários, aditivos, produção, estoque, documentação, exportação e embarque, faturamento, exceções, avisos, fontes, indicadores, configurações, usuários, validação e glossário). Cada capítulo traz o que é, o passo a passo, as regras importantes, dicas e o botão "Abrir esta tela"; há busca por palavra. Em toda tela, um botão **"?"** ao lado do sino abre o manual no capítulo daquela tela. O texto do manual é editável pelo administrador (parâmetro de conteúdo, com histórico), para acompanhar mudanças de configuração sem mexer no código.

**CA-PF-23-11:** o "?" de cada tela abre o capítulo correspondente; a busca encontra o capítulo por qualquer palavra do texto; o administrador edita um capítulo e a mudança fica no histórico.

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T23.8 | Construir o Manual de uso (capítulos, busca, "?" contextual em todas as telas e edição pelo administrador) | Fábio Pimentel (Champion) | SPEC-PF-23 | "?" abre o capítulo certo.<br>Busca funciona.<br>Edição com histórico. | CA-PF-23-11 | A fazer |

**Emenda de 01/12/2026 (noite, 3):** **tour guiado de boas-vindas**. Uma sequência de passos que destaca cada parte do sistema (painel, "O que fazer agora", aviso de paralisação, Contrato 360, régua e "falta para avançar", checklist, trilha de origem, licença e navio, comentários, disponibilidade, faturamento por projeto, cargas de planilha, configurações, Meu dia e assistente) e explica, em linguagem de negócio, o que a pessoa ganha com ela. Abre por convite na primeira visita, pelo botão "Fazer o tour guiado" no Painel e pelo endereço com `#tour`; navega com Próximo e Voltar e pelas setas do teclado, e fecha com Esc. Os textos dos passos são editáveis pelo administrador, para acompanhar mudanças de configuração.

**CA-PF-23-12:** o tour abre pelos três caminhos, cada passo destaca o elemento certo da tela e fecha sem deixar nada bloqueado; o convite não volta depois de visto na mesma sessão.

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T23.9 | Construir o tour guiado de boas-vindas (passos editáveis, convite na primeira visita, botão no Painel, endereço #tour, teclado) | Fábio Pimentel (Champion) | SPEC-PF-23 | Três formas de abrir.<br>Destaque certo em cada passo.<br>Textos editáveis. | CA-PF-23-12 | A fazer |
