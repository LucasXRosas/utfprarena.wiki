Esta página detalha a lógica financeira do sistema, especificando as regras que o back-end deve seguir para automatizar a cobrança, o bloqueio por inadimplência e a reativação de contas.

---

# Documentação de Requisitos: Regras de Negócio (RN)
**Projeto:** Sistema de Gerenciamento de Arena Beach Tennis com Cobrança Autônoma

---

## 1. Ciclo de Vida da Mensalidade
A gestão financeira de cada aluno obedece ao fluxo padrão abaixo:

*   **Geração:** A cada 30 dias, o sistema gera uma nova fatura vinculada ao plano do aluno com o status `PENDENTE`.
*   **Vencimento:** Toda fatura possui uma `due_date` (data de vencimento). Caso a data atual ultrapasse a data de vencimento e o status continue `PENDENTE`, a fatura é considerada em atraso.
*   **Liquidação:** Quando o pagamento é confirmado, o status muda para `PAGA` e o campo `paid_at` armazena o momento exato da baixa.

---

## 2. Lógica de Bloqueio Automático (RN001)
A suspensão temporária do direito de uso da arena (acesso às quadras e reservas) ocorre de forma automatizada assim que o aluno acumular **duas ou mais faturas vencidas e não pagas simultaneamente**.

### Critério Técnico para Bloqueio
Para que o gatilho de bloqueio seja disparado, o aluno precisa cumprir cumulativamente os seguintes requisitos no banco de dados:
1. Possuir `2` ou mais faturas com `status = 'PENDENTE'`.
2. Estas faturas devem estar com a `due_date` menor do que a data atual (`current_date`).

### Exemplo Prático
*   **Fatura 1:** Venceu em 10/05 (Atrasada) — 1º mês de atraso.
*   **Fatura 2:** Venceu em 10/06 (Atrasada) — 2º mês de atraso.
*   **Cenário:** Em 11/06, o sistema identifica 2 faturas vencidas simultaneamente. O status do usuário é alterado automaticamente para `BLOQUEADO`.

---

## 3. Régua de Cobrança e Notificações Preventivas (RN002)
O atraso de uma única fatura ativa não gera o desligamento imediato, mas aciona uma régua de notificações automáticas para incentivar a adimplência antes do bloqueio definitivo:

*   **No dia do vencimento:** Envio de lembrete de cobrança preventiva.
*   **Após 7 dias de atraso:** Envio do primeiro aviso formal de pendência financeira.
*   **Após 14 dias de atraso:** Envio do segundo aviso, alertando sobre a proximidade do teto de tolerância do sistema (bloqueio iminente na próxima fatura).
*   **Após 21 dias de atraso:** Envio do último alerta de notificação extrajudicial, informando que o bloqueio ocorrerá automaticamente assim que a próxima fatura vencer e o sistema contabilizar duas pendências.

---

## 4. Lógica de Reativação Automática / Desbloqueio Dinâmico (RN003)
A reativação da conta e a liberação imediata do acesso do aluno ocorrem de forma automatizada assim que o total de parcelas vencidas restantes no sistema for **estritamente menor do que duas** (0 ou 1 fatura pendente). 

O aluno não precisa quitar todo o histórico de dívidas para voltar a frequentar a arena, bastando apenas sair da zona de bloqueio de 2 faturas.

### Exemplo Prático
*   O aluno possui `2` faturas atrasadas (Status: `BLOQUEADO`).
*   O aluno realiza o pagamento de apenas `1` delas.
*   O número de faturas pendentes cai para `1`.
*   Como `1` é menor que `2`, o sistema altera o status do usuário de volta para `ATIVO` instantaneamente.

---

## 5. Impacto do Status BLOQUEADO no Sistema
O status do usuário afeta diretamente as permissões do back-end através dos Middlewares de Autenticação:

*   **Bloqueio no Login (Opcional):** Ao tentar autenticar, o sistema pode retornar o token JWT normalmente, mas deve incluir a flag `status: 'BLOQUEADO'` para que o front-end exiba um aviso financeiro na tela.
*   **Bloqueio de Ações Básicas (Obrigatório):** Qualquer rota de agendamento de quadras, check-in ou inscrição em campeonatos (Ex: `POST /reservas`, `POST /checkin`) deve validar o status no banco de dados e recusar a operação caso o retorno seja `BLOQUEADO`.
