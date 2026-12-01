# SPEC-PF-01 — Configurações e parâmetros com vigência

**Fase:** 2 a 5 (pacote final) — Onda 1 (Base configurável)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §6 (dados e regras de domínio); §8 Fases 2 a 5; §9 (governança); §12 (decisões pendentes que viram parâmetros); Emenda de 01/12/2026
**Degrau da solução:** novo — coleções de listas e de parâmetros versionados no PocketBase e uma tela Configurações; substitui as listas e números hoje fixos no código (`ContratoNovo.tsx`, `contratos.ts`, migrações 0023 e 0025).

## Resultado observável

Existe a tela **Configurações**, com abas, onde quem tem a permissão "configurar" edita listas e parâmetros sem mudar código. Cada parâmetro mostra dono, valor, "vale a partir de", situação de aprovação e histórico. Nenhuma lista ou número de regra de negócio continua fixo no código: formulários, cálculos e alertas leem daqui. Parâmetro não aprovado aparece com o selo "premissa não aprovada", e o indicador que depende dele mostra "aguardando definição".

## Limites e dependências

- **Inclui:**
  - listas editáveis: espécies (nome comercial, nome científico, exige CITES, ativa), produtos, unidades de medida, conversões aprovadas (de, para, fator, precisão, aprovador), locais/unidades/filiais, empresas do grupo (as 5 do Omie, com CNPJ), mercados, certificações, moedas, clientes/importadores, trades, representantes, despachantes, portos, companhias marítimas;
  - parâmetros numéricos e de regra com padrão (tabela da seção "Regras de negócio na tela");
  - as regras da antiga D-F1 como parâmetros com dono: contrato ativo, marco de entrega por mercado, faturamento conta como entrega, fonte preferencial por campo, indicador de 95%;
  - vigência, histórico, aprovação e versão do parâmetro gravada em cada cálculo;
  - botão "Editar" na tela afetada pelo parâmetro, que abre o mesmo editor da tela Configurações;
  - carga inicial das listas com os valores hoje fixos no código e os da planilha atual.
- **Fora de escopo:** etapas do fluxo e setores responsáveis (SPEC-PF-06); tipos de documento (SPEC-PF-11); regras de alerta (SPEC-PF-16); grupos e permissões (SPEC-PF-02); campos personalizados (SPEC-PF-03).
- **Entradas e pré-condições:** valores hoje fixos no código (local, produto, certificação, CITES, moedas, prefixo `IK`, tolerância 2%); lista das 5 empresas do Omie já usada em `projetos_omie`.
- **Saídas/artefatos:** migração com as coleções de listas e de parâmetros (valor, vigência, dono, aprovação, histórico); tela Configurações; função única de leitura do parâmetro vigente usada por telas e hooks.
- **Dependências e responsáveis:** nenhuma SPEC anterior; a ação "configurar" que protege esta tela é definida na SPEC-PF-02 (até lá, só administrador edita). Direção Fortimber aprova os parâmetros (na SPEC-PF-20).
- **Risco e plano B:** se a Fortimber não aprovar um valor a tempo, o padrão desta SPEC vale como premissa, com selo; o sistema não trava.
- **Rollback ou reversão:** parâmetro errado se corrige com nova versão (o histórico fica); a migração tem `down` só para desenvolvimento.

## Regras de negócio na tela

