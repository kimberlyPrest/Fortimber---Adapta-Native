# SPEC-PF-21 — Fluxo de trabalho: responsáveis, distribuição e checklists

**Fase:** 2 a 5 (pacote final) — Onda 2 (Contrato)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (ciclo do contrato), §5 (papéis e setores), §6 (regras: rastreabilidade e histórico), §9 (governança e privilégio mínimo); Emenda de 01/12/2026 (tarde)
**Degrau da solução:** extensão — as etapas configuradas da SPEC-PF-06 (`etapas_contrato`) ganham regra de responsável, modo de atribuição, continuidade e checklist por etapa; o contrato passa a ter um responsável (pessoa) além do setor.

## Resultado observável

Em Configurações › Fluxo de trabalho, o administrador define, para cada etapa, quem faz, como o item é distribuído, se o responsável segue o contrato até o fim e quais subtarefas precisam ser cumpridas. No contrato, o responsável atual aparece com foto ou iniciais; só ele marca o checklist, cada marca grava quem e quando pelo servidor, e o item obrigatório pendente aparece no "Falta para avançar". "Meus contratos" e "O que fazer agora" mostram o que é da pessoa, não só do setor.

## Limites e dependências

- **Inclui:**
  - aba "Fluxo de trabalho" em Configurações (PF-01), uma linha por etapa ativa da PF-06;
  - por etapa: setor que faz (o da etapa, PF-06); modo de atribuição: "qualquer pessoa do setor pega", "responsável fixo", "distribuir igual", "por porcentagem" ou "escolher na hora";
  - continuidade: parâmetro geral "o responsável vai do início ao fim" ou "troca a cada etapa" (padrão: troca a cada etapa), com exceção por etapa;
  - checklist (subtarefas) por etapa: nome, ordem, "exige anexo" sim/não, "obrigatório para avançar" sim/não, ativo;
  - checklist padrão da etapa Cadeia de custódia: conferir a GF do SISFLORA (anexo); conferir a AUTEF (anexo); enviar a CoC ao despachante; anexar a CoC aprovada (anexo, obrigatório);
  - no contrato (mãe e filho): campo responsável atual, ação "Pegar para mim", ação "Reatribuir" com motivo, checklist da etapa com marca, autor, data e anexo;
  - redistribuição automática quando um usuário é desativado (PF-02), pelo mesmo modo da etapa, com registro;
  - "Meus contratos" (PF-06) e "O que fazer agora" (PF-23) filtrados pelo responsável (pessoa), com a opção "do meu setor sem dono".
- **Fora de escopo:** carga de trabalho por capacidade ou horas; aviso externo (e-mail ou mensagem) de atribuição; checklist para contrato mãe em etapas que a mãe não percorre; avaliação de desempenho por pessoa.
- **Entradas e pré-condições:** parâmetros com vigência (PF-01); usuários, grupos, permissões e desativação (PF-02); etapas, "Avançar" e linha do tempo (PF-06); documentos e anexos (PF-11).
- **Saídas/artefatos:** aba "Fluxo de trabalho"; coleções de regra por etapa, de itens de checklist e de marcas por contrato; ações "Pegar para mim" e "Reatribuir" no servidor; registro de distribuição (quem recebeu, por qual regra, quando).
- **Dependências e responsáveis:** Champion constrói; Carol (Comercial/Contratos) valida modos e checklists das etapas comerciais; Documentação florestal valida o checklist da CoC; Direção Fortimber aprova os modos e a continuidade.
- **Risco e plano B:** se uma etapa ficar sem nenhum usuário ativo no setor, o item fica "sem dono" e vira exceção para o Administrador (PF-16); nunca é atribuído a alguém de fora do setor por palpite.
- **Rollback ou reversão:** voltar uma etapa para "qualquer pessoa do setor pega" vale a partir da nova vigência; itens já atribuídos mantêm o responsável. Marcas de checklist nunca são apagadas; desmarcar grava uma nova linha.

**Por que assim.** Hoje o contrato só sabe o setor da etapa, então ninguém sabe quem está cuidando dele e o trabalho cai no "alguém do setor vê". Cada setor da Fortimber trabalha de um jeito (a Documentação divide os processos, o Comercial tem uma pessoa por cliente), por isso o modo é escolhido por etapa e não fixo no código. O checklist transforma o que hoje é memória da pessoa (conferir GF, AUTEF, enviar ao despachante) em passos visíveis, e o obrigatório entra no mesmo "Falta para avançar" da PF-06.

## Regras de negócio na tela

