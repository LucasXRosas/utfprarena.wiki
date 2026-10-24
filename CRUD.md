Esta página aborda sobre a entrega 4.2 CRUD

# **Link do Pull Request**
https://github.com/LucasXRosas/utfprarena/pull/7

# Link do Vídeo
> em criação...

# Entrega: Implementação do CRUD de Usuários — UTFPR Arena

## 1. Visão Geral

Esta entrega implementa a funcionalidade de gerenciamento de usuários no projeto **UTFPR Arena**, permitindo realizar as operações fundamentais de **CRUD**:

* **Create:** cadastrar um usuário;
* **Read:** listar usuários e consultar seus detalhes;
* **Update:** editar informações de um usuário;
* **Delete:** remover um usuário.

A funcionalidade também contempla **validações de dados**, **mensagens de retorno**, **paginação** e **proteções** relacionadas ao acesso administrativo.

---

## 2. Objetivos

* Implementar o fluxo de cadastro, consulta, edição e remoção de usuários.
* Separar as responsabilidades entre rotas, controlador, modelo e visualizações.
* Validar os dados recebidos antes de persistir alterações.
* Organizar a listagem de usuários por páginas.
* Permitir a verificação da funcionalidade por meio de testes automatizados.
* Integrar a implementação ao projeto principal por meio de *Pull Request*.

---

## 3. Organização da Implementação

Os principais arquivos envolvidos são:

| Arquivo | Responsabilidade |
| :--- | :--- |
| `app/Controllers/Admin/UsersController.php` | Coordena as ações de gerenciamento de usuários. |
| `app/Models/User.php` | Representa o usuário e suas operações de modelo. |
| `app/views/admin/users/index.phtml` | Apresenta a listagem de usuários. |
| `app/views/admin/users/new.phtml` | Apresenta o formulário de cadastro. |
| `app/views/admin/users/edit.phtml` | Apresenta o formulário de edição. |
| `app/views/admin/users/show.phtml` | Apresenta os detalhes de um usuário. |
| `config/routes.php` | Define o encaminhamento das requisições para as ações correspondentes. |
| `core/Database/ActiveRecord/Model.php` | Fornece a infraestrutura de persistência utilizada pelos modelos. |
| `lib/Paginator.php` | Dá suporte à paginação dos registros. |

A implementação utiliza uma estrutura baseada em **MVC (*Model-View-Controller*)**. O controlador coordena o fluxo da requisição, o modelo representa os dados e as operações relacionadas a eles, e as visualizações apresentam as informações na interface.

---

## 4. Funcionalidades Entregues

### 4.1. Cadastro de Usuários
O cadastro recebe os dados enviados pelo formulário e realiza verificações antes de solicitar a persistência do registro. Entre as verificações implementadas estão o preenchimento dos campos exigidos e a confirmação da senha.

O fluxo é coordenado pelo método `create()` de `UsersController.php`.

### 4.2. Listagem e Consulta
A listagem é coordenada pelo método `index()`. Ele prepara os dados necessários à página e solicita os registros ao modelo, que são apresentados pela visualização `app/views/admin/users/index.phtml`.

O projeto também possui a visualização `show.phtml` para exibir os detalhes de um usuário.

### 4.3. Atualização de Usuários
O método `update()` localiza o usuário pelo identificador, verifica os dados enviados e solicita a persistência das alterações. A confirmação da senha é verificada quando uma nova senha é informada.

### 4.4. Remoção de Usuários
O método `destroy()` valida o identificador, localiza o registro e coordena sua remoção. A implementação contém uma proteção para impedir que o administrador remova a própria conta durante a sessão.

### 4.5. Paginação
A listagem utiliza paginação, com **cinco registros por página**. A lógica é coordenada pelo controlador e conta com o suporte de `lib/Paginator.php`.

### 4.6. Mensagens de Retorno
A aplicação utiliza mensagens de sucesso e erro para informar o resultado das operações e ajudar o usuário a compreender quando uma ação não pode ser concluída.

---

## 5. Conceitos Aplicados

### CRUD
CRUD representa as quatro operações básicas de manipulação de registros: criação, leitura, atualização e exclusão. Nesta entrega, elas são aplicadas ao gerenciamento de usuários do UTFPR Arena.  
> **Referência:** FOWLER, Martin et al. *Patterns of Enterprise Application Architecture*. Boston: Addison-Wesley, 2002.

### MVC
O padrão MVC separa a aplicação em *Model*, *View* e *Controller*. Essa divisão ajuda a manter separadas as responsabilidades de dados, apresentação e coordenação das requisições.  
> **Referência:** FOWLER, Martin et al. *Patterns of Enterprise Application Architecture*. Boston: Addison-Wesley, 2002.

### Rotas RESTful
As rotas associam endereços e métodos HTTP às operações da aplicação. Em uma convenção RESTful, `GET` é usado para consulta, `POST` para criação, `PUT` para atualização e `DELETE` para remoção. Os caminhos e métodos efetivamente utilizados devem ser consultados em `config/routes.php`.  
> **Referência:** RICHARDSON, Leonard; RUBY, Sam. *RESTful Web Services*. Sebastopol: O'Reilly Media, 2007.

