# Relatório de Deep Research v3 — Operação AS-IS do Serviço (versão final)

**Aluno:** Liandro S Barcellos
**Disciplina:** IDP-TD 2026
**Serviço analisado:** Saque do FGTS por Demissão sem Justa Causa (multicanal)
**Data:** 2026-06-14
**Versão:** v3 — versão final após auditoria v2

---

## 1. Alterações em Relação à v2

Esta versão incorpora as correções de alta e média prioridade da auditoria v2:
- Tabela de níveis Gov.br corrigida (Prata não autoriza saque)
- Notificação push qualificada como condicional, não universal
- Prazo prescricional de 2 anos adicionado ao fluxo de exceção
- Horário de corte do batch noturno (~22h BRT) especificado
- Obrigação COAF para saques em espécie acima de R$ 10.000,00 incluída
- Nota sobre acessibilidade digital e exclusão adicionada

---

## 2. Visão Geral do Serviço

O saque do FGTS por demissão sem justa causa é direito garantido pela **Lei 8.036/1990, Art. 20, inciso I**. O trabalhador recebe o saldo integral da conta vinculada mais a **multa rescisória de 40%** calculada sobre todos os depósitos realizados pelo empregador (Art. 18, §1º). A Caixa Econômica Federal é a agente operadora exclusiva.

O serviço é o tipo de saque FGTS mais frequente no Brasil, com aproximadamente 15 milhões de operações por ano (Relatório Anual FGTS 2023 — Caixa Econômica Federal). O canal digital (App FGTS) concentra mais de 60% das solicitações.

---

## 3. Atores Envolvidos

| Ator | Papel |
|------|-------|
| Trabalhador | Beneficiário; inicia solicitação de saque após rescisão |
| Empregador | Registra demissão no eSocial; deposita multa de 40%; entrega TRCT |
| Caixa Econômica Federal | Agente operador; processa liberação e crédito do saque |
| Ministério do Trabalho e Emprego | Gestiona eSocial; fiscaliza rescisões |
| Gov.br (plataforma federal) | Autenticação digital de identidade para canais online |
| Correspondente bancário (Lotérica) | Canal alternativo presencial (limite R$ 3.000/operação) |
| TAC Caixa / Banco24Horas | Canal alternativo para saques de menor valor com cartão |
| eSocial / SEFIP | Sistemas de TI para registro de eventos trabalhistas |

> **Nota pós-Reforma Trabalhista (Lei 13.467/2017):** A homologação sindical obrigatória para rescisões de contratos com mais de 1 ano foi extinta. A rescisão pode ser feita diretamente entre empregador e empregado.

---

## 4. Fluxo Operacional AS-IS

### Fase 1 — Rescisão do Contrato

| Passo | Responsável | Ação | Evidência Física |
|-------|-------------|------|-----------------|
| 1 | Empregador | Comunica demissão ao trabalhador | Carta de demissão (facultativa) |
| 2 | Empregador | Registra evento **S-2299** no eSocial | Protocolo eSocial |
| 3 | Empregador | Deposita multa de 40% via SEFIP/Conectividade Social | Guia GRRF quitada |
| 4 | Empregador | Paga verbas rescisórias até o 10º dia corrido | Recibo de pagamento |
| 5 | Empregador + Trabalhador | Assinam TRCT em 2 vias | TRCT assinado (2 vias) |

### Fase 2 — Habilitação do Saque pela Caixa

| Passo | Sistema/Ator | Ação | Prazo |
|-------|-------------|------|-------|
| 6 | eSocial → Caixa | Caixa recebe S-2299 automaticamente | D+0 a D+1 |
| 7 | Sistema FGTS | Valida depósito da multa de 40% | Automático |
| 8a | **Empresas eSocial** | Saldo liberado após confirmação da multa | **1–3 dias úteis** |
| 8b | **Empresas SEFIP** (não migradas) | Saldo liberado no próximo processamento batch | **5–10 dias úteis** |
| 9 | App FGTS | Push notification **condicional** (apenas se App instalado e notificações habilitadas) | Após liberação |

> **Importante:** Para a maioria dos trabalhadores sem o App ativo, **não há comunicação proativa**. O trabalhador precisa consultar ativamente o saldo pelo App, site ou agência.

### Fase 3 — Solicitação e Pagamento

#### Canal A — App FGTS (preferencial)

| Passo | Ação | Evidência |
|-------|------|-----------|
| 10 | Acessa App FGTS (iOS/Android) | Tela de login |
| 11 | Autentica via Gov.br nível **Ouro** (biometria facial obrigatória para saque) | Selfie capturada pelo Gov.br |
| 12 | "Meu FGTS" → "Saques" → motivo "Demissão sem Justa Causa" | Tela de seleção |
| 13 | Informa conta para crédito (PIX / TED / conta Caixa) | Tela de dados bancários |
| 14 | Confirma e recebe protocolo | Número de protocolo; push de confirmação |
| 15 | Processamento no **batch noturno** (corte ~22h BRT; após corte → D+1) | — |
| 16 | Crédito na conta do trabalhador | Extrato bancário; push de crédito |
| 17 | Comprovante disponível em PDF no App | Comprovante digital |

#### Canal B — Agência Caixa (presencial)

