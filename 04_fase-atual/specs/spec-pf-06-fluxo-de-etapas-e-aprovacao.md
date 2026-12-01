# SPEC-PF-06 — Fluxo de etapas, aprovação e histórico

**Fase:** 2 a 5 (pacote final) — Onda 2 (Contrato)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (ciclo do contrato), §5 (papéis e setores), §6 (regras: rastreabilidade e histórico), §8 fases 1 e 3, §12 (aceite); Emenda de 01/12/2026
**Degrau da solução:** extensão — o fluxo `analisado`/`aprovado`/`enviado_producao` (`moverEtapa`, `reprovarContrato` em `src/services/contratos.ts`) e o mapa fixo `status_codigo` → `setor_atual` viram etapas configuradas, com aprovação conferida no servidor e uma linha do tempo nova.

## Resultado observável

Cada contrato filho está em uma etapa configurada pela tela, com setor responsável e prazo na etapa. O botão "Avançar" mostra o que falta e só libera quando a etapa está completa. A aprovação é feita por quem tem permissão e, com o parâmetro ligado, por pessoa diferente de quem cadastrou. Toda mudança do contrato aparece numa linha do tempo com autor e data gravados pelo servidor. Cada setor abre "Meus contratos" e vê só os contratos na etapa dele.

## Limites e dependências

- **Inclui:**
  - coleção nova de etapas (`etapas_contrato`): nome, ordem, setor responsável, código legado (um ou mais), campos e documentos obrigatórios para avançar, prazo máximo na etapa (dias), terminal sim/não, ativa;
  - etapas padrão do filho: Cadastrado → Analisado → Aprovado → Em produção → ROM emitido → Cadeia de custódia (CoC) → LPCO → Pronto para embarque → Embarcado → Finalizado; Cancelado (terminal, a partir de qualquer etapa);
  - códigos legados padrão: Em produção = 1 e 2; CoC = 5; LPCO = 11 e 12; Pronto para embarque = 21, 22, 23 e 24; Cancelado = 25; Finalizado = 27; contrato mãe = 30 (marca a mãe, não é etapa do filho);
  - setor padrão: Comercial (Cadastrado, Analisado), Direção (Aprovado), Produção (Em produção, ROM emitido), Documentação florestal (CoC, LPCO), Logística (Pronto para embarque, Embarcado), Financeiro (Finalizado);
  - migração de `status_codigo`, `setor_atual` e `processo_etapa` para a etapa configurada (campo novo `etapa` no contrato), com relatório;
  - ações Avançar, Aprovar, Reprovar e Voltar etapa, executadas no servidor;
  - linha do tempo (`contratos_historico`, só inclusão): campo alterado (antes/depois), etapa, documento, aviso, evento de saldo, aditivo;
  - visão "Meus contratos" e filtro por etapa e setor na lista;
  - estados da mãe exibidos (Aberta, Totalmente desdobrada, Encerrada, Cancelada), calculados pela PF-05 e pela PF-07.
- **Fora de escopo:** cancelamento e encerramento (PF-07); regras e fila de alertas (PF-16); fluxo configurável para a mãe; aviso externo de mudança de etapa.
- **Entradas e pré-condições:** parâmetros e listas (PF-01); grupos e permissão "aprovar" (PF-02); contrato com item de quantidade (PF-04); filhos desdobrados (PF-05).
- **Saídas/artefatos:** aba "Etapas" em Configurações; migração de dados com relatório; ações no servidor; aba "Linha do tempo" no detalhe do contrato (`src/pages/ContratoDetalhe.tsx`); filtro "Meus contratos".
- **Dependências e responsáveis:** Champion constrói; Carol (Comercial/Contratos) valida etapas, campos obrigatórios e migração; Direção Fortimber aprova os setores e prazos.
- **Risco e plano B:** se `status_codigo` e `processo_etapa` discordarem num contrato, ele não é encaixado por palpite: entra no relatório como "etapa a confirmar" e a Carol decide pela tela.
- **Rollback ou reversão:** a migração guarda `status_codigo`, `setor_atual` e `processo_etapa` originais sem apagar; reverter a migração volta a ler esses campos. A linha do tempo não é apagada.

## Regras de negócio na tela

