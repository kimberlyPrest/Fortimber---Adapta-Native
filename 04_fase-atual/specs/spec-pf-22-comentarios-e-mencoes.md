# SPEC-PF-22 — Comentários e menções

**Fase:** 2 a 5 (pacote final) — Onda 2 (Contrato)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (ciclo do contrato), §5 (papéis e setores), §6 (regras: rastreabilidade e histórico), §9 (governança e privilégio mínimo); Emenda de 01/12/2026 (tarde)
**Degrau da solução:** novo — coleção de comentários por contrato e de menções, com aviso interno no sino e no "O que fazer agora"; a linha do tempo da SPEC-PF-06 passa a ser a visão "Histórico" da mesma área.

## Resultado observável

No contrato mãe e no filho, a área "Atividade" abre em "Comentários". Qualquer pessoa que vê o contrato escreve um comentário, com anexo opcional, e menciona colegas digitando "@". A pessoa mencionada vê o aviso no sino e o item "Você foi mencionado em <contrato>" no "O que fazer agora", que some quando ela abre ou marca como lido. A visão "Histórico" mostra o log automático da PF-06, só leitura. No Cliente 360, os comentários dos contratos daquele cliente aparecem juntos.

## Limites e dependências

- **Inclui:**
  - área "Atividade" no detalhe do contrato (mãe e filho) com duas visões: "Comentários" (padrão) e "Histórico" (linha do tempo da PF-06, só leitura);
  - comentário: texto livre, anexo opcional, contrato, autor e data/hora gravados pelo servidor;
  - editar: só o autor, em até N minutos (parâmetro, padrão 15), com a marca "editado" e a versão anterior guardada;
  - apagar: só Administrador; no lugar fica "comentário removido", com quem removeu e quando;
  - menção: "@" abre a lista de usuários ativos, filtrando enquanto se digita; menção de grupo (ex.: @Financeiro) avisa todos os usuários ativos do grupo, ligada ou desligada por parâmetro (padrão: ligada);
  - aviso interno: número no sino e item "Você foi mencionado em <contrato>" no "O que fazer agora" (PF-23), com link para o comentário;
  - agregação no Cliente 360 (PF-23): comentários de todos os contratos do cliente, do mais novo ao mais antigo, com o código do contrato.
- **Fora de escopo:** envio externo de qualquer tipo (e-mail ou mensagem) neste pacote; reação, curtida ou conversa privada; comentário em outras telas além do contrato e do Cliente 360; busca em texto de anexos.
- **Entradas e pré-condições:** parâmetros (PF-01); usuários, grupos e permissões (PF-02); linha do tempo (PF-06); anexos (PF-11); sino (PF-16); layout do detalhe e Cliente 360 (PF-23).
- **Saídas/artefatos:** coleções de comentários, versões de comentário e menções; visões "Comentários" e "Histórico"; aviso no sino; item no "O que fazer agora".
- **Dependências e responsáveis:** Champion constrói; Carol (Comercial/Contratos) valida o uso no dia a dia com a Produção e a Documentação florestal; Direção Fortimber aprova os parâmetros.
- **Risco e plano B:** se a lista de usuários na menção ficar lenta, ela mostra só os primeiros 20 resultados do filtro; nunca menciona alguém que não aparece na lista.
- **Rollback ou reversão:** desligar a menção de grupo pelo parâmetro vale a partir da vigência; comentários nunca são apagados de fato, só marcados como removidos.

**Por que assim.** Hoje a conversa sobre um contrato acontece fora do sistema e se perde. Com o comentário dentro do contrato, o motivo de uma decisão fica junto do dado, com autor e hora que ninguém altera. A menção substitui o "avisa fulano" e cai na lista de trabalho da pessoa, não só num número no sino. Separar "Comentários" de "Histórico" mantém o log automático limpo e só leitura.

## Regras de negócio na tela

1. Comenta quem tem permissão de ver o contrato (PF-02). Valores financeiros citados em texto livre são responsabilidade de quem escreve; anexos seguem a permissão do contrato.
2. Comentário vazio é recusado: "Escreva algo ou anexe um arquivo."
3. Editar aparece só para o autor e só dentro do prazo do parâmetro; depois do prazo o botão some e o servidor recusa: "O prazo para editar este comentário terminou."
4. Comentário editado mostra "editado" com a data da última edição; as versões anteriores ficam visíveis para o Administrador.
5. Apagar é só do Administrador; o servidor grava "comentário removido", quem removeu, quando e o motivo (pelo menos 10 caracteres).
6. A lista do "@" mostra só usuários ativos e, se a menção de grupo estiver ligada, os grupos; desativado não aparece.
7. Menção a quem não pode ver o contrato é recusada antes de gravar: "<nome> não tem acesso a este contrato." Na menção de grupo, só recebem o aviso os membros que podem ver o contrato; os outros são listados para quem escreveu.
8. O item "Você foi mencionado em <contrato>" some do "O que fazer agora" ao abrir o comentário ou ao clicar "Marcar como lido"; o sino diminui junto.
9. Autor, data e hora vêm do servidor; a tela não envia autor nem horário.
10. A visão "Histórico" é só leitura para todos; comentários não entram nela, e mudanças de campo não entram em "Comentários".

## Fluxo e regras