1. Cada parâmetro mostra: nome, dono (área), valor, unidade, "vale a partir de", aprovado por/em ou o selo **"premissa não aprovada"**.
2. Padrões configuráveis: formato do código `IK` + ano (2 dígitos) + "-" + sequência; tolerância de desdobramento **2%**; tolerância de excedente **0%**; tolerância ROM × contratado **5%**; alerta de prazo **15 dias**; alerta de LPCO vencendo **10 dias**; dias antes do deadline do navio **5**; dias máximos por etapa **15** (por etapa); frequência e atraso aceitável por fonte; margem liberada **não**; exigir aprovador diferente de quem cadastrou **sim**.
3. Regras com padrão: contrato ativo = etapas de **Aprovado até Embarcado**; marco de entrega internacional = **Embarcado**, nacional = **Finalizado/entrega**; faturamento conta como entrega = **não**; fonte preferencial por campo; indicador de 95% com universo e período definidos.
4. Editar pede valor novo, "vale a partir de" e motivo (obrigatório). O valor anterior não é apagado: vira histórico com autor e data gravados pelo servidor.
5. Mudar o valor de um parâmetro aprovado volta o selo para "premissa não aprovada" até nova aprovação do dono.
6. "Vale a partir de" no passado não recalcula registros já gravados; cálculo novo usa a versão vigente na data do cálculo, e o registro guarda qual versão usou.
7. Item de lista já usado em algum contrato **não pode ser apagado**: o botão vira "Desativar". Item desativado some das escolhas novas e continua aparecendo onde já foi usado.
8. Item duplicado (mesmo nome na mesma lista, sem diferenciar maiúsculas) é recusado: "Já existe '<nome>' nesta lista."
9. Conversão de unidade só é usada se tiver aprovador; sem tabela aprovada, o sistema mostra a quantidade na unidade original e nunca converte.
10. Espécie com "exige CITES = sim" passa a exigir o número CITES no contrato (regra aplicada na SPEC-PF-04).
11. Só quem tem "configurar" vê o botão "Editar"; quem não tem vê o valor e o histórico, só leitura.

## Fluxo e regras

1. Usuário com "configurar" abre Configurações (ou "Editar" na tela afetada) e escolhe a aba.
2. Em lista: inclui, edita ou desativa item; o servidor valida duplicidade e uso.
3. Em parâmetro: informa valor, vigência e motivo; o servidor grava nova versão com autor e data.
4. O dono da área marca "aprovar"; o servidor grava aprovador e data e retira o selo.
5. Telas e hooks leem sempre o valor vigente pela função única; o cálculo grava o id da versão.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Mudar tolerância de desdobramento de 2% para 3%, vigência hoje, com motivo | Nova versão vigente; histórico mostra 2% → 3%, autor e data | — |
| Limite | Vigência futura | Valor atual continua valendo até a data; tela mostra "3% a partir de dd/mm" | Editar a versão futura antes de valer |
| Regra | Apagar a espécie usada em contratos | Recusado; botão "Desativar" oferecido | Desativar |
| Regra | Parâmetro sem aprovação | Selo "premissa não aprovada"; indicador dependente mostra "aguardando definição" | Dono aprova |
| Falha | Salvar sem motivo ou com valor fora do tipo (ex.: tolerância negativa) | Recusado com mensagem do campo | Corrigir e salvar |
| Permissão | Usuário sem "configurar" chama a API de edição | 403; nada gravado | Pedir a quem tem a permissão |

## Checklist de execução

- [ ] Coleções de listas e parâmetros versionados criadas por migração.
- [ ] Carga inicial com os valores hoje fixos no código e os padrões desta SPEC.
- [ ] Tela Configurações com abas, histórico, selo e aprovação.
- [ ] Botão "Editar" nas telas afetadas abrindo o mesmo editor.
- [ ] Listas e números fixos removidos do código e lidos da configuração.
- [ ] Cálculos gravando a versão do parâmetro usada.

## Critérios de aceite

- [ ] **CA-PF-01-1:** cada lista do "Inclui" pode ter item incluído, editado e desativado pela tela, sem mudança de código.
- [ ] **CA-PF-01-2:** item usado em contrato não pode ser apagado (nem pela API); desativado, some do formulário novo e continua visível nos contratos que o usam.
- [ ] **CA-PF-01-3:** editar parâmetro sem motivo é recusado; com motivo, o histórico mostra valor anterior, novo, motivo, autor e data gravados pelo servidor.
- [ ] **CA-PF-01-4:** parâmetro sem aprovação mostra o selo "premissa não aprovada" e o indicador dependente mostra "aguardando definição"; aprovado, o selo some.
- [ ] **CA-PF-01-5:** com vigência futura, o valor antigo continua aplicado até a data e o novo passa a valer nela.
- [ ] **CA-PF-01-6:** um cálculo gravado (ex.: tolerância no desdobramento) guarda a versão do parâmetro; mudar o parâmetro depois não altera esse registro.
- [ ] **CA-PF-01-7:** busca no código não encontra as listas fixas (local, produto, certificação, CITES, moedas) nem os números de regra (prefixo `IK`, 2%) fora da carga inicial.
- [ ] **CA-PF-01-8:** usuário sem "configurar" (antes da SPEC-PF-02: quem não é administrador) recebe 403 ao editar pela API e não vê o botão "Editar".

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Procurar no código as listas e a tolerância de 2% | Valores fixos encontrados | Trechos citados por arquivo |
| GREEN | CA-PF-01-1 a -6 e -8 | Editar listas e parâmetros com e sem permissão; vigência futura; desdobrar antes e depois da mudança | Conforme os critérios | Capturas e respostas da API |
| REFACTOR/REGRESSÃO | CA-PF-01-7 | Busca no código; cadastro e saldo seguem funcionando | Nada fixo; sem regressão | Resultado da busca e capturas |

