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
