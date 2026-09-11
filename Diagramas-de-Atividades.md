Esta página apresenta os Diagramas de Atividades da API **Arena UTFPR**, elaborados seguindo as convenções padrão de UML (Unified Modeling Language) para modelagem de processos de negócio, condicionais, fluxos concorrentes e atualizações de estado do sistema.

---

# Vídeo Descritivo
> Em criação...
---

## Atividade 1: Gestão de Atores e Vinculação

Esta atividade descreve o fluxo de cadastro de usuários (Alunos e Professores) realizado pelo Gestor da Arena, estabelecendo os relacionamentos obrigatórios e a inicialização de contratos.

### Diagrama UML

```mermaid
stateDiagram-v2
    state "Gestor da Arena" as Gestor {
        [*] --> SolicitarCadastro: Acessa módulo de cadastro
        SolicitarCadastro --> PreencherFormulario: Informa Nome, CPF, E-mail e Telefone
        PreencherFormulario --> EnviarCadastro: Submete dados cadastrais
    }

    state "API / Sistema" as Sistema {
        EnviarCadastro --> ValidaFormulario: Recebe e valida dados
        
        state ValidaFormulario <<choice>>
        ValidaFormulario --> ProcessarProf: [Perfil == Professor]
        ValidaFormulario --> ChecarVinculoProf: [Perfil == Aluno]
        
        ChecarVinculoProf --> ExigirVinculo: [Sem Professor Vinculado]
        ExigirVinculo --> PreencherFormulario: Exibir erro de vínculo obrigatório
        
        ChecarVinculoProf --> ProcessarAluno: [Professor Válido Selecionado]
        
        ProcessarProf --> CriarUsuarioProf: Persistir perfil Professor
        ProcessarAluno --> CriarUsuarioAluno: Persistir perfil Aluno e associar Professor
        
        CriarUsuarioProf --> EndChoice: Mescla de perfis
        CriarUsuarioAluno --> GerarPrimeiraFatura: Criar cobrança do 1º ciclo
        GerarPrimeiraFatura --> EndChoice: Mescla de perfis
        
        state EndChoice <<choice>>
        EndChoice --> FinalizarCadastro: Definir status inicial
    }

    state "Banco de Dados / Repositório" as BD {
        FinalizarCadastro --> SalvarRegistro: [Objeto: Usuario (Status = ATIVO)]
        SalvarRegistro --> [*]: Cadastro Concluído
    }
```

## Detalhamento Textual
1. Início: O Gestor da Arena acessa o módulo de cadastro.
2. Entrada de Dados: Insere informações cadastrais do usuário (Nome, CPF, E-mail, Telefone).
3. Decisão de Perfil (Aluno vs. Professor):
* Caminho A (Professor): O sistema cadastra o perfil sem gerar cobranças ou mensalidades recorrentes. O status do perfil é definido como ATIVO.
* Caminho B (Aluno): O sistema cadastra o aluno e exige obrigatoriamente a vinculação com um Professor responsável da Arena.
4. Inicialização do Aluno: O sistema gera o primeiro ciclo de mensalidade e define o status inicial do aluno como ATIVO.

---

## Atividade 2: Processo de Cobrança e Baixa de Mensalidade

Esta atividade detalha o ciclo de vida do faturamento regular, a notificação prévia ao aluno, a escolha e processamento da forma de pagamento (PIX ou Cartão) e o recebimento de confirmações via Webhook ou baixa manual executada pelo gestor.

### Diagrama UML

```mermaid
stateDiagram-v2
    [*] --> MonitorarVencimento: Sistema monitora data limite do plano
    MonitorarVencimento --> DispararAvisoPrevio: Faltando X dias para o vencimento
    DispararAvisoPrevio --> SelecionarFormaPagamento: Aluno recebe notificação
    
    state SelecionarFormaPagamento <<choice>>
    SelecionarFormaPagamento --> ProcessarPIX: [Opção == PIX]
    SelecionarFormaPagamento --> ProcessarCartao: [Opção == Cartão de Crédito/Débito]
    
    ProcessarPIX --> AguardarConfirmacao: Gerar QR Code / Copia e Cola dinâmico
    ProcessarCartao --> AguardarConfirmacao: Enviar transação para adquirente/gateway
    
    AguardarConfirmacao --> RegistrarBaixa: Receber confirmação (Webhook ou Baixa Manual)
    RegistrarBaixa --> RenovacaoCiclo: Alterar status da fatura para PAGO
    RenovacaoCiclo --> [*]: Manter aluno ATIVO e renovar ciclo de 30 dias
```

## Detalhamento Textual
* Monitoramento de Vencimento: O sistema monitora de forma continuada a data limite do plano do aluno.
* Notificação Prévia: Faltando $X$ dias para o fim da mensalidade, o sistema dispara um aviso prévio notificando a proximidade do faturamento.
* Seleção da Forma de Pagamento: O aluno escolhe a modalidade para efetuar o pagamento:
    * PIX: O sistema gera o código Copia e Cola / QR Code com payload dinâmico.
    * Cartão de Crédito/Débito: O sistema processa a transação financeira junto à adquirente/gateway.
* Confirmação e Baixa:
    * O sistema recebe a confirmação do pagamento (via retorno de Webhook do gateway ou por baixa manual registrada pelo gestor).
    * O sistema registra a baixa do pagamento e altera a fatura para o status PAGO.
* Manutenção de Acesso: O cadastro do aluno é mantido com status ATIVO e o ciclo de 30 dias da mensalidade é renovado.

---

## Atividade 3: Régua de Inadimplência e Bloqueio Automático

