# Diagrama AS-IS — Saque do FGTS por Demissão sem Justa Causa

**Aluno:** Liandro S Barcellos
**Disciplina:** IDP-TD 2026
**Data:** 2026-06-14

---

## Diagrama de Jornada (Mermaid)

```mermaid
flowchart TD
    subgraph CLIENTE["TRABALHADOR (acima da linha de interacao)"]
        A([Demitido sem\njusta causa]) --> B[Recebe TRCT\nassinado]
        B --> C{Aguarda liberação\ndo saldo FGTS}
        C --> D{Escolhe canal}
        D -->|App FGTS| E1[Acessa App FGTS]
        D -->|Agência| E2[Vai à agência Caixa\ncom documentos]
        D -->|Lotérica/TAC| E3[Vai ao correspondente\nou terminal]
        E1 --> F1{Gov.br\nnível Ouro?}
        F1 -->|Sim| G1[Solicita saque:\nmotivo + conta bancária]
        F1 -->|Não| FP3[❌ FP-3: Saque\nbloqueado no App]
        FP3 --> E2
        E2 --> G2[Atendente valida\ndocumentos e processa]
        E3 --> G3[Terminal processa\nlimite R$ 3.000]
        G1 --> H[Aguarda batch\nnoturno ~22h BRT]
        G2 --> H
        G3 --> H
        H --> I([Credito na\nconta bancaria])
    end

    subgraph BACKSTAGE["BACK-STAGE (abaixo da linha de visibilidade)"]
        BS1[Empregador registra\nS-2299 no eSocial] --> BS2{Empresa\nmigrada?}
        BS2 -->|eSocial| BS3[Liberação em\n1–3 dias úteis]
        BS2 -->|SEFIP legado| BS4[Liberação em\n5–10 dias úteis]
        BS3 --> BS5[Caixa valida multa\nde 40% depositada]
        BS4 --> BS5
        BS5 -->|Multa OK| C
        BS5 -->|Multa ausente| FP1[❌ FP-1: Multa\nnão depositada\nEmpregador inadimplente]
        FP1 --> REC[Trabalhador notifica\nempregador / MTE /\nJustiça do Trabalho\n⏱ Prazo: 2 anos]

        AUTH[API Gov.br valida\nbiometria facial] --> F1
        BATCH[Batch noturno Caixa:\nprocessa créditos\nSTR → banco destino] --> H
    end

    subgraph FAILPOINTS["FAIL POINTS ADICIONAIS"]
        FP7[❌ FP-7: TRCT com erros\nimpede liberação\nAutomática] --> B
        FP9[❌ FP-9: Sem comunicação\nproativa ao trabalhador\nsem App ativo] --> C
        FP4[❌ FP-4: Fila 30–60 min\nna agência] --> E2
        FP6[❌ FP-6: Conta bancária\ninformada errada] --> H
    end

    BS1 -.->|integração automática| BS5
    AUTH -.->|API| E1
    BATCH -.->|STR/Banco Central| I
```

---

## Diagrama de Sequência — Canal Digital (App FGTS)

```mermaid
sequenceDiagram
    participant T as Trabalhador
    participant APP as App FGTS
    participant GOV as Gov.br
    participant CEF as Sistema Caixa
    participant ESOCIAL as eSocial
    participant BANCO as Banco Destino

    Note over T,BANCO: FASE 1 — RESCISÃO
    T->>ESOCIAL: Empregador registra S-2299
    ESOCIAL->>CEF: Notifica demissão (D+0/D+1)
    T->>CEF: Empregador deposita multa 40% (GRRF)
    CEF->>CEF: Valida depósito; libera saldo (1–3 dias úteis)

    Note over T,BANCO: FASE 2 — SOLICITAÇÃO
    T->>APP: Acessa App FGTS
    APP->>GOV: Solicita autenticação
    GOV->>T: Captura biometria facial
    GOV->>APP: Retorna nível Ouro ✅
    APP->>T: Exibe saldo disponível
    T->>APP: Seleciona motivo + informa conta bancária
    APP->>CEF: Envia solicitação de saque
    CEF->>T: Confirma protocolo de saque

    Note over T,BANCO: FASE 3 — PROCESSAMENTO (invisível)
    CEF->>CEF: Batch noturno ~22h BRT
    CEF->>BANCO: Ordem de crédito via STR
    BANCO->>T: Crédito na conta (D+1 útil)
    APP->>T: Push notification "FGTS creditado"
```

---

## Mapa de Esperas (Waiting Map)

