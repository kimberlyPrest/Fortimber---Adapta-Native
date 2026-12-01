# SPEC-PF-03 — Campos personalizados

**Fase:** 2 a 5 (pacote final) — Onda 1 (Base configurável)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §6 (entidades e campos do contrato); §4 (cadastro e acompanhamento); §8 Fases 2 a 5; Emenda de 01/12/2026
**Degrau da solução:** novo — coleções de definição de campo e de valor por contrato, lidas pelo cadastro, detalhe, lista e exportação; os campos fixos de `contratos` continuam como estão.

## Resultado observável

O administrador cria campos extras para o contrato mãe ou filho sem mudar código, e eles aparecem no cadastro, no detalhe, na exportação e como coluna opcional na lista. Quem tem permissão cria um campo só dentro de um contrato (campo local) quando precisa, e o administrador pode promovê-lo a campo de todos. Campo que já tem valor nunca é apagado: é desativado, e os valores antigos continuam no histórico.

## Limites e dependências

- **Inclui:**
  - definição de campo: nome, aplica-se a (mãe, filho ou ambos), tipo (texto, número com unidade, data, lista, sim/não, anexo), obrigatório a partir de qual etapa, só para qual mercado, texto de ajuda, ordem, ativo;
  - opções de campo tipo lista, editáveis com a mesma regra de desativação da SPEC-PF-01;
  - campo local criado dentro de um contrato e promoção a campo global;
  - valores por contrato com histórico (antes/depois, autor e data do servidor);
  - exibição no cadastro, detalhe, exportação e coluna opcional na lista de contratos;
  - informação "obrigatório na etapa X" exposta para o fluxo de etapas usar.
- **Fora de escopo:** bloqueio do botão "Avançar" por campo obrigatório (feito na SPEC-PF-06, que lê esta definição); fórmulas ou campos calculados; campos personalizados fora do contrato (produção, estoque, documentos).
- **Entradas e pré-condições:** listas e unidades da SPEC-PF-01; ações "configurar" e "editar" da SPEC-PF-02.
- **Saídas/artefatos:** coleções de definição, opção e valor de campo; aba "Campos do contrato" em Configurações; bloco "Outros campos" no cadastro e no detalhe; colunas opcionais e exportação.
- **Dependências e responsáveis:** depende da SPEC-PF-01 (unidades e listas) e da SPEC-PF-02 (quem configura e quem cria campo local). Carol (Comercial/Contratos) indica os primeiros campos na sessão da SPEC-PF-04.
- **Risco e plano B:** se surgirem muitos campos locais parecidos, o administrador promove um e desativa os demais; os valores migram para o promovido só com confirmação dele, contrato a contrato ou em lote.
- **Rollback ou reversão:** desativar o campo esconde-o das telas sem perder valores; a migração tem `down` só para desenvolvimento.

## Regras de negócio na tela

1. Tipos aceitos: texto, número com unidade (unidade da lista da SPEC-PF-01), data, lista (opções próprias), sim/não, anexo.
2. "Obrigatório a partir da etapa" é opcional; vazio = nunca obrigatório. "Só para o mercado" é opcional; vazio = todos os mercados.
3. Campo com "só para o mercado internacional" não aparece em contrato nacional.
4. Número vazio fica vazio: **nunca vira zero**. Sim/não sem resposta mostra "não informado", não "não".
5. Campo com algum valor gravado **não pode ser apagado**: o botão vira "Desativar". Desativado, some do cadastro e da lista; no detalhe, os valores antigos aparecem em "Campos desativados" e no histórico.
6. Mudar o tipo de um campo que já tem valor é recusado: "Este campo já tem valores. Crie um campo novo e desative este."
7. Nome repetido entre campos ativos do mesmo alvo (mãe ou filho) é recusado.
8. Campo local: quem tem "criar" em Contratos na matriz da SPEC-PF-02 (padrão: Administrador e Comercial/Contratos) cria dentro do contrato; ele aparece só naquele contrato, marcado "campo deste contrato".
9. Promover a global: só quem tem "configurar"; o campo passa a aparecer em todos os contratos do alvo, vazio nos outros.
10. Anexo guarda quem enviou e quando; anexo substituído continua no histórico.
11. Na lista de contratos, cada usuário escolhe quais campos personalizados mostrar como coluna; a escolha é só dele.

## Fluxo e regras

