# Status do projeto

**Atualizado em:** 01/12/2026
**Fase atual:** pacote final — fases 2 a 5 entregues juntas (Emenda de 01/12/2026, escopo §16)
**Estado:** pacote liberado; construção em sequência pelas ondas 1 a 6, sem parar para liberação entre tasks.

## O que mudou em 01/12/2026

- As fases 2 a 5 passaram a ser um pacote único: 23 SPECs (PF-01 a PF-23) e 132 tasks em 6 ondas, em `04_fase-atual/`.
- O plano da Fase 2 de 19/10 foi substituído e arquivado em `05_entregas/fase-2-plano-19-10/`. O que já foi construído a partir dele continua valendo.
- Integrações deste pacote: Omie (vínculo por Projeto), Santos Brasil e Siscomex (LPCO e DU-E) com leitura automática, sempre com entrada manual e por planilha. SISFLORA, SysApp e Dolphin entram por planilha ou à mão. SISAP saiu deste pacote (01/12, tarde).
- Complemento de 01/12 (tarde): fluxo de trabalho com responsáveis, distribuição e checklists (PF-21), comentários com menções (PF-22), Contrato 360, Cliente 360 e painéis com indicadores (PF-23), e Configurações que criam parâmetros, listas e etapas.
- Regras de negócio, listas, prazos, campos e permissões passam a ser configuráveis pela tela.

## Situação do sistema (leitura do código em 01/12/2026, versão 0.0.131)

Já existe: login único com guarda de rota; lista, detalhe e hierarquia mãe → filhos; saldo por várias fontes; carga de planilha; leitura do Omie (coleta manual); fila de divergências; tela Fontes (só leitura); Visão Geral com dados reais; tela de UAT. O que falta está nas SPECs PF-01 a PF-20.

## Próximos passos

1. Onda 1 — Base configurável (PF-01 a PF-03).
2. Em paralelo, a Fortimber providencia os itens da tabela "O que a Fortimber providencia" em `04_fase-atual/fase.md` (campos do contrato, matriz de permissões, chave de acesso do Siscomex, login da Santos Brasil, projetos no Omie, planilhas-exemplo, amostra real).

## Onde parou

| Onda | Situação |
|---|---|
| 1 — Base configurável | A fazer |
| 2 — Contrato | A fazer |
| 3 — Produção, estoque e disponibilidade | A fazer |
| 4 — Documentação, exportação, embarque e faturamento | A fazer |
| 5 — Acompanhamento | A fazer |
| 6 — Segurança, limpeza e aceite | A fazer |

Nenhuma aprovação funcional ou liberação para produção é inferida pelo estado deste repositório.
