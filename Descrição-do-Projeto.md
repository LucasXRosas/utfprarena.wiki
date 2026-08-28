Este projeto consiste no desenvolvimento de um sistema de back-end robusto e escalável para automatizar a gestão de arenas esportivas de beach tennis, focando no controle de acessos, cobrança de mensalidades e restrição de inadimplentes.

---
## Tema do Sistema
Desenvolvimento de um ecossistema de Back-End em PHP para o gerenciamento operacional e controle financeiro automatizado de Arenas Esportivas. O foco central está na automação do ciclo de vida das mensalidades, autenticação segura de usuários e mitigação de inadimplência por meio de um motor de regras de bloqueio e reativação automática de acessos.

## Objetivo do Projeto
O objetivo principal deste projeto é desenvolver uma API de back-end robusta e escalável, utilizando o ecossistema **PHP**, capaz de centralizar e automatizar a gestão operacional e financeira de complexos esportivos. A plataforma atua de forma estratégica na jornada do aluno e na saúde financeira do negócio através dos seguintes objetivos específicos:

* **Automação do Fluxo de Caixa:** Substituir processos manuais de cobrança por um ciclo automatizado de faturamento recorrente, garantindo previsibilidade financeira para a arena.
* **Mitigação Ativa da Inadimplência:** Implementar um motor de regras estritas que monitora o status de pagamento em tempo real, aplicando restrições lógicas de acesso (bloqueio automático) assim que o teto de tolerância (2 meses de atraso) é atingido.
* **Segurança e Rastreabilidade de Acessos:** Garantir a integridade dos dados e o controle de acesso ao ecossistema através de autenticação tradicional segura e arquitetura baseada em tokens (JWT), impedindo o uso da infraestrutura por usuários irregulares.
* **Reativação Instantânea de Operações:** Eliminar o gargalo operacional do desbloqueio manual, restabelecendo as permissões e o status ativo do aluno de forma imediata assim que a pendência financeira mínima for liquidada.

## Problemas Identificados 
No cenário real de gestão de complexos esportivos, foram mapeadas as seguintes dores que o sistema visa solucionar:
* **Evasão de Receita por Inadimplência:** Alunos frequentando a arena e utilizando os espaços mesmo com mensalidades atrasadas por longos períodos.
* **Sobrecarga na Gestão Manual:** Administradores gastando tempo revisando planilhas para descobrir quem pagou, quem está devendo e quem deve ter o acesso barrado.
* **Falhas de Segurança no Acesso:** Falta de um controle digital centralizado, permitindo que usuários não cadastrados ou irregulares utilizem as dependências da arena sem validação prévia.

## Funcionalidades Principais (Módulos)
* **Autenticação Segura:** Fluxo tradicional de cadastro e login com criptografia e tokens de sessão.
* **Gestão de Mensalidades:** Geração de faturas mensais e controle do fluxo de caixa dos alunos.
* **Bloqueio Automatizado:** Motor de regras que restringe o acesso de alunos com mais de 2 meses de mensalidades em atraso.

## Fora de Escopo
Para garantir a entrega do projeto dentro do prazo letivo da universidade, as seguintes funcionalidades foram explicitamente definidas como **fora de escopo** do back-end:
* **Desenvolvimento de Interface Visual (Front-End):** O projeto limita-se estritamente ao desenvolvimento da API (rotas, regras e banco de dados), não incluindo telas, aplicativos mobile ou interfaces web.
* **Integração Real com Gateways de Pagamento:** O sistema não fará chamadas reais para operadoras de cartão ou bancos (ex: API do Stripe, Mercado Pago ou bancos tradicionais). Os pagamentos serão simulados via endpoints de testes ou webhooks mockados.
* **Gateway Físico de Catracas:** O bloqueio é lógico (rejeição de requisições na API). O projeto não contempla a integração com hardware de catracas físicas ou leitores biométricos de portarias.
* **Agendamento Avulso de Quadras por Não-Alunos:** O sistema foca no modelo de mensalistas regulares da arena. Aluguéis avulsos de quadras por usuários externos não serão processados nesta versão.
