# SPEC-PF-07 — Aditivos, cancelamento e encerramento

**Fase:** 2 a 5 (pacote final) — Onda 2 (Contrato)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (ciclo do contrato: aditivo, parcial, cancelado), §6 (regras: nunca sobrescrever, excedente visível), §8 fases 1 e 3, §12 (aceite com amostra de aditivo e cancelado); Emenda de 01/12/2026
**Degrau da solução:** extensão — os campos `cancelado_em`, `cancelado_por` e `motivo_cancelamento` e o cálculo de saldo (`on_evento_saldo.js`, que já mostra excedente negativo sem truncar) ganham versões de contrato, aprovação e regras de encerramento no servidor.

## Resultado observável

Uma mudança de quantidade, preço, prazo ou produto vira um aditivo: uma nova versão do contrato, com motivo e aprovação, sem apagar a anterior. O saldo passa a usar a versão vigente. Entrega acima do contratado aparece em vermelho como "excedente". Cancelar e encerrar seguem regras conferidas pelo servidor: a mãe só é cancelada ou encerrada depois de os filhos estarem resolvidos, e o sistema diz quais faltam.

## Limites e dependências

- **Inclui:**
  - coleção `contratos_versoes`: contrato, número da versão, campos alterados (m³, preço por m³ e moeda, prazo, produto, e espécie/mercado/certificação do filho), motivo, estado (proposta, aprovada, recusada), quem propôs, quem aprovou ou recusou e quando;
  - versão 1 criada na migração a partir dos dados atuais de cada contrato;
  - quantidade contratada do item (`contratos_itens`) atualizada pelo servidor só quando a versão é aprovada, guardando a versão usada;
  - selo "excedente" e campo "excedente (m³)" no filho e na mãe;
  - ações Cancelar, Reativar e Encerrar no servidor;
  - estados da mãe Encerrada e Cancelada; etapa Finalizado do filho por requisito configurado.
- **Fora de escopo:** desdobramento e movimentação de volume entre filhos (PF-05); liberação das reservas de estoque (regra da PF-09, disparada pelo cancelamento); regra e fila do alerta de excedente (PF-16); faturamento (PF-14); aviso ao cliente.
- **Entradas e pré-condições:** etapas, aprovação e linha do tempo (PF-06); parâmetros "tolerância de excedente" (padrão 0%), "tolerância de desdobramento" (padrão 2%) e "exigir aprovador diferente de quem cadastrou" (PF-01).
- **Saídas/artefatos:** coleção e migração de versões; aba "Versões" no detalhe do contrato; botões Propor aditivo, Cancelar, Reativar e Encerrar; relatório de contratos com excedente.
- **Dependências e responsáveis:** Champion constrói; Carol (Comercial/Contratos) valida aditivos e cancelamentos; Direção Fortimber aprova a regra de encerramento.
- **Risco e plano B:** se aditivos antigos só existirem em papel, a versão 1 nasce com os dados atuais e marca "histórico anterior não registrado"; a Carol pode lançar as versões antigas como já aprovadas, com a data original e o motivo "registro retroativo".
- **Rollback ou reversão:** versão aprovada por engano é corrigida por nova versão (nunca por edição); cancelamento indevido é desfeito por "Reativar". A migração de versões pode ser revertida sem perda, porque os campos do contrato não são apagados.

## Regras de negócio na tela

1. Quantidade, preço, prazo e produto de contrato aprovado não são editados direto: o campo mostra o cadeado e o botão "Propor aditivo".
2. Aditivo exige motivo (mínimo de 10 caracteres, parâmetro) e aprovação por quem tem "aprovar"; com o parâmetro ligado, quem propôs não aprova.
3. Enquanto a proposta não é aprovada, a versão vigente continua valendo; a proposta aparece com o selo "aditivo pendente".
4. Aditivo que reduz o m³ de um filho abaixo do já entregue é recusado: "O novo volume é menor que o já entregue (X m³)." Aditivo que reduz a mãe abaixo da soma dos filhos segue a tolerância e a aprovação da PF-05.
5. Versões anteriores ficam visíveis na aba "Versões", com diferença campo a campo; nenhuma é editada nem apagada.
6. Entregue maior que o contratado vigente: número em vermelho com "excedente: X m³". Acima da tolerância de excedente (padrão 0%), o contrato entra na regra de alerta de excedente (PF-16).
7. Cancelar exige motivo e a permissão "aprovar". Filho cancelado sai dos indicadores de contrato ativo e continua consultável, com o selo "cancelado".
8. Cancelar a mãe com filhos ativos é bloqueado com a lista: "Antes, cancele ou encerre: <códigos>."
9. Reativar contrato cancelado exige "aprovar" e motivo; volta à etapa em que estava.
10. Filho vai a Finalizado quando cumpre os requisitos da etapa Finalizado configurados na PF-06 (padrão: data de embarque e faturamento registrados).
11. A mãe é encerrada quando todos os filhos estão Finalizados ou Cancelados e o saldo está dentro da tolerância de desdobramento; fora dela, encerrar exige aprovação da Direção com justificativa.

## Fluxo e regras

