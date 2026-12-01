# SPEC-PF-17 — Fontes, cargas e saúde

**Fase:** 2 a 5 (pacote final) — Onda 5 (Acompanhamento)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 item 8 (fontes e integração); §6 regra 4 ("atualizado em" por fonte); §8 fases 2 e 4 (estado e horário por fonte, falha visível, lacuna identificada); §9 (sistemas de origem somente leitura); Emenda de 01/12/2026
**Degrau da solução:** extensão — a coleção `fontes` (migração 0037), `execucoes_fonte` (rota `/backend/v1/fontes/registrar-execucao`), o fluxo de `cargas` (pré-validar, publicar, reverter) e a tela `Fontes.tsx`, hoje só leitura, passam a ser editáveis e ganham modelo de planilha e agenda.

## Resultado observável

A tela Fontes lista as fontes do pacote com tipo, dono, frequência esperada, situação, última carga, atraso e modelo de planilha para baixar, e quem tem "configurar" edita tudo pela tela. Cada carga de planilha e cada execução automática deixa um registro com início, fim, lidos, aceitos, rejeitados, erro e quem executou. Fonte atrasada ou com falha aparece na tela, no detalhe dos contratos que dependem dela e na fila de exceções (PF-16). A área de dados aparece como "descartada — decisão de 23/11/2026".

## Limites e dependências

- **Inclui:**
  - catálogo do pacote: Omie, Santos Brasil e Siscomex (automática + planilha + manual); SISFLORA, SISAP, SysApp, Dolphin e planilha de contratos (planilha/manual); entrada manual;
  - remoção da "Área de dados (Postgres)" do catálogo ativo, com a situação "descartada — decisão de 23/11/2026" (registro mantido, não apagado);
  - edição pela tela de tipo, dono, frequência esperada, tolerância de atraso, situação e agenda das fontes automáticas (padrões: Omie de hora em hora; Santos Brasil a cada 2 h e atracação 2× por dia; Siscomex a cada 60 min em horário comercial, sem consultas das 01h às 03h);
  - modelo de planilha por fonte (cabeçalho, tipos, exemplo, versão) para baixar;
  - cargas: validação de cabeçalho contra o modelo, pré-visualização, duplicidade por registro de origem, publicação e reversão;
  - registro único de execução para carga, leitura automática e lançamento manual;
  - fonte preferencial por campo (PF-01) aplicada quando duas fontes divergem, com a divergência enviada à fila (PF-16).
- **Fora de escopo:** integração automática de SISFLORA, SISAP, SysApp e Dolphin (decisão futura da Fortimber); escrita em qualquer sistema de origem; área de dados.
- **Entradas e pré-condições:** parâmetros e fonte preferencial (PF-01); permissões (PF-02); leituras automáticas (PF-12, PF-13, PF-14); fila de exceções (PF-16).
- **Saídas/artefatos:** tela Fontes editável; modelos de planilha por fonte; agenda no servidor; ajustes em `cargas_prevalidar.js`, `cargas_publicar.js`, `cargas_reverter.js` e `fonte_execucao.js`.
- **Dependências e responsáveis:** Champion constrói; cada dono de fonte confere o modelo da sua planilha.
- **Risco e plano B:** se uma leitura automática ficar indisponível (credencial vencida, portal fora), a fonte fica "com falha" e a área carrega pela planilha ou à mão; nunca se mostra o dado antigo como atual.
- **Rollback ou reversão:** cada carga pode ser revertida; a agenda pode ser pausada por fonte; mudanças de cadastro ficam no histórico.

## Regras de negócio na tela

