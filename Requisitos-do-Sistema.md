# Requisitos do Sistema - Gerenciamento de Arena

Este documento detalha as funcionalidades, restrições e regras técnicas que guiam o desenvolvimento do back-end do sistema.

---

## 1. Requisitos Funcionais (RF)
Os requisitos funcionais descrevem as ações que o sistema deve ser capaz de executar.

### Módulo de Autenticação e Usuários
* **RF001 - Cadastro de Aluno:** O sistema deve permitir o autoregistro de alunos coletando Nome, E-mail, CPF, Telefone e Senha.
* **RF002 - Login de Usuário:** O sistema deve autenticar usuários (alunos e administradores) utilizando e-mail e senha tradicionais.
* **RF003 - Controle de Perfis (RBAC):** O sistema deve diferenciar as permissões entre o perfil `ALUNO` e o perfil `ADMINISTRADOR`.

### Módulo Financeiro
* **RF004 - Geração de Faturas:** O sistema deve gerar automaticamente uma nova fatura de mensalidade para cada aluno ativo a cada 30 dias.
* **RF005 - Registro de Pagamento:** O sistema deve permitir que um administrador dê baixa manual em uma fatura ou receba a confirmação via webhook de pagamento.
* **RF006 - Histórico Financeiro:** O aluno deve ser capaz de visualizar sua lista de faturas com os respectivos status (Paga, Pendente, Atrasada).

### Módulo de Controle de Acesso
* **RF007 - Validação de Entrada:** O sistema deve validar o status do aluno (Ativo/Bloqueado) no momento do login ou ao tentar realizar uma reserva.
* **RF008 - Bloqueio Automático:** O sistema deve alterar o status do aluno para `BLOQUEADO` caso o critério de inadimplência seja atingido.
* **RF009 - Desbloqueio Automático:** O sistema deve retornar o status do aluno para `ATIVO` assim que os débitos atrasados forem regularizados.

---

## 2. Requisitos Não Funcionais (RNF)
Os requisitos não funcionais definem os critérios de qualidade, técnicos e de segurança do software.

* **RNF001 - Segurança de Credenciais:** Todas as senhas devem ser criptografadas utilizando um algoritmo de hash robusto (como BCrypt) antes de serem salvas no banco.
* **RNF002 - Autenticação Stateless:** A sessão do usuário deve ser controlada via tokens JWT (JSON Web Tokens) com tempo de expiração definido.
* **RNF003 - Performance do Cron Job:** A rotina de varredura de inadimplentes deve rodar em horários de baixo pico (ex: 02:00 AM) para não impactar o banco de dados em horário comercial.
* **RNF004 - Persistência:** Os dados devem ser armazenados em um banco de dados relacional que garanta integridade referencial (ACID).

---

## 3. Regras de Negócio (RN)
As regras de negócio determinam as diretrizes operacionais da arena refletidas no código.

### RN001 - Critério de Bloqueio por Atraso
Um aluno será considerado elegível para bloqueio se possuir **2 ou mais faturas com status 'PENDENTE' e que já tenham ultrapassado a data de vencimento**. 
* *Nota:* O atraso parcial de apenas uma mensalidade não gera o bloqueio automático do acesso.

### RN002 - Critério de Desbloqueio
A conta do aluno será reativada de forma imediata quando o número de faturas vencidas em aberto for **menor que 2**, indicando que ele pagou ao menos uma das mensalidades atrasadas para sair da zona de corte.

### RN003 - Unicidade de Cadastro
Não deve ser permitido o cadastro de dois usuários com o mesmo **CPF** ou o mesmo **E-mail**.
