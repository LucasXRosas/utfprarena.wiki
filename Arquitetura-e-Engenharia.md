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
Este script PHP deve ser configurado no servidor (Crontab do Linux) para rodar todas as madrugadas de forma automatizada (ex: `0 2 * * * php /caminho/projeto/cron/verificar_bloqueios.php`). Ele busca no banco de dados todos os usuários que violam a regra de inadimplência e aplica o bloqueio de acesso.

```php
<?php

declare(strict_types=1);

require_once __DIR__ . '/../vendor/autoload.php';

use App\Services\BloqueioUsuarioService;
use App\Database\Connection;

try {
    echo "[" . date('Y-m-d H:i:s') . "] Iniciando rotina de verificação de inadimplência...\n";

    $pdo = Connection::getInstance();
    $bloqueioService = new BloqueioUsuarioService($pdo);

    $totalBloqueados =$bloqueioService->processarUsuariosInadimplentes();

    echo "[" . date('Y-m-d H:i:s') . "] Processo concluído com sucesso. Total de alunos bloqueados: {$totalBloqueados}\n";
    exit(0);
} catch (\Throwable $e) {
    fwrite(STDERR, "[" . date('Y-m-d H:i:s') . "] ERRO: " . $e->getMessage() . "\n");
    exit(1);
}