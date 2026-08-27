Esta página detalha as decisões arquiteturais, o ecossistema técnico e os exemplos práticos de implementação em PHP para o sistema de gerenciamento de arena.

---

## Padrão Arquitetural
O back-end é desenvolvido utilizando a versão estável do **PHP 8.x**, seguindo o paradigma de **Programação Orientada a Objetos (POO)** e a arquitetura em camadas estruturadas em:
* **Controllers:** Responsáveis por receber as requisições HTTP, validar os dados de entrada e retornar respostas JSON.
* **Services/Business Logic:** Onde residem as regras de negócio puras (cálculo de mensalidades e checagem de bloqueios).
* **Repositories/Models:** Camada encarregada da persistência e comunicação com o banco de dados via **PDO (PHP Data Objects)** de forma segura contra *SQL Injection*.

---

## Ecossistema e Dependências
O gerenciamento de pacotes do projeto é feito através do **Composer**. O arquivo `composer.json` inclui:
* **Autoload (PSR-4):** Para carregamento automático e organizado das classes.
* **firebase/php-jwt:** Biblioteca para geração e validação de tokens JWT no login tradicional.
* **vlucas/phpdotenv:** Para gerenciar variáveis de ambiente de forma segura (credenciais de banco de dados).

---

## Implementação das Regras de Negócio em PHP

### 1. Rotina de Verificação e Bloqueio (Script para CLI/Cron Job)
Este script PHP deve ser configurado no servidor (Crontab do Linux) para rodar todas as madrugadas de forma automatizada. Ele busca no banco de dados todos os usuários que violam a regra de inadimplência.


---

### 2. Gatilho de Desbloqueio Automático (Service PHP)
Método responsável por dar baixa no pagamento em PHP e verificar instantaneamente se o número de faturas pendentes caiu abaixo de 2 para reativar o aluno.
