# SPEC-PF-02 — Usuários, grupos e permissões

**Fase:** 2 a 5 (pacote final) — Onda 1 (Base configurável)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (usuários e áreas); §9 (privilégio mínimo, acesso individual, auditoria); §8 Fases 2 a 5; Emenda de 01/12/2026
**Degrau da solução:** extensão — mantém a coleção `users` e o login único com guarda de rota; troca o campo `role` (leitor/operador/admin) e a rota `/backend/v1/usuarios/papel` por grupos editáveis, matriz de permissões e exceções por usuário, conferidos no servidor.

## Resultado observável

Existem as telas **Usuários** e **Grupos**. Cada pessoa tem conta individual, um grupo e, se preciso, exceções. Menu, botões e campos financeiros aparecem só para quem tem a permissão efetiva, e o servidor recusa a mesma ação quando chamada direto pela API. Toda mudança de permissão fica registrada com quem, quando, antes, depois e motivo.

## Limites e dependências

- **Inclui:**
  - tela Usuários: criar, editar nome e grupo, desativar/reativar, resetar senha, conceder ou negar exceção;
  - tela Grupos: criar, renomear, desativar e editar a matriz página × ação;
  - ações por página: ver, criar, editar, apagar, aprovar, exportar, configurar; permissões de dado: "ver valores financeiros" e "ver dados de preço";
  - oito grupos padrão editáveis e a matriz padrão abaixo;
  - cálculo da permissão efetiva (grupo + exceções) único, usado pela tela e pelas regras do servidor;
  - migração dos papéis antigos e remoção do campo `role` como fonte de permissão;
  - "Minha conta": a pessoa troca o próprio nome e senha;
  - auditoria de toda mudança de usuário, grupo, matriz e exceção.
- **Fora de escopo:** SSO e MFA; permissão por linha (por filial ou cliente); revisão final de todas as regras de acesso das coleções (SPEC-PF-19).
- **Entradas e pré-condições:** lista de pessoas reais e respectivo grupo, enviada pela Fortimber; login único já existente.
- **Saídas/artefatos:** coleções de grupos, matriz, exceções e auditoria; telas Usuários, Grupos e Minha conta; regras de API das coleções existentes reescritas sobre a permissão efetiva; migração de papéis.
- **Dependências e responsáveis:** depende da SPEC-PF-01 (a ação "configurar" passa a proteger a tela Configurações). Direção Fortimber aprova a matriz padrão; Champion cadastra as contas.
- **Risco e plano B:** se a matriz não for aprovada a tempo, a matriz padrão vale como premissa, com o selo "premissa não aprovada" na tela Grupos.
- **Rollback ou reversão:** a migração guarda o papel antigo de cada usuário; reverter devolve o `role` e desliga a checagem por grupo (só em homologação).

## Regras de negócio na tela

1. Grupos padrão (editáveis): Administrador, Direção, Comercial/Contratos, Produção, Documentação florestal, Logística, Financeiro, Leitor.
2. Matriz padrão (premissa até aprovação da Direção). Legenda: V ver, C criar, E editar, A apagar, Ap aprovar, X exportar, Cf configurar.

| Página / permissão | Administrador | Direção | Comercial/Contratos | Produção | Doc. florestal | Logística | Financeiro | Leitor |
|---|---|---|---|---|---|---|---|---|
| Visão Geral | V X | V X | V X | V | V | V | V X | V |
| Contratos | V C E A Ap X | V E Ap X | V C E X | V E | V E | V E | V E X | V |
| Cargas | V C A X | V | V C A | V C | V C | V C | V C | — |
| Fontes | V E Cf | V | V | V | V | V | V | V |
| Divergências/exceções | V E | V E | V E | V E | V E | V E | V E | V |
| Omie e Faturamento | V C E X | V X | V | — | — | — | V C E X | — |
| UAT | V C E Ap X | V E Ap | V E | V E | V E | V E | V E | — |
| Configurações | V Cf Ap | V Cf Ap | V Ap | V Ap | V Ap | V Ap | V Ap | V |
| Usuários e Grupos | V C E Cf | — | — | — | — | — | — | — |
| Ver dados de preço | sim | sim | sim | não | não | não | sim | não |
| Ver valores financeiros | sim | sim | não | não | não | não | sim | não |

