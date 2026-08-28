# Modelagem do Banco de Dados

Esta página documenta a estrutura de dados necessária para suportar o gerenciamento de usuários, faturas e o controle de bloqueio automatizado da arena de beach tennis.

---

## Diagrama Entidade-Relacionamento (Conceitual)
O sistema baseia-se em três entidades principais fortemente conectadas:
* **Usuário (User):** Armazena os dados cadastrais e o status de acesso controlado pelo sistema.
* **Plano (Plan):** Define os valores e regras das mensalidades da arena.
* **Fatura (Invoice):** Registra cada cobrança mensal gerada para o aluno e alimenta o motor de regras.

---

## 📐 Estrutura das Tabelas (Dicionário de Dados)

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

## 🔍 Script SQL de Criação (DDL)
Script em conformidade com o padrão SQL (PostgreSQL/MySQL) com tratamento correto de integridade referencial:

```sql
-- 1. Criação da tabela de planos primeiro (entidade independente)
CREATE TABLE plans (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    description TEXT
);

-- 2. Criação da tabela de usuários
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    cpf VARCHAR(11) UNIQUE NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'ALUNO', -- 'ADMIN' ou 'ALUNO'
    status VARCHAR(20) NOT NULL DEFAULT 'ATIVO', -- 'ATIVO' ou 'BLOQUEADO'
    plan_id INT REFERENCES plans(id) ON DELETE RESTRICT, -- Impede deletar plano ativo
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 3. Criação da tabela de faturas (depende de usuários)
CREATE TABLE invoices (
    id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(id) ON DELETE CASCADE, -- Remove faturas se usuário sumir
    value DECIMAL(10,2) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDENTE', -- 'PENDENTE', 'PAGA', 'CANCELADA'
    due_date DATE NOT NULL,
    paid_at TIMESTAMP DEFAULT NULL
);
```
