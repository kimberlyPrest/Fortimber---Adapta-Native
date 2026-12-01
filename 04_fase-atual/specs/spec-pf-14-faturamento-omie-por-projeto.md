# SPEC-PF-14 — Faturamento Omie por Projeto

**Fase:** 2 a 5 (pacote final) — Onda 4 (Documentação, exportação, embarque e faturamento)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (itens 2, 8 e 9), §6 (faturamento e valores financeiros; regra 7 "preço/resultado"), §7 (mapa de fontes: Omie), §8 Fase 2, §9, §12 itens 3, 5 e 10; Emenda de 01/12/2026
**Degrau da solução:** extensão — reaproveita a leitura do Omie que já existe (`omie_coletar`, `omie_ingerir`, cinco empresas, `faturamento_sugerir`, vínculo despesa → nota, margem oculta) e troca a chave de vínculo para o Projeto do Omie, com leitura agendada e entrada manual e por planilha.

## Resultado observável

Cada contrato filho aprovado tem um código de projeto igual ao código do contrato. A tela "Faturamento" mostra o código e lista os contratos aprovados que ainda não têm projeto no Omie, por empresa. Quando o Financeiro lança o pedido e as contas a pagar escolhendo o projeto na lista do Omie, a leitura agendada traz pedido, nota, contas a receber e contas a pagar para o contrato certo, sem digitação de código em observação. No filho aparecem faturado, recebido, câmbio e custo; a margem continua oculta até o parâmetro "margem liberada" ser ligado.

## Limites e dependências

- **Inclui:**
  - Parâmetro "nível do projeto no Omie" (PF-01): filho ou mãe; padrão filho. Nome do projeto = código do contrato.
  - `projetos_omie` passa a guardar empresa, código do projeto no Omie, nome, contrato vinculado e situação (encontrado, sem contrato, contrato sem projeto); o espelho antigo por nota continua só como histórico.
  - Lista "Contratos aprovados sem projeto no Omie" por empresa, com o nome exato a criar.
  - Vínculo em ordem: 1º projeto (`codProj` no pedido; `nIdProjeto`/`nCodProjeto` na nota e nos títulos; `codigo_projeto` em contas a receber e a pagar); 2º `numero_contrato` do pedido; 3º texto das observações, sempre marcado "vínculo por observação — conferir"; sem vínculo → fila.
  - Leitura agendada por empresa, só o que mudou desde a última execução bem-sucedida (filtro "apenas alterados" por data).
  - Entrada manual (Financeiro registra nota, recebimento ou despesa no filho) e carga por planilha (modelo "Omie — faturamento").
  - Recebimento e câmbio no filho (`valor_recebido_brl`, `taxa_cambio`, data e fonte da taxa); despesas do projeto como custo do contrato.
  - Margem: a constante fixa da tela Omie vira o parâmetro "margem liberada" (padrão não), somada à permissão "ver valores financeiros".
- **Fora de escopo:** criar ou alterar projeto, pedido, nota ou título no Omie; política de custo, câmbio e impostos para margem contábil; cobrança.
- **Entradas e pré-condições:** empresas do grupo e parâmetros (SPEC-PF-01); permissões financeiras (SPEC-PF-02); etapas (SPEC-PF-06); aditivos e encerramento (SPEC-PF-07); alertas e divergências (SPEC-PF-16); Fontes e execuções (SPEC-PF-17).
- **Saídas/artefatos:** tela "Faturamento" com projetos e pendências; leitura agendada; modelo de planilha; nota de orientação ao Financeiro em `03_documentos/integracao/omie-projeto-financeiro.md`.
- **Dependências e responsáveis:** Champion constrói; Financeiro Fortimber cria os projetos no Omie e passa a escolher o projeto nos lançamentos; Direção aprova os parâmetros.
- **Risco e plano B:** se o Financeiro não puder criar projetos em alguma empresa, o vínculo cai para `numero_contrato` no pedido (até 20 caracteres); nunca por semelhança de nome, valor ou data.
- **Rollback ou reversão:** desligar a leitura na tela Fontes; reverter uma execução remove os eventos que ela criou; voltar o nível do projeto vale só a partir da nova vigência.

**Por que assim.** O Projeto é o único campo do Omie que acompanha o pedido, a nota fiscal, os títulos, as contas a receber e as contas a pagar, e é também um filtro aceito pela leitura. O número do contrato no pedido não chega à nota, e a observação é texto livre: qualquer variação de escrita quebra o vínculo. Para o Financeiro, a mudança é pequena: em vez de digitar o código do contrato nas observações, escolhe o projeto numa lista ao lançar o pedido e cada conta a pagar. O nível do projeto é configurável (padrão: um projeto por contrato filho). A observação fica como último recurso e sempre aparece marcada "conferir".

