# Transcript da Sessão /grill-me

**Aluno:** Liandro S Barcellos
**Disciplina:** IDP-TD 2026
**Serviço:** Saque do FGTS por Demissão sem Justa Causa
**Data:** 2026-06-14
**Modo:** /grill-me — entrevista adversarial para validação do blueprint AS-IS

---

## Início da Sessão

**Auditor:** Vou testar seu conhecimento sobre o serviço antes de validarmos o blueprint. Responda com precisão — vou questioná-lo sobre detalhes operacionais, pontos de falha e lógica de serviço.

---

## Bloco 1 — Jornada do Usuário

**Auditor:** Descreva em 3 frases o que acontece entre a demissão e o dinheiro cair na conta do trabalhador.

**Aluno:** Após a demissão sem justa causa, o empregador registra o desligamento no eSocial (evento S-2299) e deposita a multa de 40% na conta FGTS do trabalhador. A Caixa recebe essa notificação automaticamente e libera o saldo para saque em 1 a 10 dias úteis, dependendo se a empresa usa eSocial ou o sistema legado SEFIP. O trabalhador então solicita o saque pelo App FGTS, agência ou correspondente bancário, e o valor é creditado em conta após o processamento em batch noturno (corte às 22h BRT).

**Auditor:** Bom. Agora me diga: o que acontece se o empregador depositar a multa 15 dias após a demissão? Isso bloqueia o saque do saldo principal?

**Aluno:** Não. O saldo principal (depósitos mensais realizados ao longo do contrato) fica disponível para saque assim que a Caixa recebe a Comunicação de Dispensa (CD) via eSocial — independentemente da multa. A multa de 40% é um valor separado: quando depositada, entra na mesma conta vinculada e também fica disponível para saque. O atraso no depósito da multa pelo empregador impede apenas o saque da multa em si, não do saldo principal.

**Auditor:** Correto. E se o trabalhador tentar sacar pelo App sem ter o Gov.br nível Ouro — o que exatamente aparece na tela?

**Aluno:** O App FGTS exibe uma mensagem informando que é necessário elevar o nível da conta Gov.br para realizar saques, redirecionando o usuário para o fluxo de biometria facial do Gov.br. Se o trabalhador não completar esse processo, o saque fica bloqueado no canal digital. O sistema não permite contornar essa validação — a alternativa é ir à agência física ou ao correspondente bancário, onde a identidade é verificada presencialmente com documentos.

---

## Bloco 2 — Back-Stage e Sistemas

**Auditor:** Você mencionou "batch noturno". Quem executa esse batch — é a Caixa ou o banco do trabalhador?

**Aluno:** O batch noturno é executado pela Caixa Econômica Federal no sistema FGTS. Após o corte de ~22h BRT, a Caixa processa todas as solicitações de saque do dia e emite as ordens de crédito. Se a conta de destino for de outro banco, a transferência é enviada via STR (Sistema de Transferência de Reservas) do Banco Central, que processa na madrugada. O crédito aparece na conta do trabalhador tipicamente no dia útil seguinte (D+1) para solicitações feitas antes do corte.

**Auditor:** O eSocial e o SEFIP coexistem? Por quê?

**Aluno:** Sim, ainda coexistem em 2026, embora o governo federal tenha avançado significativamente na migração. Pequenas empresas, empregadores domésticos e alguns segmentos específicos ainda podem estar em transição. O SEFIP (Sistema Empresa de Recolhimento do FGTS e Informações à Previdência Social) foi o sistema legado obrigatório por décadas; o eSocial é seu substituto moderno, que integra múltiplas obrigações trabalhistas em tempo real. Para o saque FGTS, a diferença prática é o prazo de liberação: eSocial libera em 1–3 dias úteis; SEFIP pode levar 5–10 dias úteis por depender de processamento em lote mensal.

---

## Bloco 3 — Fail Points e Experiência do Usuário

**Auditor:** Você listou 9 fail points no v3. Qual deles afeta o maior volume de trabalhadores e por quê?

