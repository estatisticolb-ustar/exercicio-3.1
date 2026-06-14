# Service Blueprint AS-IS
## Saque do FGTS por Demissão sem Justa Causa

**Aluno:** Liandro S Barcellos
**Disciplina:** IDP-TD 2026
**Data:** 2026-06-14

---

## Etapas da Jornada

| # | Etapa |
|---|-------|
| E1 | Comunicação da Demissão |
| E2 | Assinatura do TRCT |
| E3 | Habilitação do Saque (Caixa) |
| E4 | Acesso ao Canal de Saque |
| E5 | Autenticação de Identidade |
| E6 | Solicitação do Saque |
| E7 | Processamento e Crédito |

---

## Camada 1 — Evidências Físicas

Elementos tangíveis/digitais que o trabalhador vê ou recebe em cada etapa.

| E1 | E2 | E3 | E4 | E5 | E6 | E7 |
|----|----|----|----|----|----|----|
| Carta de demissão (facultativa) | TRCT impresso (2 vias) | Push notification condicional / ausência de comunicação | Tela inicial do App FGTS / Senha de fila na agência | Tela de biometria Gov.br / Balcão com atendente | Tela de confirmação / Comprovante impresso | Extrato bancário com crédito / Comprovante PDF no App |

---

## Camada 2 — Ações do Cliente (acima da Linha de Interação)

O que o trabalhador faz em cada etapa.

| E1 | E2 | E3 | E4 | E5 | E6 | E7 |
|----|----|----|----|----|----|----|
| Recebe comunicação verbal/escrita da demissão | Lê, confere verbas rescisórias e assina o TRCT | Aguarda liberação do saldo (passivo); verifica App ou liga para Caixa | Baixa/acessa App FGTS **ou** vai à agência/lotérica | Realiza biometria facial Gov.br (App) **ou** apresenta documentos (presencial) | Seleciona motivo "Demissão sem Justa Causa" e informa conta bancária | Aguarda crédito; confere extrato bancário |

---

## — LINHA DE INTERAÇÃO —

*(Separa as ações do cliente das ações do prestador de serviço visíveis ao cliente)*

---

## Camada 3 — Ações de Linha de Frente / Front-Stage (visíveis ao cliente)

O que o atendente ou sistema faz de forma visível ao trabalhador.

| E1 | E2 | E3 | E4 | E5 | E6 | E7 |
|----|----|----|----|----|----|----|
| — (empregador, não Caixa) | — (empregador) | App exibe alerta "Saldo disponível" (se notificação ativa) | App apresenta tela inicial com saldo disponível / Atendente chama o cliente pela senha | Sistema Gov.br valida biometria e retorna aprovação ao App / Atendente confere documentos fisicamente | App confirma solicitação com número de protocolo / Atendente processa no terminal e imprime comprovante | App exibe comprovante PDF / Banco credita o valor e app mostra extrato atualizado |

---

## — LINHA DE VISIBILIDADE —

*(Separa front-stage do back-stage — o cliente não vê o que está abaixo desta linha)*

---

## Camada 4 — Ações de Suporte / Back-Stage (invisíveis ao cliente)

O que acontece nos bastidores da Caixa e dos sistemas.

| E1 | E2 | E3 | E4 | E5 | E6 | E7 |
|----|----|----|----|----|----|----|
| Empregador registra S-2299 no eSocial; registra GRRF | Empregador deposita multa 40% via GRRF na conta FGTS vinculada | Sistema FGTS recebe S-2299 do eSocial; valida depósito da multa; atualiza status da conta para "disponível para saque" | Sistema Caixa verifica saldo disponível e modalidade de saque elegível | Plataforma Gov.br processa reconhecimento facial e retorna nível de autenticação ao App FGTS via API | Sistema FGTS registra solicitação de saque; reserva o saldo; enfileira para processamento | Batch noturno (~22h BRT): Caixa processa créditos; emite ordem de transferência via STR (Banco Central) para bancos destino; conciliação contábil interna |

---

## — LINHA DE INTERAÇÃO INTERNA —

*(Separa processos de suporte dos sistemas de infraestrutura e parceiros externos)*

---

## Camada 5 — Processos de Suporte / Infraestrutura

Sistemas, regulações e parceiros que sustentam o serviço.

| E1 | E2 | E3 | E4 | E5 | E6 | E7 |
|----|----|----|----|----|----|----|
| eSocial (MTE); SEFIP (legado) | Sistema FGTS / Conectividade Social | Sistema FGTS (validação automática); integração eSocial–Caixa | Infraestrutura do App (AWS/nuvem Caixa); Rede de agências; Terminal correspondente | API Gov.br (autenticação); SERPRO (biometria facial) | Sistema de Gestão FGTS (core bancário Caixa); Fila de processamento | STR (Banco Central); Sistemas de liquidação bancária; COAF (saques em espécie > R$ 10.000) |

---

## Fail Points (FP) Mapeados por Etapa

| Etapa | Fail Point | Descrição | Impacto |
|-------|-----------|-----------|---------|
| E1 | **FP-7** | TRCT com erros ou divergências de dados impede liberação automática | Alto |
| E2 | **FP-1** | Empregador não deposita multa de 40% ou deposita valor incorreto | Alto |
| E3 | **FP-2** | Empresa em SEFIP (não migrada ao eSocial) → atraso de 5–10 dias úteis na liberação | Médio |
| E3 | **FP-9** | Ausência de comunicação proativa ao trabalhador sem App ativo | Médio |
| E4 | **FP-4** | Fila de 30–60 min nas agências; deslocamento físico necessário | Médio |
| E5 | **FP-3** | Trabalhador sem Gov.br nível Ouro → saque bloqueado no canal digital | Alto |
| E6 | **FP-5** | Limite de R$ 3.000,00 nas lotéricas/TAC para saldos maiores | Médio |
| E7 | **FP-6** | Conta bancária informada incorretamente → atraso no estorno e reprocessamento | Médio |
| E7 | **FP-8** | Saque em espécie > R$ 10.000 → verificação COAF → demora adicional na agência | Baixo |

---

## Resumo dos Momentos de Espera (Waiting Moments)

| # | Espera | Duração típica | Controlado pelo |
|---|--------|---------------|-----------------|
| W1 | Empregador pagar verbas rescisórias e assinar TRCT | Até 10 dias corridos | Empregador (CLT Art. 477) |
| W2 | Caixa liberar o saldo após registro da demissão | 1–3 dias (eSocial) ou 5–10 dias (SEFIP) | Caixa / Empregador |
| W3 | Fila de atendimento presencial (se agência/lotérica) | 30–60 min | Caixa |
| W4 | Processamento batch noturno + crédito bancário | Até D+1 útil | Caixa / Banco do trabalhador |

**Melhor cenário (eSocial + App + Gov.br Ouro):** ~3 dias úteis do total.
**Pior cenário (SEFIP + agência + documentação incompleta):** ~3–4 semanas.

---

## Linhas do Blueprint — Definições

| Linha | Separação |
|-------|-----------|
| **Linha de Interação** | Cliente ↔ Prestador (contato direto) |
| **Linha de Visibilidade** | Front-stage visível ↔ Back-stage invisível ao cliente |
| **Linha de Interação Interna** | Back-stage da Caixa ↔ Sistemas e parceiros de infraestrutura |
