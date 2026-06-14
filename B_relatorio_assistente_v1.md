# Relatório de Deep Research v1 — Operação AS-IS do Serviço

**Aluno:** Liandro S Barcellos
**Disciplina:** IDP-TD 2026
**Serviço analisado:** Saque do FGTS por Demissão sem Justa Causa (canal digital — App FGTS / Caixa.gov.br)
**Data da pesquisa:** 2026-06-14

---

## 1. Visão Geral do Serviço

O saque do FGTS por demissão sem justa causa é o processo pelo qual o trabalhador demitido sem justa causa pelo empregador solicita e recebe o saldo acumulado em sua conta vinculada ao Fundo de Garantia do Tempo de Serviço (FGTS), acrescido da multa rescisória de 40% calculada sobre o total de depósitos realizados durante o contrato de trabalho.

Trata-se de um direito garantido pela **Lei nº 8.036/1990, Art. 20, inciso I**, regulamentado pela Caixa Econômica Federal (agente operador do FGTS), que disponibiliza múltiplos canais de atendimento: agências físicas, correspondentes bancários (casas lotéricas), site caixa.gov.br e o aplicativo móvel FGTS (disponível para Android e iOS).

---

## 2. Atores Envolvidos

| Ator | Papel |
|------|-------|
| **Trabalhador (cliente)** | Beneficiário do saque; inicia a solicitação após rescisão |
| **Empregador** | Responsável por efetuar o pagamento da multa de 40% e entregar o TRCT assinado |
| **Caixa Econômica Federal** | Agente operador do FGTS; processa e libera o saque |
| **Ministério do Trabalho e Emprego (MTE)** | Fiscaliza a homologação de rescisões e mantém o sistema SEFIP/eSocial |
| **Sindicato (quando aplicável)** | Homologa a rescisão de contratos com mais de 1 ano de vigência (em alguns casos) |
| **Correspondente bancário (Lotérica)** | Canal alternativo de atendimento presencial para saque |
| **Sistema FGTS (SEFIP/Conectividade Social)** | Sistema de TI que registra depósitos e autoriza saques |

---

## 3. Fluxo Operacional Atual (AS-IS)

### Fase 1 — Rescisão do Contrato de Trabalho

1. O empregador comunica verbalmente ou por escrito a demissão sem justa causa ao trabalhador.
2. O empregador prepara o **Termo de Rescisão do Contrato de Trabalho (TRCT)** via sistema eSocial ou formulário próprio.
3. O empregador realiza o **depósito da multa rescisória de 40%** na conta FGTS do trabalhador via SEFIP/Conectividade Social (prazo: até o 1º dia útil do mês seguinte ao evento).
4. O empregador paga as **verbas rescisórias** (saldo de salário, férias proporcionais + 1/3, 13º proporcional, aviso prévio) até o **10º dia corrido** após a comunicação da demissão (Art. 477 da CLT).
5. O trabalhador assina o TRCT (assinatura em 2 vias) na presença de testemunhas ou representante sindical (quando exigido).

### Fase 2 — Habilitação do Saque na Caixa

6. A Caixa Econômica Federal recebe automaticamente a notificação do desligamento via integração com o **eSocial/SEFIP**, o que gera a **Comunicação de Dispensa (CD)**.
7. O sistema da Caixa valida se a CD foi registrada e se a multa foi depositada.
8. O saldo é **liberado para saque** após a confirmação — o prazo típico é de **5 a 10 dias úteis** após a homologação da rescisão.

### Fase 3 — Solicitação do Saque pelo Trabalhador

**Canal 1 — App FGTS (mais comum)**

9. O trabalhador baixa/acessa o **App FGTS** (disponível em fgts.caixa.gov.br ou nas lojas de aplicativos).
10. Realiza o login com CPF e senha cadastrada (ou cria conta pela primeira vez).
11. Na tela inicial, verifica se há **alerta/notificação** de saldo disponível para saque.
12. Acessa a opção **"Meu FGTS" > "Saques"** e seleciona o motivo "Demissão sem Justa Causa".
13. Informa os dados da conta bancária para crédito (pode ser conta Caixa, poupança ou conta-corrente de qualquer banco via PIX/TED).
14. Confirma os dados e conclui a solicitação.
15. O sistema apresenta previsão de pagamento (normalmente 5 dias úteis).
16. O valor é creditado na conta informada.