1. A migração cria a versão 1 aprovada de cada contrato e liga o item de quantidade a ela.
2. O usuário propõe o aditivo; o servidor valida as regras 2 e 4 e grava a versão "proposta".
3. O aprovador aprova; o servidor marca a versão como vigente, atualiza a quantidade do item e recalcula o saldo pelo hook existente.
4. Eventos de entrega já registrados não mudam; o saldo passa a ser versão vigente − entregue.
5. Cancelar, Reativar e Encerrar são ações do servidor com motivo, autor e data gravados por ele, e cada uma gera linha na linha do tempo (PF-06).
6. Ao cancelar um filho, o servidor registra o evento que a PF-09 usa para liberar reservas.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Filho de 100 m³, entregue 40; aditivo aprovado para 120 m³ | Versão 2 vigente; saldo 80; versão 1 consultável | — |
| Limite | Aditivo para 30 m³ com 40 entregues | Recusa com a mensagem da regra 4 | Propor volume ≥ 40 |
| Regra | Entregue 105 em contrato de 100, tolerância 0% | "Excedente: 5 m³" em vermelho; alerta de excedente | Aditivo ou divergência tratada |
| Falha | Cancelar mãe com 2 filhos em Em produção | Bloqueio com os 2 códigos | Cancelar ou encerrar os filhos |
| Permissão | Usuário sem "aprovar" aprova aditivo pelo servidor | 403; versão continua "proposta" | — |
| Encerramento | Todos os filhos finalizados, saldo da mãe 4% acima da tolerância | Encerrar pede aprovação da Direção com justificativa | Direção aprova ou recusa |

## Checklist de execução

- [ ] Coleção `contratos_versoes` e migração da versão 1.
- [ ] Proposta e aprovação de aditivo no servidor, com cadeado nos campos.
- [ ] Saldo lendo a versão vigente.
- [ ] Selo e campo de excedente.
- [ ] Cancelar, Reativar e Encerrar com as regras 7 a 11.
- [ ] Aba "Versões" com diferença campo a campo.

## Critérios de aceite

- [ ] **CA-PF-07-1:** todo contrato existente tem versão 1 aprovada após a migração, com o saldo igual ao de antes.
- [ ] **CA-PF-07-2:** aditivo aprovado cria nova versão vigente e o saldo passa a usar o novo volume; a versão anterior continua consultável e inalterada.
- [ ] **CA-PF-07-3:** aditivo pendente não muda o saldo; aditivo abaixo do entregue é recusado.
- [ ] **CA-PF-07-4:** com o parâmetro ligado, quem propôs não aprova; sem "aprovar", o servidor responde 403.
- [ ] **CA-PF-07-5:** entregue acima do contratado aparece como excedente em vermelho e, acima da tolerância, entra na regra de alerta de excedente.
- [ ] **CA-PF-07-6:** filho cancelado sai da contagem de ativos, continua consultável, e o cancelamento mostra motivo, autor e data do servidor.
- [ ] **CA-PF-07-7:** cancelar ou encerrar a mãe com filho ativo é bloqueado e lista os filhos pendentes.
- [ ] **CA-PF-07-8:** a mãe encerra sozinha quando os filhos estão resolvidos e o saldo está na tolerância; fora dela, só com aprovação da Direção.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido (decisão de 19/10/2026).

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Editar o m³ de um contrato aprovado; cancelar uma mãe com filho ativo | Valor sobrescrito sem versão; mãe cancelada | Capturas |
| GREEN | CA-PF-07-2 a -8 | Propor, aprovar e recusar aditivos; cancelar, reativar e encerrar filhos e mãe | Conforme os critérios | Capturas e linha do tempo |
| REFACTOR/REGRESSÃO | CA-PF-07-1 | Comparar o saldo de todos os contratos antes e depois da migração | Nenhuma diferença | Planilha de comparação |

**Dados/fixtures:** família de homologação com uma mãe e três filhos (um entregue parcial, um com excedente, um em produção).
**Caminhos de erro obrigatórios:** aditivo abaixo do entregue, duas propostas abertas no mesmo contrato, aprovação concorrente, reativação de filho cuja mãe foi cancelada.
**Evidência exigida:** capturas, aba "Versões" e linha do tempo de dois contratos, planilha de comparação de saldo.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T07.1 | Criar `contratos_versoes`, migrar a versão 1 e ligar o item de quantidade à versão vigente | Fábio Pimentel (Champion) | SPEC-PF-07 | Versão 1 para todos.<br>Saldo igual ao anterior. | CA-PF-07-1 | A fazer |
| PF-T07.2 | Implementar proposta e aprovação de aditivo no servidor, com cadeado e aba "Versões" | Fábio Pimentel (Champion) | SPEC-PF-07 | Regras 1 a 5.<br>403 sem permissão. | CA-PF-07-2, -3 e -4 | A fazer |
| PF-T07.3 | Exibir excedente no filho e na mãe e expor a condição para a regra de alerta | Fábio Pimentel (Champion) | SPEC-PF-07 | Vermelho e valor em m³.<br>Tolerância lida do parâmetro. | CA-PF-07-5 | A fazer |
| PF-T07.4 | Implementar Cancelar, Reativar e Encerrar com as regras de mãe e filhos | Fábio Pimentel (Champion) | SPEC-PF-07 | Regras 7 a 11.<br>Lista de filhos pendentes. | CA-PF-07-6, -7 e -8 | A fazer |
| PF-T07.5 | Validar aditivos, cancelamento e encerramento com uma família real de contratos | Carol (Comercial/Contratos) | SPEC-PF-07 | Cenário com aditivo, cancelado e encerrado conferido. | CA-PF-07-2, -6 e -8 | A fazer |
| PF-T07.6 | Aprovar a regra de encerramento da mãe e a tolerância de excedente | Direção Fortimber | SPEC-PF-07 | Parâmetros aprovados (aprovador e data); selo removido. | CA-PF-07-5 e -8 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
