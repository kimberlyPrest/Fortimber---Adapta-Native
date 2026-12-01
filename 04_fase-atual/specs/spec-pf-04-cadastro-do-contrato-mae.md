# SPEC-PF-04 — Cadastro completo do contrato mãe

**Fase:** 2 a 5 (pacote final) — Onda 2 (Contrato)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (cadastro de contratos); §6 (entidades, quantidade e saldo; dado ausente nunca vira zero); §8 Fases 2 a 5; §12 (campos do contrato a fechar); Emenda de 01/12/2026
**Degrau da solução:** extensão — reaproveita `ContratoNovo.tsx`, `criarContrato`, `contratos_valores`, `contratos_itens` e o hook de saldo; a gravação passa a ser uma rota única no servidor e a quantidade contratada passa a viver só no item usado pelo saldo.

## Resultado observável

A Carol cadastra um contrato mãe completo numa tela só, escolhendo tudo nas listas da Configurações, e o contrato já nasce com saldo. A quantidade contratada vive num só lugar, o item de quantidade, e lista, detalhe, desdobramento e Visão Geral leem dele. Os contratos que já existem foram migrados sem perder saldo. A planilha atual de contratos entra pelo mesmo caminho, na tela Cargas.

## Limites e dependências

- **Inclui:**
  - formulário com: código, data do contrato, cliente/importador, trade, representante, mercado, local/unidade, empresa do grupo, espécie, produto, quantidade e unidade, contêineres, certificação, CITES (número e validade), prazo de entrega, observação e os campos personalizados da SPEC-PF-03;
  - valores por moeda: moeda principal, preço por m³, valor total, taxa para R$ com data e fonte, com histórico;
  - código sugerido pelo formato configurado e recusado se duplicado;
  - rascunho;
  - rota única no servidor que grava contrato, item de quantidade, valores e campos personalizados juntos (tudo ou nada);
  - migração dos contratos existentes para o modelo único de quantidade;
  - edição dos dados do contrato com histórico;
  - importação da planilha atual de contratos pela tela Cargas, com pré-validação, publicação e reversão;
  - sessão com a Carol para fechar os campos.
- **Fora de escopo:** criação de filhos (SPEC-PF-05); etapas, aprovação e linha do tempo completa (SPEC-PF-06); aditivos e cancelamento (SPEC-PF-07); documentos e CoC do filho (SPEC-PF-11).
- **Entradas e pré-condições:** listas e parâmetros da SPEC-PF-01 (formato do código, espécies com CITES, moedas, unidades); permissões da SPEC-PF-02 ("criar", "editar", "ver dados de preço"); campos da SPEC-PF-03; planilha atual de contratos e lista de campos da Carol.
- **Saídas/artefatos:** rota de cadastro no servidor; formulário revisto; migração de quantidade com relatório antes/depois; modelo de planilha de contratos na tela Cargas; lista de campos aprovada pela Carol.
- **Dependências e responsáveis:** depende da SPEC-PF-01, da SPEC-PF-02 e da SPEC-PF-03. Carol (Comercial/Contratos) fecha os campos e valida o cadastro.
- **Risco e plano B:** se a migração encontrar contrato com quantidade diferente entre o contrato e o item, ele não é corrigido automaticamente: entra numa lista "quantidade a confirmar", com as duas leituras, e a Carol escolhe.
- **Rollback ou reversão:** a migração guarda a quantidade antiga de cada contrato e o relatório; a carga de planilha se reverte pela tela Cargas; a migração tem `down` só em homologação.

## Regras de negócio na tela

