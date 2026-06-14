# Relatório de Auditoria v2 — Segunda Revisão Adversarial

**Papel:** Assistente 2 (Auditor)
**Documento auditado:** B_relatorio_assistente_v2.md
**Data:** 2026-06-14

---

## Avaliação Geral

A v2 representa uma melhoria substancial em relação à v1. As cinco correções prioritárias foram endereçadas: o prazo de liberação foi diferenciado (eSocial vs. SEFIP), a homologação sindical foi corretamente contextualizada à Reforma de 2017, o fluxo de exceção para multa não depositada foi incluído, o canal TAC foi adicionado e a autenticação Gov.br/biometria foi detalhada.

Contudo, a auditoria identificou novos pontos de inconsistência e lacunas que precisam ser resolvidos antes da versão final (v3).

---

## Inconsistências Residuais

### 1. Nível Gov.br × Funcionalidades — Descrição Parcialmente Imprecisa

**Problema:** A tabela de níveis Gov.br classifica "Prata" como permitindo "saques de menor valor", mas na prática o App FGTS exige nível **Ouro** para qualquer modalidade de saque, independentemente do valor. O nível Prata permite consultar saldo e emitir extratos, mas não autoriza saques. Essa imprecisão pode confundir o leitor e levar a expectativas incorretas.

**Recomendação:** Corrigir a tabela: Nível Bronze = apenas consulta de saldo; Nível Prata = extrato e algumas funcionalidades informativas; Nível Ouro = autorização de saques (qualquer valor).

### 2. Notificação Push — Não é Universal

**Problema:** O relatório menciona "push notification ou alerta na tela inicial informando disponibilidade" como parte do fluxo padrão (Fase 2, Passo 9). Na prática, a notificação push só é enviada se o trabalhador tiver o App instalado **e** as notificações habilitadas. Para a maioria dos trabalhadores que não usam o App regularmente, não há comunicação proativa — o trabalhador precisa ir ao App ou à agência para verificar. O fluxo atual não tem comunicação ativa multicanal (SMS, e-mail) para todos os casos.

**Recomendação:** Qualificar a notificação como opcional/condicional; incluir que o fluxo padrão requer iniciativa do trabalhador para descobrir que o saldo está disponível.

### 3. Fluxo de Exceção — Ausência do Prazo Prescricional para Ação Trabalhista

**Problema:** O fluxo de exceção (multa não depositada) orienta o trabalhador a ajuizar ação trabalhista, mas não menciona o **prazo prescricional de 2 anos após a extinção do contrato** (CF/88, Art. 7º, XXIX) para ingressar com reclamação trabalhista. Trabalhadores que esperarem mais de 2 anos perdem o direito de cobrar a multa judicialmente.

**Recomendação:** Adicionar alerta sobre prazo prescricional de 2 anos no fluxo de exceção.

### 4. Batch Noturno — Horário de Corte não Especificado

**Problema:** O Canal A (App FGTS), Passo 15, menciona "batch noturno" sem especificar o horário de corte. Na prática, solicitações recebidas após as 22h (horário de Brasília) são processadas no batch do dia seguinte. Essa informação é relevante para o trabalhador gerenciar expectativas sobre quando o crédito estará disponível.

**Recomendação:** Indicar o horário de corte do processamento batch (~22h BRT) e o prazo de crédito resultante (D+1 útil para solicitações antes do corte).

### 5. Limite de Saque em Espécie na Agência — Regulação COAF Não Mencionada

**Problema:** O Canal B (Agência) menciona "saque em espécie limitado à disponibilidade de caixa" mas não menciona que saques em espécie acima de **R$ 10.000,00** estão sujeitos a comunicação ao COAF (Conselho de Controle de Atividades Financeiras), o que pode gerar demora adicional no atendimento e exigir documentação complementar.

**Recomendação:** Adicionar nota sobre regulação COAF para saques em espécie de alto valor.

---

## Lacunas Persistentes

| Lacuna | Impacto no Blueprint AS-IS |
|--------|---------------------------|
| Sem descrição do back-office da Caixa (conciliação contábil, lançamentos no FGTS) | Blueprint incompleto na linha de suporte back-stage |
| LGPD — coleta de biometria facial não discutida sob perspectiva de proteção de dados | Risco regulatório não mapeado |
| Processo de contestação/estorno de saque incorreto | Fail point #6 listado mas sem fluxo de resolução |
| Acessibilidade digital — trabalhadores sem smartphone ou acesso à internet | Exclusão digital não quantificada |

---

## Pontos Positivos Consolidados (manter na v3)

- Estrutura tabular das fases facilita o mapeamento direto para o blueprint
- Distinção eSocial × SEFIP é precisa e relevante
- Fluxo de exceção para multa não depositada é claro e prático
- Tabela de fail points numerada e com impacto classificado é excelente
- Evidências físicas por etapa adicionam valor real ao blueprint

---

## Recomendações para v3 (priorizadas)

1. **Alta prioridade:** Corrigir tabela de níveis Gov.br (Prata não autoriza saque)
2. **Alta prioridade:** Qualificar notificação push como condicional, não universal
3. **Alta prioridade:** Adicionar prazo prescricional de 2 anos no fluxo de exceção
4. **Média prioridade:** Especificar horário de corte do batch noturno (~22h BRT)
5. **Média prioridade:** Mencionar obrigação COAF para saques em espécie acima de R$ 10.000,00
6. **Baixa prioridade:** Descrever back-office de conciliação contábil da Caixa
7. **Baixa prioridade:** Adicionar nota sobre acessibilidade / exclusão digital
