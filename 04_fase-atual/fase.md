# Pacote final — Fases 2 a 5 (entrega única)

**Liberado em:** 01/12/2026 · **Base:** Escopo definitivo com a Emenda de 01/12/2026 (§16) · **Champion:** Fábio Pimentel

**Resultado:** a Fortimber passa a operar contratos, produção, estoque, documentação, exportação, embarque e faturamento num sistema único, configurável pela tela, com permissões por grupo, leitura automática do Omie, da Santos Brasil e do Siscomex, entrada por planilha ou manual para as demais fontes, alertas com fila de exceções e indicadores com fonte e data. A última onda fecha a segurança e o aceite.

**SPECs:** ver [índice de SPECs](specs/00-INDICE.md).

## Como executar

- **Em sequência, sem parar para liberação entre tasks.** Siga as linhas da tabela Tasks na ordem (onda 1 → 6). Ao terminar uma task: demonstre o "Recorte da prova", marque "Feito" aqui e na SPEC e siga para a próxima.
- **Tasks de validação** (dono que não é o Champion) correm em paralelo e **não bloqueiam** a construção. Enquanto a área não decide, vale a premissa padrão da SPEC, exibida com o selo "premissa não aprovada".
- **Tudo o que pode mudar é configurável pela tela** (SPEC-PF-01). Nenhum número, lista, prazo ou regra fixo no código.
- **Autor gravado pelo servidor e permissão conferida no servidor** em toda ação (SPEC-PF-02).
- **Fontes somente leitura.** Nenhuma escrita em Omie, Siscomex, porto ou sistemas florestais; nenhum envio externo.
- **Segurança e limpeza por último** (onda 6), antes do aceite.
- Ao concluir cada onda, atualize `STATUS.md` e `changelog.md`.

## Ondas

| Onda | Objetivo | SPECs |
|---|---|---|
| 1 — Base configurável | Listas, parâmetros, permissões e campos editáveis pela tela | PF-01, PF-02, PF-03 |
| 2 — Contrato | Cadastro completo, desdobramento, fluxo de etapas, aditivos, cancelamento, responsáveis e checklists, comentários e o Contrato 360 | PF-04, PF-05, PF-06, PF-07, PF-21, PF-22, PF-23 |
| 3 — Produção, estoque e disponibilidade | Produção e ROM, estoque, reservas, disponibilidade e necessidade de produção | PF-08, PF-09, PF-10 |
| 4 — Documentação, exportação, embarque e faturamento | Documentação florestal, LPCO e DU-E, embarque e faturamento | PF-11, PF-12, PF-13, PF-14 |
| 5 — Acompanhamento | Avisos de paralisação, alertas e exceções, fontes e indicadores | PF-15, PF-16, PF-17, PF-18 |
| 6 — Segurança, limpeza e aceite | Segurança, limpeza, validação e aceite final | PF-19, PF-20 |

## O que a Fortimber providencia (em paralelo)

| Item | Quem | SPEC |
|---|---|---|
| Lista de campos do contrato e a planilha atual de contratos | Carol (Comercial/Contratos) | PF-04 |
| Aprovação da matriz de grupos e permissões e da lista de pessoas por grupo | Direção Fortimber | PF-02 |
| Representante habilitado no perfil de exportador do Portal Único, entrando com e-CPF, para gerar a chave de acesso | Representante Siscomex da Fortimber | PF-12 |
| Login do Portal do Cliente da Santos Brasil para o sistema e 3 a 5 contêineres para a prova | Logística Fortimber | PF-13 |
| Criar no Omie um Projeto por contrato e passar a escolhê-lo nos lançamentos | Financeiro Fortimber | PF-14 |
| Planilhas-exemplo de produção, ROM, estoque e SISFLORA | Produção e Documentação florestal Fortimber | PF-08, PF-09, PF-11 |
| Quem faz cada etapa, como distribuir (fixo, rodízio ou porcentagem) e o checklist de cada etapa | Direção e áreas Fortimber | PF-21 |
| Amostra real de 20 a 30 contratos | Carol (Comercial/Contratos) | PF-20 |

## Aceite do pacote (escopo §8 e §14)

- [ ] Contratos, filhos, etapas, aditivos e cancelamentos operados pela tela, com histórico e autor gravado pelo servidor.
- [ ] Listas, parâmetros, campos e permissões editáveis pela tela, com vigência e histórico.
- [ ] Produção, ROM, estoque, reservas, disponibilidade e necessidade de produção visíveis, com estimado separado de confirmado.
- [ ] Documentação, LPCO e DU-E, embarque e faturamento ligados ao contrato, com leitura automática onde existe e entrada manual ou por planilha sempre disponível.
- [ ] Execuções repetíveis sem duplicar; estado e atraso de cada fonte visíveis; falha gera sinal.
- [ ] Alertas viram exceções com responsável e decisão; avisos de paralisação aparecem nos contratos afetados.
- [ ] Indicadores com fórmula, n/N, fonte e data; os que dependem de parâmetro não aprovado mostram "aguardando definição".
- [ ] Segurança e limpeza concluídas (onda 6) e roteiro de validação executado com contas individuais, com aceite da Direção.

## Fora deste pacote

- Integração automática de SISFLORA, SysApp e Dolphin (entram por planilha ou à mão).
- SISAP (a Fortimber não vai subir a planilha agora; produção entra à mão ou pela planilha de produção genérica).
- Área de dados (Postgres) como fonte (decisão de 23/11/2026).
- Escrita em qualquer sistema de origem e envio externo (e-mail, mensagens) a clientes.
- Margem contábil e política financeira (a margem fica oculta até o parâmetro "margem liberada").
- Otimização automática de produção ou de corte; ordem de produção gerada pelo sistema.

