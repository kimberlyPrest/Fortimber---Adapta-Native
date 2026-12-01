# SPEC-PF-12 — LPCO e DU-E (Siscomex)

**Fase:** 2 a 5 (pacote final) — Onda 4 (Documentação, exportação, embarque e faturamento)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (itens 5, 8 e 9), §6 (expedição e documentos associados), §7 (princípios de integração e mapa de fontes: Siscomex), §8 Fases 2 e 4, §9, §12 item 5; Emenda de 01/12/2026
**Degrau da solução:** extensão — dá tela aos campos de LPCO que já existem no contrato (`lpco_numero`, `lpco_protocolo_em`, `lpco_validade`, `lpco_situacao`, `lpco_quantidade`, `lpco_exigencia`, `lpco_atualizado_em`), acrescenta a DU-E e uma leitura agendada do Portal Único Siscomex, somente leitura.

## Resultado observável

No contrato filho, a aba "Exportação" mostra o LPCO (número, protocolo, situação, validade, quantidade, exigência) e a DU-E (número, situação, data de averbação), cada um com fonte e "atualizado em". A Documentação florestal preenche à mão ou por planilha a qualquer momento; quando a chave de acesso está configurada, o sistema lê a situação no Portal Único na frequência definida na tela Fontes. LPCO "em exigência" e LPCO vencendo viram alerta; DU-E averbada é mostrada como confirmação fiscal do embarque. Valor lido diferente do digitado vai para a fila de divergências.

## Limites e dependências

- **Inclui:**
  - Tela de edição do LPCO e da DU-E no filho; novos campos `due_numero`, `due_chave_nf`, `due_situacao`, `due_averbada_em`, `due_atualizado_em` e fonte por campo (manual, planilha, automática).
  - Situação do LPCO alinhada ao portal: não protocolado, protocolado, em análise, em exigência, deferido, indeferido, vencido, cancelado (a lista atual ganha "vencido"; o rótulo de cada código fica na PF-01).
  - Carga por planilha (modelo "Siscomex — LPCO e DU-E" na tela Fontes).
  - Leitura automática: consulta de LPCO por número (situação, validade, exigência, histórico) e de DU-E por número ou pela chave da NF, só para os números informados nos contratos ativos.
  - Autenticação por chave de acesso (Client-Id e Client-Secret) guardada como segredo do sistema; reutiliza o token de sessão de 60 min.
  - Registro de cada execução (início, fim, lidos, aceitos, rejeitados, erro) na tela Fontes (PF-17).
- **Fora de escopo:** protocolar, responder exigência ou alterar qualquer coisa no Portal Único; consulta de dados de terceiros (contrato pago Integra Comex do Serpro); IBAMA fora do que o próprio LPCO informa.
- **Entradas e pré-condições:** parâmetros e fonte preferencial por campo (SPEC-PF-01); permissões (SPEC-PF-02); "Avançar" (SPEC-PF-06); documentos e CITES (SPEC-PF-11); fila de alertas e divergências (SPEC-PF-16); Fontes e execuções (SPEC-PF-17).
- **Saídas/artefatos:** aba "Exportação"; campos da DU-E; leitor agendado do Portal Único; modelo de planilha; guia de geração da chave de acesso em `03_documentos/integracao/siscomex-chave-de-acesso.md`.
- **Dependências e responsáveis:** Champion constrói; representante da Fortimber habilitado no perfil de exportador gera e renova a chave; Documentação florestal valida.
- **Risco e plano B:** sem chave ou com chave recusada, a fonte fica "sem credencial" na tela Fontes e tudo segue por entrada manual e planilha; nunca se mostra "nenhum LPCO" no lugar de "fonte não consultada".
- **Rollback ou reversão:** desligar a leitura automática na tela Fontes; reverter uma execução restaura os valores anteriores (o histórico guarda antes/depois); a chave pode ser revogada no próprio portal.