### Persistência e Active Record
A camada de modelo utiliza a infraestrutura de persistência do projeto para consultar e salvar dados. O padrão Active Record associa operações de persistência ao objeto que representa os dados.  
> **Referência:** FOWLER, Martin et al. *Patterns of Enterprise Application Architecture*. Boston: Addison-Wesley, 2002.

### Validação e Qualidade
A validação dos dados antes da persistência ajuda a evitar registros incompletos ou inconsistentes. As verificações devem ser avaliadas tanto em cenários válidos quanto inválidos.  
> **Referência:** SOMMERVILLE, Ian. *Software Engineering*. 10. ed. Pearson, 2015.

### Testes Automatizados
Testes unitários, de integração e de aceitação podem verificar diferentes níveis do comportamento da aplicação. Os arquivos de teste devem ser consultados para identificar os cenários efetivamente cobertos e os resultados obtidos.  
> **Referência:** MESZAROS, Gerard. *xUnit Test Patterns: Refactoring Test Code*. Boston: Addison-Wesley Professional, 2007.

### Integração Contínua
A integração contínua utiliza verificações automatizadas para fornecer feedback sobre alterações no código. Os *checks* e seus resultados devem ser conferidos diretamente no Pull Request.  
> **Referência:** HUMBLE, Jez; FARLEY, David. *Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation*. Boston: Addison-Wesley, 2010.

---

## 6. Testes e Validação

A rubrica de avaliação prevê a verificação dos seguintes cenários:

* Cadastro com dados incorretos;
* Cadastro com dados válidos;
* Atualização com dados incorretos;
* Atualização com dados válidos;
* Listagem de registros;
* Remoção de um registro;
* Paginação;
* Acesso a rotas restritas sem autenticação;
* Testes unitários de modelos e de outras classes, quando aplicáveis.

Arquivos de teste identificados na estrutura da entrega incluem:
* `tests/Acceptance/Admin/UsersCrudCest.php`
* `tests/Unit/Models/Users/UserTest.php`

> **Nota:** A existência de um arquivo de teste não garante, por si só, que todos os cenários da rubrica estejam cobertos ou que os testes estejam passando. A cobertura e os resultados devem ser confirmados executando os testes e examinando sua saída.

### Comandos de Teste
Os seguintes comandos são documentados no projeto:

```bash
# Executar a suíte de testes
./run test

# Executar testes de navegador/aceitação
./run test:browser

# Executar testes de integração de acesso
./run test tests/Integration/Access
```

## 7. Demonstração Manual Sugerida
Para apresentar a entrega, recomenda-se seguir esta ordem:

Abrir o painel administrativo e a área de gerenciamento de usuários.

Tentar cadastrar um usuário com dados inválidos e observar a validação.

Cadastrar um usuário com dados válidos.

Editar o usuário com dados inválidos e verificar a resposta.

Editar o usuário com dados válidos e confirmar a alteração.

Mostrar a listagem e os detalhes de um registro.

Remover um usuário de teste, sem excluir a conta administrativa.

Navegar entre as páginas da listagem, garantindo que existam registros suficientes.

Demonstrar o comportamento das rotas protegidas sem autenticação.

Executar os testes automatizados e apresentar os resultados reais.

## 8. Pull Request
A entrega foi associada ao Pull Request:

PR #7: [feat: construção do crud](https://github.com/LucasXRosas/utfprarena/pull/7)

Branch de origem: feature/crud

Branch de destino: main

O registro do Pull Request indica que ele foi integrado à branch main e apresenta seis verificações aprovadas. Para relatar quais verificações foram executadas, consulte a aba Checks do próprio Pull Request.

## 9. Critérios para a Apresentação
Durante a apresentação, demonstrar e explicar:

O objetivo da funcionalidade;

A arquitetura e os arquivos envolvidos;

O comportamento do CRUD em cenários válidos e inválidos;

A validação de dados e as mensagens de retorno;

A persistência dos registros;

A paginação;

As rotas e o controle de acesso;

Os testes existentes e seus resultados reais;

O Pull Request e os checks registrados.

## 10. Referências Bibliográficas
FOWLER, Martin; RICE, Dave; FOEMMEL, Matthew; HIEATT, Edward; MEE, Robert; STAFFORD, Randy. Patterns of Enterprise Application Architecture. Boston: Addison-Wesley, 2002.

HUMBLE, Jez; FARLEY, David. Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation. Boston: Addison-Wesley, 2010.

MESZAROS, Gerard. xUnit Test Patterns: Refactoring Test Code. Boston: Addison-Wesley Professional, 2007.

RICHARDSON, Leonard; RUBY, Sam. RESTful Web Services. Sebastopol: O'Reilly Media, 2007.

SOMMERVILLE, Ian. Software Engineering. 10. ed. Pearson, 2015.