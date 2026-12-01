# SPEC-PF-16 — Alertas e fila de exceções

**Fase:** 2 a 5 (pacote final) — Onda 5 (Acompanhamento)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 item 7 (alertas de prazo e de risco); §6 regra 5 (expor discrepância, nunca escondê-la); §8 fases 2, 4 e 5 (fila de divergências, alertas, acompanhamento); §10 (indicadores); Emenda de 01/12/2026
**Degrau da solução:** extensão — a coleção `divergencias`, a rota `/backend/v1/divergencias/detectar` e a tela `Divergencias.tsx` viram a fila única de exceções, com regras configuráveis e uma rotina agendada no servidor (hoje não há nenhuma).

## Resultado observável

Uma rotina agendada no servidor avalia regras determinísticas e cada condição encontrada vira um item na fila de exceções, com motivo, dados que o sustentam, contrato, setor e pessoa responsáveis, prazo e estado. A mesma condição nunca gera dois itens abertos; se uma condição resolvida volta a acontecer, o mesmo item reabre com histórico. O sino do cabeçalho mostra as exceções abertas do setor do usuário. A antiga fila de divergências passa a ser um tipo dentro desta fila.

## Limites e dependências

- **Inclui:**
  - tabela de regras de alerta editável (ligar/desligar, limite, severidade, setor responsável), com vigência e histórico (PF-01);
  - rotina agendada (padrão a cada 60 min, configurável) e reavaliação imediata após carga, execução de fonte ou mudança de etapa;
  - fila de exceções com estados aberta, em tratamento, resolvida e descartada, decisão e justificativa;
  - migração dos itens atuais de `divergencias` (aberta → aberta; em_analise → em tratamento; resolvida → resolvida; ignorada → descartada), sem perder histórico;
  - chave de deduplicação (regra + contrato + objeto de referência) e reabertura do mesmo item;
  - sino filtrado pelo setor do usuário; selo "paralisação ativa: <motivo>" quando há aviso da PF-15 que alcança o contrato.
- **Fora de escopo:** envio externo de qualquer tipo (e-mail, mensagem); resolução automática; correção de dado na origem; alteração automática do prazo contratual.
- **Entradas e pré-condições:** parâmetros com vigência (PF-01); grupos e permissões (PF-02); etapas e setores (PF-06); produção e ROM (PF-08); reservas (PF-09); necessidade (PF-10); documentos e LPCO (PF-11, PF-12); embarque (PF-13); faturamento (PF-14); avisos (PF-15); saúde das fontes (PF-17).
- **Saídas/artefatos:** coleção de regras; fila de exceções (evolução de `divergencias`); rotina agendada; tela "Exceções" (substitui `/divergencias`); sino ligado a dados reais.
- **Dependências e responsáveis:** Champion constrói; cada área dona valida os limites das regras do seu setor.
- **Risco e plano B:** se a primeira avaliação com dados reais gerar centenas de itens, agrupar por regra e contrato e ordenar por severidade e prazo; nunca desligar regra para "limpar" a fila sem registro da área dona.
- **Rollback ou reversão:** desligar a rotina agendada e as regras novas; os itens migrados de `divergencias` continuam consultáveis.

## Regras de negócio na tela

