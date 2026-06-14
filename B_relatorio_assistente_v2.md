# Relatório de Deep Research v2 — Operação AS-IS do Serviço (revisado)

**Aluno:** Liandro S Barcellos
**Disciplina:** IDP-TD 2026
**Serviço analisado:** Saque do FGTS por Demissão sem Justa Causa (multicanal — App / Site / Agência / TAC)
**Data:** 2026-06-14
**Versão:** v2 — revisado após auditoria v1

---

## 1. Alterações em Relação à v1

Esta versão corrige cinco inconsistências identificadas pela auditoria:
- Prazo de liberação diferenciado entre empresas eSocial e SEFIP
- Atualização sobre fim da homologação sindical obrigatória (Lei 13.467/2017)
- Inclusão do fluxo de exceção para multa não depositada
- Adição do canal TAC / Banco24Horas
- Detalhamento do processo de autenticação Gov.br / biometria facial no App
- Inclusão de evidências físicas por etapa (comprovantes, push, e-mails)

---

## 2. Visão Geral do Serviço

O saque do FGTS por demissão sem justa causa é um direito garantido pela **Lei 8.036/1990, Art. 20, inciso I**. O trabalhador faz jus ao saldo total da conta vinculada mais a multa rescisória de **40% calculada sobre todos os depósitos feitos pelo empregador** durante o contrato (Art. 18, §1º). A Caixa Econômica Federal é o agente operador exclusivo do FGTS e responsável pela operação do saque.

---

## 3. Atores Envolvidos (revisado)

| Ator | Papel |
|------|-------|
| Trabalhador | Beneficiário; inicia a solicitação de saque |
| Empregador | Registra demissão no eSocial, deposita multa de 40% e entrega TRCT |
| Caixa Econômica Federal | Agente operador; processa liberação e pagamento |
| Ministério do Trabalho e Emprego | Gestão do eSocial; fiscalização de rescisões |
| Gov.br (plataforma digital federal) | Autenticação de identidade para canais digitais |
| Correspondente bancário (Lotérica) | Canal alternativo presencial (limite R$ 3.000/operação) |
| Rede Banco24Horas / TAC Caixa | Canal alternativo para saques de menor valor |
| Sistema eSocial / SEFIP | Infraestrutura de TI para comunicação de eventos trabalhistas |

> **Nota:** Desde a Lei nº 13.467/2017 (Reforma Trabalhista), a **homologação sindical obrigatória** para rescisões de contratos com mais de 1 ano foi extinta. A rescisão pode ser realizada diretamente entre empregador e empregado, sem necessidade de assistência do sindicato ou do MTE (salvo convenção coletiva específica).

---

## 4. Fluxo Operacional Atual AS-IS

### Fase 1 — Rescisão do Contrato de Trabalho

| Passo | Responsável | Ação | Evidência Física |
|-------|-------------|------|-----------------|
| 1 | Empregador | Comunica a demissão sem justa causa ao trabalhador | Carta de demissão (opcional) |
| 2 | Empregador | Registra o evento **S-2299 (Desligamento)** no eSocial | Protocolo eSocial |
| 3 | Empregador | Calcula e deposita a **multa de 40%** via SEFIP/Conectividade Social | Guia GRRF quitada |
| 4 | Empregador | Paga verbas rescisórias até o **10º dia corrido** da demissão | Recibo de pagamento / TRCT |
| 5 | Empregador + Trabalhador | Assinam o **TRCT** em 2 vias | TRCT assinado |

> Prazo para verbas rescisórias: **Art. 477, §6º da CLT** — até o 1º dia útil após o término do aviso prévio, ou 10 dias corridos se não houver aviso prévio trabalhado.

### Fase 2 — Habilitação do Saque pela Caixa

| Passo | Sistema/Ator | Ação | Prazo |
|-------|-------------|------|-------|
| 6 | eSocial → Caixa | Caixa recebe automaticamente o evento S-2299 | Imediato (D+0 ou D+1) |
| 7 | Sistema FGTS | Valida depósito da multa de 40% na conta vinculada | Automático |
| 8a | **eSocial** (empresa migrada) | Saldo liberado para saque após confirmação da multa | **1 a 3 dias úteis** |
| 8b | **SEFIP** (empresa não migrada) | Saldo liberado após processamento batch mensal do SEFIP | **5 a 10 dias úteis** |
| 9 | App FGTS / Sistema Caixa | Push notification ou alerta na tela inicial informando disponibilidade | Push/SMS ao trabalhador |

### Fase 3 — Solicitação e Pagamento do Saque

#### Canal A — App FGTS (canal digital preferencial)

| Passo | Ação | Evidência / Ponto de Contato |
|-------|------|------------------------------|
| 10 | Trabalhador acessa App FGTS (iOS/Android) | Tela de login |
| 11 | Autentica com CPF + senha Gov.br ou cria conta com **biometria facial** | Selfie capturada pelo Gov.br; token de sessão |
| 12 | Acessa "Meu FGTS" → "Saques" → seleciona motivo "Demissão sem Justa Causa" | Tela de motivo de saque |
| 13 | Informa conta bancária para crédito (PIX, TED ou conta Caixa) | Tela de dados bancários |
| 14 | Confirma solicitação e recebe protocolo | Número de protocolo; push de confirmação |
| 15 | Sistema FGTS processa o crédito (batch noturno) | — |
| 16 | Valor creditado na conta do trabalhador | Extrato bancário; push de crédito |
| 17 | Comprovante disponível no App | PDF de comprovante no app |

#### Canal B — Agência Caixa (presencial)