1. Etapas são editáveis em Configurações → Etapas e pelo botão "Editar" na lista de contratos (permissão "configurar"). Etapa já usada por algum contrato não é apagada, só desativada; não se desativa etapa com contrato nela.
2. Mudança de ordem, setor, campos obrigatórios ou prazo segue o padrão de parâmetro (dono, vigência, histórico, selo "premissa não aprovada" até a Direção aprovar).
3. "Avançar" fica desabilitado enquanto faltar algo e mostra a lista do que falta (ex.: "Falta: número do ROM; anexo do ROM"). Campos personalizados obrigatórios na etapa (PF-03) entram na mesma lista.
4. Só avança uma etapa por vez, sempre para a próxima ativa na ordem. Mensagem ao tentar pular: "Avance uma etapa por vez."
5. Aprovar exige a permissão "aprovar" no grupo (PF-02). Com o parâmetro "exigir aprovador diferente de quem cadastrou" ligado (padrão: sim), quem cadastrou vê o botão desabilitado com a mensagem "Você cadastrou este contrato; outra pessoa precisa aprovar."
6. Reprovar exige motivo com pelo menos 10 caracteres (parâmetro, padrão 10) e volta o contrato para Analisado.
7. Voltar etapa exige motivo (mesmo mínimo) e é permitido a quem tem "editar" no contrato; voltar a partir de Aprovado ou adiante exige "aprovar".
8. Tempo na etapa acima do prazo máximo (parâmetro por etapa, padrão 15 dias) mostra o contador em vermelho na lista e no detalhe; o alerta é da PF-16.
9. Autor e data de toda ação vêm do usuário logado no servidor; a tela não envia autor.
10. A linha do tempo é só leitura para todos que veem o contrato; valores financeiros nela seguem a permissão "ver valores financeiros".

## Fluxo e regras

1. A migração lê cada contrato: `status_codigo` conhecido → etapa com aquele código legado; vazio → `processo_etapa` (`recebido` → Cadastrado, `analisado` → Analisado, `aprovado` → Aprovado, `enviado_producao` → Em produção); código 30 → marca de mãe; demais casos → "etapa a confirmar".
2. O usuário clica "Avançar"; o servidor recalcula o que falta pela configuração vigente e recusa se algo faltar.
3. Na etapa Aprovado, o servidor confere a permissão e a regra de aprovador diferente.
4. Reprovar e Voltar gravam o motivo e a etapa de destino.
5. Toda gravação no contrato, nos documentos, nos eventos de saldo (`contratos_eventos`) e nos aditivos acrescenta uma linha em `contratos_historico` pelo servidor.
6. A planilha antiga continua importando pelo código legado (Cargas); código sem etapa configurada é rejeitado na pré-validação.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Filho em Em produção com ROM registrado | Avança para ROM emitido; linha do tempo com autor e data | — |
| Limite | Filho em CoC sem anexo obrigatório | "Avançar" desabilitado com "Falta: anexo da CoC" | Anexar e avançar |
| Regra | Quem cadastrou tenta aprovar, parâmetro ligado | Recusa com a mensagem da regra 5 | Outro aprovador aprova |
| Falha | Migração encontra código 2 com `processo_etapa = analisado` | Contrato em "etapa a confirmar" no relatório | Carol escolhe a etapa; fica na linha do tempo |
| Permissão | Usuário sem "aprovar" chama a ação pelo endereço do servidor | 403; nada muda | — |
| Reprovação | Motivo com 5 caracteres | Recusa: "Motivo precisa de pelo menos 10 caracteres." | Completar motivo |

## Checklist de execução

- [ ] Coleção `etapas_contrato` com as etapas, setores e códigos legados padrão.
- [ ] Aba "Etapas" em Configurações e botão "Editar" na lista.
- [ ] Migração com relatório e campos originais preservados.
- [ ] Ações Avançar, Aprovar, Reprovar e Voltar no servidor, sem autor vindo da tela.
- [ ] `contratos_historico` alimentado por todas as gravações.
- [ ] Aba "Linha do tempo" e filtro "Meus contratos".
- [ ] Importação da planilha antiga pelo código legado.

## Critérios de aceite

