# SPEC-PF-15 — Aviso de paralisação

**Fase:** 2 a 5 (pacote final) — Onda 5 (Acompanhamento)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (itens 6, 7 e 8), §6 (regra 4 "tempo de atualização"), §8 Fase 4 (exceções com motivo, responsável e histórico), §12 itens 1 e 3; Emenda de 01/12/2026
**Degrau da solução:** novo — uma coleção de avisos e uma tela no padrão existente, que só lê contratos e escreve na linha do tempo deles; nenhuma regra de prazo é alterada.

## Resultado observável

Na tela "Avisos", quem tem permissão registra uma paralisação (por exemplo, IBAMA parado, SISFLORA fora do ar, greve no porto, feriado coletivo) com motivo, início, fim previsto e alcance. Enquanto o aviso está ativo, os contratos afetados mostram uma faixa no topo, um ícone na lista e um cartão na Visão Geral; os alertas de prazo desses contratos trazem "paralisação ativa: <motivo>". Ao encerrar, com o fim real, a linha do tempo de cada contrato afetado registra quantos dias ele ficou parado. O prazo contratual nunca muda sozinho.

## Limites e dependências

- **Inclui:**
  - Coleção `avisos_paralisacao`: o que parou (lista configurável), motivo, início, fim previsto, fim real, alcance, situação (programado, ativo, encerrado, cancelado), registrado por e em (servidor).
  - Lista "O que parou" em Configurações (PF-01). Padrão: IBAMA, SISFLORA, Siscomex, porto, transporte, interna/feriado coletivo, outro.
  - Alcance: todos os contratos; por etapa (ex.: IBAMA afeta "Cadeia de custódia" e "LPCO"); por local; por mercado; ou contratos escolhidos. Combinações por etapa + local + mercado são aceitas.
  - Faixa no detalhe do contrato, ícone na lista de contratos, cartão "Avisos ativos" na Visão Geral (PF-18).
  - Texto "paralisação ativa: <motivo>" nos alertas de prazo e de etapa parada dos contratos afetados (PF-16).
  - Registro dos dias parados na linha do tempo de cada contrato afetado (PF-06) e edição do aviso com histórico.
- **Fora de escopo:** prorrogar prazo contratual automaticamente; avisar cliente ou parceiro por qualquer canal externo; leitura automática de status de órgão público.
- **Entradas e pré-condições:** listas e parâmetros (SPEC-PF-01); permissões (SPEC-PF-02); etapas e linha do tempo (SPEC-PF-06); alertas (SPEC-PF-16); Visão Geral (SPEC-PF-18).
- **Saídas/artefatos:** tela "Avisos"; coleção `avisos_paralisacao` e `avisos_contratos` (contrato, aviso, dias parados); faixa, ícone e cartão; eventos na linha do tempo.
- **Dependências e responsáveis:** Champion constrói; Direção Fortimber define quem registra avisos e aprova a lista "O que parou".
- **Risco e plano B:** aviso com alcance amplo demais esconde atrasos reais; por isso a faixa explica o motivo, o alerta de prazo continua aparecendo (só ganha o texto) e o relatório de dias parados é revisado pela Direção.
- **Rollback ou reversão:** cancelar o aviso (com motivo) remove a faixa e o texto dos alertas; os eventos já gravados na linha do tempo ficam, com a anotação "aviso cancelado em dd/mm".

## Regras de negócio na tela

1. Campos obrigatórios: o que parou, motivo (mínimo 10 caracteres), início e alcance. Fim previsto é opcional; sem ele aparece "sem previsão".
2. Início futuro → aviso "programado"; vira "ativo" sozinho na data de início.
3. Fim previsto já passou e o aviso não foi encerrado → alerta para quem registrou: "Aviso com fim previsto vencido — encerre ou atualize a previsão".
4. Alcance por etapa é dinâmico: o contrato que entra numa etapa afetada durante o aviso passa a ser afetado; o que sai deixa de ser. Os dias parados contam só os dias em que o contrato esteve no alcance.
5. Dois avisos sobrepostos no mesmo contrato não somam o mesmo dia duas vezes; a faixa mostra os dois motivos.
6. Encerrar exige o fim real (não anterior ao início). O servidor calcula os dias parados por contrato e grava na linha do tempo: "Parado X dias por <o que parou>: <motivo>".
7. O prazo contratual não muda. O detalhe mostra ao lado do prazo "X dias parados por avisos" como explicação.
8. Editar motivo, datas ou alcance guarda antes/depois, autor e data do servidor; editar um aviso encerrado recalcula os dias parados e registra o ajuste, sem apagar o registro anterior.
9. Aviso nunca é apagado: só cancelado, com motivo.
10. Quem pode: registrar, editar, encerrar e cancelar = permissão "criar/editar" na página Avisos (padrão: Administrador e Direção); todos os grupos veem a faixa e a lista.

## Fluxo e regras

