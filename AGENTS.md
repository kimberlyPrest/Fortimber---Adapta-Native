# Orientações do repositório Fortimber

- Trate `01_projeto/02-Escopo-Definitivo.md` (com a **Emenda de 01/12/2026, §16**) como o recorte global e `04_fase-atual/specs/` como o contrato de comportamento do pacote final.
- **Modo de execução:** o pacote final é construído **em sequência, sem parar para liberação entre tasks**. Siga as ondas 1 a 6 da tabela Tasks de `04_fase-atual/fase.md`, na ordem das linhas. Ao terminar uma task, demonstre o "Recorte da prova", marque o status como "Feito" em `fase.md` e na SPEC, registre em `STATUS.md` e siga para a próxima.
- Tasks de validação humana (dono que não é o Champion) não bloqueiam a construção. Enquanto a área não decide, vale a premissa padrão da SPEC, exibida na tela com o selo "premissa não aprovada".
- **Tudo o que é regra de negócio, número, prazo, lista ou campo que pode mudar é configurável pela tela** (SPEC-PF-01). Nunca escreva esses valores fixos no código.
- O autor e a data de toda ação são gravados pelo servidor, a partir do usuário logado. Nunca aceite autor enviado pela tela.
- A permissão é conferida no servidor (SPEC-PF-02). Esconder botão ou menu na tela não é proteção.
- Preserve a trilha de origem, as unidades e o estado de qualidade dos dados. Nunca transforme dado ausente em zero, dado estimado em confirmado, nem converta unidade sem a tabela aprovada.
- Fontes externas são **somente leitura**: Omie, Santos Brasil e Siscomex (leitura automática agendada dentro do sistema), SISFLORA, SISAP, SysApp e Dolphin (planilha ou entrada manual). Não adicione escrita, envio externo ou acesso a portal governamental sem aprovação de escopo e segurança.
- Credenciais e chaves das integrações ficam só no cofre de segredos do sistema. Nunca no repositório, no código, em URL, em mensagem de erro ou em tela.
- Não grave segredos, dados pessoais ou cópias de dados operacionais no Git. Use dados de teste minimizados.
- Mudança de banco é sempre uma migração nova. Migração já aplicada não é editada nem apagada.
- Ao concluir uma onda, atualize `STATUS.md` e `changelog.md`.
