# SPEC-PF-09 — Estoque, reservas e disponibilidade

**Fase:** 2 a 5 (pacote final) — Onda 3 (Produção, estoque e disponibilidade)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (ciclo: disponibilidade para vender e cumprir), §5 (Produção e Comercial), §6 (regras: estimado nunca vira confirmado, dado ausente não vira zero), §8 fases 1 e 3, §12; Emenda de 01/12/2026
**Degrau da solução:** novo — não há estoque no sistema; usa o caminho de Cargas existente para a planilha e os registros de produção prevista da PF-08.

## Resultado observável

A tela "Disponibilidade" mostra, por produto, espécie, local e período, quanto há disponível, reservado, bloqueado e em trânsito, quanto vem da produção prevista (sempre rotulado "estimada") e quanto já está comprometido com contratos. Cada número mostra fonte, data de referência e fórmula. Uma pessoa com permissão reserva estoque para um contrato filho; a reserva nunca passa do disponível e é liberada quando o filho é cancelado.

## Limites e dependências

- **Inclui:**
  - coleção `estoque_posicoes`: produto, espécie, local, unidade, estado (disponível, reservado, bloqueado, em trânsito), quantidade, data de referência, fonte (manual ou planilha), carga, autor e data do servidor;
  - posição vigente = registro mais recente por produto, espécie, local, unidade, estado e fonte; posições antigas ficam no histórico;
  - coleção `estoque_reservas`: contrato filho, produto, espécie, local, unidade, quantidade, estado (ativa, liberada, consumida), motivo de liberação, autor e data do servidor;
  - liberação automática ao cancelar o filho (evento da PF-07) e consumo quando o filho chega a Embarcado;
  - cálculo de disponibilidade futura e tela "Disponibilidade" com filtros (produto, espécie, local, período, unidade);
  - aba "Reservas" no filho;
  - modelo de planilha de estoque e condição "reserva acima do disponível" exposta para a PF-16.
- **Fora de escopo:** leitura automática de sistemas de estoque ou de fábrica; valor do estoque; movimentação física entre locais; ordem de produção.
- **Entradas e pré-condições:** produtos, espécies, locais, unidades e conversões aprovadas (PF-01); produção prevista e ROMs (PF-08); contrato ativo e saldo pela versão vigente (PF-01, PF-07).
- **Saídas/artefatos:** coleções; tela "Disponibilidade"; aba "Reservas"; formulário de posição manual; modelo de planilha de estoque.
- **Dependências e responsáveis:** Champion constrói; Produção Fortimber fornece a planilha de estoque e valida; Carol (Comercial/Contratos) valida reservas.
- **Risco e plano B:** se não houver posição de estoque confiável por local, a tela mostra "sem dado" para o local e a disponibilidade fica só com produção prevista, marcada "estimada"; nada é preenchido com zero.
- **Rollback ou reversão:** reverter a carga de estoque remove as posições dela e a posição anterior volta a valer; reservas liberadas e consumidas ficam no histórico.

## Regras de negócio na tela

1. Lançar posição exige "criar" na página Estoque (Produção por padrão); reservar e liberar exigem "editar" em Contratos (Comercial por padrão). Liberar à mão exige motivo.
2. Toda posição tem data de referência e fonte; a tela mostra "atualizado em" e marca "posição antiga" quando a data passa da frequência esperada da fonte (PF-17).
3. Reserva ≤ disponível não reservado, conferido no servidor no momento de gravar. Mensagem: "Disponível para reservar: X m³."
4. Reserva usa o produto, a espécie e a unidade do filho; outra unidade só com conversão aprovada.
5. Se uma nova posição deixar o disponível abaixo das reservas ativas, as reservas não são apagadas: a linha fica em vermelho com "reserva acima do disponível" e entra na regra de alerta da PF-16.
6. Disponibilidade futura = disponível não reservado + produção prevista no período (estimada) − saldo comprometido. Saldo comprometido = saldo dos filhos ativos com prazo no período, menos as reservas e os ROMs já vinculados a eles.
7. A tela mostra em colunas separadas o físico e o estimado; o total com previsão leva o rótulo "estimada". Previsão nunca é somada ao físico.
8. Quantidades em unidades diferentes não são somadas sem conversão aprovada; aparecem em linhas separadas.
9. Local, produto ou período sem posição mostra "sem dado", nunca zero.
10. Cada número abre a lista que o compõe, com a fórmula visível.

## Fluxo e regras

