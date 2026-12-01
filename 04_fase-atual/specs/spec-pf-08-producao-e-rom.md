# SPEC-PF-08 — Produção e ROM

**Fase:** 2 a 5 (pacote final) — Onda 3 (Produção, estoque e disponibilidade)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (ciclo: produção e romaneio), §5 (Produção como setor responsável), §6 (regras: sem vínculo por aproximação, dado ausente não vira zero), §8 fases 1 e 3, §12; Emenda de 01/12/2026
**Degrau da solução:** extensão — os campos `rom`, `volume_rom` e `data_rom` do contrato e a função `registrarROM` (tolerância fixa de 2% que bloqueia) viram registros próprios de produção e ROM, com tolerância configurável, entrada manual e planilha por fonte pelo caminho de Cargas que já existe.

## Resultado observável

No contrato filho, a Produção vê o que está previsto, em produção e concluído, e os ROMs emitidos, cada um com fonte e "atualizado em". Os dados entram à mão ou por planilha no modelo de cada fonte (SISAP, SysApp, Dolphin), com pré-visualização, checagem de duplicidade e reversão. Diferença entre ROM e m³ do filho acima da tolerância vira alerta. Produção sem contrato fica "não alocada" até alguém vincular, nunca por aproximação.

## Limites e dependências

- **Inclui:**
  - coleção `producao_registros`: contrato filho (opcional), data, produto, espécie, volume, unidade, estado (prevista, em produção, concluída), fonte (manual ou planilha de SISAP/SysApp/Dolphin), registro de origem, carga, autor e data do servidor;
  - coleção `roms`: número, data, volume, unidade, peças, contrato filho (opcional), anexo, fonte, registro de origem, carga, autor e data do servidor;
  - vários ROMs por filho; volume de ROM do filho = soma dos ROMs vinculados;
  - migração dos campos `rom`, `volume_rom` e `data_rom` existentes para `roms`, com fonte "migração";
  - evento `producao` em `contratos_eventos` para cada ROM vinculado (exibido à parte; não desconta saldo de entrega, conforme o parâmetro de marco de entrega da PF-01);
  - aba "Produção" no filho e tela "Produção" com a lista "não alocada";
  - planilha com modelo por fonte, usando a pré-validação, a publicação e a reversão de Cargas;
  - condição "ROM × contratado fora da tolerância" exposta para a PF-16.
- **Fora de escopo:** leitura automática de SISAP, SysApp ou Dolphin; ordem de produção e programação de fábrica; custo de produção; estoque (PF-09).
- **Entradas e pré-condições:** produto, espécie, unidade, conversões aprovadas e parâmetro "tolerância ROM × contratado" (padrão 5%) da PF-01; contrato filho com versão vigente (PF-04, PF-05, PF-07); cadastro das fontes e modelo de planilha por fonte (PF-17).
- **Saídas/artefatos:** coleções e migração; aba e tela "Produção"; formulários de registro e de ROM; três modelos de planilha (um por fonte); relatório de carga.
- **Dependências e responsáveis:** Champion constrói; Produção Fortimber fornece um exemplo de planilha de cada fonte e valida.
- **Risco e plano B:** se uma fonte não tiver campo com o código do contrato, a planilha entra inteira como "não alocada" e a Produção vincula na tela; o modelo da fonte ganha a coluna "código do contrato" para as próximas cargas.
- **Rollback ou reversão:** reverter uma carga remove os registros, ROMs e eventos `producao` que ela criou; a migração mantém os campos antigos do contrato.

## Regras de negócio na tela

1. Registro e ROM podem ser lançados por quem tem "criar" na página Produção (grupo Produção por padrão); vincular e desvincular exige "editar" e motivo.
2. Campos obrigatórios do ROM: número, data, volume e unidade. Mensagem: "Informe o número do ROM." (e equivalentes).
3. Número de ROM repetido na mesma fonte é recusado: "ROM <n> já registrado em <contrato ou não alocado>."
4. Volume informado em unidade diferente da do contrato só é somado se houver conversão aprovada na PF-01; sem ela, o ROM aparece com "unidade sem conversão aprovada" e não entra na soma.
5. Volume vazio fica "sem dado", nunca zero. Produção "prevista" aparece sempre com o rótulo "estimada" e nunca soma no volume produzido.
6. Diferença entre volume de ROM do filho e m³ vigente acima da tolerância (padrão 5%) mostra a diferença em vermelho; não bloqueia o registro.
7. Linha de planilha sem contrato reconhecido entra como "não alocada"; o sistema não sugere contrato por semelhança de volume, data ou nome.
8. Registrar um ROM não muda a etapa; ele completa o requisito da etapa ROM emitido e o botão "Avançar" (PF-06) é liberado.
9. Cada aba mostra a fonte e o "atualizado em" do último registro; fonte atrasada segue o aviso da PF-17.

## Fluxo e regras

1. A migração cria um ROM para cada contrato com `rom` preenchido e o evento `producao` correspondente, sem duplicar eventos já existentes.
2. Entrada manual: o usuário preenche o formulário; o servidor valida as regras 2 a 5 e grava autor e data.
3. Planilha: o usuário escolhe a fonte, envia o arquivo; a pré-validação confere o cabeçalho do modelo, duplicidade e unidade, e mostra a pré-visualização (aceitas, rejeitadas com motivo, não alocadas).
4. Publicar grava os registros, os ROMs e os eventos; reverter desfaz exatamente o que a carga criou.
5. Após cada gravação, o servidor recalcula o volume de ROM do filho e a condição de tolerância.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | ROM de 48 m³ para filho de 50 m³ | ROM na aba; evento `producao`; dentro da tolerância | — |
| Limite | ROMs somando 53 m³ para filho de 50 m³, tolerância 5% | Diferença de 6% em vermelho; condição de alerta ativa | Verificar ROM ou propor aditivo |
| Regra | Planilha do SysApp com linha sem código de contrato | Linha em "não alocada" | Produção vincula com motivo |
| Falha | Planilha com cabeçalho diferente do modelo | Pré-validação recusa a carga e diz qual coluna falta | Baixar o modelo e reenviar |
| Duplicidade | Mesma planilha enviada duas vezes | Segunda carga sem novos registros; linhas marcadas "já registrado" | — |
| Permissão | Usuário do Comercial tenta vincular ROM | Botão oculto; servidor responde 403 | — |

