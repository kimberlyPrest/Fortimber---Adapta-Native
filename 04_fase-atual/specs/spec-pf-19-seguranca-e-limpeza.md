# SPEC-PF-19 — Segurança e limpeza

**Fase:** 2 a 5 (pacote final) — Onda 6 (Segurança, limpeza e aceite)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §9 (segurança, privilégio mínimo, acesso individual, segredos); §8 fase 5 (operação e encerramento); §14 (critério de encerramento); Emenda de 01/12/2026
**Degrau da solução:** extensão — usa os recursos nativos da plataforma (regras de acesso, migrações, variáveis de ambiente, backup) e a matriz de permissões da PF-02; nenhum componente novo.

## Resultado observável

Antes do aceite final, o sistema está fechado: o repositório de código é privado e o histórico não contém dados reais; as senhas que circularam foram trocadas; a conta de teste compartilhada está desativada; dados de demonstração e de teste foram apagados por migração nova; código, rotas de faxina e telas sem uso foram removidos; nenhuma exportação leva credencial na URL; cada regra de acesso do servidor bate com a matriz da PF-02; os segredos estão só no cofre do sistema e inventariados por nome; o backup foi restaurado com sucesso; existe um ambiente de homologação separado. Esta é a última onda por decisão do projeto.

## Limites e dependências

- **Inclui:** os dez itens da tabela de tasks, cada um com prova própria.
- **Fora de escopo:** login único corporativo (SSO) e segundo fator; testes de invasão por terceiros; monitoramento de infraestrutura além da saúde das fontes (PF-17).
- **Entradas e pré-condições:** PF-01 a PF-18 construídas; matriz de permissões da PF-02 aprovada; contas individuais criadas para todos os usuários reais.
- **Saídas/artefatos:** migrações novas (limpeza e regras de acesso); repositório privado com histórico reescrito; `03_documentos/operacao/inventario-de-segredos.md` (sem valores); `03_documentos/operacao/backup-e-restauracao.md`; tabela grupo × coleção × ação × resultado.
- **Dependências e responsáveis:** Champion executa; TI Fortimber cuida de repositório, cofre, backup e ambientes; cada usuário troca a própria senha.
- **Risco e plano B:** se reescrever o histórico do repositório não for possível na plataforma, criar repositório novo e privado só com o código atual, arquivar o antigo como privado e registrar o risco aceito pela Direção.
- **Rollback ou reversão:** migrações de regra de acesso têm reversão; a migração de limpeza não tem (os dados de teste não voltam), por isso roda primeiro em homologação e só depois de um backup verificado.

## Regras de negócio na tela

1. Nenhuma tela ou mensagem de erro mostra senha, chave ou credencial; erro de login diz só "E-mail ou senha inválidos".
2. Conta desativada não entra: "Conta desativada. Procure o administrador."
3. Exportações (ata da UAT, listas, detalhe) baixam por requisição autenticada; a URL nunca contém credencial.
4. Telas e itens de menu sem uso não aparecem; rotas de faxina e de limpeza de teste não existem mais.
5. O servidor recusa com 403 qualquer ação fora da permissão efetiva do usuário, mesmo chamada direto, sem passar pela tela.
6. Tela de segredos não existe: o inventário mostra só nomes, local, dono e rotação.
7. O ambiente de homologação mostra uma faixa "HOMOLOGAÇÃO" em todas as telas.

## Fluxo e regras

1. Fazer backup verificado de produção e restaurar em homologação.
2. Executar limpeza, remoções e regras novas em homologação; conferir a tabela de acessos.
3. Repetir em produção na mesma ordem; trocar senhas e desativar a conta de teste.
4. Tornar o repositório privado e reescrever o histórico; conferir que nenhum dado real permanece.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Limpeza aplicada em homologação | Contagens de teste = 0; dados reais intactos | — |
| Limite | Migração de limpeza rodada duas vezes | Nada a mais apagado | — |
| Regra | Leitor tenta mudar estado de exceção pela API | 403 | — |
| Falha | Restauração do backup falha | Incidente registrado; limpeza em produção suspensa | Refazer backup |
| Permissão | Conta de teste tenta login | Recusada | — |

## Checklist de execução

- [ ] Repositório privado e histórico sem dados reais.
- [ ] Senhas que circularam trocadas.
- [ ] Conta de teste compartilhada desativada.
- [ ] Migração nova de limpeza de teste e demonstração.
- [ ] Código, rotas e telas sem uso removidos.
- [ ] Exportações sem credencial na URL.
- [ ] Regras de acesso revisadas contra a PF-02.
- [ ] Segredos no cofre e inventariados por nome.
- [ ] Backup com restauração testada.
- [ ] Ambiente de homologação separado.

## Critérios de aceite