1. Código sugerido no formato configurado (padrão `IK` + ano com 2 dígitos + "-" + sequência), editável. Código já usado (inclusive em rascunho) é recusado: "Já existe o contrato <código>", com link para ele.
2. Cliente, trade, representante, mercado, local, empresa, espécie, produto, unidade, certificação e moeda vêm das listas da Configurações; item desativado não aparece.
3. Quantidade maior que zero; vazio não vira zero. Prazo de entrega igual ou depois da data do contrato.
4. Espécie marcada "exige CITES": o formulário mostra o bloco CITES e avisa "CITES obrigatório antes da etapa LPCO"; o avanço para LPCO fica bloqueado sem o número (aplicado na SPEC-PF-06).
5. Certificação FSC: o contrato mostra "CoC obrigatória"; o filho não passa da etapa Cadeia de custódia sem CoC (SPEC-PF-06 e SPEC-PF-11).
6. Valores: exatamente uma moeda principal; moeda não se repete; taxa para R$ exige data e fonte. Mudança de valor pede motivo e guarda o anterior.
7. Preço e valores só aparecem para quem tem "ver dados de preço"; os demais veem o contrato sem esse bloco.
8. "Salvar rascunho" aceita campos obrigatórios em branco; rascunho aparece na lista com o selo "rascunho" e **não conta em nenhum indicador nem saldo**.
9. "Salvar contrato" exige os obrigatórios; se qualquer parte falhar (valores, item, campo personalizado), nada é gravado e a tela mostra o motivo.
10. Autor e data do cadastro e de cada edição são gravados pelo servidor.
11. Na importação, linha com código duplicado, valor fora das listas ou quantidade inválida é rejeitada com o motivo; as linhas válidas seguem pelo mesmo caminho do cadastro.

## Fluxo e regras

1. Usuário com "criar" em Contratos abre "Novo contrato"; o código vem sugerido.
2. Preenche o formulário e escolhe "Salvar rascunho" ou "Salvar contrato".
3. O servidor valida as regras, grava contrato, item de quantidade (quantidade e unidade), valores e campos numa só operação e registra autor e data.
4. O hook de saldo calcula o saldo a partir do item; lista e detalhe mostram o contrato com saldo.
5. A migração cria o item que faltava em cada contrato existente a partir da quantidade atual, sem alterar os itens que já existem, e passa a ler a quantidade só do item.
6. A planilha de contratos é pré-validada, publicada e, se preciso, revertida pela tela Cargas.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Mãe de 320 m³, espécie sem CITES, USD principal | Contrato e item criados; saldo 320 m³ no detalhe | — |
| Limite | Rascunho sem espécie e sem quantidade | Salvo como rascunho; fora dos indicadores e do saldo | Completar e salvar contrato |
| Regra | Código já existente | Recusado com link para o contrato existente | Aceitar o próximo código sugerido |
| Regra | Espécie exige CITES, sem número | Contrato salvo com aviso "CITES obrigatório antes da etapa LPCO" | Informar o CITES |
| Falha | Erro ao gravar os valores | Nada gravado; mensagem com o motivo | Corrigir e salvar de novo |
| Falha | Contrato antigo com quantidades diferentes no contrato e no item | Fica em "quantidade a confirmar"; saldo não muda até a escolha | Carol escolhe a quantidade certa |
| Permissão | Usuário de Produção pede o contrato pela API | Resposta sem preço e valores; criar → 403 | — |

## Checklist de execução

- [ ] Sessão com a Carol: lista de campos fechada.
- [ ] Rota única de cadastro no servidor (tudo ou nada), com autor do servidor.
- [ ] Formulário com listas, valores por moeda, campos personalizados e rascunho.
- [ ] Migração de quantidade com relatório antes/depois e lista "quantidade a confirmar".
- [ ] Lista, detalhe, desdobramento e Visão Geral lendo a quantidade do item.
- [ ] Importação da planilha de contratos pela tela Cargas.

## Critérios de aceite