1. Quem tem "configurar" abre Configurações → Campos do contrato e cria o campo.
2. O servidor valida nome, tipo, alvo e unidade e grava a definição com autor e data.
3. Cadastro e detalhe montam o bloco "Outros campos" a partir das definições ativas que valem para o alvo e o mercado do contrato.
4. Cada valor salvo gera registro de histórico com antes/depois.
5. Exportação inclui uma coluna por campo ativo, respeitando as permissões de dado da SPEC-PF-02.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Criar campo "Inspeção de terceiros" sim/não para filho | Aparece no cadastro e no detalhe de filhos; coluna opcional na lista | — |
| Limite | Campo só internacional em contrato nacional | Não aparece | — |
| Regra | Desativar campo com valores | Some do cadastro; valores em "Campos desativados" | Reativar |
| Regra | Promover campo local a global | Aparece em todos os contratos do alvo, vazio | — |
| Falha | Mudar tipo de campo com valores | Recusado com a mensagem da regra 6 | Criar campo novo |
| Permissão | Usuário sem "configurar" cria campo global pela API | 403 | Pedir ao administrador |

## Checklist de execução

- [ ] Coleções de definição, opção e valor de campo, com histórico.
- [ ] Aba "Campos do contrato" em Configurações.
- [ ] Bloco "Outros campos" no cadastro e no detalhe.
- [ ] Campo local e promoção a global.
- [ ] Colunas opcionais na lista e colunas na exportação.
- [ ] Definição "obrigatório na etapa" disponível para a SPEC-PF-06.

## Critérios de aceite

- [ ] **CA-PF-03-1:** um campo de cada tipo criado pela tela aparece no cadastro e no detalhe do alvo certo, sem mudança de código.
- [ ] **CA-PF-03-2:** campo restrito a um mercado não aparece em contrato de outro mercado.
- [ ] **CA-PF-03-3:** campo com valor não pode ser apagado nem ter o tipo mudado (tela e API); desativado, os valores antigos continuam no detalhe e no histórico.
- [ ] **CA-PF-03-4:** número deixado vazio é gravado e exibido como vazio, nunca como 0.
- [ ] **CA-PF-03-5:** campo local aparece só no contrato onde foi criado; promovido, aparece em todos os contratos do alvo.
- [ ] **CA-PF-03-6:** a exportação traz uma coluna por campo ativo, e a lista permite mostrar ou esconder cada um como coluna.
- [ ] **CA-PF-03-7:** cada alteração de valor fica no histórico com antes, depois, autor do servidor e data.
- [ ] **CA-PF-03-8:** usuário sem "configurar" recebe 403 ao criar campo global ou promover campo local.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Tentar acrescentar um campo ao contrato pela tela | Impossível sem código | Captura |
| GREEN | CA-PF-03-1 a -7 | Criar um campo por tipo; preencher em mãe e filho nacionais e internacionais; desativar; promover; exportar | Conforme os critérios | Capturas e planilha exportada |
| REFACTOR/REGRESSÃO | CA-PF-03-8 | Repetir com usuário sem "configurar"; abrir contratos antigos | 403; contratos antigos intactos | Respostas da API e capturas |

**Dados/fixtures:** um contrato mãe nacional e um internacional, cada um com dois filhos, em homologação.
**Caminhos de erro obrigatórios:** nome repetido, mudança de tipo com valores, apagar campo com valor, número vazio, anexo grande demais.
**Evidência exigida:** capturas por tipo de campo; planilha exportada; extrato do histórico.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T03.1 | Criar as coleções de definição, opção e valor de campo personalizado com histórico e as regras de desativação e de tipo | Fábio Pimentel (Champion) | SPEC-PF-03 | Migração aplicada.<br>Apagar com valor e mudar tipo recusados. | CA-PF-03-3, -4 e -7 | A fazer |
| PF-T03.2 | Construir a aba "Campos do contrato" em Configurações, protegida por "configurar" | Fábio Pimentel (Champion) | SPEC-PF-03 | Criar, editar, desativar, ordenar.<br>403 sem permissão. | CA-PF-03-1 e -8 | A fazer |
| PF-T03.3 | Mostrar e gravar os campos no bloco "Outros campos" do cadastro e do detalhe, por alvo e mercado | Fábio Pimentel (Champion) | SPEC-PF-03 | Campos certos por alvo e mercado.<br>Vazio continua vazio. | CA-PF-03-1, -2 e -4 | A fazer |
| PF-T03.4 | Permitir campo local no contrato e a promoção a campo global | Fábio Pimentel (Champion) | SPEC-PF-03 | Local só no contrato.<br>Promovido em todos. | CA-PF-03-5 | A fazer |
| PF-T03.5 | Incluir os campos ativos como colunas opcionais na lista e na exportação | Fábio Pimentel (Champion) | SPEC-PF-03 | Coluna escolhida pelo usuário.<br>Exportação com os campos. | CA-PF-03-6 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
