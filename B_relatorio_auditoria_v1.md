# Relatório de Auditoria v1 — Revisão Adversarial

**Papel:** Assistente 2 (Auditor)
**Documento auditado:** B_relatorio_assistente_v1.md
**Serviço analisado:** Saque do FGTS por Demissão sem Justa Causa
**Data da auditoria:** 2026-06-14

---

## Avaliação Geral

O relatório v1 apresenta uma estrutura sólida e abrange os elementos essenciais do serviço. Identifica corretamente os principais atores, o fluxo geral e os pontos de falha mais evidentes. Contudo, há lacunas relevantes que comprometem a completude da pesquisa AS-IS, especialmente no que diz respeito à **experiência real do usuário**, à **integração entre sistemas** e à **profundidade do back-office**.

---

## Inconsistências e Erros Identificados

### 1. Prazo de Liberação — Informação Imprecisa

**Problema:** O relatório afirma que o saldo é liberado em "5 a 10 dias úteis após a homologação da rescisão". Na prática operacional atual, com a integração eSocial, a Caixa recebe a Comunicação de Dispensa (CD) em tempo real ou em até **1 dia útil** após o registro do evento S-2299 no eSocial. O prazo de "5 a 10 dias úteis" refere-se ao processamento dos **depósitos antigos via SEFIP** (empresas não migradas) ou ao período de **quarentena de segurança** que a Caixa aplica internamente. O relatório não faz essa distinção.

**Recomendação:** Separar o prazo para empresas eSocial (praticamente imediato após depósito da multa) vs. empresas ainda em SEFIP.

### 2. Processo de Homologação Sindical — Desatualizado

**Problema:** O v1 menciona "Sindicato (quando aplicável)" mas não explica que, desde a **Reforma Trabalhista (Lei nº 13.467/2017)**, a homologação sindical para contratos com mais de 1 ano foi **abolida** — a rescisão pode ser feita diretamente na empresa ou no MTE. A presença do sindicato é hoje opcional/facultativa. Manter essa informação sem a ressalva legal é enganoso.

**Recomendação:** Remover ou corrigir a referência ao sindicato, deixando claro o regime pós-2017.

### 3. Ausência do Fluxo de Falha — Multa Não Depositada

**Problema:** O relatório lista "demora no depósito da multa" como ponto de atrito, mas **não descreve o fluxo alternativo** que o trabalhador deve seguir quando o empregador não deposita a multa. O trabalhador precisa: (a) notificar o empregador formalmente, (b) ajuizar reclamação trabalhista ou (c) registrar denúncia no MTE — mas esses caminhos estão ausentes do fluxo documentado.

**Recomendação:** Incluir fluxo de exceção para "multa não depositada", com os passos concretos disponíveis ao trabalhador.

### 4. Canal Banco24Horas / Terminais de Autoatendimento — Omitido

**Problema:** O relatório descreve três canais (App, Agência, Lotérica), mas omite o **terminal de autoatendimento Caixa (TAC)** e os **caixas eletrônicos da rede Banco24Horas**, que também permitem saques FGTS em determinadas condições (saldo até limite do canal). Este é um canal relevante, especialmente em municípios sem agência Caixa.

**Recomendação:** Incluir TAC/Banco24Horas como quarto canal de atendimento.

### 5. Verificação de Identidade no Canal Digital — Subestimada

**Problema:** O v1 menciona "senha cadastrada (ou cria conta pela primeira vez)" sem detalhar que o App FGTS exige **validação biométrica (reconhecimento facial)** via Gov.br para criar conta e realizar saques acima de determinado valor. Esse passo é um dos principais pontos de abandono do fluxo digital.

**Recomendação:** Detalhar o processo de autenticação Gov.br + biometria facial e seu impacto na jornada.

### 6. Volume e Escala — Fonte não verificável

**Problema:** O relatório cita "aproximadamente 15 milhões de saques-rescisão em 2023" e "60% via canal digital", mas não aponta a página ou seção específica do Relatório Anual FGTS 2023. Números sem fonte precisa não passam pela rubrica de verificabilidade do exercício.

**Recomendação:** Indicar fonte exata (URL ou nome do documento + seção/tabela) para todos os dados quantitativos.

---

## Lacunas Estruturais

| Elemento ausente | Impacto no Blueprint AS-IS |
|---|---|
| Linha de visibilidade (back-stage da Caixa) | Sem descrição do que acontece nos sistemas internos Caixa após a solicitação |
| Evidências físicas por etapa | Nenhuma menção a comprovantes emitidos, SMS/push notifications, e-mails de confirmação |
| Tempo de espera por etapa | Apenas prazo total; falta tempo de cada subetapa (ex: tempo de fila no app, tempo de processamento) |
| Tratamento de dados pessoais (LGPD) | Não menciona coleta de biometria e implicações LGPD |
| Fluxo de cancelamento/reversão de saque | Não documentado |

---

## Pontos Positivos Mantidos

- Estrutura em fases (1, 2, 3) é adequada para o blueprint
- Tabela de prazos críticos é útil e bem organizada
- Identificação dos 6 fail points é pertinente, mesmo que incompleta
- Base legal está correta e relevante

---

## Recomendações Prioritárias para v2

1. Corrigir o prazo de liberação diferenciando eSocial vs. SEFIP
2. Remover/corrigir referência à homologação sindical (pós-Reforma 2017)
3. Adicionar fluxo de exceção para multa não depositada
4. Incluir o canal TAC/Banco24Horas
5. Detalhar autenticação Gov.br/biometria no canal digital
6. Especificar fontes dos dados quantitativos
7. Adicionar coluna de evidências físicas (comprovantes, notificações) por etapa
8. Descrever o back-stage da Caixa após a solicitação (batch de crédito, conciliação)
