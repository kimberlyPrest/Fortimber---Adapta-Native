# SPEC-PF-13 — Embarque e porto (Santos Brasil)

**Fase:** 2 a 5 (pacote final) — Onda 4 (Documentação, exportação, embarque e faturamento)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (item 5 "entregas e expedição"), §6 (expedição/embarque/entrega), §7 (princípios de integração e mapa de fontes: sistema do porto), §8 Fases 2 e 4, §9, §12 item 5; Emenda de 01/12/2026
**Degrau da solução:** reuso com correção — aproveita o conector `terminal_coletar` e as coleções `embarques` e `execucoes_terminal` que já existem, corrige a gravação de `data_container_porto` no contrato (o campo só existe em `embarques`), e acrescenta tela, agenda, atracação e entrada manual.

## Resultado observável

No contrato filho, a aba "Embarque" mostra booking, companhia marítima, navio, viagem, lista de contêineres, portos de origem e destino, deadline de carga, atracação prevista e real, data de embarque, BL e chegada ao destino, cada dado com fonte e "atualizado em". A Logística preenche à mão ou por planilha a qualquer momento; com o login do Portal do Cliente configurado, o sistema lê a situação de cada contêiner e a programação de atracação do Tecon Santos na frequência definida na tela Fontes. Deadline perto com o filho ainda não pronto vira alerta; contêiner embarcado com DU-E averbada sugere avançar para "Embarcado", e uma pessoa confirma.

## Limites e dependências

- **Inclui:**
  - Aba "Embarque" no filho, gravando em `embarques` (um registro por contêiner) e nos campos de embarque do contrato (`booking`, `cia_maritima`, `navio`, `bl_numero`, `data_embarque`, `data_chegada_destino`).
  - Novos campos em `embarques`: `entrada_gate_em`, `deadline_carga`, `atracacao_prevista`, `atracacao_real`, `operacao_inicio`, `operacao_fim`, `saida_em`, `status_terminal`.
  - Coleção `atracacoes` (navio, viagem, previsão, real, deadline, fonte, lida em) com a programação de −3 a +90 dias.
  - Correção do conector: `data_container_porto` passa a ser gravado só em `embarques`; o contrato mostra a data a partir do embarque principal. O campo `fonte` de `embarques` passa a aceitar automática, planilha e manual.
  - Leitura automática pela API "Integra Aqui", unidade TECON_SANTOS, login do Portal do Cliente como segredo do sistema, token de 6 h reaproveitado.
  - Carga por planilha (modelo "Santos Brasil — contêineres" na tela Fontes) e registro de cada execução (lidos, aceitos, rejeitados, erro).
- **Fora de escopo:** reservar booking, alterar qualquer dado no terminal, outros terminais ou unidades, rastreio do navio em alto-mar, avanço automático de etapa sem confirmação.
- **Entradas e pré-condições:** listas de portos e companhias marítimas e parâmetros (SPEC-PF-01); permissões (SPEC-PF-02); "Avançar" (SPEC-PF-06); DU-E (SPEC-PF-12); alertas e divergências (SPEC-PF-16); Fontes e execuções (SPEC-PF-17).
- **Saídas/artefatos:** aba "Embarque"; conector corrigido e agendado; coleção `atracacoes`; modelo de planilha; registro do vocabulário de status lido do terminal.
- **Dependências e responsáveis:** Champion constrói; Logística Fortimber fornece o login do Portal do Cliente e valida a leitura.
- **Risco e plano B:** o formato da resposta da API só é conhecido com credencial real; o leitor guarda o texto original de todo status não reconhecido e não decide etapa com ele. Sem credencial, tudo segue por entrada manual e planilha, e a fonte mostra "sem credencial", nunca "zero contêineres".
- **Rollback ou reversão:** desligar a leitura na tela Fontes; reverter uma execução restaura os valores anteriores de `embarques`; a correção do campo não apaga dado (a data continua em `embarques`).

## Regras de negócio na tela