## Regras de negócio na tela

1. Nível do projeto: filho (padrão) ou mãe, com vigência. No nível mãe, o faturamento fica na mãe como "não distribuído" até haver `numero_contrato` do filho no pedido ou escolha manual do Financeiro.
2. Contrato aprovado sem projeto na empresa onde é faturado aparece na lista de pendências com o nome exato a criar; alerta para o Financeiro após N dias (padrão 2, configurável).
3. Vínculo por observação aparece com selo amarelo "vínculo por observação — conferir" até alguém do Financeiro confirmar.
4. Lançamento sem nenhum vínculo vai para a fila como "faturamento sem vínculo"; nunca é ligado por aproximação.
5. Faturamento só vira evento no saldo se o parâmetro "faturamento conta como entrega" estiver ligado (padrão não); desligado, aparece como "faturado" sem alterar o saldo.
6. Margem: oculta com "margem não apurada — aguardando definição financeira" enquanto "margem liberada" = não; ligada, aparece só para quem tem "ver valores financeiros".
7. Valor do Omie diferente do lançado à mão → divergência; a tela segue a fonte preferencial do campo (PF-01, padrão: Omie).
8. Frequência configurável na tela Fontes. Padrão: de hora em hora, por empresa, só o que mudou. O leitor respeita os limites da API do Omie (240 requisições por minuto por método, até 4 simultâneas) e para a empresa após erros seguidos, antes do bloqueio de 30 min do Omie.
9. Credenciais das cinco empresas: só como segredo do sistema, nunca no repositório, em URL ou na tela.
10. Quem pode: ver valores = "ver valores financeiros"; confirmar vínculo, lançar à mão e carregar planilha = Financeiro e Administrador; configurar fonte e parâmetros = "configurar".

## Fluxo e regras

1. Filho aprovado → o sistema mostra o código de projeto e o coloca na lista de pendências das empresas onde é faturado.
2. O Financeiro cria o projeto no Omie com esse nome e passa a escolhê-lo nos lançamentos.
3. A leitura agendada encontra o projeto pelo nome e o liga ao contrato; lê pedidos, notas, contas a receber e a pagar alterados desde a última execução.
4. Cada lançamento é vinculado pela ordem projeto → `numero_contrato` → observação; sem vínculo vai para a fila.
5. A execução é registrada (lidos, aceitos, rejeitados, erro) por empresa.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Nota com projeto = código do filho | Faturado, recebido e custo no filho; vínculo "projeto" | — |
| Limite | Pedido sem projeto, com `numero_contrato` válido | Vínculo "número do contrato" | Financeiro inclui o projeto no próximo lançamento |
| Regra | Só a observação cita o código | Vínculo com selo "conferir" | Financeiro confirma ou rejeita com motivo |
| Regra | "Faturamento conta como entrega" = não | Saldo inalterado; faturado visível | — |
| Falha | Lançamento sem projeto, número ou observação | Item "faturamento sem vínculo" na fila | Financeiro vincula com justificativa |
| Fonte fora do ar | Omie sem resposta ou com erros seguidos | Execução "falhou" naquela empresa; as outras seguem | Nova tentativa na próxima execução |
| Credencial vencida | Chave de uma empresa recusada | Execução "sem credencial" na empresa; alerta ao Administrador | Atualizar o segredo |
| Permissão | Leitor abre o filho | Valores financeiros e margem ocultos; servidor não os devolve | — |

## Checklist de execução

- [ ] Parâmetros "nível do projeto", "margem liberada" e "faturamento conta como entrega" em Configurações.
- [ ] `projetos_omie` por empresa e contrato; lista de pendências.
- [ ] Vínculo em três níveis com selo "conferir" e fila para sem vínculo.
- [ ] Leitura agendada "apenas alterados" por empresa, dentro dos limites.
- [ ] Entrada manual e planilha; recebimento, câmbio e custo no filho.
- [ ] Nota de orientação ao Financeiro publicada.

## Critérios de aceite

