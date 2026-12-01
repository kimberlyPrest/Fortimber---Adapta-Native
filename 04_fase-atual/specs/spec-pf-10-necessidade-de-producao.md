# SPEC-PF-10 — Necessidade de produção

**Fase:** 2 a 5 (pacote final) — Onda 3 (Produção, estoque e disponibilidade)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (ciclo: do contrato à produção), §5 (Produção e Direção), §6 (regras: estimado nunca vira confirmado, dado ausente não vira zero), §8 fases 1 e 3, §12; Emenda de 01/12/2026
**Degrau da solução:** novo — cálculo e tela de leitura sobre dados já existentes (versão vigente do filho, ROMs da PF-08, estoque e produção prevista da PF-09); nada é gravado além da condição de alerta.

## Resultado observável

A Produção e a Direção abrem a tela "Necessidade de produção" e veem, para cada contrato filho ativo, quanto falta produzir, agrupado por produto, espécie e mês de prazo. Onde a necessidade até o prazo é maior que o estoque mais a produção prevista, a linha aparece como lacuna e vira alerta. Uma visão de priorização ordena os contratos por prazo ou cliente só para leitura, sem criar ordem de produção.

## Limites e dependências

- **Inclui:**
  - saldo a produzir por filho ativo = m³ da versão vigente − volume de ROM confirmado vinculado;
  - lista de necessidade por produto, espécie, unidade e prazo, com totais;
  - visão por mês de prazo (colunas por mês, linhas por produto/espécie);
  - cálculo de lacuna demanda × oferta até o prazo, com o critério de alocação configurável;
  - condição "saldo sem produção prevista até o prazo" exposta para a PF-16;
  - visão de priorização informativa (ordenar por prazo, cliente ou volume) e exportação conforme a permissão "exportar".
- **Fora de escopo:** ordem, programação ou sequenciamento de produção; capacidade de fábrica; compra de toras; gravar a ordem da priorização; leitura automática de sistemas de produção.
- **Entradas e pré-condições:** contrato ativo (parâmetro da PF-01, padrão Aprovado até Embarcado) e versão vigente (PF-07); ROMs e produção prevista (PF-08); estoque disponível não reservado e reservas (PF-09); conversões aprovadas (PF-01).
- **Saídas/artefatos:** tela "Necessidade de produção" com lista, visão por mês e priorização; parâmetro "critério de alocação da oferta"; condição de alerta; exportação em planilha.
- **Dependências e responsáveis:** Champion constrói; Produção Fortimber valida a lista com contratos reais; Direção Fortimber aprova o critério de alocação.
- **Risco e plano B:** se a produção prevista estiver incompleta, a lacuna fica superestimada; a tela mostra a cobertura ("produção prevista informada para X de Y produtos") e a lacuna desses produtos aparece com o selo "previsão ausente", não como lacuna confirmada.
- **Rollback ou reversão:** a tela só lê; desligar a condição de alerta na PF-16 ou ocultar a página pela permissão desfaz o efeito.

## Regras de negócio na tela

1. A tela é vista por quem tem "ver" na página Necessidade de produção (Produção, Direção e Comercial por padrão).
2. Entram só os filhos em etapas que contam como contrato ativo (parâmetro da PF-01); rascunhos e cancelados não entram.
3. Saldo a produzir usa só ROM confirmado; produção prevista ou em produção não reduz o saldo, aparece ao lado como "estimada".
4. ROM acima do contratado mostra o saldo negativo com "produzido acima do contrato"; o número não é truncado em zero.
5. Filho sem m³ vigente ou sem prazo fica no grupo "sem dado" ou "sem prazo", fora dos totais por mês, sempre visível.
6. Quantidades em unidades diferentes não são somadas sem conversão aprovada.
7. Lacuna: necessidade com prazo até a data > estoque disponível não reservado + reservas do próprio filho + produção prevista até a data. A oferta é distribuída entre os filhos pelo critério de alocação (parâmetro, padrão "prazo mais próximo primeiro"; dono: Direção).
8. Linha com lacuna fica em vermelho com a diferença em m³ e entra na regra de alerta "saldo sem produção prevista até o prazo" (PF-16).
9. A priorização só muda a ordem na tela e na exportação; não grava ordem e mostra o aviso "Visão informativa — não é ordem de produção."
10. Cada total abre a lista de filhos que o compõe, com a fórmula visível; o selo "premissa não aprovada" aparece enquanto o critério de alocação não for aprovado.

## Fluxo e regras