1. Entrada manual e planilha sempre disponíveis, com ou sem leitura automática.
2. Frequência configurável na tela Fontes. Padrão: contêineres dos contratos ativos a cada 2 h; programação de atracação 2 vezes por dia (07h e 15h).
3. O sistema nunca passa de 4 consultas por minuto por endpoint; quando o lote não cabe na execução, consulta primeiro os contêineres com deadline mais próximo e deixa o resto para a seguinte, marcando a execução "parcial".
4. Contêiner é vinculado ao filho só pelo número informado na aba "Embarque" (normalizado: maiúsculas, sem espaço nem traço). Contêiner lido que não está em nenhum contrato não é vinculado.
5. Deadline do navio a menos de N dias (padrão 5, configurável) com o filho antes de "Pronto para embarque" → alerta para Logística.
6. Contêiner com status "embarcado" no terminal **e** DU-E averbada (PF-12) → o filho mostra "Sugestão: avançar para Embarcado". Só uma pessoa com permissão confirma; sem DU-E averbada, a sugestão não aparece e o motivo é mostrado.
7. Contêiner informado que não aparece no terminal → divergência "contêiner não encontrado no terminal" (um único item enquanto durar).
8. Valor automático diferente do manual → divergência; a tela segue a fonte preferencial do campo (PF-01, padrão: automática). Dado digitado nunca é apagado por leitura sem data.
9. Credencial: só como segredo do sistema, nunca no repositório, em URL ou na tela. Mensagens: "Login do Portal do Cliente recusado — atualize a senha em Fontes", "Integra Aqui fora do ar — nova tentativa na próxima execução".
10. Quem pode: editar embarque e confirmar "Embarcado" = Logística e Administrador; configurar fonte e credencial = permissão "configurar"; demais veem.

## Fluxo e regras

1. A Logística informa booking, navio, viagem e contêineres no filho (à mão ou por planilha).
2. Na hora agendada, o leitor autentica (token de 6 h) e consulta cada contêiner dos contratos ativos, respeitando 4 consultas por minuto.
3. Grava status, entrada no gate, navio/viagem, deadline, atracação, operação e saída em `embarques`; status não reconhecido fica com o texto original.
4. Duas vezes ao dia lê a lista de atracação e atualiza `atracacoes`; o deadline do filho vem do navio/viagem informado.
5. A execução é registrada; divergências e alertas seguem para a PF-16.
6. Com as duas condições da regra 6, a sugestão aparece e a pessoa confirma pelo "Avançar".

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Contêiner informado entra no gate | `entrada_gate_em` e status gravados com fonte automática | — |
| Limite | 30 contêineres ativos, 4 consultas/min | Execução em ~8 min; nunca acima do limite | Se exceder a janela, marca "parcial" |
| Regra | Deadline em 3 dias, filho em "LPCO" | Alerta "deadline do navio sem prontidão" para Logística | Avançar o filho ou ajustar o booking |
| Regra | Contêiner embarcado e DU-E averbada | Sugestão de "Embarcado"; etapa não muda sozinha | Pessoa confirma ou descarta com motivo |
| Falha | Status desconhecido no retorno | Texto guardado; etapa não deduzida | Logística classifica e o vocabulário é atualizado |
| Fonte fora do ar | API sem resposta | Execução "falhou"; últimos dados mantidos com a data | Nova tentativa na próxima execução |
| Credencial vencida | Login recusado | Execução "sem credencial"; alerta ao Administrador | Atualizar a senha como segredo |
| Permissão | Usuário do Comercial tenta confirmar "Embarcado" | Botão ausente; servidor recusa | — |

## Checklist de execução

- [ ] Correção de `data_container_porto` (só em `embarques`) e do campo `fonte`.
- [ ] Aba "Embarque" com lista de contêineres, entrada manual e planilha.
- [ ] Novos campos de terminal e coleção `atracacoes`.
- [ ] Leitura agendada com 4 consultas/min, token de 6 h e prioridade por deadline.
- [ ] Sugestão de "Embarcado" condicionada à DU-E averbada.
- [ ] Alertas e divergências ligados à PF-16; execuções na PF-17.