3. "Aprovar" em Configurações só vale para parâmetros cujo dono é o grupo da pessoa; Administrador e Direção aprovam qualquer um.
4. Exceção por usuário: conceder ou negar uma permissão, com motivo obrigatório e validade opcional. **Negar vence conceder.** Exceção vencida deixa de valer sozinha e fica no histórico.
5. Sem "ver valores financeiros" ou "ver dados de preço", o campo some da tela, da exportação e da resposta da API (não basta esconder).
6. O **último administrador ativo** não pode ser desativado, mudado de grupo nem perder "configurar": "É preciso manter ao menos um administrador ativo."
7. Usuário desativado não entra ("Conta desativada. Procure o administrador."); o histórico continua mostrando o nome dele.
8. Resetar senha gera senha provisória exibida uma vez ao administrador e obriga troca no primeiro acesso.
9. Grupo com usuários ativos não pode ser apagado, só desativado depois de esvaziado.
10. Toda mudança de permissão pede motivo; autor e data são gravados pelo servidor.

## Fluxo e regras

1. Administrador cria o usuário (nome, e-mail de acesso, grupo); o servidor grava autor e data.
2. No login, o servidor calcula a permissão efetiva: matriz do grupo, mais concessões válidas, menos negações válidas.
3. A tela monta menu, botões e campos a partir da permissão efetiva; o servidor confere a mesma permissão em cada leitura e escrita.
4. Mudança de grupo, matriz ou exceção vale a partir da próxima requisição e entra na auditoria com antes/depois e motivo.
5. A migração converte admin → Administrador, operador → Comercial/Contratos, leitor → Leitor e registra cada conversão na auditoria.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Usuário de Produção entra | Menu sem Omie, Usuários e Grupos; preço e valores ocultos | — |
| Limite | Exceção "conceder exportar" vencida ontem | Botão Exportar some; API responde 403 | Renovar a exceção com motivo |
| Regra | Exceção conceder e negar a mesma permissão | Negar vence | Remover a negação |
| Regra | Desativar o último administrador | Recusado com a mensagem da regra 6 | Promover outro antes |
| Falha | Usuário desativado tenta entrar | Login recusado; histórico mantém o nome | Administrador reativa |
| Permissão | Leitor chama a API de contratos pedindo campos de preço | Resposta sem os campos; escrita direta → 403 | — |

## Checklist de execução

- [ ] Coleções de grupos, matriz, exceções e auditoria criadas.
- [ ] Grupos e matriz padrão carregados.
- [ ] Permissão efetiva calculada num só lugar e usada por tela e servidor.
- [ ] Regras de API das coleções existentes reescritas sobre a permissão efetiva.
- [ ] Campos de preço e financeiros filtrados na resposta do servidor.
- [ ] Telas Usuários, Grupos e Minha conta.
- [ ] Papéis antigos migrados e `role` fora da checagem.

## Critérios de aceite