1. O usuário abre "Atividade" › "Comentários", escreve, menciona e envia.
2. O servidor confere permissão de ver o contrato, conteúdo e cada menção; grava o comentário e as menções válidas.
3. Para cada pessoa mencionada (ou membro do grupo com acesso), o servidor cria o aviso no sino e o item no "O que fazer agora".
4. A pessoa abre o comentário ou marca como lido; o servidor grava a leitura com data.
5. O Cliente 360 lê os comentários dos contratos do cliente, respeitando a permissão de cada contrato.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Comentário com @ de uma pessoa da Produção no filho | Comentário gravado; aviso no sino e item no "O que fazer agora" dela | — |
| Limite | Autor edita no minuto 14 com prazo 15 | Edição aceita, marca "editado" | — |
| Regra | Autor edita no minuto 16 | Recusa com a mensagem da regra 3 | Escrever novo comentário |
| Regra | @Financeiro com menção de grupo ligada | Todos os membros ativos com acesso recebem o aviso | — |
| Falha | @ a usuário sem acesso ao contrato | Recusa com a mensagem da regra 7; nada é gravado | Remover a menção ou pedir acesso |
| Permissão | Não administrador chama "apagar" pelo endereço do servidor | 403; nada muda | — |
| Leitura | Mencionado abre o comentário | Item some do "O que fazer agora" e o sino diminui | — |

## Checklist de execução

- [ ] Coleções de comentários, versões e menções, com autor e data do servidor.
- [ ] Área "Atividade" com "Comentários" (padrão) e "Histórico" (PF-06) no detalhe da mãe e do filho.
- [ ] Editar com prazo por parâmetro e apagar só pelo Administrador.
- [ ] Lista do "@" com usuários ativos e grupos; checagem de acesso no servidor.
- [ ] Aviso no sino e item no "O que fazer agora", com leitura.
- [ ] Comentários agregados no Cliente 360.

## Critérios de aceite

- [ ] **CA-PF-22-1:** a área "Atividade" abre em "Comentários" e a visão "Histórico" mostra a linha do tempo da PF-06 sem comentários e sem permitir edição.
- [ ] **CA-PF-22-2:** comentário com e sem anexo é gravado com autor e hora do servidor; enviar outro autor pela tela não altera o registro.
- [ ] **CA-PF-22-3:** o autor edita dentro do prazo (marca "editado"); fora do prazo, ou por outra pessoa, a edição é recusada na tela e no servidor.
- [ ] **CA-PF-22-4:** só o Administrador apaga, com motivo; fica "comentário removido" com quem e quando.
- [ ] **CA-PF-22-5:** o "@" lista só usuários ativos, filtrando enquanto se digita; menção a quem não tem acesso é recusada com a mensagem.
- [ ] **CA-PF-22-6:** a pessoa mencionada recebe aviso no sino e item no "O que fazer agora", que some ao abrir ou marcar como lido.
- [ ] **CA-PF-22-7:** a menção de grupo avisa todos os membros ativos com acesso e pode ser desligada pelo parâmetro.
- [ ] **CA-PF-22-8:** o Cliente 360 mostra os comentários dos contratos do cliente, sem os de contratos que o usuário não pode ver.
- [ ] **CA-PF-22-9:** nenhum comentário ou menção gera e-mail ou mensagem externa.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido (decisão de 19/10/2026).

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Procurar onde comentar num contrato | Não existe; só a linha do tempo | Captura |
| GREEN | CA-PF-22-1 a -9 | Comentar, editar dentro e fora do prazo, apagar, mencionar pessoa, grupo e usuário sem acesso, com contas de grupos diferentes | Conforme os critérios | Capturas do contrato, do sino e do "O que fazer agora" |
| REFACTOR/REGRESSÃO | PF-06 | Conferir a linha do tempo de três contratos depois de comentários | Linha do tempo igual à de antes | Capturas |

**Dados/fixtures:** filhos e mãe de homologação; usuários de Produção, Financeiro, Comercial e Leitor, um deles sem acesso a um dos contratos; anexo de exemplo sem dado real.
**Caminhos de erro obrigatórios:** comentário vazio, edição fora do prazo, apagar sem ser Administrador, menção a usuário desativado ou sem acesso, grupo com membro sem acesso.
**Evidência exigida:** capturas e a lista de avisos gerados por um comentário com menção de grupo.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T22.1 | Criar as coleções de comentários e versões e a área "Atividade" com "Comentários" e "Histórico" na mãe e no filho | Fábio Pimentel (Champion) | SPEC-PF-22 | Autor e hora do servidor.<br>"Histórico" só leitura. | CA-PF-22-1 e -2 | A fazer |
| PF-T22.2 | Implementar editar com prazo por parâmetro e apagar só pelo Administrador, conferidos no servidor | Fábio Pimentel (Champion) | SPEC-PF-22 | Marca "editado".<br>"Comentário removido" com motivo. | CA-PF-22-3 e -4 | A fazer |
| PF-T22.3 | Implementar a menção de pessoa e de grupo com checagem de acesso, aviso no sino e item no "O que fazer agora" | Fábio Pimentel (Champion) | SPEC-PF-22 | Só usuários ativos.<br>Sem envio externo. | CA-PF-22-5, -6, -7 e -9 | A fazer |
| PF-T22.4 | Agregar os comentários no Cliente 360 respeitando a permissão de cada contrato | Fábio Pimentel (Champion) | SPEC-PF-22 | Contrato sem acesso não aparece. | CA-PF-22-8 | A fazer |
| PF-T22.5 | Validar o uso de comentários e menções com Produção e Documentação florestal e aprovar os parâmetros com a Direção | Carol (Comercial/Contratos) | SPEC-PF-22 | Prazo de edição e menção de grupo aprovados. | CA-PF-22-3 e -7 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