- [ ] **CA-PF-14-1:** filho aprovado sem projeto aparece na lista de pendências com o nome exato a criar, na empresa certa.
- [ ] **CA-PF-14-2:** nota, conta a receber e conta a pagar com o projeto do filho aparecem no filho com vínculo "projeto".
- [ ] **CA-PF-14-3:** vínculo por observação aparece sempre com o selo "conferir"; lançamento sem vínculo vai para a fila e não aparece em nenhum contrato.
- [ ] **CA-PF-14-4:** com "faturamento conta como entrega" = não, o saldo não muda; com sim, desconta uma única vez.
- [ ] **CA-PF-14-5:** a margem fica oculta com o parâmetro desligado e, ligada, só aparece para quem tem "ver valores financeiros", inclusive na resposta do servidor.
- [ ] **CA-PF-14-6:** reexecutar o mesmo período não duplica eventos, e a leitura traz só o que mudou.
- [ ] **CA-PF-14-7:** o Financeiro registra faturamento à mão e por planilha com a leitura automática desligada.
- [ ] **CA-PF-14-8:** para 10 filhos da amostra, faturado, recebido e custo batem com o Omie, em planilha assinada pelo Financeiro.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Procurar a lista de pendências de projeto e a leitura agendada | Não existem; vínculo depende de espelho por nota e de coleta manual | Captura |
| GREEN | CA-PF-14-1 a -7 | Criar projetos de homologação; lançar com projeto, só número, só observação e sem nada; alternar parâmetros; usar perfil Leitor | Conforme os critérios | Capturas, execuções e itens na fila |
| REFACTOR/REGRESSÃO | CA-PF-14-8 | Reconciliar 10 filhos com o Financeiro | Planilha assinada | Planilha |

**Dados/fixtures:** projetos e lançamentos de homologação em uma das cinco empresas, combinados com o Financeiro.
**Caminhos de erro obrigatórios:** projeto inexistente, nome de projeto com variação, nota cancelada, limite de requisições, credencial recusada, unidade diferente da do contrato.
**Evidência exigida:** capturas, registros de execução por empresa, itens na fila e planilha de reconciliação.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T14.1 | Aprovar o nível do projeto e criar no Omie os projetos dos filhos ativos, passando a escolher o projeto nos lançamentos | Financeiro Fortimber | SPEC-PF-14 | Parâmetro aprovado.<br>Projetos criados nas empresas certas. | CA-PF-14-1 e -2 | A fazer |
| PF-T14.2 | Criar os parâmetros, ampliar `projetos_omie` e a lista de contratos sem projeto | Fábio Pimentel (Champion) | SPEC-PF-14 | Pendências por empresa com o nome a criar. | CA-PF-14-1 | A fazer |
| PF-T14.3 | Reescrever o vínculo em três níveis com selo "conferir" e fila para sem vínculo | Fábio Pimentel (Champion) | SPEC-PF-14 | Ordem projeto → número → observação.<br>Nada por aproximação. | CA-PF-14-2, -3 e -4 | A fazer |
| PF-T14.4 | Agendar a leitura "apenas alterados" por empresa, dentro dos limites do Omie, com registro de execução | Fábio Pimentel (Champion) | SPEC-PF-14 | Frequência editável em Fontes.<br>Sem duplicação. | CA-PF-14-6 | A fazer |
| PF-T14.5 | Criar entrada manual e planilha, recebimento, câmbio e custo no filho e a margem por parâmetro | Fábio Pimentel (Champion) | SPEC-PF-14 | Margem oculta por parâmetro e permissão no servidor. | CA-PF-14-5 e -7 | A fazer |
| PF-T14.6 | Reconciliar 10 filhos entre o sistema e o Omie | Financeiro Fortimber | SPEC-PF-14 | Planilha assinada.<br>Diferenças classificadas. | CA-PF-14-8 | A fazer |

## Emendas

<!-- Append-only: mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| 01/12/2026 | Decisões da consultora em 01/12/2026 (tarde) | PF-T14.3 | Três caminhos para lançamento sem vínculo na fila |

**Emenda de 01/12/2026 (tarde):** Fica detalhado **como vincular um lançamento sem vínculo**, em três caminhos na fila: (1) **recomendado — corrigir na origem:** o sistema mostra o nome do projeto a usar e o Financeiro inclui o projeto no lançamento do Omie; o item fica "aguardando próxima leitura" e se resolve sozinho quando a leitura trouxer o projeto; (2) **vincular aqui:** o sistema sugere contratos do mesmo cliente com pontuação explicada (mesmo cliente, volume compatível com o saldo, espécie e produto, data próxima do embarque); a pessoa escolhe um e escreve a justificativa; o vínculo fica marcado "manual", com autor e data do servidor; (3) **não é de contrato:** marcar "fora de contrato" (ex.: reposição, venda avulsa) com justificativa; o item sai da fila e não entra em nenhum saldo. A sugestão nunca vira vínculo sozinha: nada é ligado por aproximação sem a escolha de uma pessoa. Ajusta a regra 4 e o CA-PF-14-3 (o item da fila mostra os três caminhos; o vínculo manual aparece marcado "manual"; "fora de contrato" não entra em saldo) e a task PF-T14.3.
