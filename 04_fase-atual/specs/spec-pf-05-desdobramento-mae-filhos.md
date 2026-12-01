# SPEC-PF-05 — Desdobramento mãe → filhos

**Fase:** 2 a 5 (pacote final) — Onda 2 (Contrato)
**Status:** planejada
**Dono:** Fábio Pimentel (Champion)
**Origem no escopo:** Escopo §4 (contrato mãe e execução por lote/embarque); §6 (saldo, tolerância, dado ausente nunca vira zero); §8 Fases 2 a 5; Emenda de 01/12/2026
**Degrau da solução:** extensão — reaproveita a hierarquia `contrato_mae_id`/`tipo_contrato`, `carregarFilhos` e `criarFilho`; a criação passa para uma rota no servidor, a tolerância sai do código (hoje 2% fixo) e cada filho nasce com o seu item de quantidade.

## Resultado observável

Na mãe, o botão **"Desdobrar"** cria um ou mais filhos de uma vez, cada um com m³, contêineres, prazo e preço herdados da mãe e editáveis. A mãe mostra contratado, desdobrado, a desdobrar, entregue e saldo, e muda sozinha para "Totalmente desdobrada" quando o que falta cabe na tolerância. Passar da tolerância exige aprovação da Direção com justificativa (ou é bloqueado, conforme o parâmetro). Mover volume entre filhos exige motivo e fica no histórico.

## Limites e dependências

- **Inclui:**
  - botão "Desdobrar" na mãe com grade de filhos (m³, contêineres, prazo, preço, medida) e soma ao vivo contra o que falta desdobrar;
  - rota no servidor que valida e cria todos os filhos da grade juntos (tudo ou nada), cada um com item de quantidade e etapa inicial Cadastrado;
  - código do filho gerado pelo sistema a partir do código da mãe;
  - herança de cliente, espécie, produto, mercado e certificação;
  - painel de quantidades na mãe e estados da mãe Aberta / Totalmente desdobrada;
  - pedido de aprovação de excedente de desdobramento;
  - "Mover volume" entre filhos da mesma mãe, com motivo;
  - parâmetro "acima da tolerância: exigir aprovação ou bloquear" (padrão: exigir aprovação), editável na Configurações da SPEC-PF-01.
- **Fora de escopo:** aditivo que muda herança, quantidade da mãe ou preço contratual, cancelamento de filho e encerramento da mãe (SPEC-PF-07); etapas do filho depois de Cadastrado (SPEC-PF-06); entrega física (produção, embarque) que alimenta o "entregue".
- **Entradas e pré-condições:** mãe cadastrada com item de quantidade (SPEC-PF-04), fora de rascunho, cancelamento e encerramento; tolerância de desdobramento e marco de entrega por mercado (SPEC-PF-01); permissões "criar", "editar" e "aprovar" em Contratos (SPEC-PF-02).
- **Saídas/artefatos:** rota de desdobramento e de mover volume; tela "Desdobrar"; painel de quantidades da mãe; pedidos de aprovação; registros de histórico.
- **Dependências e responsáveis:** depende da SPEC-PF-04. Carol (Comercial/Contratos) valida com mães reais; Direção Fortimber aprova excedentes.
- **Risco e plano B:** se um filho antigo não tiver quantidade, ele aparece como "quantidade não informada" e não entra na soma; a mãe mostra "desdobrado incompleto" em vez de um número errado.
- **Rollback ou reversão:** filho criado por engano é cancelado (SPEC-PF-07) e devolve o volume à mãe; nada é apagado.

## Regras de negócio na tela