**Por que assim.** O Portal Único só entrega dados de LPCO e DU-E do exportador para quem está autenticado no perfil de exportador, e esse perfil exige que o representante entre com certificado **e-CPF**. Com e-CNPJ o portal recusa o acesso — provavelmente foi por isso que a primeira tentativa não funcionou. O caminho é: o representante habilitado entra com e-CPF, abre "Perfil do usuário", gera a chave de acesso (Client-Id e Client-Secret) e a entrega ao administrador do sistema, que a grava como segredo. A consulta dos próprios LPCOs é gratuita. Primeiro se valida tudo no ambiente de validação do Portal Único, depois em produção.

## Regras de negócio na tela

1. A entrada manual e a planilha estão sempre disponíveis, com ou sem leitura automática.
2. Frequência configurável na tela Fontes. Padrão: a cada 60 min, de segunda a sexta, das 07h às 19h. O sistema nunca agenda entre 01h e 03h (portal indisponível) e mostra "janela de manutenção do portal" se alguém tentar.
3. Vínculo só pelo número do LPCO ou da DU-E (ou chave da NF) gravado no contrato. Contrato sem número não é consultado e mostra "sem número informado".
4. LPCO "em exigência" → alerta para Documentação florestal com o texto da exigência.
5. LPCO com validade a N dias → alerta (padrão 10, configurável); LPCO vencido conta como faltante no "Avançar" de "LPCO".
6. DU-E averbada aparece com selo "confirmação fiscal do embarque" e é usada pela PF-13 para sugerir "Embarcado".
7. Valor automático diferente do manual → item na fila de divergências com os dois valores; o que aparece no contrato segue a fonte preferencial do campo (PF-01, padrão: automática). Nenhum valor é apagado.
8. Chave de acesso: guardada só como segredo do sistema, nunca no repositório, em URL ou na tela. A tela Fontes mostra só "configurada em dd/mm", "válida até dd/mm" (informada pelo administrador) e alerta de renovação N dias antes (padrão 15, configurável).
9. Mensagens: "Chave de acesso recusada pelo Portal Único — peça ao representante uma chave nova", "Portal Único fora do ar — nova tentativa na próxima janela", "Limite de consultas atingido — retomada às hh:mm".
10. Quem pode: editar LPCO/DU-E = Documentação florestal e Administrador; configurar a fonte e a chave = permissão "configurar" (Administrador); disparar leitura avulsa = "configurar"; demais veem.

## Fluxo e regras

1. A Documentação florestal informa o número do LPCO (e, depois, da DU-E) no filho.
2. Na hora agendada, o leitor autentica com a chave (no máximo uma autenticação a cada 60 s, token reaproveitado por 60 min) e consulta só os números dos contratos ativos.
3. Para cada resposta: compara com o valor atual; igual → atualiza "atualizado em"; diferente de valor automático anterior → grava novo valor com antes/depois; diferente de valor manual → divergência.
4. A execução é registrada com lidos, aceitos, rejeitados e erro.
5. As regras de alerta (PF-16) leem a situação e a validade.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | LPCO informado passa de "em análise" a "deferido" no portal | Situação atualizada com fonte automática e data | — |
| Limite | 120 LPCOs ativos e limite por hora do portal | Consulta em lotes dentro do limite; o restante na execução seguinte | Execução marcada "parcial" |
| Regra | Portal diz "em exigência" | Alerta para Documentação florestal com o texto | Tratar a exigência no portal e aguardar a leitura |
| Regra | Manual "deferido" × portal "em exigência" | Divergência com os dois valores; tela segue a fonte preferencial | Resolver na fila com justificativa |
| Falha | Número não encontrado no portal | Linha rejeitada com "não encontrado"; valor manual mantido | Conferir o número digitado |
| Fonte fora do ar | Portal responde indisponível ou está entre 01h e 03h | Execução "falhou", nada alterado, fonte marcada atrasada após o limite | Nova tentativa na próxima janela |
| Credencial vencida | Chave revogada ou expirada | Execução "sem credencial"; alerta ao Administrador; entrada manual segue | Representante gera chave nova |
| Permissão | Leitor tenta editar a DU-E | Campo somente leitura; servidor recusa | — |

## Checklist de execução