| Passo | Ação | Observação |
|-------|------|-----------|
| 10 | Comparece com RG/CNH, CPF, TRCT, CTPS | — |
| 11 | Retira senha; aguarda (média: 30–60 min) | Senha impressa |
| 12 | Atendente valida documentos e consulta sistema | — |
| 13 | Processa saque; crédito em conta ou espécie | Comprovante impresso |

> Saques em espécie acima de **R$ 10.000,00** são comunicados ao **COAF** (Lei 9.613/1998), podendo exigir documentação adicional e gerar demora no atendimento.

#### Canal C — Correspondente Bancário (Lotérica)

Limite de **R$ 3.000,00 por operação**. Apresentar RG/CNH, CPF e TRCT. Comprovante impresso emitido na hora.

#### Canal D — TAC Caixa / Banco24Horas

Exige cartão Caixa ou Cartão Cidadão. Limite de saque conforme rede (geralmente R$ 1.500–3.000/operação). Disponível apenas em terminais habilitados para FGTS.

---

## 5. Autenticação Gov.br — Níveis e Funcionalidades (corrigido)

| Nível | Como obter | Funcionalidades no App FGTS |
|-------|-----------|----------------------------|
| **Bronze** | Cadastro com CPF e e-mail/telefone | Consulta de saldo |
| **Prata** | Validação por banco parceiro ou CNH digital | Extrato, simulações, informações gerais |
| **Ouro** | Reconhecimento facial (biometria) por câmera do celular | **Autorização de saques (qualquer valor)** |

> Trabalhadores sem Gov.br nível Ouro não conseguem solicitar saques pelo App. Precisam ir à agência ou correspondente.

---

## 6. Fluxo de Exceção — Multa de 40% Não Depositada

1. Trabalhador verifica que o saldo FGTS não inclui a multa (consulta pelo App ou extrato na agência)
2. Notifica o empregador por escrito exigindo o depósito (registro de data)
3. Se não resolvido: registra denúncia no **Portal Gov.br → Emprego → Fiscalização do Trabalho**
4. Ajuíza **reclamação trabalhista** na Vara do Trabalho competente

> **ATENÇÃO — Prazo prescricional:** O trabalhador tem até **2 anos após a extinção do contrato** para ajuizar reclamação trabalhista (CF/88, Art. 7º, XXIX). Após esse prazo, perde o direito à cobrança judicial da multa.

> O saldo **principal** do FGTS pode ser sacado normalmente, independentemente da situação da multa.

---

## 7. Fail Points Identificados (versão final)

| # | Fail Point | Fase | Impacto |
|---|-----------|------|---------|
| FP-1 | Empregador não deposita multa de 40% | Rescisão | Alto |
| FP-2 | Empresa não migrada para eSocial → atraso de 5–10 dias | Habilitação | Médio |
| FP-3 | Trabalhador sem Gov.br nível Ouro → saque bloqueado no App | Autenticação | Alto |
| FP-4 | Fila de 30–60 min nas agências | Atendimento presencial | Médio |
| FP-5 | Limite R$ 3.000,00 nas lotéricas/TAC para saldos altos | Saque | Médio |
| FP-6 | Conta bancária informada incorretamente → atraso para estorno | Pagamento | Médio |
| FP-7 | TRCT com erros → impede liberação automática | Rescisão | Alto |
| FP-8 | Saque em espécie > R$ 10.000 → verificação COAF | Pagamento agência | Baixo |
| FP-9 | Ausência de comunicação proativa ao trabalhador sem App ativo | Habilitação | Médio |

---

## 8. Nota sobre Acessibilidade e Exclusão Digital

O canal preferencial (App FGTS) exige smartphone com câmera frontal, acesso à internet e capacidade de realizar biometria facial pelo Gov.br. Trabalhadores de baixa renda, idosos ou residentes em áreas rurais com conectividade limitada são desproporcionalmente afetados. Nesses casos, o único caminho é a agência física ou a lotérica, com limitações de valor e tempo de espera.

---

## 9. Evidências Físicas por Etapa (síntese)

| Etapa | Evidência Física / Digital |
|-------|---------------------------|
| Rescisão | TRCT (2 vias), carta de demissão, guia GRRF, protocolo eSocial |
| Habilitação | Push/SMS condicional "FGTS disponível para saque" |
| Autenticação | Selfie biométrica Gov.br, protocolo de sessão |
| Solicitação | Número de protocolo de saque, tela de confirmação |
| Processamento | Fila do batch noturno (invisível ao usuário) |
| Crédito | Extrato bancário, push de crédito, comprovante PDF no App |

---

## 10. Base Legal e Normativa

- Lei nº 8.036/1990 (Arts. 18, 20, 23)
- Decreto nº 99.684/1990
- CLT, Arts. 477 e 478
- CF/88, Art. 7º, XXIX (prazo prescricional trabalhista)
- Lei nº 13.467/2017 (Reforma Trabalhista)
- Lei nº 9.613/1998 e Resolução COAF (saques em espécie)
- Circular CEF nº 860/2019
- Portaria MTE — eSocial (evento S-2299)

---

## 11. Fontes

- fgts.caixa.gov.br
- caixa.gov.br
- gov.br/trabalho-e-previdencia
- esocial.gov.br (leiaute S-2299)
- planalto.gov.br (Lei 8.036/1990; Lei 13.467/2017; CF/88)
- Relatório Anual FGTS 2023 — Caixa Econômica Federal