1. Cada fonte mostra: tipo (automática, planilha, manual), dono, frequência esperada, situação (ativa, pausada, com falha, atrasada, descartada), última carga, "atualizado em" e atraso.
2. Atraso (padrão configurável): atrasada quando agora − último sucesso > 1,5 × frequência esperada. Fonte sem frequência mostra "frequência não definida" e não calcula atraso.
3. Fonte atrasada ou com falha mostra aviso no detalhe dos contratos que dependem dela e abre exceção para o dono da fonte (PF-16).
4. Botão "Baixar modelo" em cada fonte com planilha; o modelo traz a versão no nome.
5. Carga com cabeçalho diferente do modelo é bloqueada: "Cabeçalho não confere com o modelo da fonte <nome> (versão N). Baixe o modelo atual."
6. Pré-visualização obrigatória antes de publicar: linhas novas, alteradas, duplicadas e rejeitadas, com o motivo de cada rejeição.
7. Linha com o mesmo registro de origem de uma carga já publicada não é duplicada: vira atualização com histórico ou é rejeitada, conforme o modelo.
8. Reverter uma carga desfaz apenas o que ela gravou e pede motivo.
9. Agenda das fontes automáticas é editada aqui (intervalo, janela de horário, pausa); respeita os limites de cada origem (ex.: Santos Brasil, 4 consultas por minuto).
10. Quando duas fontes divergem, o campo mostra o valor da fonte preferencial com o selo "divergente" e o link para a exceção.
11. Editar fontes e agenda exige "configurar"; carregar planilha exige "criar" em Cargas; ver a tela exige "ver".
12. Autor, início e fim de cada execução são gravados pelo servidor.

## Fluxo e regras

1. A agenda dispara a leitura automática ou o usuário envia uma planilha ou lança à mão.
2. O servidor abre o registro de execução (início, fonte, tipo, quem).
3. Planilha: valida cabeçalho, mostra a pré-visualização, publica o aceito; automática: lê só o que mudou.
4. Fecha o registro com lidos, aceitos, rejeitados e erro; recalcula situação e atraso da fonte.
5. Divergência com outra fonte aplica a fonte preferencial e abre exceção; falha ou atraso abre exceção.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Planilha do SISAP no modelo atual | Pré-visualização, publicação e registro com contagens | — |
| Limite | Mesma planilha enviada duas vezes | Nenhuma duplicidade; linhas iguais marcadas | — |
| Regra | Omie e planilha divergem no faturado | Vale a fonte preferencial; exceção aberta | Tratar na fila |
| Falha | Leitura do Siscomex falha | Fonte "com falha", aviso nos contratos, exceção | Carregar por planilha ou à mão |
| Permissão | Usuário sem "configurar" edita agenda | 403 e botão oculto | Administrador edita |

## Checklist de execução

- [ ] Catálogo do pacote com tipos e donos; área de dados como descartada.
- [ ] Tela Fontes editável com histórico.
- [ ] Modelo de planilha por fonte para baixar.
- [ ] Validação de cabeçalho, pré-visualização, duplicidade e reversão.
- [ ] Agenda configurável das fontes automáticas.
- [ ] Registro único de execução e cálculo de atraso.
- [ ] Aviso nos contratos dependentes e exceção na PF-16.

## Critérios de aceite

- [ ] **CA-PF-17-1:** a tela lista as nove fontes do pacote com tipo, dono, frequência, situação, última carga e atraso; a área de dados aparece como "descartada — decisão de 23/11/2026".
- [ ] **CA-PF-17-2:** usuário com "configurar" edita dono, frequência e agenda, e a mudança fica no histórico; sem a permissão, o servidor responde 403.
- [ ] **CA-PF-17-3:** cada fonte com planilha oferece o modelo para baixar, e uma planilha preenchida nesse modelo passa na validação.
- [ ] **CA-PF-17-4:** planilha com cabeçalho diferente é bloqueada com a mensagem da regra 5.
- [ ] **CA-PF-17-5:** enviar a mesma planilha duas vezes não duplica registros; reverter a carga desfaz só o que ela gravou.
- [ ] **CA-PF-17-6:** cada execução registra início, fim, lidos, aceitos, rejeitados, erro e quem executou.
- [ ] **CA-PF-17-7:** fonte sem sucesso além do limite aparece "atrasada" na tela e no detalhe dos contratos dependentes, e abre exceção.
- [ ] **CA-PF-17-8:** com duas fontes divergentes, o contrato mostra o valor da fonte preferencial com o selo "divergente".

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Abrir a tela Fontes e tentar editar | Só leitura; área de dados listada como lacuna; sem modelo para baixar | Captura |
| GREEN | CA-PF-17-1 a -6 | Editar fonte; baixar modelo; carregar planilha válida, inválida e repetida; reverter | Conforme os critérios | Capturas e registros de execução |
| REFACTOR/REGRESSÃO | CA-PF-17-7 e -8 | Encurtar a frequência de uma fonte em homologação; criar divergência entre duas fontes | Atraso e selo visíveis; exceções abertas | Capturas |

