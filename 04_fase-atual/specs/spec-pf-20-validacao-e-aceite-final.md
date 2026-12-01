# SPEC-PF-20 — Roteiro de validação e aceite final

**Fase:** 2 a 5 (pacote final) — Onda 6 (Segurança, limpeza e aceite)
**Status:** planejada
**Dono:** Kimberly Prestes (Consultora Adapta) e Direção Fortimber
**Origem no escopo:** Escopo §8 fases 2, 4 e 5 (aceite binário de cada fase); §10 (indicadores e medição); §14 (critério de encerramento); Emenda de 01/12/2026
**Degrau da solução:** reuso — tela e rotas de UAT existentes (`Uat.tsx`, `uat_responder.js`, `uat_decidir.js`, `uat_consolidar.js`, `uat_ata.js`), com contas individuais (PF-02) e a ata sem credencial na URL (PF-19).

## Resultado observável

As áreas donas aprovam, em sessões registradas, os parâmetros que até aqui valiam como premissa. Uma amostra real de 20 a 30 contratos é carregada e conferida. Representantes da Fortimber executam, com as próprias contas, um roteiro com um cenário por critério de aceite das SPECs PF-01 a PF-19, e cada cenário registra esperado, observado, evidência e quem respondeu. A Direção registra o aceite do pacote, com ressalvas que têm dono e prazo, e a ata fica em `05_entregas/pacote-final/`.

## Limites e dependências

- **Inclui:**
  - sessões de aprovação: Carol (cadastro e campos), Comercial, Produção, Documentação florestal/Logística e Financeiro (projeto do Omie), com a Direção aprovando o que for transversal;
  - parâmetros a aprovar: contrato ativo; marco de entrega por mercado; faturamento conta como entrega; unidades e tabela de conversões; fonte preferencial por campo; universo e período do indicador de 95%; tolerâncias (desdobramento, excedente, ROM × contratado); etapas, setores e campos obrigatórios por etapa;
  - amostra real de 20 a 30 contratos;
  - roteiro de validação com um cenário por CA das PF-01 a PF-19, cadastrado na tela de UAT;
  - execução, consolidação, decisão e ata.
- **Fora de escopo:** integração automática de SISFLORA, SISAP, SysApp e Dolphin; novas funcionalidades pedidas durante a validação (viram evolução registrada, fora do pacote).
- **Entradas e pré-condições:** PF-01 a PF-19 construídas ou com bloqueio registrado; contas individuais para todos os executores; conta de teste desativada (PF-19).
- **Saídas/artefatos:** `03_documentos/uat/roteiro-pacote-final.md`; atas das sessões de parâmetros; respostas no sistema; ata do aceite em `05_entregas/pacote-final/`.
- **Dependências e responsáveis:** consultora redige o roteiro e conduz as sessões; Champion cadastra cenários e carrega a amostra; áreas executam; Direção (Vinícius e Fernanda) decide.
- **Risco e plano B:** parâmetro sem consenso na sessão continua como premissa, com selo e "aguardando definição" nos indicadores, e vira ressalva com dono e prazo; nunca se marca como aprovado.
- **Rollback ou reversão:** a validação pode ser repetida; a decisão nova substitui a anterior, mantendo o histórico.

## Regras de negócio na tela

1. Cada parâmetro aprovado mostra aprovador, data e vigência; o selo "premissa não aprovada" some só depois disso.
2. Responder um cenário exige estar logado com conta individual; o servidor grava quem respondeu e quando.
3. Cada cenário tem resultado aprovado, reprovado ou bloqueado; reprovado e bloqueado exigem observação e evidência.
4. Só a Direção (grupo com "aprovar" na UAT) registra a decisão do pacote: aceito, aceito com ressalvas ou não aceito.
5. Ressalva sem dono ou sem prazo é recusada: "Toda ressalva precisa de dono e prazo."
6. A ata é baixada por requisição autenticada, sem credencial na URL.
7. Cenário bloqueado por terceiro nunca aparece como aprovado.

## Fluxo e regras

1. A consultora agenda e conduz as sessões por área; cada aprovação é registrada no parâmetro (PF-01) e na ata da sessão.
2. O Champion carrega a amostra real e confere a composição mínima.
3. A consultora redige o roteiro, um cenário por CA, e o Champion cadastra na tela de UAT.
4. Os representantes executam com as próprias contas; reprovações voltam à SPEC de origem e são reexecutadas.
5. A Direção decide, registra ressalvas com dono e prazo e exporta a ata.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Todos os cenários aprovados | Aceite registrado e ata em `05_entregas/pacote-final/` | — |
| Limite | Leitura do Siscomex ainda sem chave de acesso | Cenário "bloqueado" com dono e prazo; entrada manual validada | Reexecutar depois |
| Regra | Parâmetro sem consenso | Continua premissa; ressalva com dono e prazo | Nova sessão |
| Falha | Cenário reprovado | Correção na SPEC de origem e nova rodada | — |
| Permissão | Executor de Produção responde cenário do Financeiro | Recusa pelo servidor | Responder com o próprio grupo |