## Checklist de execução

- [ ] Coleções `producao_registros` e `roms` com regras de acesso por grupo.
- [ ] Migração dos ROMs existentes sem eventos duplicados.
- [ ] Formulários manuais e aba "Produção" no filho.
- [ ] Modelos de planilha por fonte na pré-validação, publicação e reversão.
- [ ] Lista "não alocada" com vínculo manual e motivo.
- [ ] Condição de tolerância lida do parâmetro e exposta para alertas.
- [ ] `registrarROM` sem tolerância fixa e sem mudar a etapa.

## Critérios de aceite

- [ ] **CA-PF-08-1:** todo ROM existente aparece na nova aba após a migração, com o mesmo número, volume e data.
- [ ] **CA-PF-08-2:** registro e ROM lançados à mão mostram fonte "manual", autor e data do servidor.
- [ ] **CA-PF-08-3:** planilha de cada uma das três fontes é pré-validada, publicada e revertida; reverter remove só o que a carga criou.
- [ ] **CA-PF-08-4:** ROM repetido na mesma fonte é recusado, também quando vem pela segunda vez na planilha.
- [ ] **CA-PF-08-5:** linha sem contrato fica "não alocada" e nenhum vínculo é criado sem ação de uma pessoa.
- [ ] **CA-PF-08-6:** diferença ROM × m³ acima da tolerância configurada ativa a condição de alerta; mudar a tolerância pela tela muda o resultado.
- [ ] **CA-PF-08-7:** volume em unidade sem conversão aprovada não entra na soma e mostra o aviso; volume vazio aparece "sem dado".
- [ ] **CA-PF-08-8:** produção prevista aparece como "estimada" e não altera o volume produzido.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido (decisão de 19/10/2026).

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Registrar ROM 3% acima do m³ do filho; registrar segundo ROM no mesmo filho | Primeiro bloqueado pela tolerância fixa; segundo sobrescreve o anterior | Capturas |
| GREEN | CA-PF-08-2 a -8 | Lançar à mão; carregar planilhas das três fontes com linhas boas, duplicadas, sem contrato e em outra unidade | Conforme os critérios | Relatórios de carga e capturas |
| REFACTOR/REGRESSÃO | CA-PF-08-1 | Comparar ROMs antes e depois da migração; conferir saldo de entrega | Iguais; saldo de entrega inalterado | Planilha de comparação |

**Dados/fixtures:** um exemplo de planilha de SISAP, SysApp e Dolphin fornecido pela Produção, sem dado pessoal; filhos de homologação com e sem ROM.
**Caminhos de erro obrigatórios:** cabeçalho errado, ROM duplicado, unidade sem conversão, volume vazio, reversão de carga já usada em vínculo manual.
**Evidência exigida:** relatórios de carga, capturas das abas e planilha de comparação.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T08.1 | Criar as coleções de produção e ROM e migrar os ROMs existentes | Fábio Pimentel (Champion) | SPEC-PF-08 | Coleções com acesso por grupo.<br>Migração sem evento duplicado. | CA-PF-08-1 | A fazer |
| PF-T08.2 | Construir a aba "Produção" e os formulários manuais com as regras de unidade, duplicidade e "sem dado" | Fábio Pimentel (Champion) | SPEC-PF-08 | Regras 1 a 5 e 8.<br>`registrarROM` sem tolerância fixa. | CA-PF-08-2, -4, -7 e -8 | A fazer |
| PF-T08.3 | Criar os modelos de planilha por fonte e ligar à pré-validação, publicação e reversão de Cargas | Fábio Pimentel (Champion) | SPEC-PF-08 | Três modelos.<br>Reversão exata. | CA-PF-08-3 e -4 | A fazer |
| PF-T08.4 | Criar a lista "não alocada" com vínculo manual e a condição de tolerância ROM × contratado | Fábio Pimentel (Champion) | SPEC-PF-08 | Sem vínculo automático.<br>Tolerância lida do parâmetro. | CA-PF-08-5 e -6 | A fazer |
| PF-T08.5 | Fornecer as planilhas-exemplo e validar cargas e ROMs com produção real | Produção Fortimber | SPEC-PF-08 | Uma carga por fonte conferida.<br>Tolerância aprovada. | CA-PF-08-3 e -6 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| 01/12/2026 | Decisões da consultora em 01/12/2026 (tarde) | SPEC-PF-17, SPEC-PF-23; PF-T08 de planilha | SISAP fora deste pacote; planilha de produção genérica |

**Emenda de 01/12/2026 (tarde):** **O SISAP sai deste pacote**: a Fortimber não vai enviar a planilha dele agora. Produção e ROM entram à mão ou pela **planilha de produção genérica** (modelo único, com o mesmo cabeçalho validado, checagem de duplicidade e reversão). A visão de Produção segue a SPEC-PF-23 (abre com os gráficos de produção por semana, contratado × produzido e necessidade por produto). Ajusta o CA-PF-08-3 (a prova usa a planilha de produção genérica no lugar da planilha do SISAP) e os dados de teste do TDD (sem exemplo de SISAP); os demais critérios ficam como estão.