1. Quem tem permissão abre "Avisos" → "Novo aviso", escolhe o que parou, escreve o motivo, informa início, fim previsto e alcance.
2. Antes de salvar, a tela mostra quantos contratos ficam afetados agora e a lista deles.
3. Ao salvar, o servidor grava o aviso; enquanto ativo, faixa, ícone, cartão e texto nos alertas aparecem para os contratos no alcance.
4. Diariamente o servidor atualiza a situação (programado → ativo) e os contratos afetados pelo alcance dinâmico.
5. Ao encerrar, o servidor calcula os dias parados de cada contrato e grava na linha do tempo.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | IBAMA parado, alcance etapas "Cadeia de custódia" e "LPCO" | Faixa nos filhos dessas etapas; alerta de prazo com "paralisação ativa: IBAMA parado" | — |
| Limite | Filho entra em "LPCO" no 3º dia de um aviso de 10 dias | Passa a ser afetado no 3º dia; ao encerrar, registra 7 dias | — |
| Regra | Dois avisos ativos sobrepostos por 4 dias no mesmo contrato | Dias sobrepostos contados uma vez | — |
| Regra | Aviso encerrado | Prazo contratual igual ao de antes; linha do tempo com os dias parados | — |
| Falha | Fim real anterior ao início | Gravação recusada: "O fim real não pode ser antes do início" | Corrigir a data |
| Falha | Fim previsto vencido sem encerramento | Alerta para quem registrou | Encerrar ou atualizar a previsão |
| Permissão | Usuário da Produção tenta criar aviso | Botão ausente; servidor recusa | Pedir à Direção ou ao Administrador |

## Checklist de execução

- [ ] Lista "O que parou" em Configurações com vigência.
- [ ] Coleções `avisos_paralisacao` e `avisos_contratos`; tela "Avisos" com prévia dos afetados.
- [ ] Alcance por todos, etapa, local, mercado e contratos escolhidos, com etapa dinâmica.
- [ ] Faixa, ícone, cartão e texto nos alertas de prazo.
- [ ] Encerramento com dias parados na linha do tempo, sem mudar prazo.
- [ ] Edição e cancelamento com histórico.

## Critérios de aceite

- [ ] **CA-PF-15-1:** um aviso ativo mostra faixa no detalhe, ícone na lista e cartão na Visão Geral apenas para os contratos no alcance.
- [ ] **CA-PF-15-2:** os alertas de prazo de contratos afetados mostram "paralisação ativa: <motivo>" e continuam abertos.
- [ ] **CA-PF-15-3:** ao encerrar, cada contrato afetado recebe na linha do tempo o número correto de dias parados, contando só os dias no alcance e sem somar sobreposição.
- [ ] **CA-PF-15-4:** o prazo contratual de nenhum contrato muda ao criar, editar ou encerrar um aviso.
- [ ] **CA-PF-15-5:** aviso programado vira ativo sozinho na data de início.
- [ ] **CA-PF-15-6:** toda edição guarda antes/depois, autor e data do servidor; aviso não pode ser apagado, só cancelado com motivo.
- [ ] **CA-PF-15-7:** usuário sem permissão não cria nem edita aviso, pela tela ou por chamada direta.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Procurar a tela "Avisos" e qualquer registro de paralisação | Não existe | Captura |
| GREEN | CA-PF-15-1, -2, -5 a -7 | Criar aviso por etapa e por local; criar aviso programado; editar; tentar com perfil Produção | Conforme os critérios | Capturas e linha do tempo |
| REFACTOR/REGRESSÃO | CA-PF-15-3 e -4 | Encerrar avisos sobrepostos com um filho que entrou na etapa no meio; conferir prazos antes e depois | Dias corretos; prazos iguais | Planilha de conferência |

**Dados/fixtures:** 6 contratos de homologação em etapas, locais e mercados diferentes; dois avisos sobrepostos.
**Caminhos de erro obrigatórios:** fim real antes do início, fim previsto vencido, alcance que não afeta nenhum contrato, usuário sem permissão.
**Evidência exigida:** capturas, linha do tempo dos contratos e conferência dos dias parados.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T15.1 | Aprovar a lista "O que parou" e os grupos que registram avisos | Direção Fortimber | SPEC-PF-15 | Lista e grupos aprovados com aprovador e data. | CA-PF-15-7 | A fazer |
| PF-T15.2 | Criar as coleções e a tela "Avisos" com alcance, prévia dos afetados, edição e cancelamento com histórico | Fábio Pimentel (Champion) | SPEC-PF-15 | Prévia mostra os afetados.<br>Nada é apagado. | CA-PF-15-5, -6 e -7 | A fazer |
| PF-T15.3 | Mostrar faixa, ícone e cartão e acrescentar o texto da paralisação aos alertas de prazo | Fábio Pimentel (Champion) | SPEC-PF-15 | Só contratos no alcance.<br>Alertas continuam abertos. | CA-PF-15-1 e -2 | A fazer |
| PF-T15.4 | Calcular os dias parados no encerramento e gravar na linha do tempo sem mudar o prazo | Fábio Pimentel (Champion) | SPEC-PF-15 | Alcance dinâmico e sobreposição tratados. | CA-PF-15-3 e -4 | A fazer |
| PF-T15.5 | Conferir os dias parados de 6 contratos de homologação | Direção Fortimber | SPEC-PF-15 | Conferência assinada. | CA-PF-15-3 | A fazer |

## Emendas

<!-- Append-only: mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