- [ ] Aba "Exportação" com LPCO e DU-E editáveis e fonte por campo.
- [ ] Modelo de planilha e carga com validação e reversão.
- [ ] Guia da chave de acesso (e-CPF, perfil de exportador, validade, revogação).
- [ ] Leitor agendado no ambiente de validação e depois em produção.
- [ ] Execuções registradas e divergências enviadas à fila.
- [ ] Regras "LPCO em exigência", "LPCO vencendo" e "chave vencendo" ligadas à PF-16.

## Critérios de aceite

- [ ] **CA-PF-12-1:** LPCO e DU-E são editáveis à mão e por planilha, com a leitura automática desligada.
- [ ] **CA-PF-12-2:** com a chave do ambiente de validação, a leitura atualiza a situação de um LPCO e de uma DU-E informados e registra a execução com lidos, aceitos, rejeitados e erro.
- [ ] **CA-PF-12-3:** a chave não aparece no repositório, em URL, em tela nem no registro de execução.
- [ ] **CA-PF-12-4:** nenhuma leitura é agendada entre 01h e 03h, e duas autenticações nunca ocorrem com menos de 60 s.
- [ ] **CA-PF-12-5:** LPCO "em exigência" e LPCO a N dias da validade geram um alerta cada, sem duplicar.
- [ ] **CA-PF-12-6:** valor automático diferente do manual gera divergência e nenhum dos dois é apagado.
- [ ] **CA-PF-12-7:** com chave recusada, a fonte mostra "sem credencial" e o contrato mantém o último valor com a data dele.
- [ ] **CA-PF-12-8:** a mesma leitura repetida não cria histórico nem divergência novos.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Abrir um filho e procurar LPCO/DU-E editáveis e leitura do portal | Sem tela; sem leitura | Captura |
| GREEN | CA-PF-12-1, -2, -5 a -8 | Entrada manual e por planilha; leitura no ambiente de validação; forçar exigência, divergência e chave inválida | Conforme os critérios | Capturas e execuções na tela Fontes |
| REFACTOR/REGRESSÃO | CA-PF-12-3 e -4 | Procurar a chave no repositório e nos registros; conferir a agenda | Nada encontrado; agenda respeita a janela | Busca registrada e captura da agenda |

**Dados/fixtures:** LPCOs e DU-Es do ambiente de validação do Portal Único; planilha fictícia.
**Caminhos de erro obrigatórios:** chave recusada, portal fora do ar, limite por hora, número não encontrado, unidade diferente da do contrato.
**Evidência exigida:** capturas, registros de execução, itens nas filas e busca pela chave.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T12.1 | Entrar com e-CPF no perfil de exportador, gerar a chave de acesso de validação e de produção e entregar ao Administrador | Representante Siscomex da Fortimber | SPEC-PF-12 | Chaves geradas.<br>Validade informada. | CA-PF-12-2 | A fazer |
| PF-T12.2 | Criar a aba "Exportação" com LPCO e DU-E editáveis, fonte por campo e modelo de planilha | Fábio Pimentel (Champion) | SPEC-PF-12 | Manual e planilha funcionando sem a leitura automática. | CA-PF-12-1 | A fazer |
| PF-T12.3 | Construir o leitor agendado do Portal Único com a chave como segredo e o registro de execução | Fábio Pimentel (Champion) | SPEC-PF-12 | Janela 01h–03h e intervalo de 60 s respeitados.<br>Chave fora de URL e tela. | CA-PF-12-2, -3, -4 e -8 | A fazer |
| PF-T12.4 | Ligar divergências e alertas (exigência, vencimento, chave vencendo) às filas da PF-16 | Fábio Pimentel (Champion) | SPEC-PF-12 | Alerta único.<br>Divergência com os dois valores. | CA-PF-12-5, -6 e -7 | A fazer |
| PF-T12.5 | Conferir no ambiente de validação 5 LPCOs e 3 DU-Es contra o portal | Documentação florestal Fortimber | SPEC-PF-12 | Conferência assinada. | CA-PF-12-2 | A fazer |

## Emendas

<!-- Append-only: mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
