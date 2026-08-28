# Modelagem do Banco de Dados

Esta página documenta a estrutura de dados necessária para suportar o gerenciamento de usuários, faturas e o controle de bloqueio automatizado da arena.

---

## Diagrama Entidade-Relacionamento (Conceitual)
O sistema baseia-se em três entidades principais fortemente conectadas:
* **Usuário (User):** Armazena os dados cadastrais e o status de acesso.
* **Plano (Plan):** Define os valores e regras das mensalidades da arena.
* **Fatura (Invoice):** Registra cada cobrança mensal gerada para o aluno.

---

## 📐 Estrutura das Tabelas (Dicionário de Dados)

### 1. Tabela: `users`
Armazena alunos e administradores. O campo `status` é a chave para o bloqueio de acesso.

| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | UUID / INT | PK, Auto Increment | Identificador único do usuário. |
| `name` | VARCHAR(100) | NOT NULL | Nome completo. |
| `email` | VARCHAR(100) | NOT NULL, UNIQUE | E-mail utilizado para o login. |
| `password` | VARCHAR(255) | NOT NULL | Senha criptografada (Hash BCrypt). |
| `cpf` | VARCHAR(11) | NOT NULL, UNIQUE | CPF para validação e emissão de cobrança. |
| `role` | VARCHAR(20) | NOT NULL | Perfil do usuário: `'ADMIN'` ou `'ALUNO'`. |
| `status` | VARCHAR(20) | NOT NULL | Estado atual: `'ATIVO'` ou `'BLOQUEADO'`. |
| `plan_id` | UUID / INT | FK (plans.id), NULL | Plano atual do aluno (nulo se for Admin). |
| `created_at`| TIMESTAMP | DEFAULT NOW() | Data de criação da conta. |

### 2. Tabela: `plans`
Registra os planos oferecidos pela arena (mensal, trimestral, etc.).

| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | UUID / INT | PK, Auto Increment | Identificador único do plano. |
| `name` | VARCHAR(50) | NOT NULL | Nome do plano (ex: "Mensal Free Pass"). |
| `price` | DECIMAL(10,2)| NOT NULL | Valor cobrado mensalmente. |
| `description`| TEXT | NULL | Detalhes sobre o que o plano inclui. |

### 3. Tabela: `invoices`
Controla o histórico financeiro. O status `'PENDENTE'` combinado com a `due_date` ativa o motor de bloqueio.

| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | UUID / INT | PK, Auto Increment | Identificador único da fatura. |
| `user_id` | UUID / INT | FK (users.id), NOT NULL | Aluno atrelado à cobrança. |
| `value` | DECIMAL(10,2)| NOT NULL | Valor a ser pago (copiado do plano). |
| `status` | VARCHAR(20) | NOT NULL | Situação: `'PAGA'`, `'PENDENTE'` ou `'CANCELADA'`. |
| `due_date` | DATE | NOT NULL | Data de vencimento da mensalidade. |
| `paid_at` | TIMESTAMP | NULL | Data e hora em que o pagamento foi confirmado. |

---

## 🔍 Script SQL de Criação (DDL)
Você pode utilizar o script abaixo para inicializar o seu banco de dados (Exemplo em PostgreSQL/MySQL):

```sql
CREATE TABLE plans (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    description TEXT
);

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    cpf VARCHAR(11) UNIQUE NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'ALUNO',
    status VARCHAR(20) NOT NULL DEFAULT 'ATIVO',
    plan_id INT REFERENCES plans(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE invoices (
    id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    value DECIMAL(10,2) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDENTE',
    due_date DATE NOT NULL,
    paid_at TIMESTAMP
);
```
