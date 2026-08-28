# Requisitos do Sistema - Gerenciamento de Arena

Este documento detalha as funcionalidades, restrições e regras técnicas que guiam o desenvolvimento do back-end do sistema.

---

## 1. Requisitos Funcionais (RF)
Os requisitos funcionais descrevem as ações que o sistema deve ser capaz de executar.

### Módulo de Autenticação e Usuários
* **RF001 - Autenticação de Usuários:** O sistema deve permitir o autoregistro de alunos coletando Nome, E-mail, CPF, Telefone e Senha.
* **RF002 - Cadastro de Clientes:** O sistema deve autenticar usuários (alunos e administradores) utilizando e-mail e senha tradicionais.
* **RF003 - Restrição de Acesso por Perfil:** Garantir que as funcionalidades do sistema sejam liberadas de acordo com o perfil do usuário, divididos em:
	* **Cliente:** Visualizar horários, realizar agendamentos e efetuar pagamentos.
	* **Professor:** Gerenciar suas turmas e visualizar os clientes vinculados às suas aulas.
	* **Gestor da Arena:** Controlar o funcionamento das quadras, visualizar relatórios financeiros da cobrança autônoma e gerenciar o cadastro de professores.
* **RF004 - Vínculo de Aluno e Professor:**  Permitir a associação de um cliente a um professor específico no momento da contratação de aulas ou planos de treinamento. 

### Módulo Financeiro
* **RF005 - Emissão Automática de Mensalidades:** Gerar automaticamente uma nova cobrança de fatura vinculada ao plano do aluno a cada ciclo recorrente de 30 dias.
* **RF006 -  Registro de Baixa de Pagamento:** Habilitar a conciliação financeira alterando o status da fatura após baixa manual por administrador ou via confirmação automatizada integrada a meios de pagamento digitais externos (como PIX ou cartão).
* **RF007 - Histórico Financeiro Individual:** Disponibilizar ao aluno a consulta detalhada de suas parcelas e faturas com os respectivos status de pagamento.

### Módulo de Controle de Acesso
* **RF008 - Verificação Automática de Acesso:** Validar o status cadastral e financeiro (Ativo/Bloqueado) de forma automatizada tanto nas barreiras de controle de ingresso físico na arena quanto nas tentativas de reservas de quadras
* **RF009 - Bloqueio Automatizado por Inadimplência:** Alterar o status do aluno para 'BLOQUEADO' caso as regras financeiras de corte sejam estouradas.
* **RF010 - Reativação Automática de Cadastro:**  Restabelecer o status do aluno para 'ATIVO' 
imediatamente após a regularização das pendências totalitárias obrigatórias

---

## 2. Requisitos Não Funcionais (RNF)
Os requisitos não funcionais definem os critérios de qualidade, técnicos e de segurança do software.

* **RNF001 - Segurança e Privacidade de Credenciais:** Todas as senhas de usuários devem ser protegidas por algoritmos de descaracterização irreversível antes do armazenamento, garantindo que nenhum operador do sistema, administrador ou invasor tenha acesso às senhas originais dos alunos. 
* **RNF002 - Sessões Seguras e Independentes:** O sistema deve validar a identidade do usuário a cada requisição de forma segura, sem armazenar dados voláteis no servidor, garantindo estabilidade nas conexões mesmo com múltiplos acessos simultâneos e aplicando tempo limite de inatividade por segurança. 
* **RNF003 - Processamento em Horário de Baixo Impacto:** A rotina diária de verificação financeira e aplicação de bloqueios deve ser executada de forma automatizada fora do horário comercial (durante a madrugada), garantindo que o sistema funcione com velocidade máxima para os clientes durante o dia. 
* **RNF004 - Integridade e Confiabilidade dos Dados Financeiros:** O armazenamento das informações deve seguir padrões rigorosos de transação bancária, garantindo que nenhuma falha de energia ou interrupção de rede salve dados pela metade, assegurando a exatidão dos históricos de pagamentos. 

---

## Requisitos Técnicos

A infraestrutura back-end foi desenhada com foco em desempenho, segurança de dados e facilidade de manutenção.

| Componente | Tecnologia Sugerida / Utilizada | Justificativa |
| :--- | :--- | :--- |
| **Linguagem / Runtime** | Node.js (TypeScript) *ou* Java (Spring Boot) | Garantia de forte tipagem, grande suporte da comunidade e ecossistema maduro para construção de APIs REST seguras e escaláveis. |
| **Framework Web** | Express / NestJS *(se Node)* ou Spring Boot *(se Java)* | Facilita a criação de endpoints padronizados, injeção de dependências e middleware para validação de autenticação/autorização. |
| **Banco de Dados** | PostgreSQL | Banco relacional robusto com total suporte a transações ACID (RNF004), essencial para garantir a integridade dos dados financeiros sem inconsistências. |
| **ORM / Query Builder** | Prisma / TypeORM *(Node)* ou JPA / Hibernate *(Java)* | Mapeamento objeto-relacional seguro que previne ataques de SQL Injection e agiliza a manipulação das entidades do sistema. |
| **Autenticação** | JWT (JSON Web Tokens) + Bcrypt | Implementação de autenticação *stateless* (RNF002) com criptografia hash irreversível para senhas de usuários (RNF001). |
| **Processamento em Segundo Plano** | Node-Cron / BullMQ *(Node)* ou Spring Scheduler *(Java)* | Execução automatizada diária em horários de baixo tráfego (RNF003) para verificação de pendências e atualização de status de bloqueio. |

---

## 3. Regras de Negócio (RN)
As regras de negócio determinam as diretrizes operacionais da arena refletidas no código.

### RN001 - Gatilho de Bloqueio Automático:
A suspensão temporária do direito de uso da arena deve ocorrer automaticamente apenas se o aluno acumular duas ou mais faturas vencidas e não pagas simultaneamente.

### RN002 - Régua de Cobrança e Notificações Preventivas:
 O atraso de uma única fatura ativa não gera o desligamento imediato, mas aciona uma régua de notificações automáticas para incentivar a adimplência antes do bloqueio definitivo:
No dia do vencimento: Envio de lembrete de cobrança preventiva.
* **Após 7 dias de atraso:** Envio do primeiro aviso formal de pendência financeira.
* **Após 14 dias de atraso:** Envio do segundo aviso, alertando sobre a proximidade do teto de tolerância do sistema.
* **Após 21 dias de atraso:** Envio do último alerta de notificação extrajudicial informando sobre a iminência da suspensão dos serviços caso uma nova fatura venha a vencer.


### RN003 - Desbloqueio Dinâmico e Instantâneo:
A reativação da conta e a liberação imediata do acesso do aluno às quadras e reservas ocorrem de forma automatizada assim que o total de parcelas vencidas restantes no sistema for estritamente menor que duas.