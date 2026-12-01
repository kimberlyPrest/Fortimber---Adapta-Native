# SPEC-PF-18 — Visão Geral, indicadores e exportação

**Fase:** 2 a 5 (pacote final) — Onda 5 (Acompanhamento)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 item 7 (visão gerencial); §6 (dado ausente nunca vira zero; fonte e "atualizado em"); §8 fases 2, 4 e 5 (cobertura, rastreabilidade, acompanhamento); §10 (indicadores e medição); §14 (critério de encerramento); Emenda de 01/12/2026
**Degrau da solução:** extensão — a Visão Geral atual (`Index.tsx`, já com dados reais) ganha os indicadores do pacote, fórmula visível, listas clicáveis, filtros e exportação conforme permissão.

## Resultado observável

A Visão Geral mostra, para cada usuário, só os indicadores que a permissão dele permite. Cada número mostra a fórmula, o n/N, a fonte e o "atualizado em", e o clique abre a lista que o compõe. Indicador que depende de parâmetro não aprovado aparece como "aguardando definição", nunca como percentual. Rastreabilidade e cobertura mostram a meta de 95% com o universo e o período do parâmetro aprovado. Listas e detalhes podem ser exportados em planilha por quem tem "exportar", e valores financeiros só saem para quem tem "ver valores financeiros".

## Limites e dependências

- **Inclui:**
  - contratos ativos com saldo (n/N), pelo parâmetro "contrato ativo" (PF-01);
  - contratos por etapa e por setor responsável;
  - contratado × produzido × entregue por unidade e por período, sem somar unidades diferentes nem converter sem tabela aprovada;
  - disponibilidade (física e estimada, separadas) da PF-09;
  - cobertura por fonte: proporção de contratos ativos com dado de cada fonte e a lista dos que não têm;
  - rastreabilidade: contratos ativos com trilha completa origem (GF/AUTEF) → produção/ROM → embarque, meta de 95%;
  - exceções abertas por setor (PF-16) e avisos de paralisação ativos (PF-15);
  - filtros: período, cliente, mercado, espécie, produto, local, etapa;
  - exportação em planilha da lista de qualquer indicador, da lista de contratos e do detalhe do contrato.
- **Fora de escopo:** margem e resultado enquanto o parâmetro "margem liberada" estiver em "não"; painéis externos; envio automático de relatório.
- **Entradas e pré-condições:** parâmetros "contrato ativo", "marco de entrega por mercado", "faturamento conta como entrega", conversões e "indicador de 95%" (PF-01); permissões (PF-02); dados das PF-04 a PF-15; fila de exceções (PF-16); saúde das fontes (PF-17).
- **Saídas/artefatos:** `Index.tsx` com os indicadores; cálculo dos indicadores no servidor (a tela só exibe); listas clicáveis; exportação no servidor.
- **Dependências e responsáveis:** Champion constrói; a Direção confere os números com a amostra real (PF-20).
- **Risco e plano B:** se algum parâmetro não for aprovado até o aceite, o indicador fica "aguardando definição" com n e N separados; o aceite registra a ressalva com dono e prazo.
- **Rollback ou reversão:** ocultar um indicador por configuração; a exportação pode ser desligada por grupo.

## Regras de negócio na tela

1. Cada cartão mostra: valor, n/N, fórmula em linguagem simples (ex.: "contratos ativos com saldo calculado ÷ contratos ativos"), fonte e "atualizado em".
2. Clicar no n ou no N abre a lista exata que compõe o número; a contagem da lista é igual ao número do cartão.
3. Indicador que usa parâmetro com selo "premissa não aprovada" mostra "aguardando definição" no lugar do percentual, com o nome do parâmetro pendente.
4. Meta de rastreabilidade e cobertura: 95% (configurável), mostrada com o universo (ex.: contratos ativos internacionais) e o período do parâmetro; abaixo da meta, o cartão fica em destaque.
5. Dado ausente aparece como "sem dado", nunca como zero; estimado aparece rotulado "estimado" e separado do confirmado.
6. Totais são por unidade; m³ e peças nunca se somam; conversão só com tabela aprovada.
7. Contrato em rascunho ou cancelado não entra em indicador de ativo.
8. Filtros combinam entre si e valem para cartões, listas e exportação; o filtro aplicado aparece no arquivo exportado.
9. Botão "Exportar" só aparece para quem tem "exportar" na página; o servidor confere a mesma permissão.
10. Sem "ver valores financeiros", preço, valor, câmbio e custo não aparecem na tela nem no arquivo exportado (as colunas não existem no arquivo).
11. O arquivo exportado traz data e hora da geração, quem gerou e a versão dos parâmetros usados; a exportação fica registrada.
12. Usuário vê só os cartões das páginas que tem "ver".

## Fluxo e regras

1. O servidor calcula cada indicador com os parâmetros vigentes e guarda a versão usada.
2. A tela recebe valor, n, N, fórmula, fonte e "atualizado em"; não calcula nada sozinha.
3. O clique pede ao servidor a lista com o mesmo filtro e a mesma versão de parâmetro.
4. A exportação é gerada no servidor, com as colunas permitidas ao usuário, e baixada por requisição autenticada (sem credencial na URL).

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Amostra carregada, parâmetros aprovados | Cartões com n/N, fórmula e lista clicável | — |
| Limite | Itens em m³ e em peças | Dois totais separados | — |
| Regra | "Contrato ativo" não aprovado | "Aguardando definição" com n e N separados | Aprovar o parâmetro (PF-20) |
| Falha | Fonte com falha | Cartão com "atualizado em" antigo e aviso de fonte com falha | Ver PF-17 |
| Permissão | Usuário sem "ver valores financeiros" exporta | Arquivo sem colunas financeiras | — |