**Dados/fixtures:** homologação com as listas da carga inicial e dois usuários (com e sem "configurar").
**Caminhos de erro obrigatórios:** motivo vazio, valor fora do tipo, item duplicado, apagar item usado, edição sem permissão.
**Evidência exigida:** capturas do histórico e do selo; respostas da API; resultado da busca no código.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T01.1 | Criar as coleções de listas e de parâmetros versionados (dono, valor, vigência, aprovação, histórico) e a função de leitura do valor vigente | Fábio Pimentel (Champion) | SPEC-PF-01 | Migração aplicada.<br>Autor e data gravados pelo servidor.<br>Versão consultável por id. | CA-PF-01-3, -5 e -6 | A fazer |
| PF-T01.2 | Carregar as listas e os parâmetros padrão com os valores hoje fixos no código e na planilha | Fábio Pimentel (Champion) | SPEC-PF-01 | Todas as listas preenchidas.<br>Parâmetros com padrão e selo de premissa. | CA-PF-01-4 | A fazer |
| PF-T01.3 | Construir a tela Configurações com abas, histórico, selo, aprovação e desativação de item usado | Fábio Pimentel (Champion) | SPEC-PF-01 | Incluir, editar, desativar, aprovar.<br>Apagar item usado recusado. | CA-PF-01-1, -2 e -4 | A fazer |
| PF-T01.4 | Trocar as listas e números fixos do código pela leitura da configuração e pôr o botão "Editar" nas telas afetadas | Fábio Pimentel (Champion) | SPEC-PF-01 | Formulários e cálculos leem a configuração.<br>Cálculo grava a versão. | CA-PF-01-6 e -7 | A fazer |
| PF-T01.5 | Restringir a edição de listas e parâmetros no servidor e na tela ao administrador, num único ponto de checagem que a SPEC-PF-02 troca pela ação "configurar" | Fábio Pimentel (Champion) | SPEC-PF-01 | 403 sem permissão.<br>Botão oculto. | CA-PF-01-8 | A fazer |
| PF-T01.6 | Revisar com a Direção os padrões da carga inicial e registrar quais ficam como premissa | Direção Fortimber | SPEC-PF-01 | Lista de parâmetros com dono e situação. | CA-PF-01-4 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| 01/12/2026 | Decisões da consultora em 01/12/2026 (tarde) | SPEC-PF-21 (aba Fluxo de trabalho); PF-T01 existentes | Criar parâmetro e lista novos pela tela; aba "Fluxo de trabalho" |

**Emenda de 01/12/2026 (tarde):** Configurações passa a permitir **criar parâmetro novo** (nome, tipo número/texto/lista/sim-não/data, unidade, dono, valor, vigência e tela onde é usado) e **criar lista nova** (nome e itens), além de editar os existentes. Todo parâmetro criado entra com o selo "premissa não aprovada" até a área dona aprovar, e segue as mesmas regras de histórico, vigência e versão no cálculo. Configurações ganha a aba "Fluxo de trabalho", especificada na SPEC-PF-21. Ajusta o CA-PF-01-1 (vale também para lista criada pela tela) e o CA-PF-01-4 (vale para parâmetro criado pela tela); os demais critérios ficam como estão.