1. A Produção lança posições à mão ou por planilha (pré-validação, publicação, reversão de Cargas).
2. O usuário abre o filho, aba "Reservas", escolhe o local e a quantidade; o servidor valida a regra 3 e grava.
3. Cancelamento do filho (PF-07) libera as reservas ativas com motivo "contrato cancelado"; Embarcado consome as reservas.
4. A tela "Disponibilidade" calcula na hora, a partir das posições vigentes, reservas ativas, produção prevista e saldos dos filhos ativos.
5. Após cada carga, o servidor confere reservas × disponível e ativa a condição de alerta quando houver excesso.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Disponível 200 m³; reserva de 50 para um filho | Reserva ativa; disponível não reservado 150 | — |
| Limite | Disponível não reservado 30; pedido de reserva de 40 | Recusa com "Disponível para reservar: 30 m³." | Reservar 30 ou aguardar produção |
| Regra | Previsão de 80 m³ no mês, físico 100 | Físico 100 e estimado 80 em colunas separadas; total 180 "estimada" | — |
| Falha | Nova carga baixa o disponível para 20 com 50 reservados | Reservas mantidas; "reserva acima do disponível" em vermelho; alerta | Liberar reserva ou corrigir carga |
| Permissão | Usuário Leitor tenta reservar | Botão oculto; servidor responde 403 | — |
| Cancelamento | Filho com reserva de 50 é cancelado | Reserva liberada com motivo; disponível volta a subir | — |

## Checklist de execução

- [ ] Coleções `estoque_posicoes` e `estoque_reservas` com acesso por grupo.
- [ ] Lançamento manual e planilha de estoque pelo caminho de Cargas.
- [ ] Reserva com checagem no servidor, liberação e consumo.
- [ ] Cálculo de disponibilidade futura com físico e estimado separados.
- [ ] Tela "Disponibilidade" com filtros, fórmula e "sem dado".
- [ ] Condição "reserva acima do disponível" exposta para alertas.

## Critérios de aceite

- [ ] **CA-PF-09-1:** posição lançada à mão ou por planilha aparece com fonte, data de referência e autor do servidor; reverter a carga volta à posição anterior.
- [ ] **CA-PF-09-2:** reserva acima do disponível não reservado é recusada pelo servidor, também com dois usuários reservando ao mesmo tempo.
- [ ] **CA-PF-09-3:** cancelar o filho libera as reservas ativas com motivo; Embarcado as consome.
- [ ] **CA-PF-09-4:** a disponibilidade mostra físico e estimado separados e o total com previsão leva o rótulo "estimada".
- [ ] **CA-PF-09-5:** a disponibilidade de um produto confere com a fórmula da regra 6 numa planilha de conferência.
- [ ] **CA-PF-09-6:** local sem posição mostra "sem dado"; quantidades em unidades sem conversão aprovada não são somadas.
- [ ] **CA-PF-09-7:** carga que deixa reservas acima do disponível mantém as reservas e ativa a condição de alerta.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido (decisão de 19/10/2026).

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Procurar posição de estoque ou reserva de um filho | Não existe | Consulta |
| GREEN | CA-PF-09-1 a -4, -6 e -7 | Carregar estoque; reservar, liberar e cancelar; carregar posição menor; lançar previsão | Conforme os critérios | Capturas e relatórios de carga |
| REFACTOR/REGRESSÃO | CA-PF-09-5 | Calcular à mão a disponibilidade de dois produtos e comparar com a tela | Iguais | Planilha de conferência |

**Dados/fixtures:** planilha de estoque de homologação com dois locais, três produtos e uma linha em outra unidade; filhos ativos com e sem reserva; produção prevista da PF-08.
**Caminhos de erro obrigatórios:** reserva concorrente, unidade sem conversão, local sem posição, reversão de carga com reservas feitas depois dela.
**Evidência exigida:** capturas da tela e da aba, relatórios de carga, planilha de conferência.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T09.1 | Criar a coleção de posições de estoque com lançamento manual e planilha por Cargas | Fábio Pimentel (Champion) | SPEC-PF-09 | Fonte e data de referência.<br>Reversão volta à posição anterior. | CA-PF-09-1 e -6 | A fazer |
| PF-T09.2 | Criar reservas com checagem no servidor, liberação ao cancelar e consumo ao embarcar | Fábio Pimentel (Champion) | SPEC-PF-09 | Regras 1, 3 e 4.<br>Concorrência tratada. | CA-PF-09-2 e -3 | A fazer |
| PF-T09.3 | Calcular a disponibilidade futura e construir a tela "Disponibilidade" com filtros e fórmula | Fábio Pimentel (Champion) | SPEC-PF-09 | Físico e estimado separados.<br>"Sem dado" no lugar de zero. | CA-PF-09-4, -5 e -6 | A fazer |
| PF-T09.4 | Expor a condição "reserva acima do disponível" para os alertas | Fábio Pimentel (Champion) | SPEC-PF-09 | Reservas mantidas.<br>Condição ativa após carga. | CA-PF-09-7 | A fazer |
| PF-T09.5 | Fornecer a planilha de estoque e conferir a disponibilidade de dois produtos | Produção Fortimber | SPEC-PF-09 | Planilha de conferência assinada. | CA-PF-09-5 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| 01/12/2026 | Decisões da consultora em 01/12/2026 (tarde) | SPEC-PF-23 | Tela abre em Disponibilidade com indicadores |

**Emenda de 01/12/2026 (tarde):** A tela de estoque passa a abrir em **Disponibilidade** (antes abria em Posições), com a faixa de indicadores coloridos clicáveis no topo, conforme a SPEC-PF-23; Posições e Reservas continuam acessíveis na mesma tela. Ajusta a forma de verificar o CA-PF-09-4 (a disponibilidade é a primeira visão); as regras de cálculo e os demais critérios não mudam.
