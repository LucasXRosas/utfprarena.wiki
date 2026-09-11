Esta página apresenta os Diagramas de Atividades da API **Arena UTFPR**, elaborados seguindo as convenções padrão de UML (Unified Modeling Language) para modelagem de processos de negócio, condicionais, fluxos concorrentes e atualizações de estado do sistema.

---

# Vídeo Descritivo
> Em criação...
---

## Atividade 1: Gestão de Atores e Vinculação

Esta atividade descreve a criação de perfis de acesso pelo Gestor da Arena, mapeando a diferenciação de fluxos entre Alunos e Professores, a obrigatoriedade da vinculação e a instanciação do contrato inicial.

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
* Início: O Gestor da Arena acessa o módulo de cadastro de usuários.
* Entrada de Dados: O Gestor preenche o formulário informando Nome, CPF, E-mail, Telefone e seleciona o perfil do usuário.
* Validação de Formato e Regras de Perfil:
* Decisão de Perfil (Aluno vs. Professor):
    * Caminho A (Professor): O sistema valida os dados e envia para persistência do perfil de Professor sem a criação de mensalidades recorrentes.
    * Caminho B (Aluno): O sistema verifica a indicação obrigatória de um Professor responsável. Caso o campo esteja ausente, o formulário é rejeitado com mensagem de erro.
* Instanciação e Estado:
    * Para o Aluno, o sistema gera o primeiro ciclo financeiro [Objeto: Fatura (Status = PENDENTE)] e associa seu vínculo ao professor indicado.
    * O sistema finaliza definindo o nó objeto [Objeto: Usuario (Status = ATIVO)] e conclui o cadastro no banco de dados.
---

## Atividade 2: Processo de Cobrança e Baixa de Mensalidade

Esta atividade mapeia o faturamento periódico, a emissão de lembretes preventivos, a escolha do meio de pagamento e a baixa sincronizada via callback de Webhook ou liberação manual pelo gestor.

### Diagrama UML

```mermaid
stateDiagram-v2
    state "Processo Agendado / Cron" as Cron {
        [*] --> VarreduraVencimentos: Roda diariamente
        VarreduraVencimentos --> IdentificarVencimentos: Filtrar faturas com vencimento próximo
        IdentificarVencimentos --> ForkNotificacao: Faltando X dias
        
        state ForkNotificacao <<fork>>
        ForkNotificacao --> DispararEmail: [Via E-mail]
        ForkNotificacao --> DispararPush: [Via App/WhatsApp]
        
        state JoinNotificacao <<join>>
        DispararEmail --> JoinNotificacao
        DispararPush --> JoinNotificacao
    }

    state "Aluno / Cliente" as Aluno {
        JoinNotificacao --> ReceberAlerta: Notificado sobre faturamento
        ReceberAlerta --> EscolherPagamento: Acessa fatura aberta
        
        state EscolherPagamento <<choice>>
        EscolherPagamento --> SolicitacaoPIX: [Meio == PIX]
        EscolherPagamento --> SolicitacaoCartao: [Meio == Cartão]
    }

    state "Gateway de Pagamento / Adquirente" as Gateway {
        SolicitacaoPIX --> GerarPayloadPIX: Criar QR Code / Copia e Cola
        SolicitacaoCartao --> ProcessarTransacao: Autorizar transação de crédito
        
        GerarPayloadPIX --> ConfirmarGateway: Pagamento realizado pelo Aluno
        ProcessarTransacao --> ConfirmarGateway: Transação aprovada
        ConfirmarGateway --> DispararWebhook: Enviar Callback de pagamento
    }

    state "API / Sistema Arena" as API {
        DispararWebhook --> ProcessarBaixa: Recebe payload validado
        ProcessarBaixa --> AtualizarFatura: Alterar estado [Fatura: PAGO]
        AtualizarFatura --> RenovarCiclo: Prorrogar acesso por +30 dias
        RenovarCiclo --> [*]: Manter Status ATIVO
    }
```

## Detalhamento Textual
* Monitoramento Continuado: Um job agendado executa diariamente a busca por faturas cujo vencimento expira em $X$ dias.
* Disparo Concorrente de Alertas: Ao encontrar registros, o sistema executa um nó de garfo (Fork), disparando em paralelo as notificações via E-mail e Push/WhatsApp, sincronizando os fluxos em um nó de junção (Join).
* Processamento de Pagamento:
    * O aluno seleciona a fatura e opta por PIX (com geração de QR Code dinâmico) ou Cartão de Crédito/Débito.
    * A transação é processada na adquirente/gateway parceiro.
* Baixa e Transição de Estado:
    * O gateway dispara um Webhook para a API da Arena confirmando o recebimento.
    * O sistema executa a transição do nó objeto de [Fatura: PENDENTE] para [Fatura: PAGO], renovando a validade da assinatura do aluno por mais 30 dias com status ATIVO.

---

## Atividade 3: Régua de Inadimplência e Bloqueio Automático

Esta atividade descreve a verificação automatizada de pendências financeiras, a régua gradual de notificações preventivas por tempo de atraso, o bloqueio do aluno ao atingir o limite tolerado e o desbloqueio instantâneo após a quitação.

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

* Varredura Diária de Madrugada: A API executa uma rotina em segundo plano para contabilizar os dias de atraso das faturas abertas.
* Régua de Cobrança Preventiva (Nó de Decisão):
   * 7 dias de atraso: Envio do 1º aviso formal de cobrança.
   * 14 dias de atraso: Envio do 2º aviso de cobrança com alerta de suspensão iminente.
   * 21 dias de atraso: Envio do 3º e último aviso preventivo.
   * Os fluxos de notificação reconvergem em um nó de mescla (Merge) finalizando a execução do job.
* Suspensão Automatizada:
   * Ao atingir 30 dias de atraso ou acumular 2 faturas vencidas, o sistema realiza a alteração do nó objeto do aluno para [Usuario: BLOQUEADO].
   * As requisições ao endpoint de controle de acesso (CheckAccess) passam a retornar resposta negativa, impedindo a liberação de catracas ou a reserva de quadras.
* Reativação em Tempo Real:
    *Assim que a quitação da dívida é processada pela Atividade 2, o sistema dispara a transição imediata do nó objeto do aluno de volta para [Usuario: ATIVO], liberando o acesso às instalações instantaneamente.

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