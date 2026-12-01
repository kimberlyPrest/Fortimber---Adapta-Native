# SPEC-PF-11 — Documentação florestal e cadeia de custódia

**Fase:** 2 a 5 (pacote final) — Onda 4 (Documentação, exportação, embarque e faturamento)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (itens 5, 8 e 9), §6 (entidade "origem/manejo/lote florestal" e regra 8 "rastreabilidade de origem"), §7 (mapa de fontes: Sysflora/SISFLORA sem API, por relatório autorizado), §8 Fases 3 e 4, §12 item 5; Emenda de 01/12/2026
**Degrau da solução:** extensão — dá tela de edição aos campos de CoC, AUTEF e CITES que já existem no contrato (`coc`, `data_coc_despachante`, `coc_aprovada`, `autef`, `cites_numero`) e acrescenta documentos configuráveis, guias florestais e a trilha de origem.

## Resultado observável

No contrato filho, a aba "Documentação" mostra a CoC, as guias florestais (GF) do SISFLORA, a AUTEF, a CITES e os demais documentos exigidos para aquele contrato, cada um com número, datas, validade, anexo, quem enviou e quando. Documento obrigatório que falta trava o "Avançar" da etapa configurada, com o motivo escrito. Documento perto de vencer gera alerta. O contrato mostra a trilha origem (GF/AUTEF) → produção/ROM → embarque e aponta cada lacuna, sem afirmar legalidade.

## Limites e dependências

- **Inclui:**
  - Edição pela tela dos campos de CoC (número, data de envio ao despachante, aprovada sim/não, data de aprovação, anexo), AUTEF e CITES (número, validade, anexo).
  - Coleção `guias_florestais`: número da GF, data, volume, unidade, espécie, origem (AUTEF/área de manejo), contrato filho, fonte (manual ou planilha), registro de origem.
  - Carga de GF por planilha exportada do SISFLORA, com modelo próprio na tela Fontes (PF-17): cabeçalho validado, pré-visualização, duplicidade por número da GF, reversão.
  - Cadastro de tipos de documento na tela Configurações (PF-01): nome, tem validade, dias de aviso, obrigatório para avançar de qual etapa, e para qual mercado, certificação e espécie.
  - Coleção `documentos_contrato`: tipo, número, emissão, validade, anexo, situação (pendente, recebido, aprovado, vencido, substituído), enviado por e em (gravados pelo servidor).
  - Painel "Trilha de origem" no detalhe do contrato e indicador de lacuna na lista.
- **Fora de escopo:** integração automática com SISFLORA-PA (sem API para empresas; decisão futura da Fortimber); validação jurídica do documento; envio de documento a despachante ou cliente; LPCO e DU-E (SPEC-PF-12).
- **Entradas e pré-condições:** listas e parâmetros com vigência (SPEC-PF-01); permissões (SPEC-PF-02); campos personalizados (SPEC-PF-03); etapas e "Avançar" (SPEC-PF-06); produção e ROM (SPEC-PF-08); embarque (SPEC-PF-13).
- **Saídas/artefatos:** aba "Documentação"; coleções `guias_florestais` e `documentos_contrato`; aba "Tipos de documento" em Configurações; modelo de planilha "SISFLORA — guias florestais"; painel de trilha.
- **Dependências e responsáveis:** Champion constrói; Documentação florestal Fortimber define os tipos de documento, as etapas que travam e fornece a planilha exportada do SISFLORA.
- **Risco e plano B:** se o relatório do SISFLORA mudar de colunas, a carga é recusada no cabeçalho e a GF entra à mão até o modelo ser ajustado na tela Fontes; nada é lido por aproximação.
- **Rollback ou reversão:** reverter a carga de GF remove só o que ela criou; documento trocado vira "substituído" e continua no histórico; tipo de documento já usado só é desativado.

## Regras de negócio na tela

