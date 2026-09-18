Esta página documenta a estrutura de dados necessária para suportar o gerenciamento de usuários, faturas e o controle de bloqueio automatizado da arena de beach tennis.

---
## Vídeo de Apresentação
>Em criação...
---

## Diagrama Entidade-Relacionamento (Conceitual)

<img styles: width=100% height=auto alt="Diagrama Entidade-Relacionamento (DER)" src="https://github.com/user-attachments/assets/93f24e57-a43c-413d-bcf0-b0e8cef21fda" />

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

### 1. Diagrama de Atividade 1
* **Persistência de Usuários e Perfis:** A tabela `users` armazena os dados cadastrais (`full_name`, `cpf`, `email`, `phone`) e diferencia os papéis do sistema através do campo `role` (`student`, `teacher`, `manager`).
* **Regra de Vínculo Obrigatório:** O vínculo entre Aluno e Professor é garantido e persistido na tabela pivot `student_teacher`, vinculando `student_id` a `teacher_id`.
* **Geração do 1º Ciclo Financeiro:** Na criação do perfil do Aluno, o sistema instancia um registro na tabela `subscriptions` e gera a primeira cobrança pendente na tabela `invoices` com `status = 'pending'`.
* **Estado Inicial do Usuário:** O acesso é finalizado persistindo o campo `status = 'active'` na tabela `users`.

### 2. Diagrama de Atividade 2
* **Varredura Diária de Vencimentos:** O job agendado consulta a tabela `invoices` filtrando os registros com base na coluna `due_date` e `status = 'pending'`.
* **Escolha do Meio de Pagamento:** Quando o usuário efetua o pagamento, o meio escolhido (`pix`, `credit_card`, `debit_card`) é mapeado na coluna `method` da tabela `payments`.
* **Tratamento de Callback e Quitação:** O callback do Webhook gera uma inserção na tabela `payments` vinculada à chave estrangeira `invoice_id`.
* **Transição de Estado e Renovação:** A tabela `invoices` atualiza seu estado para `status = 'paid'`, enquanto a tabela `subscriptions` estende o campo `expires_at` por mais 30 dias.

### 3. Diagrama de Atividade 3
* **Cálculo de Inadimplência:** A rotina de varredura contabiliza a diferença de dias entre a data atual e a coluna `due_date` para faturas com `status = 'pending'` na tabela `invoices`.
* **Aplicação de Bloqueio Operacional:** Ao atingir 30 dias de atraso ou 2 faturas abertas, o campo `status` da tabela `users` transiciona de `'active'` para `'blocked'`.
* **Validação no Endpoint de Acesso (`CheckAccess`):** As tentativas de acesso consultam `users.status`. Caso bloqueado, a requisição é negada e persistida em `access_logs` com `granted = false` e `denial_reason = 'BLOQUEADO - Inadimplência'`.
* **Reativação em Tempo Real:** Assim que a fatura é quitada na tabela `payments`, o campo `users.status` retorna para `'active'`, registrando liberações futuras em `access_logs` (`granted = true`).

### 4. Uso de Inteligência Artificial
* **Ferramentas Utilizadas:** Gemini.
* **Finalidade:** Auxílio na estruturação das tabelas relacionais, validação dos tipos de dados de acordo com os estados dos diagramas UML e garantia de conformidade com os padrões de nomenclatura estipulados no projeto.
* **Exemplos de Prompts e Resultados:**
  * **Prompt:** *"Como modelar a estrutura da tabela pivot de vinculação entre alunos e professores mantendo a conformidade com as regras de nomenclatura N-N e integridade referencial?"*
  * **Resultado:** A IA sugeriu a criação da tabela `student_teacher` com as FKs `student_id` e `teacher_id` apontando para `users.id`, utilizando uma constraint de unicidade composta para evitar duplicidade de vínculos.

---

## 2. Banco de dados – Atendimento Completo dos Requisitos

### 1. Autenticação
Garantida pela tabela `users`, utilizando os campos `email` (único para identificação do usuário) e `cpf` (validação), integrando o atributo `status` para barrar a autenticação ou autorização de usuários inativos ou bloqueados.

### 2. CRUD
Operações de leitura, escrita, atualização e remoção lógica/física são suportadas em todas as entidades do sistema (`users`, `subscriptions`, `invoices`, `payments`, `access_logs`), mantendo o histórico de auditoria por meio dos campos `created_at` e `updated_at`.

### 3. Galeria de imagens (Relação 1xN)
Implementada através da tabela `user_photos`, que estabelece uma relação de um para muitos (1xN) com a entidade de usuários, permitindo o armazenamento de múltiplos comprovantes de pagamento ou fotos de perfil.
* **Tabela `user_photos`:**
  * `id` (PK)
  * `user_id` (FK -> `users.id`)
  * `image_path` (VARCHAR)
  * `created_at` (TIMESTAMP)

### 4. Relação NXN com Ajax
Representada pela tabela pivot `student_teacher`, permitindo a associação e dessassociação assíncrona (via requisições Ajax na interface) de múltiplos alunos a múltiplos professores.
* **Tabela `student_teacher`:**
  * `id` (PK)
  * `student_id` (FK -> `users.id`)
  * `teacher_id` (FK -> `users.id`)
  * `created_at` (TIMESTAMP)

---

## 1. Tipos de Campos - Utilização em Tabelas e Colunas

### 1. Campos de entrada: text, email, password, date, file
* `users.full_name` (`text` / VARCHAR)
* `users.email` (`email` / VARCHAR)
* `users.password` (`password` / VARCHAR)
* `invoices.due_date` (`date` / DATE)
* `subscriptions.starts_at` (`date` / DATE)
* `user_photos.image_path` (`file` / VARCHAR)

### 2. Campos de seleção: select
* `student_teacher.teacher_id` (Seleção do professor responsável no formulário de cadastro de aluno)
* `payments.invoice_id` (Seleção da fatura a ser quitada)

### 3. Opções múltiplas: checkbox
* Preferências de notificação ou permissões do usuário (armazenadas via array/JSON no campo `users.preferences` ou tabela auxiliar de configurações).

### 4. Escolha única: radio
* `users.role` (`manager`, `teacher`, `student`)
* `payments.method` (`pix`, `credit_card`, `debit_card`)

---