- [ ] **CA-PF-19-1:** o repositório não abre sem login, e a busca no histórico por dados reais de contratos não retorna resultado.
- [ ] **CA-PF-19-2:** as senhas que circularam foram trocadas (registro com data, sem valor) e a senha antiga não entra.
- [ ] **CA-PF-19-3:** a conta de teste compartilhada não entra e não tem mais papel de administrador; nenhuma migração promove conta a administrador.
- [ ] **CA-PF-19-4:** após a migração de limpeza, as contagens de registros de teste e demonstração são zero, e as de dados reais são iguais às de antes.
- [ ] **CA-PF-19-5:** `/backend/v1/admin/limpar` e `/backend/v1/omie/limpar-teste` respondem 404; `src/data/dashboard.ts`, `src/lib/skipAi.ts`, os componentes sem uso de `src/components/dashboard/` e as funções não usadas de `src/lib/skipConnectors.ts` não existem mais, e o build passa.
- [ ] **CA-PF-19-6:** nenhuma URL de exportação contém credencial; o endpoint da ata sem cabeçalho de autorização responde 401.
- [ ] **CA-PF-19-7:** a tabela grupo × coleção × ação × resultado bate com a matriz da PF-02 em todas as linhas, inclusive `divergencias`, `users` e `uat_execucoes`.
- [ ] **CA-PF-19-8:** o inventário lista cada segredo com nome, local, dono e rotação, sem nenhum valor, e nenhum segredo aparece no código.
- [ ] **CA-PF-19-9:** um backup de produção foi restaurado em homologação com contagens iguais de contratos, itens, eventos e usuários.
- [ ] **CA-PF-19-10:** homologação e produção têm endereços, bases e segredos separados.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Abrir o repositório sem login; chamar a rota de limpeza; exportar a ata; mudar exceção com conta de leitura | Acesso público, rota ativa, `&token=` na URL, alteração aceita | Capturas sem credenciais |
| GREEN | CA-PF-19-1 a -8 | Repetir cada chamada depois das tasks; percorrer a matriz com uma conta de cada grupo | Recusas e ausências conforme os critérios | Tabela de acessos e capturas |
| REFACTOR/REGRESSÃO | CA-PF-19-9 e -10 | Restaurar backup em homologação; rodar o fluxo principal de contrato | Contagens iguais; sem regressão | Registro da restauração |

**Dados/fixtures:** uma conta individual por grupo da PF-02; lista dos registros de teste criados pelas migrações 0003, 0013, 0014, 0016 e 0026 a 0028.
**Caminhos de erro obrigatórios:** migração aplicada não se apaga (a limpeza é sempre migração nova); usuário que esquece de trocar a senha; backup corrompido; regra de acesso que bloqueia demais.
**Evidência exigida:** tabela de acessos, contagens antes/depois, inventário de segredos e registro da restauração.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T19.1 | Tornar o repositório de código privado e reescrever o histórico sem dados reais de contratos | TI Fortimber | SPEC-PF-19 | Repositório privado.<br>Histórico limpo. | CA-PF-19-1 | A fazer |
| PF-T19.2 | Trocar as senhas que circularam e registrar a troca sem o valor | TI Fortimber | SPEC-PF-19 | Senha antiga recusada. | CA-PF-19-2 | A fazer |
| PF-T19.3 | Desativar a conta de teste compartilhada e neutralizar a promoção a administrador por migração nova | Fábio Pimentel (Champion) | SPEC-PF-19 | Conta não entra.<br>Sem promoção automática. | CA-PF-19-3 | A fazer |
| PF-T19.4 | Criar migração nova que apaga dados de teste e de demonstração, preservando os reais | Fábio Pimentel (Champion) | SPEC-PF-19 | Teste = 0.<br>Reais iguais. | CA-PF-19-4 | A fazer |
| PF-T19.5 | Remover código, componentes, rotas de faxina e telas sem uso | Fábio Pimentel (Champion) | SPEC-PF-19 | Rotas 404.<br>Build passa. | CA-PF-19-5 | A fazer |
| PF-T19.6 | Trocar a exportação da ata e das listas para download autenticado sem credencial na URL | Fábio Pimentel (Champion) | SPEC-PF-19 | Sem credencial na URL.<br>401 sem cabeçalho. | CA-PF-19-6 | A fazer |
| PF-T19.7 | Revisar todas as regras de acesso do servidor contra a matriz da PF-02 | Fábio Pimentel (Champion) | SPEC-PF-19 | Tabela completa conferida. | CA-PF-19-7 | A fazer |
| PF-T19.8 | Inventariar os segredos por nome, local, dono e rotação, todos no cofre do sistema | TI Fortimber | SPEC-PF-19 | Nenhum valor registrado. | CA-PF-19-8 | A fazer |
| PF-T19.9 | Configurar o backup e testar a restauração em homologação | TI Fortimber | SPEC-PF-19 | Contagens iguais. | CA-PF-19-9 | A fazer |
| PF-T19.10 | Separar o ambiente de homologação de produção | TI Fortimber | SPEC-PF-19 | Endereço, base e segredos próprios. | CA-PF-19-10 | A fazer |

## Emendas

<!-- Append-only: mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