1. Desdobrado = soma dos m³ dos filhos não cancelados. A desdobrar = contratado − desdobrado. Filho cancelado devolve o volume.
2. Entregue = soma das entregas dos filhos, pelo marco de entrega do mercado (padrão: internacional = Embarcado; nacional = Finalizado/entrega). Saldo = contratado − entregue. Entrega ausente fica "não informado", nunca zero.
3. Limite: soma dos filhos ≤ contratado × (1 + tolerância de desdobramento), padrão **2%**, configurável.
4. Acima do limite, com o parâmetro em "exigir aprovação" (padrão): a tela avisa "Passa X m³ da tolerância. Precisa da aprovação da Direção." e pede justificativa (mín. 10 caracteres); os filhos só são criados quando alguém com "aprovar" em Contratos aprova. Com o parâmetro em "bloquear": "Passa X m³ da tolerância. Ajuste os volumes."
5. A mãe fica **"Totalmente desdobrada"** quando a desdobrar ≤ contratado × tolerância; volta para **"Aberta"** se um filho for cancelado ou tiver volume reduzido.
6. m³ de cada filho > 0; vazio não vira zero. Prazo do filho ≤ prazo da mãe; prazo depois do da mãe pede confirmação e fica marcado "prazo além da mãe".
7. Filho herda cliente, espécie, produto, mercado e certificação; esses campos aparecem travados com "herdado da mãe — mudar só por aditivo".
8. Contêineres, prazo e preço vêm da mãe (preço por m³; contêineres proporcionais, arredondados) e são editáveis; preço só aparece para quem tem "ver dados de preço".
9. Código do filho gerado pelo sistema (código da mãe + medida + sequência); não é digitado.
10. "Mover volume": escolhe filho de origem, filho de destino e m³; motivo obrigatório; a soma da mãe não muda; filho de origem não fica com m³ ≤ 0 nem abaixo do já entregue.
11. Não se desdobra mãe em rascunho, cancelada ou encerrada.
12. Autor e data de cada criação, aprovação e movimento são gravados pelo servidor.

## Fluxo e regras

1. Usuário com "criar" em Contratos clica "Desdobrar" na mãe e preenche a grade (uma linha por filho).
2. A tela mostra a soma e o que sobra; o servidor recalcula com a tolerância vigente e grava a versão do parâmetro usada.
3. Dentro do limite: cria os filhos, seus itens e o histórico numa só operação.
4. Acima do limite: cria o pedido de aprovação com a grade e a justificativa; quem aprova vê o excedente e aprova ou recusa com motivo; aprovado, os filhos são criados como no passo 3.
5. O painel da mãe e o estado Aberta/Totalmente desdobrada são recalculados a cada criação, mudança de volume ou cancelamento de filho.

| Cenário | Dado/condição | Resultado esperado | Caminho de erro/recuperação |
|---|---|---|---|
| Principal | Mãe 320 m³; grade com 16 filhos de 20 m³ | 16 filhos criados; a desdobrar 0; mãe "Totalmente desdobrada" | — |
| Limite | Filhos somando 326 m³ com tolerância 2% (limite 326,4) | Criados sem aprovação | — |
| Regra | Filhos somando 330 m³, parâmetro "exigir aprovação" | Pedido de aprovação; nenhum filho criado ainda | Direção aprova ou recusa com motivo |
| Regra | Mover 5 m³ do filho A para o B sem motivo | Recusado | Informar motivo |
| Falha | Erro ao criar o 9º filho da grade | Nenhum filho da grade criado; mensagem com o motivo | Corrigir e repetir |
| Permissão | Usuário de Produção chama a rota de desdobrar ou aprova excedente | 403 | Comercial desdobra; Direção aprova |

## Checklist de execução

- [ ] Rota de desdobramento no servidor (tudo ou nada) com item por filho e autor do servidor.
- [ ] Tolerância e comportamento acima dela lidos da configuração, com versão gravada.
- [ ] Tela "Desdobrar" com grade, herança travada e soma ao vivo.
- [ ] Painel de quantidades e estados da mãe.
- [ ] Pedido de aprovação de excedente.
- [ ] "Mover volume" com motivo e histórico.

## Critérios de aceite