1. Tipos de documento são configuráveis (PF-01). Padrão: CoC (obrigatória para sair de "Cadeia de custódia" quando a certificação é FSC), GF (obrigatória para sair de "Cadeia de custódia"), AUTEF (obrigatória para sair de "Cadeia de custódia"), CITES (obrigatória para sair de "LPCO" quando a espécie está marcada "exige CITES"). Enquanto a Documentação florestal não aprovar, a lista aparece com o selo "premissa não aprovada".
2. O botão "Avançar" lista o que falta, por exemplo: "Falta: CoC aprovada; GF vinculada". Bloqueia até completar.
3. Documento com validade: alerta quando faltam N dias (padrão 10, configurável por tipo); documento vencido mostra "vencido em dd/mm" em vermelho e conta como faltante para avançar.
4. Volume das GF vinculadas menor que o m³ do filho mostra "GF cobre X de Y m³" em amarelo; não bloqueia, salvo se o tipo estiver marcado "cobertura total obrigatória".
5. Unidade diferente da do contrato só é comparada com conversão aprovada (PF-01); sem ela aparece "unidade sem conversão aprovada" e a comparação fica em branco, nunca zero.
6. A mesma GF pode cobrir mais de um filho, mas a soma vinculada nunca passa do volume da guia; acima disso a gravação é recusada com "GF nº … já tem X m³ vinculados".
7. Anexo aceito: PDF ou imagem, até o tamanho configurado (padrão 10 MB). Quem enviou e quando são gravados pelo servidor.
8. Quem pode: editar documento = permissão "editar" na página Documentação (padrão: Documentação florestal e Administrador); marcar CoC como aprovada = permissão "aprovar"; demais grupos veem.
9. A trilha mostra "lacuna" quando falta elo (sem GF, sem ROM, sem embarque) e nunca escreve "legal" ou "certificado".

## Fluxo e regras

1. A Documentação florestal abre o filho, aba "Documentação", e vê a lista de documentos exigidos para aquele mercado, certificação e espécie.
2. Registra cada documento (número, datas, anexo) ou carrega a planilha de GF do SISFLORA pela tela Cargas.
3. A carga valida cabeçalho, mostra pré-visualização, recusa GF duplicada e vincula ao filho pelo código do contrato informado na linha; linha sem contrato fica "não vinculada" na lista de GF.
4. O servidor recalcula a situação da etapa; "Avançar" libera quando nada falta.
5. A rotina diária de alertas (PF-16) verifica validades e cria o alerta "documento vencendo".
6. O painel "Trilha de origem" junta GF/AUTEF → produção/ROM (PF-08) → embarque (PF-13) e lista as lacunas.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Filho FSC com CoC aprovada, GF e AUTEF | "Avançar" de "Cadeia de custódia" liberado; trilha sem lacuna até ROM | — |
| Limite | GF de 30 m³ já com 28 m³ vinculados; novo vínculo de 5 m³ | Recusa com a mensagem do volume já vinculado | Ajustar o volume ou vincular outra GF |
| Regra | Espécie "exige CITES" sem número CITES | "Avançar" de "LPCO" bloqueado com "Falta: CITES" | Registrar a CITES |
| Regra | CITES com validade em 8 dias, aviso em 10 | Alerta "documento vencendo" para Documentação florestal | Renovar e registrar o novo documento |
| Falha | Planilha do SISFLORA com coluna renomeada | Carga recusada no cabeçalho, nada gravado | Ajustar o modelo na tela Fontes ou registrar à mão |
| Permissão | Usuário do Comercial tenta marcar CoC aprovada | Botão ausente; o servidor recusa a chamada direta | Pedir à Documentação florestal |

## Checklist de execução

- [ ] Aba "Tipos de documento" em Configurações, com vigência e selo de premissa.
- [ ] Aba "Documentação" no filho com CoC, AUTEF, CITES e documentos configuráveis.
- [ ] Coleção e carga de GF por planilha com modelo, duplicidade e reversão.
- [ ] "Avançar" lendo os documentos obrigatórios da etapa.
- [ ] Regra de alerta "documento vencendo" ligada à PF-16.
- [ ] Painel "Trilha de origem" com lacunas.

## Critérios de aceite