1. Regras de alerta (padrão configurável · severidade · setor responsável):
   - prazo de entrega próximo: faltam 15 dias ou menos · média · setor da etapa atual;
   - prazo de entrega vencido: prazo < hoje e filho não embarcado/entregue · alta · setor da etapa atual;
   - etapa parada além do limite: dias na etapa > máximo da etapa (padrão 15) · média · setor da etapa;
   - LPCO em exigência: situação "em exigência" · alta · Documentação florestal;
   - LPCO vencendo: validade em 10 dias ou menos · alta · Documentação florestal;
   - documento vencendo (CoC, CITES, GF e outros com validade): 10 dias ou menos · média · Documentação florestal;
   - deadline do navio sem prontidão: deadline em 5 dias ou menos e filho antes de "Pronto para embarque" · alta · Logística;
   - ROM × contratado fora da tolerância: diferença > 5% · média · Produção;
   - excedente: entregue acima do contratado além da tolerância de excedente (padrão 0%) · alta · Comercial;
   - saldo sem produção prevista até o prazo: saldo a produzir > 0 sem produção prevista até o prazo · alta · Produção;
   - reserva acima do disponível: reservas > disponível do produto/espécie/local · alta · Produção;
   - fonte atrasada ou com falha: conforme a frequência da fonte (PF-17) · média (atraso) / alta (falha) · dono da fonte;
   - faturamento sem vínculo: nota ou pedido do Omie sem projeto nem contrato · média · Financeiro;
   - divergência entre fontes: valores diferentes para o mesmo campo, acima da tolerância · média · dono da fonte preferencial.
2. Toda regra pode ser ligada ou desligada; o limite, a severidade e o setor são editáveis no botão "Editar" da própria fila e em Configurações. Regra com limite não aprovado mostra o selo "premissa não aprovada".
3. A mesma condição não cria um segundo item aberto: atualiza "visto pela última vez em" no item existente.
4. Condição resolvida que volta a acontecer reabre o mesmo item, com a anotação "reaberto em <data>" no histórico.
5. Resolver ou descartar exige justificativa de no mínimo 10 caracteres; a mensagem é "Informe a justificativa (mínimo de 10 caracteres)".
6. Só quem tem "editar" na fila e pertence ao setor responsável (ou tem "configurar") muda o estado; os demais veem e recebem "Você não tem permissão para tratar esta exceção".
7. O responsável pessoa é opcional; sem pessoa, o item fica com o setor.
8. Alertas de prazo de contrato alcançado por aviso ativo da PF-15 mostram "paralisação ativa: <motivo>" e continuam abertos.
9. O sino mostra o número de itens abertos do setor do usuário; clicar abre a fila já filtrada.
10. Autor e data de cada mudança de estado são gravados pelo servidor.

## Fluxo e regras

1. A rotina agendada (ou um evento de carga, execução ou etapa) avalia cada regra ligada com o parâmetro vigente.
2. Para cada condição verdadeira, calcula a chave; sem item aberto, cria; com item resolvido, reabre; com item aberto, atualiza.
3. O item guarda a versão da regra e os dados que sustentam a condição (valores, fonte e "atualizado em").
4. O responsável assume (em tratamento), decide e justifica; o servidor grava autor e data.
5. Condição que deixa de existir num item aberto marca "condição não observada desde <data>", sem resolver sozinho.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Filho com prazo em 10 dias, regra em 15 | Item "prazo próximo" aberto, setor da etapa, no sino desse setor | — |
| Limite | Rotina roda duas vezes com a mesma condição | Um único item aberto | — |
| Regra | Item resolvido e condição volta | Mesmo item reaberto, histórico preservado | Tratar de novo |
| Falha | Resolver sem justificativa | Recusa com a mensagem da regra 5 | Preencher |
| Permissão | Usuário de outro setor tenta tratar | 403 no servidor e botão oculto | Setor responsável trata |

## Checklist de execução

- [ ] Coleção de regras com os 14 tipos, padrões, severidade, setor e vigência.
- [ ] Rotina agendada no servidor e reavaliação por evento.
- [ ] Deduplicação por chave e reabertura do mesmo item.
- [ ] Migração dos itens de `divergencias` com mapeamento de estados.
- [ ] Tela "Exceções" com filtros (regra, severidade, setor, estado, contrato) e tratamento.
- [ ] Sino por setor e selo de paralisação ativa.

## Critérios de aceite