## Tasks

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Onda | Status |
|---|---|---|---|---|---|---|---|
| PF-T01.1 | Criar as coleções de listas e de parâmetros versionados (dono, valor, vigência, aprovação, histórico) e a função de leitura do valor vigente | Fábio Pimentel (Champion) | SPEC-PF-01 | Migração aplicada.<br>Autor e data gravados pelo servidor.<br>Versão consultável por id. | CA-PF-01-3, -5 e -6 | 1 | A fazer |
| PF-T01.2 | Carregar as listas e os parâmetros padrão com os valores hoje fixos no código e na planilha | Fábio Pimentel (Champion) | SPEC-PF-01 | Todas as listas preenchidas.<br>Parâmetros com padrão e selo de premissa. | CA-PF-01-4 | 1 | A fazer |
| PF-T01.3 | Construir a tela Configurações com abas, histórico, selo, aprovação e desativação de item usado | Fábio Pimentel (Champion) | SPEC-PF-01 | Incluir, editar, desativar, aprovar.<br>Apagar item usado recusado. | CA-PF-01-1, -2 e -4 | 1 | A fazer |
| PF-T01.4 | Trocar as listas e números fixos do código pela leitura da configuração e pôr o botão "Editar" nas telas afetadas | Fábio Pimentel (Champion) | SPEC-PF-01 | Formulários e cálculos leem a configuração.<br>Cálculo grava a versão. | CA-PF-01-6 e -7 | 1 | A fazer |
| PF-T01.5 | Restringir a edição de listas e parâmetros no servidor e na tela ao administrador, num único ponto de checagem que a SPEC-PF-02 troca pela ação "configurar" | Fábio Pimentel (Champion) | SPEC-PF-01 | 403 sem permissão.<br>Botão oculto. | CA-PF-01-8 | 1 | A fazer |
| PF-T01.6 | Revisar com a Direção os padrões da carga inicial e registrar quais ficam como premissa | Direção Fortimber | SPEC-PF-01 | Lista de parâmetros com dono e situação. | CA-PF-01-4 | 1 | A fazer |
| PF-T02.1 | Criar grupos, matriz, exceções e auditoria, carregar os grupos e a matriz padrão e migrar os papéis antigos | Fábio Pimentel (Champion) | SPEC-PF-02 | Oito grupos com a matriz.<br>Usuários convertidos.<br>Conversão na auditoria. | CA-PF-02-7 | 1 | A fazer |
| PF-T02.2 | Calcular a permissão efetiva (grupo + exceções, negar vence) e reescrever as regras do servidor sobre ela, incluindo "configurar" da SPEC-PF-01 | Fábio Pimentel (Champion) | SPEC-PF-02 | Ação fora da matriz → 403.<br>Exceção vencida ignorada.<br>`role` fora das regras. | CA-PF-02-1, -3 e -7 | 1 | A fazer |
| PF-T02.3 | Filtrar no servidor os campos de preço e financeiros e esconder menu, botões e campos conforme a permissão efetiva | Fábio Pimentel (Champion) | SPEC-PF-02 | Campos ausentes na API e na exportação.<br>Menu por grupo. | CA-PF-02-1 e -2 | 1 | A fazer |
| PF-T02.4 | Construir as telas Usuários, Grupos e Minha conta com desativação, reset de senha, exceções e proteção do último administrador | Fábio Pimentel (Champion) | SPEC-PF-02 | Telas funcionando.<br>Último administrador protegido.<br>Desativado não entra. | CA-PF-02-4, -5, -6 e -8 | 1 | A fazer |
| PF-T02.5 | Revisar e aprovar a matriz padrão grupo × página × ação e a lista de pessoas por grupo | Direção Fortimber | SPEC-PF-02 | Matriz aprovada ou ajustada com motivo.<br>Pessoas com grupo. | CA-PF-02-1 | 1 | A fazer |
| PF-T03.1 | Criar as coleções de definição, opção e valor de campo personalizado com histórico e as regras de desativação e de tipo | Fábio Pimentel (Champion) | SPEC-PF-03 | Migração aplicada.<br>Apagar com valor e mudar tipo recusados. | CA-PF-03-3, -4 e -7 | 1 | A fazer |
| PF-T03.2 | Construir a aba "Campos do contrato" em Configurações, protegida por "configurar" | Fábio Pimentel (Champion) | SPEC-PF-03 | Criar, editar, desativar, ordenar.<br>403 sem permissão. | CA-PF-03-1 e -8 | 1 | A fazer |
| PF-T03.3 | Mostrar e gravar os campos no bloco "Outros campos" do cadastro e do detalhe, por alvo e mercado | Fábio Pimentel (Champion) | SPEC-PF-03 | Campos certos por alvo e mercado.<br>Vazio continua vazio. | CA-PF-03-1, -2 e -4 | 1 | A fazer |
| PF-T03.4 | Permitir campo local no contrato e a promoção a campo global | Fábio Pimentel (Champion) | SPEC-PF-03 | Local só no contrato.<br>Promovido em todos. | CA-PF-03-5 | 1 | A fazer |
| PF-T03.5 | Incluir os campos ativos como colunas opcionais na lista e na exportação | Fábio Pimentel (Champion) | SPEC-PF-03 | Coluna escolhida pelo usuário.<br>Exportação com os campos. | CA-PF-03-6 | 1 | A fazer |
| PF-T04.1 | Fechar com a Carol a lista de campos do contrato mãe (padrão e personalizados) e cadastrar os personalizados | Carol (Comercial/Contratos) | SPEC-PF-04 | Lista assinada.<br>Personalizados criados na SPEC-PF-03. | CA-PF-04-9 | 2 | A fazer |
| PF-T04.2 | Criar a rota única de cadastro e edição no servidor que grava contrato, item, valores e campos juntos, com as validações e o autor do servidor | Fábio Pimentel (Champion) | SPEC-PF-04 | Tudo ou nada.<br>Duplicado recusado.<br>Rascunho fora do saldo. | CA-PF-04-1 a -5 | 2 | A fazer |
| PF-T04.3 | Refazer o formulário de cadastro com listas da Configurações, valores por moeda com histórico, campos personalizados e rascunho | Fábio Pimentel (Champion) | SPEC-PF-04 | Listas lidas da configuração.<br>Preço oculto sem permissão. | CA-PF-04-4 a -6 | 2 | A fazer |
| PF-T04.4 | Migrar os contratos existentes para o modelo único de quantidade e fazer lista, detalhe e Visão Geral lerem só do item | Fábio Pimentel (Champion) | SPEC-PF-04 | Relatório antes/depois.<br>Lista "quantidade a confirmar". | CA-PF-04-7 | 2 | A fazer |
| PF-T04.5 | Importar a planilha atual de contratos pela tela Cargas usando a mesma rota de cadastro | Fábio Pimentel (Champion) | SPEC-PF-04 | Modelo de planilha.<br>Rejeição por linha.<br>Reversão. | CA-PF-04-8 | 2 | A fazer |
| PF-T04.6 | Validar o cadastro com contratos reais e decidir os casos de "quantidade a confirmar" | Carol (Comercial/Contratos) | SPEC-PF-04 | Cadastro aprovado.<br>Cada caso com decisão. | CA-PF-04-1 e -7 | 2 | A fazer |
| PF-T05.1 | Criar a rota de desdobramento no servidor que valida a tolerância vigente e cria os filhos com item, código e herança numa só operação | Fábio Pimentel (Champion) | SPEC-PF-05 | Tudo ou nada.<br>Tolerância da configuração.<br>Herança travada. | CA-PF-05-1, -2, -3 e -6 | 2 | A fazer |
| PF-T05.2 | Construir a tela "Desdobrar" com grade, soma ao vivo e o painel de quantidades e estados da mãe | Fábio Pimentel (Champion) | SPEC-PF-05 | Grade com herança e edição.<br>Painel e estados recalculados. | CA-PF-05-4 e -5 | 2 | A fazer |
| PF-T05.3 | Criar o pedido de aprovação de excedente com justificativa e a decisão da Direção | Fábio Pimentel (Champion) | SPEC-PF-05 | Filhos só após aprovação.<br>Modo "bloquear" recusa. | CA-PF-05-3 e -8 | 2 | A fazer |
| PF-T05.4 | Criar "Mover volume" entre filhos com motivo e histórico | Fábio Pimentel (Champion) | SPEC-PF-05 | Motivo obrigatório.<br>Soma da mãe inalterada. | CA-PF-05-7 | 2 | A fazer |
| PF-T05.5 | Desdobrar mães reais em homologação e conferir o painel com a planilha atual | Carol (Comercial/Contratos) | SPEC-PF-05 | Painel igual à planilha ou diferença explicada. | CA-PF-05-1, -4 e -5 | 2 | A fazer |
| PF-T06.1 | Criar a coleção de etapas com padrões, códigos legados e a aba "Etapas" em Configurações | Fábio Pimentel (Champion) | SPEC-PF-06 | Etapas padrão criadas.<br>Edição com vigência e histórico. | CA-PF-06-1 | 2 | A fazer |
| PF-T06.2 | Migrar `status_codigo`/`setor_atual`/`processo_etapa` para a etapa configurada, com relatório | Fábio Pimentel (Champion) | SPEC-PF-06 | Campos originais preservados.<br>Casos ambíguos no relatório. | CA-PF-06-2 e -8 | 2 | A fazer |
| PF-T06.3 | Implementar Avançar, Aprovar, Reprovar e Voltar no servidor, com "o que falta" | Fábio Pimentel (Champion) | SPEC-PF-06 | Regras 3 a 7 e 9.<br>403 sem permissão. | CA-PF-06-3, -4 e -5 | 2 | A fazer |
| PF-T06.4 | Gravar a linha do tempo em todas as gravações e exibir a aba no detalhe | Fábio Pimentel (Champion) | SPEC-PF-06 | Antes/depois e autor do servidor.<br>Valores conforme permissão. | CA-PF-06-6 | 2 | A fazer |
| PF-T06.5 | Criar "Meus contratos" e filtros por etapa e setor | Fábio Pimentel (Champion) | SPEC-PF-06 | Lista por setor do grupo. | CA-PF-06-7 | 2 | A fazer |
| PF-T06.6 | Validar etapas, campos obrigatórios e o relatório da migração | Carol (Comercial/Contratos) | SPEC-PF-06 | Etapas a confirmar resolvidas.<br>Setores e prazos aprovados pela Direção. | CA-PF-06-2 e -3 | 2 | A fazer |
| PF-T07.1 | Criar `contratos_versoes`, migrar a versão 1 e ligar o item de quantidade à versão vigente | Fábio Pimentel (Champion) | SPEC-PF-07 | Versão 1 para todos.<br>Saldo igual ao anterior. | CA-PF-07-1 | 2 | A fazer |
| PF-T07.2 | Implementar proposta e aprovação de aditivo no servidor, com cadeado e aba "Versões" | Fábio Pimentel (Champion) | SPEC-PF-07 | Regras 1 a 5.<br>403 sem permissão. | CA-PF-07-2, -3 e -4 | 2 | A fazer |
| PF-T07.3 | Exibir excedente no filho e na mãe e expor a condição para a regra de alerta | Fábio Pimentel (Champion) | SPEC-PF-07 | Vermelho e valor em m³.<br>Tolerância lida do parâmetro. | CA-PF-07-5 | 2 | A fazer |
| PF-T07.4 | Implementar Cancelar, Reativar e Encerrar com as regras de mãe e filhos | Fábio Pimentel (Champion) | SPEC-PF-07 | Regras 7 a 11.<br>Lista de filhos pendentes. | CA-PF-07-6, -7 e -8 | 2 | A fazer |
| PF-T07.5 | Validar aditivos, cancelamento e encerramento com uma família real de contratos | Carol (Comercial/Contratos) | SPEC-PF-07 | Cenário com aditivo, cancelado e encerrado conferido. | CA-PF-07-2, -6 e -8 | 2 | A fazer |
| PF-T07.6 | Aprovar a regra de encerramento da mãe e a tolerância de excedente | Direção Fortimber | SPEC-PF-07 | Parâmetros aprovados (aprovador e data); selo removido. | CA-PF-07-5 e -8 | 2 | A fazer |
| PF-T21.1 | Criar a aba "Fluxo de trabalho" com modo de atribuição, pessoas, %, continuidade e checklist por etapa, no padrão de parâmetro | Fábio Pimentel (Champion) | SPEC-PF-21 | Cinco modos editáveis.<br>Soma de % validada.<br>Checklist padrão da CoC. | CA-PF-21-1 e -2 | 2 | A fazer |
| PF-T21.2 | Atribuir o responsável no servidor ao entrar na etapa, com continuidade, "Pegar para mim", "Reatribuir" e registro da regra | Fábio Pimentel (Champion) | SPEC-PF-21 | Regras 2 a 9.<br>Concorrência tratada. | CA-PF-21-1, -3, -7 e -9 | 2 | A fazer |
| PF-T21.3 | Exibir o checklist no contrato com marca, anexo e autor do servidor e ligá-lo ao "Falta para avançar" | Fábio Pimentel (Champion) | SPEC-PF-21 | Regras 10 a 12 e 14.<br>403 sem permissão. | CA-PF-21-4, -5 e -6 | 2 | A fazer |
| PF-T21.4 | Redistribuir os contratos de usuário desativado e filtrar "Meus contratos" e "O que fazer agora" por responsável | Fábio Pimentel (Champion) | SPEC-PF-21 | Só usuários ativos.<br>"Sem dono" à parte. | CA-PF-21-8 e -10 | 2 | A fazer |
| PF-T21.5 | Validar modos, pessoas e checklists de cada etapa com as áreas e obter a aprovação da Direção | Carol (Comercial/Contratos) | SPEC-PF-21 | Checklist da CoC conferido pela Documentação florestal.<br>Selo "premissa não aprovada" retirado. | CA-PF-21-1 e -4 | 2 | A fazer |
| PF-T22.1 | Criar as coleções de comentários e versões e a área "Atividade" com "Comentários" e "Histórico" na mãe e no filho | Fábio Pimentel (Champion) | SPEC-PF-22 | Autor e hora do servidor.<br>"Histórico" só leitura. | CA-PF-22-1 e -2 | 2 | A fazer |
| PF-T22.2 | Implementar editar com prazo por parâmetro e apagar só pelo Administrador, conferidos no servidor | Fábio Pimentel (Champion) | SPEC-PF-22 | Marca "editado".<br>"Comentário removido" com motivo. | CA-PF-22-3 e -4 | 2 | A fazer |
| PF-T22.3 | Implementar a menção de pessoa e de grupo com checagem de acesso, aviso no sino e item no "O que fazer agora" | Fábio Pimentel (Champion) | SPEC-PF-22 | Só usuários ativos.<br>Sem envio externo. | CA-PF-22-5, -6, -7 e -9 | 2 | A fazer |
| PF-T22.4 | Agregar os comentários no Cliente 360 respeitando a permissão de cada contrato | Fábio Pimentel (Champion) | SPEC-PF-22 | Contrato sem acesso não aparece. | CA-PF-22-8 | 2 | A fazer |
| PF-T22.5 | Validar o uso de comentários e menções com Produção e Documentação florestal e aprovar os parâmetros com a Direção | Carol (Comercial/Contratos) | SPEC-PF-22 | Prazo de edição e menção de grupo aprovados. | CA-PF-22-3 e -7 | 2 | A fazer |
| PF-T23.1 | Montar o Contrato 360 do filho em três colunas com árvore, régua, indicadores, seções e coluna direita fixa | Fábio Pimentel (Champion) | SPEC-PF-23 | Sem sub-rotas.<br>Seções independentes. | CA-PF-23-1, -2, -3 e -4 | 2 | A fazer |
| PF-T23.2 | Montar o Contrato 360 da mãe e o Cliente 360 | Fábio Pimentel (Champion) | SPEC-PF-23 | Barra por etapa.<br>Comentários agregados. | CA-PF-23-4 e -5 | 2 | A fazer |
| PF-T23.3 | Criar a faixa de indicadores clicáveis e os três tipos de gráfico nos sete painéis | Fábio Pimentel (Champion) | SPEC-PF-23 | Produção e Estoque nas visões indicadas.<br>Fórmula visível. | CA-PF-23-6 | 2 | A fazer |
| PF-T23.4 | Criar o "O que fazer agora" com responsável, menções e exceções | Fábio Pimentel (Champion) | SPEC-PF-23 | Mesma lista em todas as páginas iniciais. | CA-PF-23-9 | 2 | A fazer |
| PF-T23.5 | Aplicar a permissão de valores no servidor nas três páginas e o layout de celular | Fábio Pimentel (Champion) | SPEC-PF-23 | Resposta sem valores para quem não pode.<br>Uma coluna no celular. | CA-PF-23-7 e -8 | 2 | A fazer |
| PF-T23.6 | Validar Contrato 360, Cliente 360 e painéis com as áreas e aprovar os indicadores com a Direção | Carol (Comercial/Contratos) | SPEC-PF-23 | Painéis conferidos por Produção, Logística e Financeiro. | CA-PF-23-4, -5 e -6 | 2 | A fazer |
| PF-T23.7 | Construir a página "Meu dia" com os afazeres da pessoa, tarefas pessoais, progresso e contagem por tipo | Fábio Pimentel (Champion) | SPEC-PF-23 | Quatro origens + tarefas pessoais.<br>Sem duplicidade.<br>"Feito" não resolve exceção. | CA-PF-23-10 | 2 | A fazer |
| PF-T23.8 | Construir o Manual de uso (capítulos, busca, "?" contextual em todas as telas e edição pelo administrador) | Fábio Pimentel (Champion) | SPEC-PF-23 | "?" abre o capítulo certo.<br>Busca funciona.<br>Edição com histórico. | CA-PF-23-11 | 2 | A fazer |
| PF-T23.9 | Construir o tour guiado de boas-vindas (passos editáveis, convite na primeira visita, botão no Painel, endereço #tour, teclado) | Fábio Pimentel (Champion) | SPEC-PF-23 | Três formas de abrir.<br>Destaque certo em cada passo.<br>Textos editáveis. | CA-PF-23-12 | 2 | A fazer |
| PF-T08.1 | Criar as coleções de produção e ROM e migrar os ROMs existentes | Fábio Pimentel (Champion) | SPEC-PF-08 | Coleções com acesso por grupo.<br>Migração sem evento duplicado. | CA-PF-08-1 | 3 | A fazer |
| PF-T08.2 | Construir a aba "Produção" e os formulários manuais com as regras de unidade, duplicidade e "sem dado" | Fábio Pimentel (Champion) | SPEC-PF-08 | Regras 1 a 5 e 8.<br>`registrarROM` sem tolerância fixa. | CA-PF-08-2, -4, -7 e -8 | 3 | A fazer |
| PF-T08.3 | Criar os modelos de planilha por fonte e ligar à pré-validação, publicação e reversão de Cargas | Fábio Pimentel (Champion) | SPEC-PF-08 | Três modelos.<br>Reversão exata. | CA-PF-08-3 e -4 | 3 | A fazer |
| PF-T08.4 | Criar a lista "não alocada" com vínculo manual e a condição de tolerância ROM × contratado | Fábio Pimentel (Champion) | SPEC-PF-08 | Sem vínculo automático.<br>Tolerância lida do parâmetro. | CA-PF-08-5 e -6 | 3 | A fazer |
| PF-T08.5 | Fornecer as planilhas-exemplo e validar cargas e ROMs com produção real | Produção Fortimber | SPEC-PF-08 | Uma carga por fonte conferida.<br>Tolerância aprovada. | CA-PF-08-3 e -6 | 3 | A fazer |
| PF-T09.1 | Criar a coleção de posições de estoque com lançamento manual e planilha por Cargas | Fábio Pimentel (Champion) | SPEC-PF-09 | Fonte e data de referência.<br>Reversão volta à posição anterior. | CA-PF-09-1 e -6 | 3 | A fazer |
| PF-T09.2 | Criar reservas com checagem no servidor, liberação ao cancelar e consumo ao embarcar | Fábio Pimentel (Champion) | SPEC-PF-09 | Regras 1, 3 e 4.<br>Concorrência tratada. | CA-PF-09-2 e -3 | 3 | A fazer |
| PF-T09.3 | Calcular a disponibilidade futura e construir a tela "Disponibilidade" com filtros e fórmula | Fábio Pimentel (Champion) | SPEC-PF-09 | Físico e estimado separados.<br>"Sem dado" no lugar de zero. | CA-PF-09-4, -5 e -6 | 3 | A fazer |
| PF-T09.4 | Expor a condição "reserva acima do disponível" para os alertas | Fábio Pimentel (Champion) | SPEC-PF-09 | Reservas mantidas.<br>Condição ativa após carga. | CA-PF-09-7 | 3 | A fazer |
| PF-T09.5 | Fornecer a planilha de estoque e conferir a disponibilidade de dois produtos | Produção Fortimber | SPEC-PF-09 | Planilha de conferência assinada. | CA-PF-09-5 | 3 | A fazer |
| PF-T10.1 | Calcular o saldo a produzir por filho ativo e construir a lista e a visão por mês | Fábio Pimentel (Champion) | SPEC-PF-10 | Regras 2 a 6.<br>Grupos "sem dado" e "sem prazo". | CA-PF-10-1, -2 e -3 | 3 | A fazer |
| PF-T10.2 | Criar o parâmetro de critério de alocação e o cálculo de lacuna com a condição de alerta | Fábio Pimentel (Champion) | SPEC-PF-10 | Regras 7, 8 e 10.<br>Versão do parâmetro gravada. | CA-PF-10-4 e -5 | 3 | A fazer |
| PF-T10.3 | Construir a visão de priorização informativa e a exportação por permissão | Fábio Pimentel (Champion) | SPEC-PF-10 | Regra 9.<br>Nada gravado. | CA-PF-10-6 | 3 | A fazer |
| PF-T10.4 | Conferir a necessidade de 10 filhos reais com o cálculo da Produção | Produção Fortimber | SPEC-PF-10 | Planilha de conferência assinada. | CA-PF-10-7 | 3 | A fazer |
| PF-T10.5 | Aprovar o critério de alocação da oferta | Direção Fortimber | SPEC-PF-10 | Parâmetro aprovado (aprovador e data); selo removido. | CA-PF-10-4 | 3 | A fazer |
| PF-T11.1 | Definir os tipos de documento, as etapas que travam e os dias de aviso | Documentação florestal Fortimber | SPEC-PF-11 | Lista aprovada com aprovador e data. | CA-PF-11-2 | 4 | A fazer |
| PF-T11.2 | Criar a aba "Tipos de documento" e a coleção `documentos_contrato` com a aba "Documentação" no filho | Fábio Pimentel (Champion) | SPEC-PF-11 | CoC, AUTEF e CITES editáveis.<br>Tipos configuráveis por mercado, certificação e espécie. | CA-PF-11-1, -2 e -8 | 4 | A fazer |
| PF-T11.3 | Ligar os documentos obrigatórios ao "Avançar" e a regra "documento vencendo" à fila de alertas | Fábio Pimentel (Champion) | SPEC-PF-11 | "Avançar" mostra o que falta.<br>Alerta único por documento. | CA-PF-11-3 e -6 | 4 | A fazer |
| PF-T11.4 | Criar `guias_florestais` e a carga da planilha do SISFLORA com modelo, duplicidade e reversão | Fábio Pimentel (Champion) | SPEC-PF-11 | Cabeçalho validado.<br>Soma vinculada ≤ volume da GF. | CA-PF-11-4 e -5 | 4 | A fazer |
| PF-T11.5 | Construir o painel "Trilha de origem" com as lacunas | Fábio Pimentel (Champion) | SPEC-PF-11 | Elos GF/AUTEF → ROM → embarque visíveis. | CA-PF-11-7 | 4 | A fazer |
| PF-T11.6 | Exportar do SISFLORA a planilha de homologação e conferir a trilha de 5 filhos | Documentação florestal Fortimber | SPEC-PF-11 | Planilha entregue.<br>Conferência assinada. | CA-PF-11-4 e -7 | 4 | A fazer |
| PF-T12.1 | Entrar com e-CPF no perfil de exportador, gerar a chave de acesso de validação e de produção e entregar ao Administrador | Representante Siscomex da Fortimber | SPEC-PF-12 | Chaves geradas.<br>Validade informada. | CA-PF-12-2 | 4 | A fazer |
| PF-T12.2 | Criar a aba "Exportação" com LPCO e DU-E editáveis, fonte por campo e modelo de planilha | Fábio Pimentel (Champion) | SPEC-PF-12 | Manual e planilha funcionando sem a leitura automática. | CA-PF-12-1 | 4 | A fazer |
| PF-T12.3 | Construir o leitor agendado do Portal Único com a chave como segredo e o registro de execução | Fábio Pimentel (Champion) | SPEC-PF-12 | Janela 01h–03h e intervalo de 60 s respeitados.<br>Chave fora de URL e tela. | CA-PF-12-2, -3, -4 e -8 | 4 | A fazer |
| PF-T12.4 | Ligar divergências e alertas (exigência, vencimento, chave vencendo) às filas da PF-16 | Fábio Pimentel (Champion) | SPEC-PF-12 | Alerta único.<br>Divergência com os dois valores. | CA-PF-12-5, -6 e -7 | 4 | A fazer |
| PF-T12.5 | Conferir no ambiente de validação 5 LPCOs e 3 DU-Es contra o portal | Documentação florestal Fortimber | SPEC-PF-12 | Conferência assinada. | CA-PF-12-2 | 4 | A fazer |
| PF-T13.1 | Entregar ao Administrador o login do Portal do Cliente e indicar 3 a 5 contêineres para a prova | Logística Fortimber | SPEC-PF-13 | Credencial gravada como segredo.<br>Contêineres indicados. | CA-PF-13-2 | 4 | A fazer |
| PF-T13.2 | Corrigir o conector (`data_container_porto` só em `embarques`, valores de `fonte`) e criar os campos novos e `atracacoes` | Fábio Pimentel (Champion) | SPEC-PF-13 | Nenhuma gravação de campo inexistente.<br>Campos criados por migração. | CA-PF-13-2 e -8 | 4 | A fazer |
| PF-T13.3 | Criar a aba "Embarque" com lista de contêineres, entrada manual e modelo de planilha | Fábio Pimentel (Champion) | SPEC-PF-13 | Manual e planilha funcionando sem a leitura automática. | CA-PF-13-1 | 4 | A fazer |
| PF-T13.4 | Agendar a leitura de contêineres e de atracação com 4 consultas/min, token de 6 h e registro de execução | Fábio Pimentel (Champion) | SPEC-PF-13 | Frequência editável em Fontes.<br>Credencial fora de URL e tela. | CA-PF-13-3 e -7 | 4 | A fazer |
| PF-T13.5 | Ligar alerta de deadline, divergência de contêiner e sugestão de "Embarcado" à PF-16 e ao "Avançar" | Fábio Pimentel (Champion) | SPEC-PF-13 | Alerta único.<br>Etapa muda só com confirmação. | CA-PF-13-4, -5 e -6 | 4 | A fazer |
| PF-T13.6 | Conferir a leitura dos contêineres indicados contra o Portal do Cliente | Logística Fortimber | SPEC-PF-13 | Conferência assinada. | CA-PF-13-2 | 4 | A fazer |
| PF-T14.1 | Aprovar o nível do projeto e criar no Omie os projetos dos filhos ativos, passando a escolher o projeto nos lançamentos | Financeiro Fortimber | SPEC-PF-14 | Parâmetro aprovado.<br>Projetos criados nas empresas certas. | CA-PF-14-1 e -2 | 4 | A fazer |
| PF-T14.2 | Criar os parâmetros, ampliar `projetos_omie` e a lista de contratos sem projeto | Fábio Pimentel (Champion) | SPEC-PF-14 | Pendências por empresa com o nome a criar. | CA-PF-14-1 | 4 | A fazer |
| PF-T14.3 | Reescrever o vínculo em três níveis com selo "conferir" e fila para sem vínculo | Fábio Pimentel (Champion) | SPEC-PF-14 | Ordem projeto → número → observação.<br>Nada por aproximação. | CA-PF-14-2, -3 e -4 | 4 | A fazer |
| PF-T14.4 | Agendar a leitura "apenas alterados" por empresa, dentro dos limites do Omie, com registro de execução | Fábio Pimentel (Champion) | SPEC-PF-14 | Frequência editável em Fontes.<br>Sem duplicação. | CA-PF-14-6 | 4 | A fazer |
| PF-T14.5 | Criar entrada manual e planilha, recebimento, câmbio e custo no filho e a margem por parâmetro | Fábio Pimentel (Champion) | SPEC-PF-14 | Margem oculta por parâmetro e permissão no servidor. | CA-PF-14-5 e -7 | 4 | A fazer |
| PF-T14.6 | Reconciliar 10 filhos entre o sistema e o Omie | Financeiro Fortimber | SPEC-PF-14 | Planilha assinada.<br>Diferenças classificadas. | CA-PF-14-8 | 4 | A fazer |
| PF-T15.1 | Aprovar a lista "O que parou" e os grupos que registram avisos | Direção Fortimber | SPEC-PF-15 | Lista e grupos aprovados com aprovador e data. | CA-PF-15-7 | 5 | A fazer |
| PF-T15.2 | Criar as coleções e a tela "Avisos" com alcance, prévia dos afetados, edição e cancelamento com histórico | Fábio Pimentel (Champion) | SPEC-PF-15 | Prévia mostra os afetados.<br>Nada é apagado. | CA-PF-15-5, -6 e -7 | 5 | A fazer |
| PF-T15.3 | Mostrar faixa, ícone e cartão e acrescentar o texto da paralisação aos alertas de prazo | Fábio Pimentel (Champion) | SPEC-PF-15 | Só contratos no alcance.<br>Alertas continuam abertos. | CA-PF-15-1 e -2 | 5 | A fazer |
| PF-T15.4 | Calcular os dias parados no encerramento e gravar na linha do tempo sem mudar o prazo | Fábio Pimentel (Champion) | SPEC-PF-15 | Alcance dinâmico e sobreposição tratados. | CA-PF-15-3 e -4 | 5 | A fazer |
| PF-T15.5 | Conferir os dias parados de 6 contratos de homologação | Direção Fortimber | SPEC-PF-15 | Conferência assinada. | CA-PF-15-3 | 5 | A fazer |
| PF-T16.1 | Criar a configuração das 14 regras de alerta com padrão, severidade, setor, vigência e histórico | Fábio Pimentel (Champion) | SPEC-PF-16 | Regras listadas e editáveis.<br>Selo de premissa não aprovada. | CA-PF-16-1 | 5 | A fazer |
| PF-T16.2 | Evoluir `divergencias` para fila de exceções e migrar os itens atuais com mapeamento de estados | Fábio Pimentel (Champion) | SPEC-PF-16 | Estados novos.<br>Itens antigos preservados. | CA-PF-16-9 | 5 | A fazer |
| PF-T16.3 | Construir a rotina agendada e a reavaliação por evento, com deduplicação e reabertura do mesmo item | Fábio Pimentel (Champion) | SPEC-PF-16 | Um item por chave.<br>Resolvida reabre. | CA-PF-16-2, -3 e -4 | 5 | A fazer |
| PF-T16.4 | Construir a tela "Exceções" com filtros, tratamento justificado e permissão por setor no servidor | Fábio Pimentel (Champion) | SPEC-PF-16 | Justificativa obrigatória.<br>403 fora do setor. | CA-PF-16-5 e -6 | 5 | A fazer |
| PF-T16.5 | Ligar o sino às exceções abertas do setor e mostrar o selo de paralisação ativa | Fábio Pimentel (Champion) | SPEC-PF-16 | Contagem do sino = fila filtrada.<br>Selo nos alertas de prazo. | CA-PF-16-7 e -8 | 5 | A fazer |
| PF-T16.6 | Validar os limites das regras de cada setor (Produção, Documentação florestal, Logística, Financeiro, Comercial) | Direção Fortimber | SPEC-PF-16 | Limites aprovados com aprovador e data. | CA-PF-16-1 | 5 | A fazer |
| PF-T17.1 | Atualizar o catálogo de fontes do pacote por migração nova e marcar a área de dados como descartada | Fábio Pimentel (Champion) | SPEC-PF-17 | Nove fontes com tipo e dono.<br>Área de dados descartada, não apagada. | CA-PF-17-1 | 5 | A fazer |
| PF-T17.2 | Tornar a tela Fontes editável, com agenda das fontes automáticas e histórico | Fábio Pimentel (Champion) | SPEC-PF-17 | Edição com "configurar".<br>403 sem permissão. | CA-PF-17-2 | 5 | A fazer |
| PF-T17.3 | Publicar o modelo de planilha de cada fonte e validar cabeçalho, pré-visualização, duplicidade e reversão | Fábio Pimentel (Champion) | SPEC-PF-17 | Modelo para baixar.<br>Bloqueio de cabeçalho.<br>Sem duplicidade. | CA-PF-17-3, -4 e -5 | 5 | A fazer |
| PF-T17.4 | Unificar o registro de execução para carga, leitura automática e lançamento manual | Fábio Pimentel (Champion) | SPEC-PF-17 | Contagens, erro e autor do servidor. | CA-PF-17-6 | 5 | A fazer |
| PF-T17.5 | Calcular atraso e falha por fonte, avisar nos contratos dependentes e aplicar a fonte preferencial | Fábio Pimentel (Champion) | SPEC-PF-17 | Atraso pela frequência.<br>Selo "divergente". | CA-PF-17-7 e -8 | 5 | A fazer |
| PF-T17.6 | Conferir o modelo de planilha das fontes da própria área (SISFLORA, SISAP, SysApp, Dolphin, contratos) | Donos das fontes (Produção, Documentação florestal, Comercial/Contratos) | SPEC-PF-17 | Modelo aprovado por área. | CA-PF-17-3 | 5 | A fazer |
| PF-T18.1 | Calcular os indicadores do pacote no servidor com a versão do parâmetro e "aguardando definição" | Fábio Pimentel (Champion) | SPEC-PF-18 | Cálculo no servidor.<br>Sem percentual com premissa. | CA-PF-18-3, -4 e -5 | 5 | A fazer |
| PF-T18.2 | Montar os cartões da Visão Geral com fórmula, n/N, fonte, "atualizado em" e lista clicável | Fábio Pimentel (Champion) | SPEC-PF-18 | Contagem da lista = cartão. | CA-PF-18-1 e -2 | 5 | A fazer |
| PF-T18.3 | Aplicar os filtros combinados a cartões, listas e exportação | Fábio Pimentel (Champion) | SPEC-PF-18 | Sete filtros coerentes. | CA-PF-18-6 | 5 | A fazer |
| PF-T18.4 | Construir a exportação em planilha no servidor conforme "exportar" e "ver valores financeiros" | Fábio Pimentel (Champion) | SPEC-PF-18 | 403 sem permissão.<br>Colunas financeiras só com permissão. | CA-PF-18-7 e -8 | 5 | A fazer |
| PF-T18.5 | Conferir os números da Visão Geral com a amostra real | Direção Fortimber | SPEC-PF-18 | Planilha de conferência assinada. | CA-PF-18-9 | 5 | A fazer |
| PF-T19.1 | Tornar o repositório de código privado e reescrever o histórico sem dados reais de contratos | TI Fortimber | SPEC-PF-19 | Repositório privado.<br>Histórico limpo. | CA-PF-19-1 | 6 | A fazer |
| PF-T19.2 | Trocar as senhas que circularam e registrar a troca sem o valor | TI Fortimber | SPEC-PF-19 | Senha antiga recusada. | CA-PF-19-2 | 6 | A fazer |
| PF-T19.3 | Desativar a conta de teste compartilhada e neutralizar a promoção a administrador por migração nova | Fábio Pimentel (Champion) | SPEC-PF-19 | Conta não entra.<br>Sem promoção automática. | CA-PF-19-3 | 6 | A fazer |
| PF-T19.4 | Criar migração nova que apaga dados de teste e de demonstração, preservando os reais | Fábio Pimentel (Champion) | SPEC-PF-19 | Teste = 0.<br>Reais iguais. | CA-PF-19-4 | 6 | A fazer |
| PF-T19.5 | Remover código, componentes, rotas de faxina e telas sem uso | Fábio Pimentel (Champion) | SPEC-PF-19 | Rotas 404.<br>Build passa. | CA-PF-19-5 | 6 | A fazer |
| PF-T19.6 | Trocar a exportação da ata e das listas para download autenticado sem credencial na URL | Fábio Pimentel (Champion) | SPEC-PF-19 | Sem credencial na URL.<br>401 sem cabeçalho. | CA-PF-19-6 | 6 | A fazer |
| PF-T19.7 | Revisar todas as regras de acesso do servidor contra a matriz da PF-02 | Fábio Pimentel (Champion) | SPEC-PF-19 | Tabela completa conferida. | CA-PF-19-7 | 6 | A fazer |
| PF-T19.8 | Inventariar os segredos por nome, local, dono e rotação, todos no cofre do sistema | TI Fortimber | SPEC-PF-19 | Nenhum valor registrado. | CA-PF-19-8 | 6 | A fazer |
| PF-T19.9 | Configurar o backup e testar a restauração em homologação | TI Fortimber | SPEC-PF-19 | Contagens iguais. | CA-PF-19-9 | 6 | A fazer |
| PF-T19.10 | Separar o ambiente de homologação de produção | TI Fortimber | SPEC-PF-19 | Endereço, base e segredos próprios. | CA-PF-19-10 | 6 | A fazer |
| PF-T20.1 | Conduzir as sessões de aprovação dos parâmetros com Carol, Comercial, Produção, Documentação florestal/Logística e Financeiro | Kimberly Prestes (Consultora Adapta) | SPEC-PF-20 | Aprovador e data em cada parâmetro ou ressalva. | CA-PF-20-1 | 6 | A fazer |
| PF-T20.2 | Escolher a amostra real de 20 a 30 contratos com a composição mínima | Carol (Comercial/Contratos) | SPEC-PF-20 | Composição mínima conferida. | CA-PF-20-2 | 6 | A fazer |
| PF-T20.3 | Carregar a amostra no sistema e conferir contra a planilha de origem | Fábio Pimentel (Champion) | SPEC-PF-20 | Contagens conferidas. | CA-PF-20-2 | 6 | A fazer |
| PF-T20.4 | Redigir o roteiro com um cenário por CA das PF-01 a PF-19 | Kimberly Prestes (Consultora Adapta) | SPEC-PF-20 | Cada cenário aponta seu CA. | CA-PF-20-3 | 6 | A fazer |
| PF-T20.5 | Cadastrar os cenários na tela de UAT e ligar cada um ao grupo executor | Fábio Pimentel (Champion) | SPEC-PF-20 | Cenários visíveis por grupo. | CA-PF-20-3 | 6 | A fazer |
| PF-T20.6 | Executar o roteiro com contas individuais e registrar evidências | Representantes das áreas Fortimber | SPEC-PF-20 | Esperado, observado, evidência e autor. | CA-PF-20-4 e -5 | 6 | A fazer |
| PF-T20.7 | Registrar a decisão de aceite com ressalvas (dono e prazo) e exportar a ata para `05_entregas/pacote-final/` | Direção Fortimber | SPEC-PF-20 | Decisão no sistema.<br>Ata salva. | CA-PF-20-6 e -7 | 6 | A fazer |