- [ ] **CA-PF-11-1:** CoC, AUTEF e CITES são editáveis pela tela e cada mudança aparece na linha do tempo com autor e data do servidor.
- [ ] **CA-PF-11-2:** um tipo de documento criado em Configurações passa a ser exigido no "Avançar" da etapa escolhida, só para o mercado, certificação e espécie marcados.
- [ ] **CA-PF-11-3:** filho com documento obrigatório faltante ou vencido não avança, e o botão mostra o que falta.
- [ ] **CA-PF-11-4:** a carga da planilha de GF recusa cabeçalho errado e GF duplicada; a reversão remove só o que a carga criou.
- [ ] **CA-PF-11-5:** a soma vinculada de uma GF nunca passa do volume da guia.
- [ ] **CA-PF-11-6:** documento a N dias da validade gera um único alerta na fila da Documentação florestal.
- [ ] **CA-PF-11-7:** a trilha mostra GF/AUTEF → ROM → embarque e marca "lacuna" em cada elo ausente, sem a palavra "legal" ou "certificado".
- [ ] **CA-PF-11-8:** usuário sem permissão "aprovar" não consegue marcar CoC aprovada nem pela tela nem por chamada direta.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Abrir um filho e tentar editar CoC/AUTEF; avançar sem CoC | Campos sem tela; nada bloqueia | Captura |
| GREEN | CA-PF-11-1 a -6 e -8 | Cadastrar tipos; registrar documentos; carregar planilha de GF de homologação; tentar avançar com e sem documento; aproximar validade | Conforme os critérios | Capturas, relatório da carga, alerta na fila |
| REFACTOR/REGRESSÃO | CA-PF-11-7 | Conferir a trilha em 5 filhos (completo, sem GF, sem ROM, sem embarque, GF parcial) com a Documentação florestal | Lacunas corretas | Planilha conferida |

**Dados/fixtures:** planilha fictícia no formato do relatório do SISFLORA; 5 filhos de homologação (FSC e não FSC, com e sem espécie CITES).
**Caminhos de erro obrigatórios:** cabeçalho errado, GF duplicada, GF acima do volume, unidade sem conversão, documento vencido, usuário sem permissão.
**Evidência exigida:** capturas, relatório de carga e reversão, item na fila de alertas, conferência assinada.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T11.1 | Definir os tipos de documento, as etapas que travam e os dias de aviso | Documentação florestal Fortimber | SPEC-PF-11 | Lista aprovada com aprovador e data. | CA-PF-11-2 | A fazer |
| PF-T11.2 | Criar a aba "Tipos de documento" e a coleção `documentos_contrato` com a aba "Documentação" no filho | Fábio Pimentel (Champion) | SPEC-PF-11 | CoC, AUTEF e CITES editáveis.<br>Tipos configuráveis por mercado, certificação e espécie. | CA-PF-11-1, -2 e -8 | A fazer |
| PF-T11.3 | Ligar os documentos obrigatórios ao "Avançar" e a regra "documento vencendo" à fila de alertas | Fábio Pimentel (Champion) | SPEC-PF-11 | "Avançar" mostra o que falta.<br>Alerta único por documento. | CA-PF-11-3 e -6 | A fazer |
| PF-T11.4 | Criar `guias_florestais` e a carga da planilha do SISFLORA com modelo, duplicidade e reversão | Fábio Pimentel (Champion) | SPEC-PF-11 | Cabeçalho validado.<br>Soma vinculada ≤ volume da GF. | CA-PF-11-4 e -5 | A fazer |
| PF-T11.5 | Construir o painel "Trilha de origem" com as lacunas | Fábio Pimentel (Champion) | SPEC-PF-11 | Elos GF/AUTEF → ROM → embarque visíveis. | CA-PF-11-7 | A fazer |
| PF-T11.6 | Exportar do SISFLORA a planilha de homologação e conferir a trilha de 5 filhos | Documentação florestal Fortimber | SPEC-PF-11 | Planilha entregue.<br>Conferência assinada. | CA-PF-11-4 e -7 | A fazer |

## Emendas

<!-- Append-only: mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