- [ ] **CA-PF-04-1:** contrato salvo pela tela tem item de quantidade e mostra saldo no detalhe e na lista, sem passo extra.
- [ ] **CA-PF-04-2:** falha simulada em qualquer parte da gravação não deixa contrato, item, valor ou campo gravado pela metade.
- [ ] **CA-PF-04-3:** código duplicado é recusado (tela, API e planilha) indicando o contrato existente.
- [ ] **CA-PF-04-4:** quantidade ≤ 0 ou vazia e prazo antes da data do contrato são recusados ao salvar contrato; espécie que exige CITES mostra o aviso.
- [ ] **CA-PF-04-5:** rascunho aparece com selo e não entra em nenhum indicador nem saldo.
- [ ] **CA-PF-04-6:** mudança de preço, moeda principal ou taxa fica no histórico com anterior, novo, motivo, autor do servidor e data; sem "ver dados de preço" o bloco não aparece nem vem na API.
- [ ] **CA-PF-04-7:** depois da migração, todo contrato existente tem a quantidade num só lugar, e o relatório mostra o saldo de cada um igual ao de antes (ou listado em "quantidade a confirmar"); nenhum contrato perde saldo.
- [ ] **CA-PF-04-8:** a planilha atual de contratos é importada pela tela Cargas com rejeição por linha e reversão da carga.
- [ ] **CA-PF-04-9:** a lista de campos aprovada pela Carol está toda no formulário (padrão ou personalizado).

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Criar contrato pela tela e abrir o detalhe | Sem item, sem saldo | Captura |
| GREEN | CA-PF-04-1 a -6 e -8 | Cadastrar mães nacionais e internacionais, rascunho, duplicado, falha simulada; importar planilha de teste | Conforme os critérios | Capturas, respostas da API e relatório da carga |
| REFACTOR/REGRESSÃO | CA-PF-04-7 e -9 | Migrar uma cópia da base; comparar saldos antes/depois; conferir campos com a Carol | Saldos iguais ou listados; campos completos | Relatório da migração e lista assinada |

**Dados/fixtures:** cópia da base de homologação com contratos com e sem item; planilha de teste com linhas válidas, duplicadas e fora das listas.
**Caminhos de erro obrigatórios:** código duplicado, quantidade vazia, prazo invertido, moeda principal duplicada, falha no meio da gravação, valor fora da lista na planilha.
**Evidência exigida:** relatório da migração com saldo antes/depois por contrato; capturas; relatório da carga.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T04.1 | Fechar com a Carol a lista de campos do contrato mãe (padrão e personalizados) e cadastrar os personalizados | Carol (Comercial/Contratos) | SPEC-PF-04 | Lista assinada.<br>Personalizados criados na SPEC-PF-03. | CA-PF-04-9 | A fazer |
| PF-T04.2 | Criar a rota única de cadastro e edição no servidor que grava contrato, item, valores e campos juntos, com as validações e o autor do servidor | Fábio Pimentel (Champion) | SPEC-PF-04 | Tudo ou nada.<br>Duplicado recusado.<br>Rascunho fora do saldo. | CA-PF-04-1 a -5 | A fazer |
| PF-T04.3 | Refazer o formulário de cadastro com listas da Configurações, valores por moeda com histórico, campos personalizados e rascunho | Fábio Pimentel (Champion) | SPEC-PF-04 | Listas lidas da configuração.<br>Preço oculto sem permissão. | CA-PF-04-4 a -6 | A fazer |
| PF-T04.4 | Migrar os contratos existentes para o modelo único de quantidade e fazer lista, detalhe e Visão Geral lerem só do item | Fábio Pimentel (Champion) | SPEC-PF-04 | Relatório antes/depois.<br>Lista "quantidade a confirmar". | CA-PF-04-7 | A fazer |
| PF-T04.5 | Importar a planilha atual de contratos pela tela Cargas usando a mesma rota de cadastro | Fábio Pimentel (Champion) | SPEC-PF-04 | Modelo de planilha.<br>Rejeição por linha.<br>Reversão. | CA-PF-04-8 | A fazer |
| PF-T04.6 | Validar o cadastro com contratos reais e decidir os casos de "quantidade a confirmar" | Carol (Comercial/Contratos) | SPEC-PF-04 | Cadastro aprovado.<br>Cada caso com decisão. | CA-PF-04-1 e -7 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