1. Tudo nesta aba segue o padrão de parâmetro (PF-01): dono, valor, vigência, histórico e selo "premissa não aprovada" até a Direção aprovar.
2. "Qualquer pessoa do setor pega": o item entra sem dono e aparece em "do meu setor sem dono" para todos do setor; o primeiro que clicar "Pegar para mim" vira responsável. Dois cliques ao mesmo tempo: o servidor aceita o primeiro e avisa o segundo "Outra pessoa já pegou este contrato."
3. "Responsável fixo": uma pessoa escolhida; ela precisa ser ativa e do setor da etapa.
4. "Distribuir igual": rodízio entre as pessoas escolhidas, na ordem da lista, pulando quem está desativado.
5. "Por porcentagem": pessoas escolhidas com % inteiros que somam 100; o sistema escolhe quem está mais abaixo da sua proporção no período do parâmetro (padrão: mês corrente). Soma diferente de 100 é recusada: "As porcentagens precisam somar 100 (hoje: 90)."
6. "Escolher na hora": quem avança o contrato escolhe o próximo responsável numa lista das pessoas ativas do setor da próxima etapa; sem escolha, "Avançar" não conclui.
7. Continuidade "vai do início ao fim": o contrato mantém o responsável ao avançar enquanto ele for ativo e tiver acesso ao setor da etapa; se não tiver, aplica-se o modo da etapa e o motivo fica no histórico.
8. Distribuição considera só usuários ativos. Usuário desativado tem os itens redistribuídos pelo modo da etapa, com linha "redistribuído por desativação de <nome>" no histórico de cada contrato.
9. "Reatribuir" exige a permissão "editar" no contrato mais a permissão "reatribuir" (PF-02) e um motivo de pelo menos 10 caracteres (parâmetro); fica na linha do tempo.
10. Quem não é responsável vê o checklist, mas não marca, salvo permissão "editar" na página mais exceção "marcar checklist de outro" (PF-02); a marca registra que foi feita por outra pessoa.
11. Item com "exige anexo" só é marcado com arquivo enviado na própria marca; o anexo guarda quem enviou e quando (PF-11).
12. Item obrigatório pendente aparece no "Falta para avançar" da PF-06 com o nome do item (ex.: "Falta: anexar a CoC aprovada").
13. Mudança de regra ou de checklist vale para contratos que entram na etapa a partir da vigência; os que já estão lá mantêm responsável e checklist da versão em que entraram.
14. Autor e data de marca, desmarca, pega e reatribuição vêm do servidor; a tela não envia autor.

## Fluxo e regras

1. O contrato entra numa etapa (avanço, volta ou migração).
2. O servidor lê a regra vigente da etapa e a continuidade; define o responsável (ou deixa sem dono) e grava a distribuição com a regra usada.
3. O servidor copia para o contrato a versão vigente do checklist da etapa.
4. O responsável marca os itens; cada marca é conferida (permissão, anexo) e gravada com autor e data.
5. "Avançar" recalcula o que falta incluindo os itens obrigatórios pendentes.
6. Desativação de usuário dispara a redistribuição dos contratos dele, etapa por etapa.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | CoC com "distribuir igual" entre duas pessoas; dois filhos entram | Um filho para cada pessoa, com a regra no histórico | — |
| Limite | "Por porcentagem" 70/30, dez filhos no mês | Sete e três, sem passar da proporção em mais de um | — |
| Regra | Soma de % = 90 | Recusa com a mensagem da regra 5 | Ajustar as porcentagens |
| Regra | "Anexar a CoC aprovada" pendente | "Avançar" desabilitado com "Falta: anexar a CoC aprovada" | Marcar com anexo |
| Falha | Marcar item com anexo sem arquivo | Recusa: "Este item exige anexo." | Enviar o arquivo |
| Desativação | Responsável de três contratos é desativado | Três contratos redistribuídos pelo modo da etapa, com registro | Administrador reatribui se precisar |
| Permissão | Usuário não responsável chama a marca pelo endereço do servidor | 403; nada muda | — |
| Concorrência | Duas pessoas clicam "Pegar para mim" juntas | Uma fica responsável; a outra recebe o aviso | — |

## Checklist de execução

- [ ] Aba "Fluxo de trabalho" com modo, pessoas, % e continuidade por etapa, no padrão de parâmetro.
- [ ] Coleções de regra, checklist e marcas; checklist padrão da CoC.
- [ ] Atribuição no servidor ao entrar na etapa, com registro da regra usada.
- [ ] "Pegar para mim", "Reatribuir" e marcas no servidor, com permissão e autor do servidor.
- [ ] Integração do checklist obrigatório ao "Falta para avançar" (PF-06).
- [ ] Redistribuição por desativação.
- [ ] "Meus contratos" e "O que fazer agora" por responsável.