## Checklist de execução

- [ ] Cálculo dos indicadores no servidor com versão do parâmetro.
- [ ] Cartões com fórmula, n/N, fonte e "atualizado em".
- [ ] Listas clicáveis com contagem igual ao cartão.
- [ ] "Aguardando definição" e meta de 95% com universo e período.
- [ ] Filtros combinados.
- [ ] Exportação no servidor conforme "exportar" e "ver valores financeiros".

## Critérios de aceite

- [ ] **CA-PF-18-1:** cada cartão mostra fórmula, n/N, fonte e "atualizado em".
- [ ] **CA-PF-18-2:** o clique em qualquer cartão abre a lista que o compõe, e a contagem da lista é igual ao número do cartão.
- [ ] **CA-PF-18-3:** com um parâmetro do indicador em "premissa não aprovada", o cartão mostra "aguardando definição" e nenhum percentual.
- [ ] **CA-PF-18-4:** rastreabilidade e cobertura mostram a meta de 95% com o universo e o período do parâmetro.
- [ ] **CA-PF-18-5:** nenhum total soma unidades diferentes; dado ausente aparece como "sem dado".
- [ ] **CA-PF-18-6:** os filtros de período, cliente, mercado, espécie, produto, local e etapa mudam cartões e listas de forma coerente.
- [ ] **CA-PF-18-7:** usuário sem "exportar" não vê o botão, e a chamada direta ao servidor responde 403.
- [ ] **CA-PF-18-8:** usuário sem "ver valores financeiros" exporta um arquivo sem nenhuma coluna de preço, valor, câmbio ou custo.
- [ ] **CA-PF-18-9:** os números da amostra real conferem com consulta direta à base.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Abrir `/` e procurar fórmula, n/N clicável e exportação | Ausentes | Captura |
| GREEN | CA-PF-18-1 a -6 | Abrir com a amostra; clicar nos cartões; aplicar filtros; marcar um parâmetro como não aprovado em homologação | Conforme os critérios | Capturas |
| REFACTOR/REGRESSÃO | CA-PF-18-7 a -9 | Exportar com contas de grupos diferentes; consultar a base | 403, arquivo sem colunas financeiras, números iguais | Arquivos e consulta |

**Dados/fixtures:** contratos fictícios em m³ e em peças, um cancelado, um em rascunho, um sem dado de uma fonte; contas Leitor, Financeiro e Comercial.
**Caminhos de erro obrigatórios:** filtro sem resultado, N = 0 (mostrar "sem contratos no recorte", não 0%), parâmetro alterado durante a consulta, exportação grande.
**Evidência exigida:** capturas, arquivos exportados e consulta à base.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T18.1 | Calcular os indicadores do pacote no servidor com a versão do parâmetro e "aguardando definição" | Fábio Pimentel (Champion) | SPEC-PF-18 | Cálculo no servidor.<br>Sem percentual com premissa. | CA-PF-18-3, -4 e -5 | A fazer |
| PF-T18.2 | Montar os cartões da Visão Geral com fórmula, n/N, fonte, "atualizado em" e lista clicável | Fábio Pimentel (Champion) | SPEC-PF-18 | Contagem da lista = cartão. | CA-PF-18-1 e -2 | A fazer |
| PF-T18.3 | Aplicar os filtros combinados a cartões, listas e exportação | Fábio Pimentel (Champion) | SPEC-PF-18 | Sete filtros coerentes. | CA-PF-18-6 | A fazer |
| PF-T18.4 | Construir a exportação em planilha no servidor conforme "exportar" e "ver valores financeiros" | Fábio Pimentel (Champion) | SPEC-PF-18 | 403 sem permissão.<br>Colunas financeiras só com permissão. | CA-PF-18-7 e -8 | A fazer |
| PF-T18.5 | Conferir os números da Visão Geral com a amostra real | Direção Fortimber | SPEC-PF-18 | Planilha de conferência assinada. | CA-PF-18-9 | A fazer |

## Emendas

<!-- Append-only: mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| 01/12/2026 | Decisões da consultora em 01/12/2026 (tarde) | SPEC-PF-21, SPEC-PF-22, SPEC-PF-23 | Painel e indicadores no padrão da PF-23 |

**Emenda de 01/12/2026 (tarde):** O Painel e os indicadores seguem a SPEC-PF-23: indicadores coloridos com mini-gráfico e variação em relação ao período anterior, área suave para séries no tempo, lista de saldo por cliente e o "O que fazer agora" com menções (SPEC-PF-22) e responsável (SPEC-PF-21). As fórmulas, os filtros, a exportação e as regras de permissão não mudam. Ajusta a forma de verificar o CA-PF-18-1 e o CA-PF-18-2 (cada indicador colorido continua com fórmula, n/N, fonte e "atualizado em", e o clique abre a lista que o compõe).