- [ ] **CA-PF-05-1:** desdobrar pela tela cria todos os filhos da grade com item de quantidade, código gerado, etapa Cadastrado e herança da mãe.
- [ ] **CA-PF-05-2:** falha em qualquer filho da grade não deixa nenhum filho criado.
- [ ] **CA-PF-05-3:** soma até contratado × (1 + tolerância) é aceita; acima, com "exigir aprovação", nenhum filho é criado até a aprovação; com "bloquear", é recusada.
- [ ] **CA-PF-05-4:** a mãe mostra contratado, desdobrado, a desdobrar, entregue e saldo; filho cancelado devolve o volume; entrega ausente aparece como "não informado".
- [ ] **CA-PF-05-5:** a mãe passa a "Totalmente desdobrada" quando a desdobrar ≤ tolerância e volta a "Aberta" quando um filho é cancelado.
- [ ] **CA-PF-05-6:** cliente, espécie, produto, mercado e certificação do filho não mudam pela tela nem pela API sem aditivo.
- [ ] **CA-PF-05-7:** mover volume sem motivo é recusado; com motivo, o histórico dos dois filhos mostra antes, depois, motivo, autor do servidor e data, e a soma da mãe não muda.
- [ ] **CA-PF-05-8:** usuário sem "criar" em Contratos recebe 403 ao desdobrar; sem "aprovar", 403 ao aprovar excedente.

## TDD da SPEC

Prova por cenário demonstrado; registro de testes automatizados não exigido.

| Etapa | Prova | Comando/ação | Resultado esperado | Evidência |
|---|---|---|---|---|
| RED | Estado atual | Criar filho pela tela e abrir o detalhe | Filho sem item, sem cliente e com mercado fixo; tolerância fixa no código | Captura e trecho do código |
| GREEN | CA-PF-05-1 a -7 | Desdobrar mães de teste dentro, no limite e acima da tolerância; falha simulada; cancelar filho; mover volume | Conforme os critérios | Capturas e respostas da API |
| REFACTOR/REGRESSÃO | CA-PF-05-8 | Repetir com Produção e Leitor; abrir mães antigas | 403; mães antigas com painel correto | Respostas da API e capturas |

**Dados/fixtures:** três mães de teste (320 m³ internacional, 100 m³ nacional, uma com filhos antigos sem quantidade).
**Caminhos de erro obrigatórios:** soma acima da tolerância nos dois modos, m³ vazio ou zero, prazo depois da mãe, falha no meio da grade, mãe em rascunho, mover deixando filho abaixo do entregue.
**Evidência exigida:** capturas do painel antes/depois; extrato do histórico; respostas da API.

## Tasks vinculadas

| ID | Task | Dono | SPEC | Checklist/aceite | Recorte da prova | Status |
|---|---|---|---|---|---|---|
| PF-T05.1 | Criar a rota de desdobramento no servidor que valida a tolerância vigente e cria os filhos com item, código e herança numa só operação | Fábio Pimentel (Champion) | SPEC-PF-05 | Tudo ou nada.<br>Tolerância da configuração.<br>Herança travada. | CA-PF-05-1, -2, -3 e -6 | A fazer |
| PF-T05.2 | Construir a tela "Desdobrar" com grade, soma ao vivo e o painel de quantidades e estados da mãe | Fábio Pimentel (Champion) | SPEC-PF-05 | Grade com herança e edição.<br>Painel e estados recalculados. | CA-PF-05-4 e -5 | A fazer |
| PF-T05.3 | Criar o pedido de aprovação de excedente com justificativa e a decisão da Direção | Fábio Pimentel (Champion) | SPEC-PF-05 | Filhos só após aprovação.<br>Modo "bloquear" recusa. | CA-PF-05-3 e -8 | A fazer |
| PF-T05.4 | Criar "Mover volume" entre filhos com motivo e histórico | Fábio Pimentel (Champion) | SPEC-PF-05 | Motivo obrigatório.<br>Soma da mãe inalterada. | CA-PF-05-7 | A fazer |
| PF-T05.5 | Desdobrar mães reais em homologação e conferir o painel com a planilha atual | Carol (Comercial/Contratos) | SPEC-PF-05 | Painel igual à planilha ou diferença explicada. | CA-PF-05-1, -4 e -5 | A fazer |

## Emendas

<!-- Append-only (D19): mudanças aprovadas depois da geração. A história não é reescrita. -->

| Data | Origem do sinal | Micro-spec/task | Motivo |
|---|---|---|---|
| | | | |