Esta atividade mapeia a verificação diária de pendências financeiras, a régua gradual de cobrança preventiva conforme o tempo de atraso, o bloqueio automatizado do acesso e o fluxo de reativação instantânea mediante quitação dos débitos.

### Diagrama UML

```mermaid
stateDiagram-v2
    state "Processo Agendado / Cron" as Cron {
        [*] --> ChecagemInadimplencia: Executa na madrugada (02:00h)
        ChecagemInadimplencia --> AvaliarDiasAtraso: Buscar faturas vencidas
    }

    state "API / Sistema" as Sistema {
        state AvaliarDiasAtraso <<choice>>
        AvaliarDiasAtraso --> Regua7Dias: [Atraso == 7 dias]
        AvaliarDiasAtraso --> Regua14Dias: [Atraso == 14 dias]
        AvaliarDiasAtraso --> Regua21Dias: [Atraso == 21 dias]
        AvaliarDiasAtraso --> AplicarBloqueio: [Atraso >= 30 dias ou >= 2 Faturas Vencidas]
        AvaliarDiasAtraso --> MergeRegua: [Sem critérios de ação hoje]

        Regua7Dias --> EnviarAviso1: Disparar 1º Lembrete
        Regua14Dias --> EnviarAviso2: Disparar 2º Lembrete
        Regua21Dias --> EnviarAviso3: Disparar 3º Lembrete
        
        EnviarAviso1 --> MergeRegua
        EnviarAviso2 --> MergeRegua
        EnviarAviso3 --> MergeRegua

        state MergeRegua <<choice>>
        MergeRegua --> [*]: Finalizar varredura do dia

        AplicarBloqueio --> AlterarEstadoAluno: Atualizar [Usuario: BLOQUEADO]
        AlterarEstadoAluno --> NotificarBloqueio: Enviar aviso de suspensão ao aluno
        NotificarBloqueio --> BloquearCatraca: Negar requisições do endpoint CheckAccess
    }

    state "Fluxo Reativo de Quitacao" as Reativacao {
        BloquearCatraca --> AguardarPagamento: Aluno impedido de acessar
        AguardarPagamento --> IdentificarQuitacao: Aluno quita débitos em atraso
        IdentificarQuitacao --> DesbloqueioInstantaneo: Executa Baixa de Mensalidade
        DesbloqueioInstantaneo --> [*]: Restabelecer [Usuario: ATIVO]
    }
```

## Detalhamento Textual

* Checagem Diária de Inadimplência: O sistema executa uma varredura diária automatizada (processamento de madrugada) para verificar faturas em aberto após o vencimento.
* Ciclo de Cobrança / Régua de Avisos:
   * 7 dias de atraso (Semana 1): O sistema dispara o 1º Aviso de Inadimplência (via WhatsApp/E-mail).
   * 14 dias de atraso (Semana 2): O sistema dispara o 2º Aviso de Inadimplência.
   * 21 dias de atraso (Semana 3): O sistema dispara o 3º Aviso de Inadimplência.
* Bloqueio Automático de Acesso (30 Dias / 1 Mês de Atraso):
   * Caso o pagamento não seja identificado ao completar 30 dias de atraso, o sistema altera automaticamente o status do aluno para BLOQUEADO.
   * Ação na Arena: O acesso às quadras e a validação de entrada na catraca física são negados para o aluno.
* Desbloqueio (Reativação Instantânea):
   * Caso o aluno efetue o pagamento da pendência em atraso, a atividade de Baixa de Mensalidade é acionada e o status retorna para ATIVO instantaneamente.

---

# Uso de Inteligência Artificial

No desenvolvimento da Entrega 2, foram utilizadas ferramentas de Inteligência Artificial Generativa para validação da notação UML, refinamento da lógica de estados e conversão dos requisitos para sintaxe Mermaid.js.

## Ferramentas Utilizadas

Gemini: Utilizados no apoio à estruturação dos diagramas de atividades UML, alinhamento dos nós de decisão e garantia de conformidade com a literatura de modelagem orientada a objetos.

## Finalidades do Uso

1. Modelagem e Estruturação de UML: Mapeamento dos cenários de uso para identificar pontos de decisão (<<choice>>), guardas de transição e fluxos alternativos.
2. Geração e Validação em Mermaid.js: Conversão das regras textuais dos processos para código de diagramação gráfica interpretado nativamente pela Wiki do GitHub.
3. Conformidade Metodológica: Verificação das convenções UML baseadas na literatura recomendada da disciplina (Análise e Design Orientados a Objetos para Sistemas de Informação).

## Exemplos de Prompts e Resultados
### Exemplo 1: Mapeamento da Decisão de Perfil no Cadastro
* Prompt Enviado:

"Como representar em um Diagrama de Atividades UML no Mermaid.js um ponto de decisão no cadastro onde o perfil 'Professor' é ativado diretamente sem cobrança e o perfil 'Aluno' exige o vínculo com um professor e gera a primeira fatura?"

* Resultado Obtido:
A IA gerou o diagrama com o elemento <<choice>> conectando as duas ramificações exclusivas e detalhando as ações específicas de cada perfil até a transição para o estado final.

### Exemplo 2: Estruturação da Régua de Inadimplência em Cron Job
* Prompt Enviado:

"Escreva um diagrama de atividades em Mermaid.js indicando uma rotina diária de checagem financeira que dispara notificações aos 7, 14 e 21 dias de atraso, bloqueia o usuário aos 30 dias e reativa o acesso instantaneamente após a baixa da fatura."

* Resultado Obtido:

A IA produziu a estrutura gráfica da Atividade 3 com a ramificação baseada nas janelas temporais de atraso e o ciclo de desbloqueio vinculado à Baixa de Mensalidade.