```mermaid
gantt
    title Linha do Tempo — Saque FGTS (melhor vs. pior cenário)
    dateFormat  D
    axisFormat  Dia %d

    section Melhor cenário (eSocial + App)
    Demissão comunicada         :milestone, d1, 1, 0d
    Pagamento rescisório        :active, w1, 1, 2d
    Liberação eSocial           :active, w2, 3, 2d
    Solicitação no App          :crit, s1, 5, 1d
    Batch + crédito             :crit, s2, 6, 1d
    Dinheiro disponível         :milestone, done, 7, 0d

    section Pior cenário (SEFIP + agência)
    Demissão comunicada         :milestone, d2, 1, 0d
    Pagamento rescisório        :active, w3, 1, 10d
    Liberação SEFIP             :active, w4, 11, 10d
    Fila + atendimento agência  :crit, s3, 21, 1d
    Crédito em conta            :crit, s4, 22, 1d
    Dinheiro disponível         :milestone, done2, 23, 0d
```

---

## Tabela RACI — Responsabilidades por Etapa

RACI: **R** = Responsável (executa) | **A** = Aprovador (responde) | **C** = Consultado | **I** = Informado

| Etapa | Trabalhador | Empregador | Caixa CEF | Gov.br / SERPRO | eSocial / MTE | Banco Destino |
|-------|:-----------:|:----------:|:---------:|:---------------:|:-------------:|:-------------:|
| E1 — Comunicação da demissão | I | **R/A** | — | — | I | — |
| E2 — Assinatura do TRCT e depósito da multa | **R** (assina) | **R/A** (deposita) | I | — | **R** (registra S-2299) | — |
| E3 — Habilitação do saque pela Caixa | I | — | **R/A** | — | C | — |
| E4 — Acesso ao canal (App/Agência) | **R** | — | **A** | C | — | — |
| E5 — Autenticação de identidade | **R** (biometria) | — | I | **R/A** (valida) | — | — |
| E6 — Solicitação do saque | **R** | — | **R/A** (processa) | C | — | I |
| E7 — Processamento e crédito | I | — | **R/A** (batch/STR) | — | — | **R** (credita) |

---

## Descrição Completa das Interações por Etapa

### E1 — Comunicação da Demissão
- **Trabalhador → Empregador:** recebe comunicação verbal/escrita da demissão
- **Empregador → eSocial (MTE):** registra o evento S-2299 (Desligamento) em tempo real

### E2 — Assinatura do TRCT e Depósito da Multa
- **Empregador → Trabalhador:** entrega TRCT para assinatura; paga verbas rescisórias
- **Trabalhador → Empregador:** assina TRCT em 2 vias
- **Empregador → Sistema Caixa (via GRRF/Conectividade Social):** deposita multa de 40%
- **eSocial → Caixa (automático):** envia notificação do S-2299 (D+0 a D+1)

### E3 — Habilitação do Saque pela Caixa
- **eSocial → Sistema FGTS (Caixa):** transmite CD (Comunicação de Dispensa)
- **Sistema FGTS → Sistema FGTS:** valida depósito da multa; atualiza status para "disponível"
- **Sistema FGTS → App FGTS:** dispara push notification condicional ao trabalhador

### E4 — Acesso ao Canal de Saque
- **Trabalhador → App FGTS:** abre o aplicativo e visualiza saldo disponível
- **App FGTS → Sistema Caixa:** consulta status de elegibilidade para saque

### E5 — Autenticação de Identidade
- **Trabalhador → App FGTS:** inicia fluxo de login/saque
- **App FGTS → Gov.br (API):** redireciona para autenticação Gov.br
- **Gov.br → SERPRO:** solicita validação biométrica facial
- **SERPRO → Gov.br:** retorna resultado da biometria
- **Gov.br → App FGTS (API):** retorna nível de autenticação (Bronze/Prata/Ouro)
- **App FGTS → Trabalhador:** libera ou bloqueia saque conforme nível

### E6 — Solicitação do Saque
- **Trabalhador → App FGTS:** seleciona motivo "Demissão sem Justa Causa" e informa conta bancária
- **App FGTS → Sistema FGTS (Caixa):** envia solicitação de saque com dados bancários
- **Sistema FGTS → Trabalhador (App):** confirma solicitação com número de protocolo

### E7 — Processamento e Crédito
- **Sistema FGTS (Caixa) → Fila de batch:** enfileira solicitação para processamento noturno
- **Caixa (batch ~22h BRT) → STR (Banco Central):** emite ordem de transferência
- **STR → Banco Destino do Trabalhador:** liquida a transferência
- **Banco Destino → Trabalhador:** credita o valor na conta; emite comprovante
- **App FGTS → Trabalhador:** envia push de confirmação e disponibiliza comprovante PDF

---

## Legenda

| Símbolo | Significado |
|---------|-------------|
| FP-N | Fail Point numerado (ponto de falha identificado no blueprint) |
| R/A/C/I | Papéis RACI: Responsável / Aprovador / Consultado / Informado |
| Linha tracejada (-..->) | Integracao entre sistemas (chamadas de API / automacao) |