- [ ] **CA-PF-16-1:** as 14 regras aparecem na configuração com padrão, severidade e setor, e cada uma pode ser desligada e editada com histórico.
- [ ] **CA-PF-16-2:** com um filho de prazo em 10 dias e regra em 15, a rotina cria um item com motivo, dados, contrato, setor e prazo.
- [ ] **CA-PF-16-3:** rodar a avaliação duas vezes com a mesma condição mantém um único item aberto.
- [ ] **CA-PF-16-4:** resolver um item e recriar a condição reabre o mesmo item (mesmo identificador), com histórico.
- [ ] **CA-PF-16-5:** resolver ou descartar sem justificativa é recusado pelo servidor.
- [ ] **CA-PF-16-6:** usuário fora do setor responsável recebe 403 ao mudar o estado pela API.
- [ ] **CA-PF-16-7:** o sino mostra só os itens abertos do setor do usuário, e o número bate com a fila filtrada.
- [ ] **CA-PF-16-8:** contrato alcançado por aviso ativo da PF-15 mostra "paralisação ativa: <motivo>" no alerta de prazo.
- [ ] **CA-PF-16-9:** os itens que existiam em `divergencias` aparecem na fila com o estado mapeado e o histórico original.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Resolver uma divergência e rodar `/backend/v1/divergencias/detectar` de novo | Um item novo é criado (falha reproduzida); não há rotina agendada | Consulta e captura |
| GREEN | CA-PF-16-1 a -8 | Fixtures de homologação para cada regra; rodar a rotina duas vezes; resolver e recriar; tratar com contas de setores diferentes | Conforme os critérios | Capturas da fila, do sino e do histórico |
| REFACTOR/REGRESSÃO | CA-PF-16-9 | Migrar a fila atual em homologação e comparar contagens por estado | Contagens iguais | Consulta antes/depois |

**Dados/fixtures:** um contrato fictício por regra (14), um aviso de paralisação ativo, contas de Produção, Documentação florestal e Financeiro.
**Caminhos de erro obrigatórios:** regra desligada com item aberto, contrato cancelado com item aberto, duas pessoas tratando o mesmo item, parâmetro alterado entre duas avaliações.
**Evidência exigida:** capturas, contagens antes/depois da migração e histórico de um item reaberto.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T16.1 | Criar a configuração das 14 regras de alerta com padrão, severidade, setor, vigência e histórico | Fábio Pimentel (Champion) | SPEC-PF-16 | Regras listadas e editáveis.<br>Selo de premissa não aprovada. | CA-PF-16-1 | A fazer |
| PF-T16.2 | Evoluir `divergencias` para fila de exceções e migrar os itens atuais com mapeamento de estados | Fábio Pimentel (Champion) | SPEC-PF-16 | Estados novos.<br>Itens antigos preservados. | CA-PF-16-9 | A fazer |
| PF-T16.3 | Construir a rotina agendada e a reavaliação por evento, com deduplicação e reabertura do mesmo item | Fábio Pimentel (Champion) | SPEC-PF-16 | Um item por chave.<br>Resolvida reabre. | CA-PF-16-2, -3 e -4 | A fazer |
| PF-T16.4 | Construir a tela "Exceções" com filtros, tratamento justificado e permissão por setor no servidor | Fábio Pimentel (Champion) | SPEC-PF-16 | Justificativa obrigatória.<br>403 fora do setor. | CA-PF-16-5 e -6 | A fazer |
| PF-T16.5 | Ligar o sino às exceções abertas do setor e mostrar o selo de paralisação ativa | Fábio Pimentel (Champion) | SPEC-PF-16 | Contagem do sino = fila filtrada.<br>Selo nos alertas de prazo. | CA-PF-16-7 e -8 | A fazer |
| PF-T16.6 | Validar os limites das regras de cada setor (Produção, Documentação florestal, Logística, Financeiro, Comercial) | Direção Fortimber | SPEC-PF-16 | Limites aprovados com aprovador e data. | CA-PF-16-1 | A fazer |

## Emendas

<!-- Append-only: mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