| Passo | Ação | Evidência |
|-------|------|-----------|
| 10 | Trabalhador comparece com documentos (RG/CNH, CPF, TRCT, CTPS) | — |
| 11 | Retira senha; aguarda chamada (tempo médio: 30–60 min) | Senha impressa |
| 12 | Atendente valida documentos e consulta sistema FGTS | — |
| 13 | Processa saque (crédito em conta ou saque em espécie*) | Comprovante impresso |

> *Saque em espécie limitado à disponibilidade de caixa da agência; valores altos podem exigir agendamento prévio.

#### Canal C — Correspondente Bancário (Lotérica)

| Passo | Ação | Limitações |
|-------|------|-----------|
| 10 | Trabalhador apresenta documentos no balcão | — |
| 11 | Atendente processa via terminal de correspondente | Limite: R$ 3.000,00/operação |
| 12 | Saque em espécie ou crédito em conta Caixa | Comprovante impresso |

#### Canal D — TAC / Banco24Horas

| Passo | Ação | Limitações |
|-------|------|-----------|
| 10 | Trabalhador insere cartão Caixa ou cartão cidadão no terminal | Exige cartão físico |
| 11 | Seleciona opção FGTS → Saque-Rescisão | Disponível em terminais habilitados |
| 12 | Confirma valor e recebe em espécie | Limite de saque: conforme rede (geralmente R$ 1.500–3.000/operação) |

---

## 5. Fluxo de Exceção — Multa Não Depositada

Quando o empregador **não deposita a multa de 40%** ou deposita valor incorreto, o saldo base pode ser sacado (se disponível), mas o trabalhador não recebe a multa. Nesse caso:

1. **Tentativa amigável:** Notificar o empregador por escrito exigindo o depósito.
2. **Denúncia no MTE:** Registrar reclamação no Portal Gov.br → Emprego → Fiscalização do Trabalho.
3. **Reclamação trabalhista:** Ajuizar ação na Vara do Trabalho competente para cobrança da multa + juros + correção.
4. **Execução judicial:** Se houver sentença favorável, a penhora dos valores devidos pode ser redirecionada para a conta FGTS do trabalhador.

> O trabalhador pode sacar o **saldo principal** mesmo sem a multa — os dois valores são independentes no sistema FGTS.

---

## 6. Autenticação Digital — Gov.br e Biometria (novo)

O canal digital (App FGTS) exige autenticação via **plataforma Gov.br**, que classifica os usuários em três níveis:

| Nível | Requisito | Funcionalidades liberadas |
|-------|-----------|--------------------------|
| Bronze | CPF + e-mail/telefone | Consulta de saldo apenas |
| Prata | Validação com banco parceiro ou biometria parcial | Saques de menor valor |
| Ouro | Reconhecimento facial (biometria) via câmera do celular | Saques sem limite* |

> *Sujeito ao saldo disponível. Trabalhadores sem conta Gov.br nível Ouro podem ter o saque bloqueado no canal digital e precisam ir à agência.

Este é um dos **principais pontos de abandono** do fluxo digital: a exigência de biometria facial afasta trabalhadores com dispositivos sem câmera frontal, idosos ou com baixo letramento digital.

---

## 7. Evidências Físicas por Etapa (síntese)

| Etapa | Evidência Física / Digital |
|-------|---------------------------|
| Rescisão | TRCT assinado, carta de demissão, guia GRRF, protocolo eSocial |
| Habilitação | Push notification / SMS "Seu FGTS está disponível" |
| Autenticação | Selfie biométrica (Gov.br), número de protocolo de acesso |
| Solicitação | Tela de confirmação, número de protocolo de saque |
| Processamento | E-mail de confirmação de solicitação (nem sempre enviado) |
| Crédito | Extrato bancário, push de crédito, comprovante PDF no App |

---

## 8. Fail Points Identificados (atualizado)

| # | Fail Point | Fase | Impacto |
|---|-----------|------|---------|
| 1 | Empregador não deposita multa de 40% | Rescisão | Alto — trabalhador perde parte do direito |
| 2 | Divergência eSocial × SEFIP (empresa não migrada) | Habilitação | Médio — atraso de 5–10 dias úteis |
| 3 | Trabalhador sem conta Gov.br nível Ouro | Autenticação digital | Alto — impossibilita saque pelo App |
| 4 | Fila nas agências (30–60 min de espera) | Solicitação presencial | Médio — experiência ruim, deslocamento |
| 5 | Limite de R$ 3.000,00 nas lotéricas/TAC | Saque | Médio — obriga visita à agência para saldos altos |
| 6 | Conta bancária informada incorretamente | Pagamento | Médio — atraso de vários dias para estorno e reprocessamento |
| 7 | TRCT com erro/divergência de dados | Rescisão | Alto — impede liberação automática pelo sistema |

---

## 9. Base Legal e Normativa

- Lei nº 8.036/1990 (Arts. 18, 20, 23)
- Decreto nº 99.684/1990
- CLT, Arts. 477 e 478
- Lei nº 13.467/2017 (Reforma Trabalhista — extinção da homologação sindical obrigatória)
- Circular CEF nº 860/2019
- Manual de Operação do FGTS — Caixa Econômica Federal
- Portaria MTE sobre eSocial (evento S-2299)

---

## 10. Fontes

- fgts.caixa.gov.br (portal oficial FGTS)
- caixa.gov.br (informações sobre canais de saque)
- gov.br/trabalho-e-previdencia (MTE — cartilha de rescisão)
- esocial.gov.br (documentação do evento S-2299)
- Lei nº 8.036/1990 — planalto.gov.br
- Lei nº 13.467/2017 — planalto.gov.br
