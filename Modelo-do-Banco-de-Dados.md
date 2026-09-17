Esta página documenta a estrutura de dados necessária para suportar o gerenciamento de usuários, faturas e o controle de bloqueio automatizado da arena de beach tennis.

---
## Vídeo de Apresentação
>Em criação...
---

## Diagrama Entidade-Relacionamento (Conceitual)

```dbml
// Enumerações de Estado
Enum user_role {
  manager
  teacher
  student
}

Enum user_status {
  active
  blocked
  inactive
}

Enum invoice_status {
  pending
  paid
  overdue
  cancelled
}

Enum payment_method {
  pix
  credit_card
  debit_card
}

// 1. Usuários e Perfis
Table users {
  id bigint [pk, increment]
  full_name varchar(255) [not null]
  cpf varchar(11) [unique, not null]
  email varchar(255) [unique, not null]
  phone varchar(20) [not null]
  role user_role [not null]
  status user_status [not null, default: 'active']
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

// 2. Vinculação Aluno x Professor (Pivot Table - Ordem Alfabética)
Table student_teacher {
  id bigint [pk, increment]
  student_id bigint [not null, ref: > users.id]
  teacher_id bigint [not null, ref: > users.id]
  created_at timestamp [not null]
  
  Indexes {
    (student_id, teacher_id) [unique]
  }
}

// 3. Contratos / Assinaturas
Table subscriptions {
  id bigint [pk, increment]
  user_id bigint [not null, ref: > users.id]
  starts_at date [not null]
  expires_at date [not null]
  is_active boolean [not null, default: true]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

// 4. Faturas / Cobranças
Table invoices {
  id bigint [pk, increment]
  subscription_id bigint [not null, ref: > subscriptions.id]
  amount decimal(10,2) [not null]
  due_date date [not null]
  status invoice_status [not null, default: 'pending']
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

// 5. Histórico de Pagamentos e Transações
Table payments {
  id bigint [pk, increment]
  invoice_id bigint [not null, ref: > invoices.id]
  method payment_method [not null]
  transaction_code varchar(255) [unique, not null]
  paid_at timestamp [not null]
  created_at timestamp [not null]
}

// 6. Logs de Acesso (Catracas/Quadras)
Table access_logs {
  id bigint [pk, increment]
  user_id bigint [not null, ref: > users.id]
  granted boolean [not null]
  denial_reason varchar(255)
  accessed_at timestamp [not null]
}
```

---

## Estrutura das Tabelas (Dicionário de Dados)

### 1. Tabela: `users`
Armazena alunos e professores. O campo `status` é alterado pelo sistema para o controle de bloqueio de acesso.

| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | SERIAL / INT | PK, Auto Increment | Identificador único do usuário. |
| `name` | VARCHAR(100) | NOT NULL | Nome completo do usuário. |
| `email` | VARCHAR(100) | NOT NULL, UNIQUE | E-mail utilizado para o login e notificações. |
| `password` | VARCHAR(255) | NOT NULL | Senha criptografada (Hash BCrypt). |
| `cpf` | VARCHAR(11) | NOT NULL, UNIQUE | CPF para validação e emissão de cobrança. |
| `role` | VARCHAR(20) | NOT NULL | Perfil do usuário: `'ALUNO'` ou `'PROFESSOR'`. |
| `status` | VARCHAR(20) | NOT NULL | Estado atual: `'ATIVO'` ou `'BLOQUEADO'`. |
| `plan_id` | INT | FK (plans.id), NULL | Plano atual do aluno (nulo se for Gestor ou Professor). |
| `created_at`| TIMESTAMP | DEFAULT NOW() | Data de criação da conta. |
| `updated_at`| TIMESTAMP | DEFAULT NOW() | Última atualização (útil para auditar data de bloqueio). |

### 2. Tabela: `plans`
Registra os planos oferecidos pela arena (mensal, trimestral, etc.).

| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | SERIAL / INT | PK, Auto Increment | Identificador único do plano. |
| `name` | VARCHAR(50) | NOT NULL | Nome do plano (ex: "Mensal Free Pass"). |
| `price` | DECIMAL(10,2)| NOT NULL | Valor cobrado mensalmente. |
| `description`| TEXT | NULL | Detalhes sobre o que o plano inclui. |

### 3. Tabela: `invoices`
Controla o histórico financeiro. O status `'PENDENTE'` combinado com a `due_date` ativa o motor de bloqueio automático.

| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | SERIAL / INT | PK, Auto Increment | Identificador único da fatura. |
| `user_id` | INT | FK (users.id), NOT NULL | Aluno atrelado à cobrança. |
| `value` | DECIMAL(10,2)| NOT NULL | Valor a ser pago (copiado do valor do plano na geração). |
| `status` | VARCHAR(20) | NOT NULL | Situação: `'PAGA'`, `'PENDENTE'` ou `'CANCELADA'`. |
| `due_date` | DATE | NOT NULL | Data de vencimento da mensalidade. |
| `paid_at` | TIMESTAMP | NULL | Data e hora exata em que o pagamento foi confirmado. |

---