1. O servidor seleciona os filhos ativos e lê a versão vigente, os ROMs confirmados, as reservas, o estoque vigente e a produção prevista.
2. Calcula o saldo a produzir por filho e agrupa por produto, espécie, unidade e mês de prazo.
3. Distribui a oferta pelo critério de alocação, em ordem, e marca a lacuna de cada filho.
4. Grava apenas a condição de alerta por filho (ativa/inativa), com a versão do parâmetro usada.
5. A tela mostra lista, visão por mês e priorização a partir do mesmo cálculo.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Filho de 100 m³ com ROM confirmado de 60 | Saldo a produzir 40 no mês do prazo | — |
| Limite | ROMs somam 105 em filho de 100 | Saldo −5 com "produzido acima do contrato" | Aditivo ou conferência do ROM |
| Regra | Dois filhos de 50 m³, mesmo produto; oferta 60; prazos março e abril | Filho de março coberto; filho de abril com lacuna de 40 | Mudar o critério muda o resultado |
| Falha | Produto sem produção prevista informada | Lacuna com selo "previsão ausente" | Produção lança a previsão (PF-08) |
| Permissão | Usuário Leitor abre a página | Menu sem o item; acesso direto responde 403 | — |
| Sem dado | Filho sem prazo | Aparece em "sem prazo", fora do total por mês | Carol informa o prazo |

## Checklist de execução

- [ ] Cálculo do saldo a produzir com ROM confirmado e versão vigente.
- [ ] Lista e visão por mês com grupos "sem dado" e "sem prazo".
- [ ] Parâmetro "critério de alocação da oferta" com padrão, dono e selo.
- [ ] Cálculo de lacuna e condição de alerta com a versão do parâmetro.
- [ ] Priorização informativa e exportação por permissão.

## Critérios de aceite

- [ ] **CA-PF-10-1:** o saldo a produzir de cada filho ativo é igual a m³ vigente − ROM confirmado; produção prevista não reduz o saldo.
- [ ] **CA-PF-10-2:** rascunhos e cancelados não aparecem; mudar o parâmetro de contrato ativo muda a lista.
- [ ] **CA-PF-10-3:** filho sem prazo ou sem m³ aparece no grupo próprio e não entra nos totais por mês.
- [ ] **CA-PF-10-4:** o cenário de dois filhos com oferta de 60 m³ mostra a lacuna de 40 no filho de prazo mais distante; mudar o critério pela tela muda o filho com lacuna.
- [ ] **CA-PF-10-5:** filho com lacuna ativa a condição de alerta, gravada com a versão do parâmetro usada.
- [ ] **CA-PF-10-6:** a priorização muda só a ordem exibida e exportada; nenhuma ordem de produção é gravada.
- [ ] **CA-PF-10-7:** os totais de 10 filhos da amostra conferem com o cálculo feito à mão pela Produção.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido (decisão de 19/10/2026).

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Procurar onde o sistema mostra quanto falta produzir por produto | Não existe | Captura |
| GREEN | CA-PF-10-1 a -6 | Montar os cenários da tabela com filhos, ROMs, estoque e previsão de homologação; alternar parâmetros | Conforme os critérios | Capturas e exportação |
| REFACTOR/REGRESSÃO | CA-PF-10-7 | Comparar 10 filhos reais com o cálculo da Produção | Iguais ou diferenças explicadas | Planilha de conferência |

**Dados/fixtures:** filhos de homologação em várias etapas, com e sem ROM, com e sem prazo; estoque e previsão da PF-09 e da PF-08.
**Caminhos de erro obrigatórios:** ROM acima do contratado, unidade sem conversão, previsão ausente, filho sem prazo, parâmetro não aprovado.
**Evidência exigida:** capturas, exportação e planilha de conferência assinada pela Produção.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T10.1 | Calcular o saldo a produzir por filho ativo e construir a lista e a visão por mês | Fábio Pimentel (Champion) | SPEC-PF-10 | Regras 2 a 6.<br>Grupos "sem dado" e "sem prazo". | CA-PF-10-1, -2 e -3 | A fazer |
| PF-T10.2 | Criar o parâmetro de critério de alocação e o cálculo de lacuna com a condição de alerta | Fábio Pimentel (Champion) | SPEC-PF-10 | Regras 7, 8 e 10.<br>Versão do parâmetro gravada. | CA-PF-10-4 e -5 | A fazer |
| PF-T10.3 | Construir a visão de priorização informativa e a exportação por permissão | Fábio Pimentel (Champion) | SPEC-PF-10 | Regra 9.<br>Nada gravado. | CA-PF-10-6 | A fazer |
| PF-T10.4 | Conferir a necessidade de 10 filhos reais com o cálculo da Produção | Produção Fortimber | SPEC-PF-10 | Planilha de conferência assinada. | CA-PF-10-7 | A fazer |
| PF-T10.5 | Aprovar o critério de alocação da oferta | Direção Fortimber | SPEC-PF-10 | Parâmetro aprovado (aprovador e data); selo removido. | CA-PF-10-4 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| 01/12/2026 | Decisões da consultora em 01/12/2026 (tarde) | SPEC-PF-23 | Necessidade por produto na visão de Produção |

**Emenda de 01/12/2026 (tarde):** A necessidade por produto passa a aparecer também na visão de Produção (SPEC-PF-23), no mesmo formato da disponibilidade da SPEC-PF-09: falta produzir, em produção (estimado), oferta livre e lacuna, por produto, espécie e local. O cálculo não muda. Ajusta a forma de verificar o CA-PF-10-4 (a lacuna aparece nessa visão); os demais critérios ficam como estão.