- [ ] **CA-PF-02-1:** cada um dos oito grupos, logado, vê exatamente o menu e os botões da matriz; a mesma ação fora da matriz chamada pela API responde 403.
- [ ] **CA-PF-02-2:** usuário sem "ver valores financeiros"/"ver dados de preço" não recebe esses campos na tela, na exportação nem na resposta da API.
- [ ] **CA-PF-02-3:** exceção de negar vence a de conceder; exceção vencida deixa de valer sem ação manual.
- [ ] **CA-PF-02-4:** o último administrador ativo não pode ser desativado, mudado de grupo nem perder "configurar".
- [ ] **CA-PF-02-5:** usuário desativado não entra; registros antigos dele continuam com o nome.
- [ ] **CA-PF-02-6:** toda mudança de grupo, matriz, exceção e usuário aparece na auditoria com autor do servidor, data, antes, depois e motivo.
- [ ] **CA-PF-02-7:** depois da migração, todo usuário antigo está no grupo correspondente (admin → Administrador, operador → Comercial/Contratos, leitor → Leitor) e nenhuma regra do servidor lê `role`.
- [ ] **CA-PF-02-8:** a pessoa troca o próprio nome e senha em Minha conta e não consegue mudar o próprio grupo.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Com um leitor, ler preço pela API; com operador, aprovar o próprio contrato | Sucesso indevido | Respostas da API, sem credenciais |
| GREEN | CA-PF-02-1 a -6 e -8 | Uma conta por grupo; rodar a matriz pela tela e pela API; exceções; último administrador | Conforme a matriz | Tabela grupo × página × ação esperado/observado |
| REFACTOR/REGRESSÃO | CA-PF-02-7 | Aplicar a migração numa cópia da base; refazer cargas e consulta de contratos | Usuários convertidos; sem regressão | Lista antes/depois e capturas |

**Dados/fixtures:** oito contas de teste em homologação, uma por grupo, mais uma desativada.
**Caminhos de erro obrigatórios:** sessão expirada, exceção vencida, usuário desativado, rota direta por URL, último administrador.
**Evidência exigida:** tabela da matriz esperado × observado; extrato da auditoria; capturas sem credencial visível.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T02.1 | Criar grupos, matriz, exceções e auditoria, carregar os grupos e a matriz padrão e migrar os papéis antigos | Fábio Pimentel (Champion) | SPEC-PF-02 | Oito grupos com a matriz.<br>Usuários convertidos.<br>Conversão na auditoria. | CA-PF-02-7 | A fazer |
| PF-T02.2 | Calcular a permissão efetiva (grupo + exceções, negar vence) e reescrever as regras do servidor sobre ela, incluindo "configurar" da SPEC-PF-01 | Fábio Pimentel (Champion) | SPEC-PF-02 | Ação fora da matriz → 403.<br>Exceção vencida ignorada.<br>`role` fora das regras. | CA-PF-02-1, -3 e -7 | A fazer |
| PF-T02.3 | Filtrar no servidor os campos de preço e financeiros e esconder menu, botões e campos conforme a permissão efetiva | Fábio Pimentel (Champion) | SPEC-PF-02 | Campos ausentes na API e na exportação.<br>Menu por grupo. | CA-PF-02-1 e -2 | A fazer |
| PF-T02.4 | Construir as telas Usuários, Grupos e Minha conta com desativação, reset de senha, exceções e proteção do último administrador | Fábio Pimentel (Champion) | SPEC-PF-02 | Telas funcionando.<br>Último administrador protegido.<br>Desativado não entra. | CA-PF-02-4, -5, -6 e -8 | A fazer |
| PF-T02.5 | Revisar e aprovar a matriz padrão grupo × página × ação e a lista de pessoas por grupo | Direção Fortimber | SPEC-PF-02 | Matriz aprovada ou ajustada com motivo.<br>Pessoas com grupo. | CA-PF-02-1 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| 01/12/2026 | Decisões da consultora em 01/12/2026 (tarde) | PF-T02.1 e PF-T02.2 (ampliação) | Novas ações "reatribuir" e "marcar checklist de outro" para a SPEC-PF-21 e "apagar comentário" para a SPEC-PF-22 |

**Emenda de 01/12/2026 (tarde):** a matriz ganha três ações: **reatribuir** (trocar o responsável de um contrato; padrão: Administrador e Direção, e o próprio setor da etapa), **marcar checklist de outro** (marcar item do checklist sem ser o responsável; padrão: só Administrador) e **apagar comentário** (padrão: só Administrador). As três seguem a regra geral: conferidas no servidor, editáveis pela tela, com exceção por usuário e auditoria. Ajusta CA-PF-02-1 (a matriz padrão inclui as três ações) e a tabela da matriz na seção "Regras de negócio na tela".