**Canal 2 — Agência Caixa (presencial)**

9. O trabalhador comparece à agência portando: RG/CNH, CPF, TRCT e Carteira de Trabalho.
10. Retira senha de atendimento (espera média: 30–60 minutos).
11. O atendente verifica os documentos e acessa o sistema FGTS.
12. Processa o saque e emite comprovante.
13. O pagamento é feito via crédito em conta ou cheque (conforme preferência e disponibilidade).

**Canal 3 — Correspondente Bancário (Lotérica)**

9. O trabalhador vai à lotérica portando os documentos acima.
10. O atendente realiza o procedimento no terminal de correspondente bancário.
11. Limite de valor: até R$ 3.000,00 por operação (limite do canal correspondente).

---

## 4. Documentos Exigidos

- Documento de identidade com foto (RG ou CNH)
- CPF
- Termo de Rescisão do Contrato de Trabalho (TRCT) — original ou cópia autenticada
- Carteira de Trabalho e Previdência Social (CTPS)
- Dados bancários para crédito (agência, conta, banco)

---

## 5. Prazos Críticos

| Evento | Prazo Legal |
|--------|-------------|
| Pagamento das verbas rescisórias pelo empregador | Até o 10º dia corrido após a demissão (CLT, Art. 477) |
| Depósito da multa de 40% | Até o 1º dia útil do mês seguinte (Lei 8.036/90) |
| Liberação do saldo para saque pela Caixa | 5 a 10 dias úteis após registro no SEFIP/eSocial |
| Prazo para solicitar o saque (decadência) | Não há prazo de decadência — saldo fica disponível indefinidamente |

---

## 6. Falhas e Pontos de Atrito Identificados

1. **Demora no depósito da multa pelo empregador:** Empregadores frequentemente atrasam ou omitem o depósito da multa de 40%, obrigando o trabalhador a recorrer à Justiça do Trabalho.
2. **Divergência nos sistemas (SEFIP × eSocial):** Empresas ainda em transição entre SEFIP e eSocial podem gerar inconsistências no registro da demissão, retardando a liberação.
3. **Senha/acesso ao App FGTS:** Trabalhadores com dificuldades tecnológicas não conseguem completar o cadastro biométrico exigido para login.
4. **Fila nas agências:** Tempos de espera elevados nas agências Caixa, especialmente nos primeiros dias úteis após a data de pagamento rescisório.
5. **Limite de saque nas lotéricas:** O teto de R$ 3.000,00 por operação força trabalhadores com saldo maior a ir à agência.
6. **Conta bancária para crédito:** Trabalhadores sem conta bancária enfrentam dificuldades; o crédito em espécie nas agências está sujeito à disponibilidade de caixa.

---

## 7. Volume e Escala

Segundo dados do Relatório de Informações do FGTS (Caixa Econômica Federal), em 2023 foram processadas aproximadamente **15 milhões de saques-rescisão**, representando o tipo de saque mais frequente. O serviço é crítico para a estabilidade financeira de trabalhadores demitidos, sendo o canal digital (App FGTS) responsável por mais de 60% das solicitações em 2023.

---

## 8. Base Legal e Normativa

- **Lei nº 8.036/1990** — Lei do FGTS (especialmente Arts. 18, 20 e 23)
- **Decreto nº 99.684/1990** — Regulamenta a Lei do FGTS
- **CLT, Art. 477** — Prazos para pagamento de verbas rescisórias
- **Circular CEF nº 860/2019** — Procedimentos operacionais de saque do FGTS
- **Manual da Moradia Própria — Caixa Econômica Federal** (referência complementar sobre regras FGTS)
- **eSocial / Conectividade Social** — sistemas de registro de eventos trabalhistas

---

## 9. Fontes Consultadas

- Site oficial FGTS: fgts.caixa.gov.br
- Site oficial Caixa: caixa.gov.br
- Lei nº 8.036/1990 (texto integral)
- Relatório Anual FGTS 2023 — Caixa Econômica Federal
- Portal gov.br — Cartilha de Direitos do Trabalhador Demitido