**Aluno:** O FP-3 (trabalhador sem Gov.br nível Ouro) provavelmente afeta o maior volume proporcional, especialmente entre os trabalhadores de baixa renda — exatamente o perfil que mais depende do FGTS para sobreviver no período de desemprego. A exigência de biometria facial via smartphone com câmera frontal exclui trabalhadores sem dispositivo adequado ou sem letramento digital para concluir o processo Gov.br. Estimativas do setor apontam que entre 20–30% dos trabalhadores com conta FGTS ativa não têm conta Gov.br nível Ouro — forçando-os ao atendimento presencial, com filas e limitações de horário.

**Auditor:** O FP-1 (multa não depositada) — quantos dias o trabalhador tem para reclamar judicialmente?

**Aluno:** O trabalhador tem **2 anos a partir da extinção do contrato** para ajuizar reclamação trabalhista, conforme a Constituição Federal, Art. 7º, inciso XXIX. Após esse prazo, o direito à cobrança judicial da multa prescreve. Para créditos relativos a períodos trabalhados — não apenas a multa, mas qualquer verba rescisória — o prazo prescricional é de 5 anos durante o contrato (também com limite de 2 anos após a extinção).

**Auditor:** Existe algum canal onde o trabalhador pode verificar se a multa foi depositada ANTES de ir à agência?

**Aluno:** Sim — pelo próprio App FGTS, na seção "Meu FGTS" → "Extrato", o trabalhador consegue ver todos os depósitos realizados pelo empregador, incluindo a multa de 40% quando lançada. Também é possível consultar pelo site caixa.gov.br com login, ou pelo telefone 0800 726 0101 (Central Caixa). A vantagem do App é que a consulta é instantânea e disponível 24h — elimina a necessidade de deslocamento apenas para verificar o saldo.

---

## Bloco 4 — Blueprint e Camadas

**Auditor:** Se você fosse desenhar a Linha de Visibilidade (line of visibility) neste blueprint, o que ficaria acima e o que ficaria abaixo?

**Aluno:** Acima da linha de visibilidade ficam todas as ações que o trabalhador vê ou experiencia diretamente: a tela do App FGTS, o atendente na agência, o terminal da lotérica, os comprovantes recebidos e as notificações push. Abaixo da linha — no back-stage — ficam os processos invisíveis ao cliente: o registro do S-2299 no eSocial pela equipe de RH do empregador, o processamento da GRRF pela Caixa, a validação do depósito da multa nos sistemas internos FGTS, o batch noturno de crédito, a conciliação contábil e a comunicação ao Banco Central via STR. A linha de interação interna separaria ainda os sistemas de TI da Caixa (FGTS, autenticação Gov.br) dos processos de suporte (auditoria, COAF, MTE).

**Auditor:** Quantas etapas de espera ("waiting") existem na jornada do trabalhador — do momento da demissão até o dinheiro na conta?

**Aluno:** Identifico pelo menos quatro esperas distintas na jornada:
1. **Espera pela assinatura do TRCT e pagamento rescisório** (até 10 dias corridos do empregador — CLT Art. 477)
2. **Espera pela liberação do FGTS** após o registro no eSocial (1–3 dias para eSocial; 5–10 para SEFIP)
3. **Espera na fila do canal de atendimento** (se presencial: 30–60 min na agência; ou processamento do App)
4. **Espera pelo processamento do batch noturno** e crédito efetivo (até D+1 para solicitações antes das 22h)

No melhor cenário (eSocial + App FGTS + conta Gov.br Ouro), o trabalhador pode sacar em cerca de 3–5 dias úteis após a demissão. No pior cenário (SEFIP + agência + documentação incompleta), pode levar 3–4 semanas.

**Auditor:** Muito bem. Sessão encerrada — blueprint aprovado para elaboração.

---

## Encerramento

**Auditor:** Resumo da sessão: o aluno demonstrou domínio do fluxo operacional AS-IS, identificou corretamente os sistemas envolvidos (eSocial, Gov.br, batch noturno), compreendeu a distinção entre saldo principal e multa rescisória, e mapeou com precisão as camadas do blueprint (linha de visibilidade, back-stage, linhas de interação). Os fail points foram bem fundamentados com dados e prazos legais. Blueprint liberado para formalização.
