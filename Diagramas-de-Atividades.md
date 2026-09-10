# Vídeos

---

# Sobre as atividades e diagramas
Esta página apresenta os Diagramas de Atividades da API **Arena UTFPR**, elaborados seguindo as convenções padrão de UML (Unified Modeling Language) para modelagem de processos de negócio, condicionais, fluxos concorrentes e atualizações de estado do sistema.

---

## Atividade 1: Gestão de Atores e Vinculação

Esta atividade descreve o fluxo de cadastro de usuários (Alunos e Professores) realizado pelo Gestor da Arena, estabelecendo os relacionamentos obrigatórios e a inicialização de contratos.

### Diagrama UML

```mermaid
stateDiagram-v2
    [*] --> InserirDados: Gestor acessa módulo de cadastro
    InserirDados --> ChecarPerfil: Dados inseridos (Nome, CPF, E-mail, Telefone)
    
    state ChecarPerfil <<choice>>
    ChecarPerfil --> CadastrarProfessor: [Perfil == Professor]
    ChecarPerfil --> VincularProfessor: [Perfil == Aluno]
    
    CadastrarProfessor --> DefineStatusAtivoProf: Cadastrar perfil sem cobranças recorrentes
    DefineStatusAtivoProf --> [*]: Status = ATIVO

    VincularProfessor --> GerarPrimeiraMensalidade: Exigir e associar Professor responsável
    GerarPrimeiraMensalidade --> DefineStatusAtivoAluno: Inicializar ciclo financeiro
    DefineStatusAtivoAluno --> [*]: Status = ATIVO
```

## Detalhamento Textual
1. Início: O Gestor da Arena acessa o módulo de cadastro.
2. Entrada de Dados: Insere informações cadastrais do usuário (Nome, CPF, E-mail, Telefone).
3. Decisão de Perfil (Aluno vs. Professor):
*  Caminho A (Professor): O sistema cadastra o perfil sem gerar cobranças ou mensalidades recorrentes. O status do perfil é definido como ATIVO.
*  Caminho B (Aluno): O sistema cadastra o aluno e exige obrigatoriamente a vinculação com um Professor responsável da Arena.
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
*  Monitoramento de Vencimento: O sistema monitora de forma continuada a data limite do plano do aluno.
*  Notificação Prévia: Faltando $X$ dias para o fim da mensalidade, o sistema dispara um aviso prévio notificando a proximidade do faturamento.
*  Seleção da Forma de Pagamento: O aluno escolhe a modalidade para efetuar o pagamento:
  *  PIX: O sistema gera o código Copia e Cola / QR Code com payload dinâmico.