## Critérios de aceite

- [ ] **CA-PF-21-1:** cada um dos cinco modos de atribuição, configurado pela tela, define o responsável conforme as regras 2 a 6, sem publicar código.
- [ ] **CA-PF-21-2:** porcentagens que não somam 100 são recusadas com a mensagem; com 70/30, dez entradas no mês ficam em sete e três.
- [ ] **CA-PF-21-3:** com "vai do início ao fim", o responsável segue o contrato nas etapas seguintes; com "troca a cada etapa", cada etapa aplica o seu modo.
- [ ] **CA-PF-21-4:** o checklist da CoC aparece no filho; item com anexo só marca com arquivo; cada marca mostra quem e quando, gravados pelo servidor.
- [ ] **CA-PF-21-5:** item obrigatório pendente aparece no "Falta para avançar" e impede o avanço (tela e servidor).
- [ ] **CA-PF-21-6:** quem não é responsável e não tem a exceção não marca o checklist; a chamada direta ao servidor recebe 403.
- [ ] **CA-PF-21-7:** "Reatribuir" sem permissão ou sem motivo é recusado; com ambos, aparece na linha do tempo.
- [ ] **CA-PF-21-8:** desativar um usuário redistribui os contratos dele pelo modo da etapa, só para ativos, com registro em cada contrato.
- [ ] **CA-PF-21-9:** mudar a regra de uma etapa não muda o responsável nem o checklist dos contratos que já estavam nela.
- [ ] **CA-PF-21-10:** "Meus contratos" e "O que fazer agora" de um usuário listam os contratos em que ele é responsável e, à parte, os do setor sem dono.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido (decisão de 19/10/2026).

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Abrir um filho e procurar responsável e checklist | Só o setor da etapa; nenhum responsável nem subtarefa | Captura |
| GREEN | CA-PF-21-1 a -10 | Configurar os cinco modos; avançar filhos de homologação; marcar com e sem anexo; reatribuir; desativar um usuário; chamar o servidor sem permissão | Conforme os critérios | Capturas, registro de distribuição e linha do tempo |
| REFACTOR/REGRESSÃO | PF-06 | Repetir os cenários do "Avançar" da PF-06 | Regras de avanço e aprovação inalteradas | Capturas |

**Dados/fixtures:** usuários de homologação da Documentação florestal, do Comercial e da Produção (ativos e um a desativar); filhos de homologação nas etapas Aprovado e CoC; arquivos de exemplo sem dado real.
**Caminhos de erro obrigatórios:** soma de % errada, setor sem usuário ativo, pegar ao mesmo tempo, marcar sem anexo, marcar sem ser responsável, reatribuir sem motivo.
**Evidência exigida:** capturas, registro de distribuição de dez entradas e linha do tempo de três contratos.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T21.1 | Criar a aba "Fluxo de trabalho" com modo de atribuição, pessoas, %, continuidade e checklist por etapa, no padrão de parâmetro | Fábio Pimentel (Champion) | SPEC-PF-21 | Cinco modos editáveis.<br>Soma de % validada.<br>Checklist padrão da CoC. | CA-PF-21-1 e -2 | A fazer |
| PF-T21.2 | Atribuir o responsável no servidor ao entrar na etapa, com continuidade, "Pegar para mim", "Reatribuir" e registro da regra | Fábio Pimentel (Champion) | SPEC-PF-21 | Regras 2 a 9.<br>Concorrência tratada. | CA-PF-21-1, -3, -7 e -9 | A fazer |
| PF-T21.3 | Exibir o checklist no contrato com marca, anexo e autor do servidor e ligá-lo ao "Falta para avançar" | Fábio Pimentel (Champion) | SPEC-PF-21 | Regras 10 a 12 e 14.<br>403 sem permissão. | CA-PF-21-4, -5 e -6 | A fazer |
| PF-T21.4 | Redistribuir os contratos de usuário desativado e filtrar "Meus contratos" e "O que fazer agora" por responsável | Fábio Pimentel (Champion) | SPEC-PF-21 | Só usuários ativos.<br>"Sem dono" à parte. | CA-PF-21-8 e -10 | A fazer |
| PF-T21.5 | Validar modos, pessoas e checklists de cada etapa com as áreas e obter a aprovação da Direção | Carol (Comercial/Contratos) | SPEC-PF-21 | Checklist da CoC conferido pela Documentação florestal.<br>Selo "premissa não aprovada" retirado. | CA-PF-21-1 e -4 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