- [ ] **CA-PF-06-1:** criar, renomear, reordenar e desativar uma etapa pela tela muda o fluxo sem publicar código, e a mudança aparece no histórico do parâmetro.
- [ ] **CA-PF-06-2:** todos os contratos existentes têm etapa após a migração ou aparecem no relatório como "etapa a confirmar"; nenhum fica sem uma das duas.
- [ ] **CA-PF-06-3:** "Avançar" só libera com todos os campos e documentos obrigatórios da etapa e lista exatamente o que falta.
- [ ] **CA-PF-06-4:** com o parâmetro ligado, quem cadastrou não aprova (tela e servidor); usuário sem "aprovar" recebe 403.
- [ ] **CA-PF-06-5:** reprovar sem motivo de 10 caracteres é recusado; com motivo, o contrato volta para Analisado e o motivo aparece na linha do tempo.
- [ ] **CA-PF-06-6:** a linha do tempo mostra antes/depois de campo, etapa, documento, evento e aditivo, com autor e data do servidor; enviar autor pela tela não altera o registro.
- [ ] **CA-PF-06-7:** "Meus contratos" de um usuário da Produção lista só os filhos em Em produção e ROM emitido.
- [ ] **CA-PF-06-8:** uma planilha antiga com códigos 1, 5, 11, 21, 25 e 27 é importada para as etapas configuradas.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido (decisão de 19/10/2026).

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Aprovar com o mesmo usuário que cadastrou; enviar outro autor pela tela | Aprova e grava o autor enviado | Captura e registro |
| GREEN | CA-PF-06-1 a -7 | Configurar etapas; migrar; avançar, aprovar, reprovar e voltar com usuários de grupos diferentes | Conforme os critérios | Capturas, relatório da migração |
| REFACTOR/REGRESSÃO | CA-PF-06-8 | Importar a planilha antiga; conferir saldo dos contratos migrados | Etapas corretas; saldo igual ao de antes | Carga e comparação |

**Dados/fixtures:** contratos de homologação nas etapas padrão; usuários de Comercial, Direção, Produção e Leitor; planilha antiga com todos os códigos legados.
**Caminhos de erro obrigatórios:** código legado desconhecido, etapa desativada com contrato, avanço concorrente de dois usuários, aprovação sem permissão pelo servidor.
**Evidência exigida:** capturas, relatório da migração e linha do tempo de três contratos.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T06.1 | Criar a coleção de etapas com padrões, códigos legados e a aba "Etapas" em Configurações | Fábio Pimentel (Champion) | SPEC-PF-06 | Etapas padrão criadas.<br>Edição com vigência e histórico. | CA-PF-06-1 | A fazer |
| PF-T06.2 | Migrar `status_codigo`/`setor_atual`/`processo_etapa` para a etapa configurada, com relatório | Fábio Pimentel (Champion) | SPEC-PF-06 | Campos originais preservados.<br>Casos ambíguos no relatório. | CA-PF-06-2 e -8 | A fazer |
| PF-T06.3 | Implementar Avançar, Aprovar, Reprovar e Voltar no servidor, com "o que falta" | Fábio Pimentel (Champion) | SPEC-PF-06 | Regras 3 a 7 e 9.<br>403 sem permissão. | CA-PF-06-3, -4 e -5 | A fazer |
| PF-T06.4 | Gravar a linha do tempo em todas as gravações e exibir a aba no detalhe | Fábio Pimentel (Champion) | SPEC-PF-06 | Antes/depois e autor do servidor.<br>Valores conforme permissão. | CA-PF-06-6 | A fazer |
| PF-T06.5 | Criar "Meus contratos" e filtros por etapa e setor | Fábio Pimentel (Champion) | SPEC-PF-06 | Lista por setor do grupo. | CA-PF-06-7 | A fazer |
| PF-T06.6 | Validar etapas, campos obrigatórios e o relatório da migração | Carol (Comercial/Contratos) | SPEC-PF-06 | Etapas a confirmar resolvidas.<br>Setores e prazos aprovados pela Direção. | CA-PF-06-2 e -3 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| 01/12/2026 | Decisões da consultora em 01/12/2026 (tarde) | SPEC-PF-21, SPEC-PF-22, SPEC-PF-23; PF-T06.1, PF-T06.3, PF-T06.4 | Etapas criadas pela tela; checklist no "falta"; Histórico na Atividade; layout 360 |

**Emenda de 01/12/2026 (tarde):** As etapas podem ser **criadas, reordenadas e desativadas** pela tela; a etapa nova pede nome, setor, posição, campos obrigatórios, limite (prazo máximo) e código legado. O checklist obrigatório da etapa (SPEC-PF-21) entra no "falta para avançar" e bloqueia o avanço como os campos obrigatórios. A linha do tempo passa a aparecer como a visão "Histórico" da área Atividade (SPEC-PF-22), continuando só leitura. O detalhe do contrato segue o layout da SPEC-PF-23. Ajusta o CA-PF-06-1 (inclui criar com todos os campos da etapa nova), o CA-PF-06-3 (o que falta inclui itens obrigatórios do checklist) e o CA-PF-06-6 (a linha do tempo é verificada na visão "Histórico").
