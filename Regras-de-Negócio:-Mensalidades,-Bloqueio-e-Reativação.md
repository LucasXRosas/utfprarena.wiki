# Regras de Negócio: Mensalidades, Bloqueio e Reativação

Esta página detalha a lógica financeira do sistema, especificando as regras que o back-end deve seguir para automatizar a cobrança, o bloqueio por inadimplência e a reativação de contas.

---

## 1. Ciclo de Vida da Mensalidade
A gestão financeira de cada aluno obedece ao fluxo padrão abaixo:
1. **Geração:** A cada 30 dias, o sistema gera uma nova fatura vinculada ao plano do aluno com o status `PENDENTE`.
2. **Vencimento:** Toda fatura possui uma `due_date` (data de vencimento). Caso a data atual ultrapasse a data de vencimento e o status continue `PENDENTE`, a fatura é considerada **em atraso**.
3. **Liquidação:** Quando o pagamento é confirmado, o status muda para `PAGA` e o campo `paid_at` armazena o momento exato da baixa.

---

## 2. Lógica de Bloqueio Automático (Mais de 2 Meses)

A regra central do sistema determina que o aluno deve ser impedido de frequentar a arena caso acumule **mais de 2 meses de mensalidades atrasadas**. 

### Critério Técnico para Bloqueio:
Para que o bloqueio ocorra, o aluno precisa cumprir cumulativamente os seguintes requisitos no banco de dados:
* Possuir **2 ou mais** faturas com `status = 'PENDENTE'`.
* Essas faturas devem estar com a `due_date` menor do que a data atual (ou seja, vencidas).

### Exemplo Prático:
* **Fatura 1:** Venceu em 10/05 (Atrasada) — *1º mês de atraso.*
* **Fatura 2:** Venceu em 10/06 (Atrasada) — *2º mês de atraso.*
* **Cenário:** Em 11/06, o aluno atingiu exatamente **2 meses completos** de atraso. O sistema altera o status do usuário para `BLOQUEADO`.

### Pseudocódigo do Motor de Regras:
```javascript
// Executado diariamente via Cron Job às 02:00 AM
const verificarInadimplencia = async (user) => {
  const faturasAtrasadas = await db.invoices.count({
    where: {
      user_id: user.id,
      status: 'PENDENTE',
      due_date: { <: new Date() } // Vencidas antes de hoje
    }
  });

  if (faturasAtrasadas >= 2) {
    await db.users.update({
      where: { id: user.id },
      data: { status: 'BLOQUEADO' }
    });
    console.log(`Usuário ${user.name} bloqueado por inadimplência.`);
  }
};
```

---

## 3. Lógica de Reativação Automática (Desbloqueio)

O desbloqueio do aluno deve ser imediato e sem intervenção manual do administrador assim que a situação financeira deixar de violar a regra de corte.

### Critério Técnico para Desbloqueio:
O aluno **não precisa quitar todas as dívidas** para voltar a acessar a arena, basta que ele saia da zona de bloqueio (ficar com **menos de 2 faturas vencidas**).

* Se ele possui 2 faturas atrasadas e paga **uma delas**, o número de faturas pendentes cai para 1.
* Como 1 é menor que 2, o sistema altera o status do usuário de volta para `ATIVO`.

### Fluxo no Endpoint de Pagamento:
```javascript
// Executado na rota de baixa de pagamento (POST /invoices/:id/pay)
const registrarPagamento = async (invoiceId) => {
  // 1. Atualiza a fatura para PAGA
  const invoice = await db.invoices.update({
    where: { id: invoiceId },
    data: { status: 'PAGA', paid_at: new Date() }
  });

  // 2. Recalcula as faturas que ainda restaram vencidas para este usuário
  const faturasRestantes = await db.invoices.count({
    where: {
      user_id: invoice.user_id,
      status: 'PENDENTE',
      due_date: { <: new Date() }
    }
  });

  // 3. Se regularizou o mínimo necessário, desbloqueia
  if (faturasRestantes < 2) {
    await db.users.update({
      where: { id: invoice.user_id },
      data: { status: 'ATIVO' }
    });
  }
};
```

---

## 4. Impacto do Status `BLOQUEADO` no Sistema

O status do usuário afeta diretamente as permissões do back-end (Middlewares de Autenticação):
1. **Bloqueio no Login (Opcional):** Ao tentar autenticar, o sistema pode retornar o token JWT normalmente, mas incluir a flag `status: 'BLOQUEADO'` para o front-end exibir um aviso.
2. **Bloqueio de Ações Básicas (Obrigatório):** Qualquer rota de agendamento de quadras, check-in ou inscrição em campeonatos (`POST /reservas`, `POST /checkin`) deve validar o status antes de concluir a operação:
   ```javascript
   if (req.user.status === 'BLOQUEADO') {
       return res.status(403).json({ error: "Acesso negado. Regularize suas mensalidades." });
   }
   ```