**Dados/fixtures:** uma planilha fictícia por fonte (válida, com cabeçalho errado, com linha duplicada).
**Caminhos de erro obrigatórios:** arquivo vazio, unidade não cadastrada, execução que não termina, origem fora do ar, reversão de carga já revertida.
**Evidência exigida:** capturas, registros de execução e modelos baixados.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T17.1 | Atualizar o catálogo de fontes do pacote por migração nova e marcar a área de dados como descartada | Fábio Pimentel (Champion) | SPEC-PF-17 | Nove fontes com tipo e dono.<br>Área de dados descartada, não apagada. | CA-PF-17-1 | A fazer |
| PF-T17.2 | Tornar a tela Fontes editável, com agenda das fontes automáticas e histórico | Fábio Pimentel (Champion) | SPEC-PF-17 | Edição com "configurar".<br>403 sem permissão. | CA-PF-17-2 | A fazer |
| PF-T17.3 | Publicar o modelo de planilha de cada fonte e validar cabeçalho, pré-visualização, duplicidade e reversão | Fábio Pimentel (Champion) | SPEC-PF-17 | Modelo para baixar.<br>Bloqueio de cabeçalho.<br>Sem duplicidade. | CA-PF-17-3, -4 e -5 | A fazer |
| PF-T17.4 | Unificar o registro de execução para carga, leitura automática e lançamento manual | Fábio Pimentel (Champion) | SPEC-PF-17 | Contagens, erro e autor do servidor. | CA-PF-17-6 | A fazer |
| PF-T17.5 | Calcular atraso e falha por fonte, avisar nos contratos dependentes e aplicar a fonte preferencial | Fábio Pimentel (Champion) | SPEC-PF-17 | Atraso pela frequência.<br>Selo "divergente". | CA-PF-17-7 e -8 | A fazer |
| PF-T17.6 | Conferir o modelo de planilha das fontes da própria área (SISFLORA, SISAP, SysApp, Dolphin, contratos) | Donos das fontes (Produção, Documentação florestal, Comercial/Contratos) | SPEC-PF-17 | Modelo aprovado por área. | CA-PF-17-3 | A fazer |

## Emendas

<!-- Append-only: mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| 01/12/2026 | Decisões da consultora em 01/12/2026 (tarde) | SPEC-PF-08 | SISAP fora do catálogo deste pacote |

**Emenda de 01/12/2026 (tarde):** O **SISAP sai do catálogo de fontes deste pacote** e aparece na tela Fontes com a situação "fora deste pacote — decisão de 01/12/2026", sem modelo de planilha, frequência ou atraso. A exceção de fonte atrasada não vale para ele. A produção passa a entrar pela planilha de produção genérica (SPEC-PF-08). Ajusta o CA-PF-17-1 (as fontes ativas são oito; o SISAP aparece só com a situação acima), o CA-PF-17-7 (não se aplica ao SISAP), o cenário principal da tabela (planilha de produção genérica no lugar da do SISAP) e a task PF-T17.6 (sem modelo do SISAP).