## Critérios de aceite

- [ ] **CA-PF-13-1:** a Logística registra embarque e contêineres à mão e por planilha com a leitura automática desligada.
- [ ] **CA-PF-13-2:** a leitura agendada grava os dados do contêiner em `embarques` e nenhuma execução grava `data_container_porto` no contrato.
- [ ] **CA-PF-13-3:** nenhuma execução passa de 4 consultas por minuto por endpoint (conferido no registro de execução).
- [ ] **CA-PF-13-4:** deadline a menos de N dias com o filho antes de "Pronto para embarque" gera um único alerta.
- [ ] **CA-PF-13-5:** a sugestão de "Embarcado" aparece só com contêiner embarcado e DU-E averbada, e a etapa só muda com confirmação de uma pessoa.
- [ ] **CA-PF-13-6:** contêiner informado que não aparece no terminal gera uma divergência e não duplica nas execuções seguintes.
- [ ] **CA-PF-13-7:** a credencial não aparece no repositório, em URL, em tela nem no registro de execução; sem ela a fonte mostra "sem credencial".
- [ ] **CA-PF-13-8:** status não reconhecido fica com o texto original e não muda etapa.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Ler o conector e procurar a aba "Embarque" e a agenda | O conector tenta gravar `data_container_porto` no contrato (campo inexistente); sem tela nem agenda | Trecho do código e captura |
| GREEN | CA-PF-13-1, -2, -4 a -6 e -8 | Entrada manual e planilha; leitura real de contêineres da Fortimber; forçar deadline curto, DU-E averbada e contêiner inexistente | Conforme os critérios | Capturas e execuções na tela Fontes |
| REFACTOR/REGRESSÃO | CA-PF-13-3 e -7 | Conferir horários das consultas e procurar a credencial no repositório e nos registros | Limite respeitado; nada encontrado | Registro e busca |

**Dados/fixtures:** 3 a 5 contêineres reais da Fortimber em trânsito no Tecon Santos, ligados a filhos de homologação; planilha fictícia.
**Caminhos de erro obrigatórios:** login recusado, API fora do ar, status desconhecido, contêiner inexistente, lote acima do limite por minuto.
**Evidência exigida:** capturas, registros de execução, itens nas filas e busca pela credencial.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T13.1 | Entregar ao Administrador o login do Portal do Cliente e indicar 3 a 5 contêineres para a prova | Logística Fortimber | SPEC-PF-13 | Credencial gravada como segredo.<br>Contêineres indicados. | CA-PF-13-2 | A fazer |
| PF-T13.2 | Corrigir o conector (`data_container_porto` só em `embarques`, valores de `fonte`) e criar os campos novos e `atracacoes` | Fábio Pimentel (Champion) | SPEC-PF-13 | Nenhuma gravação de campo inexistente.<br>Campos criados por migração. | CA-PF-13-2 e -8 | A fazer |
| PF-T13.3 | Criar a aba "Embarque" com lista de contêineres, entrada manual e modelo de planilha | Fábio Pimentel (Champion) | SPEC-PF-13 | Manual e planilha funcionando sem a leitura automática. | CA-PF-13-1 | A fazer |
| PF-T13.4 | Agendar a leitura de contêineres e de atracação com 4 consultas/min, token de 6 h e registro de execução | Fábio Pimentel (Champion) | SPEC-PF-13 | Frequência editável em Fontes.<br>Credencial fora de URL e tela. | CA-PF-13-3 e -7 | A fazer |
| PF-T13.5 | Ligar alerta de deadline, divergência de contêiner e sugestão de "Embarcado" à PF-16 e ao "Avançar" | Fábio Pimentel (Champion) | SPEC-PF-13 | Alerta único.<br>Etapa muda só com confirmação. | CA-PF-13-4, -5 e -6 | A fazer |
| PF-T13.6 | Conferir a leitura dos contêineres indicados contra o Portal do Cliente | Logística Fortimber | SPEC-PF-13 | Conferência assinada. | CA-PF-13-2 | A fazer |

## Emendas

<!-- Append-only: mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