## Checklist de execução

- [ ] Sessões de parâmetros realizadas e aprovações registradas.
- [ ] Amostra real com a composição mínima.
- [ ] Roteiro com um cenário por CA das PF-01 a PF-19.
- [ ] Cenários cadastrados na tela de UAT.
- [ ] Execução com contas individuais.
- [ ] Decisão da Direção, ressalvas com dono e prazo e ata exportada.

## Critérios de aceite

- [ ] **CA-PF-20-1:** cada parâmetro da lista tem aprovador e data registrados, ou consta como ressalva com dono e prazo.
- [ ] **CA-PF-20-2:** a amostra tem de 20 a 30 contratos reais, com pelo menos: 1 nacional, 1 internacional, 1 com aditivo, 1 com entrega parcial, 1 cancelado e 1 com divergência entre fontes.
- [ ] **CA-PF-20-3:** o roteiro tem um cenário para cada CA das SPECs PF-01 a PF-19, e cada cenário aponta o CA que prova.
- [ ] **CA-PF-20-4:** cada cenário registra esperado, observado, evidência e quem respondeu, com conta individual.
- [ ] **CA-PF-20-5:** nenhum cenário foi respondido pela conta de teste compartilhada.
- [ ] **CA-PF-20-6:** a decisão da Direção está registrada no sistema, e toda ressalva tem dono e prazo.
- [ ] **CA-PF-20-7:** a ata do aceite está em `05_entregas/pacote-final/`, exportada sem credencial na URL.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Antes da validação | Listar parâmetros com selo de premissa e cenários do pacote na tela de UAT | Parâmetros como premissa; nenhum cenário cadastrado | Captura |
| GREEN | CA-PF-20-1 a -5 | Sessões; carga da amostra; execução do roteiro | Aprovações e respostas registradas | Atas das sessões e respostas |
| REFACTOR/REGRESSÃO | CA-PF-20-6 e -7 | Reexecutar cenários reprovados; decidir; exportar a ata | Decisão e ata salvas | Ata em `05_entregas/pacote-final/` |

**Dados/fixtures:** amostra real escolhida pela Carol e pelo Financeiro, sem copiar dados de contrato para documentos do projeto (os documentos citam só o código do contrato).
**Caminhos de erro obrigatórios:** executor ausente na data, parâmetro sem consenso, fonte automática indisponível, cenário reprovado na segunda rodada.
**Evidência exigida:** atas das sessões, respostas no sistema e ata do aceite.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T20.1 | Conduzir as sessões de aprovação dos parâmetros com Carol, Comercial, Produção, Documentação florestal/Logística e Financeiro | Kimberly Prestes (Consultora Adapta) | SPEC-PF-20 | Aprovador e data em cada parâmetro ou ressalva. | CA-PF-20-1 | A fazer |
| PF-T20.2 | Escolher a amostra real de 20 a 30 contratos com a composição mínima | Carol (Comercial/Contratos) | SPEC-PF-20 | Composição mínima conferida. | CA-PF-20-2 | A fazer |
| PF-T20.3 | Carregar a amostra no sistema e conferir contra a planilha de origem | Fábio Pimentel (Champion) | SPEC-PF-20 | Contagens conferidas. | CA-PF-20-2 | A fazer |
| PF-T20.4 | Redigir o roteiro com um cenário por CA das PF-01 a PF-19 | Kimberly Prestes (Consultora Adapta) | SPEC-PF-20 | Cada cenário aponta seu CA. | CA-PF-20-3 | A fazer |
| PF-T20.5 | Cadastrar os cenários na tela de UAT e ligar cada um ao grupo executor | Fábio Pimentel (Champion) | SPEC-PF-20 | Cenários visíveis por grupo. | CA-PF-20-3 | A fazer |
| PF-T20.6 | Executar o roteiro com contas individuais e registrar evidências | Representantes das áreas Fortimber | SPEC-PF-20 | Esperado, observado, evidência e autor. | CA-PF-20-4 e -5 | A fazer |
| PF-T20.7 | Registrar a decisão de aceite com ressalvas (dono e prazo) e exportar a ata para `05_entregas/pacote-final/` | Direção Fortimber | SPEC-PF-20 | Decisão no sistema.<br>Ata salva. | CA-PF-20-6 e -7 | A fazer |

## Emendas

<!-- Append-only: mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
