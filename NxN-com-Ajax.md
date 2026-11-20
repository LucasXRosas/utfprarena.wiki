Esta página aborda sobre a entrega 4.4: NxN com Ajax

| | |
|---|---|
| **Vídeo Entrega**| em criação... |
| **Pull Request** | https://github.com/LucasXRosas/utfprarena/pull/13 |
| **Branch** | `feature/turmas-nxn` |
| **Funcionalidades** | Relação NxN turma x aluno com matrícula via Ajax |

---

## 1. O que foi entregue

O UTFPR Arena agora tem **turmas de treino**. Uma turma possui **N alunos** e um aluno pode participar de **N turmas**: é uma relação **muitos-para-muitos (NxN)**, guardada na tabela pivô `class_enrollments`.

| Funcionalidade | Quem usa | Onde |
|---|---|---|
| Cadastrar, listar e excluir turmas | Administrador | `/admin/classes` |
| Ver os alunos de uma turma | Administrador | `/admin/classes/{id}` |
| **Matricular aluno na turma (Ajax)** | Administrador | botão **Matricular** em `/admin/classes/{id}` |
| **Remover aluno da turma (Ajax)** | Administrador | botão **Remover** em `/admin/classes/{id}` |
| Ver as turmas de um atleta | Administrador | card **Turmas do Atleta** em `/admin/users/{id}` |
| Ver as próprias turmas | Aluno | card **Minhas Turmas** em `/dashboard` |

### Regras de negócio

- O mesmo aluno **não pode ser matriculado duas vezes** na mesma turma.
- Só usuários com perfil **aluno** podem ser matriculados.
- Cada turma tem um número de **vagas**. Turma cheia aparece como **LOTADA** e não aceita novas matrículas.
- Uma turma **com alunos matriculados não pode ser excluída**. É preciso remover as matrículas antes.
- Remover um aluno da turma apaga **só o vínculo**: a turma e o aluno continuam existindo.

---

## 2. Como funciona

### 2.1 Banco de dados

| Tabela | Colunas principais | Restrições |
|---|---|---|
| `training_classes` | `id`, `name`, `level`, `schedule`, `capacity` | `name` único |
| `class_enrollments` (pivô) | `id`, `training_class_id`, `user_id`, `created_at` | `UNIQUE (training_class_id, user_id)`; FK para a turma com `ON DELETE RESTRICT`; FK para o aluno com `ON DELETE CASCADE` |

- O **índice único composto** impede matrícula duplicada direto no banco, mesmo que duas requisições cheguem ao mesmo tempo.
- O **RESTRICT** impede excluir uma turma que ainda tem alunos (erro MySQL 1451).
- O **CASCADE** remove as matrículas quando um atleta é excluído do sistema.

### 2.2 Ajax

A matrícula e a remoção são feitas **sem recarregar a página**:

1. O JavaScript ([`public/assets/js/enrollments.js`](https://github.com/LucasXRosas/utfprarena/blob/main/public/assets/js/enrollments.js)) intercepta o envio do formulário.
2. Envia a requisição em segundo plano com o cabeçalho `Accept: application/json`, usando `XMLHttpRequest` dentro de uma `Promise`, consumida com `async/await`.
3. O servidor responde **JSON** com o status HTTP adequado.
4. O JavaScript atualiza a tabela de alunos, o contador de vagas e a lista de alunos disponíveis.

| Ação | Requisição | Respostas |
|---|---|---|
| Matricular | `POST /admin/classes/{class_id}/enrollments` (campo `user_id`) | `201` matriculado · `422` erro de validação · `404` turma inexistente |
| Remover | `DELETE /admin/classes/{class_id}/enrollments/{user_id}` | `200` removido · `404` aluno não está na turma |

Exemplo de resposta:

```json
{
  "success": true,
  "message": "Aluno Beatriz Lima matriculado com sucesso na turma Kids - Sábado 10h!",
  "errors": {},
  "student": { "id": 4, "name": "Beatriz Lima", "email": "beatriz@arena.com", "status": "active" },
  "training_class": { "id": 4, "name": "Kids - Sábado 10h", "capacity": 10, "students_count": 1, "is_full": false },
  "available_students": [ { "id": 2, "name": "Aluno Beach Tennis", "email": "aluno@arena.com" } ]
}
```

Para acompanhar no navegador: **F12 → Network → filtro Fetch/XHR**. Na aba **Console** aparecem os estados da requisição (`readyState` de 1 a 4).

Sem JavaScript, os mesmos formulários continuam funcionando: o servidor responde com redirecionamento e mensagem na tela.

### 2.3 Framework

A relação usa a classe [`BelongsToMany`](https://github.com/LucasXRosas/utfprarena/blob/main/core/Database/ActiveRecord/BelongsToMany.php) do framework nos dois sentidos:

```php
// app/Models/TrainingClass.php — alunos da turma
public function students(): BelongsToMany
{
    return $this->BelongsToMany(User::class, 'class_enrollments', 'training_class_id', 'user_id');
}

// app/Models/User.php — turmas do aluno (mesma pivô, chaves invertidas)
public function trainingClasses(): BelongsToMany
{
    return $this->BelongsToMany(TrainingClass::class, 'class_enrollments', 'user_id', 'training_class_id');
}
```

Com isso, `$turma->students` e `$aluno->trainingClasses` retornam os registros relacionados.

---

## 3. Como executar

### Pré-requisitos

- [Docker](https://docs.docker.com/engine/install/) e [Docker Compose](https://docs.docker.com/compose/install/)

### Passo a passo

```bash
git clone https://github.com/LucasXRosas/utfprarena.git
cd utfprarena
cp .env.example .env
./run composer install
./run up -d
./run db:reset        # cria as tabelas, incluindo training_classes e class_enrollments
./run db:populate     # usuários, quadras, faturas, turmas e matrículas de exemplo
```

No Linux, para o upload de imagens das entregas anteriores:

```bash
sudo chown -R www-data:www-data public/assets/uploads
```

Acesse **http://localhost:8000**.

### Dados de acesso

| Perfil | E-mail | Senha |
|---|---|---|
| Administrador | `admin@arena.com` | `admin123` |
| Aluno | `aluno@arena.com` | `aluno123` |
| Aluno bloqueado | `bloqueado@arena.com` | `aluno123` |

### Turmas criadas pelo populate

| Turma | Vagas | Alunos |
|---|---|---|
| Iniciante - Terça e Quinta 19h | 8 | Aluno Beach Tennis, Beatriz Lima, Carlos Eduardo |
| Intermediário - Segunda e Quarta 20h | 6 | Aluno Beach Tennis, Eduardo Mendes |
| Avançado - Sábado 9h | 4 | Carlos Eduardo |
| Kids - Sábado 10h | 10 | nenhum (pode ser excluída) |

### Roteiro para testar

1. Entre como **administrador** e clique em **Turmas** na barra de navegação.
2. Abra a turma **Avançado**, escolha um aluno e clique em **Matricular**. O aluno aparece na lista sem a página recarregar.
3. Clique em **Remover** em um aluno. Ele sai da lista e volta para as opções de matrícula.
4. Em **Turmas**, tente excluir a turma **Iniciante**: o sistema bloqueia, porque ela tem alunos. Exclua a **Kids**, que está vazia.
5. Entre como **aluno** e veja o card **Minhas Turmas** na Área do Aluno.

---

## 4. Testes automatizados

```bash
./run test tests/Unit          # testes unitários
./run test tests/Integration   # testes de controller e de acesso
./run test:browser             # testes de aceitação (Selenium)
./run phpcs && ./run phpstan   # qualidade de código
```

| Tipo | Arquivo | O que cobre |
|---|---|---|
| Aceitação | `tests/Acceptance/Admin/TrainingClassesCest.php` | Registro, visualização e remoção da relação; Ajax sem recarregar a página; turma lotada; exclusão bloqueada por dependências; aluno sem acesso à gestão |
| Unitário | `tests/Unit/Models/TrainingClassTest.php` | Validações, matrícula e remoção, duplicidade, lotação, índice único, RESTRICT e CASCADE no banco |
| Unitário | `tests/Unit/Models/EnrollmentTest.php` | Validações da tabela pivô e relações `BelongsTo`/`HasMany` |
| Unitário | `tests/Unit/Core/Database/BelongsToManyTest.php` | A classe `BelongsToMany` do framework, nos dois sentidos |
| Controller | `tests/Integration/Controllers/TrainingClassesControllersTest.php` | Páginas de turmas, respostas JSON do Ajax e funcionamento sem JavaScript |
| Acesso | `tests/Integration/Access/AuthenticatedRoutesAccessTest.php` | Rotas de turmas e matrículas bloqueadas sem login (redirecionamento para `/login`, ou `401` em JSON para Ajax) |

**Resultado:** 174 testes unitários, 83 de integração e 32 de aceitação passando; PHPCS e PHPStan sem erros.

---

## 5. Uso de Inteligência Artificial

- **Ferramenta utilizada:** Claude Code (Anthropic).
- **Finalidade:** apoio na implementação da relação NxN (schema, models, controllers e views), no JavaScript do Ajax, na escrita dos testes automatizados e na documentação (README, roteiro de gravação e esta página).
- **Revisão:** todo o código foi revisado pelo grupo e validado com a suíte completa de testes, PHPCS e PHPStan antes do Pull Request.

**Exemplo de prompt e resultado:**

- *Prompt:* "Crie uma nova branch e nela implemente os requisitos da imagem (relação NxN com demonstração de registro, remoção, visualização, remoção com dependências e Ajax, conceitos, código e testes) e um roteiro.md explicando cada alteração para a gravação do vídeo."
- *Resultado:* branch `feature/turmas-nxn` com as turmas e a tabela pivô `class_enrollments`, matrícula e remoção via Ajax, testes de aceitação, unitários, de controller e de acesso, e o arquivo `roteiro.md` com o roteiro do vídeo.

## Referências bibliográficas

Todas as referências usadas no roteiro, reunidas num só lugar. Elas aparecem em três formatos:
- **Parte 1:** por conceito, na ordem da rubrica, com livro e capítulo. É o que deve ser mostrado ou citado no vídeo.
- **Parte 2:** lista completa dos livros em formato ABNT, em ordem alfabética.
- **Parte 3:** fontes complementares que não são livros (artigo e normas técnicas).

### Parte 1 — Referência de livro de cada conceito (rubrica 1.5)

| # | Conceito da rubrica | Livro (autor, edição, ano) | Capítulo |
|---|---|---|---|
| 1 | Definição conceitual de NxN | *Sistemas de Banco de Dados* — Elmasri e Navathe, 7. ed., Pearson, 2018 | **Cap. 3** "Modelagem de dados usando o modelo Entidade-Relacionamento (ER)", seção 3.4 (razão de cardinalidade M:N) · **Cap. 9** "Projeto de banco de dados relacional por mapeamento ER e EER para relacional", seção 9.1, passo 5 (mapeamento de relacionamentos binários M:N) |
| 1 | *(complementar)* | *Projeto de Banco de Dados* — Heuser, 6. ed., Bookman, 2009 | **Cap. 5** "Transformações entre modelos" (relacionamento n:n vira tabela) |
| 2 | `index unique: true` | *Sistemas de Banco de Dados* — Elmasri e Navathe, 7. ed., Pearson, 2018 | **Cap. 5** "O modelo de dados relacional e as restrições em bancos de dados relacionais", seção 5.2 (restrições de chave) · **Cap. 17** "Estruturas de indexação para arquivos e projeto físico de banco de dados", seção 17.4 (índices em chaves múltiplas) |
| 2 | *(complementar)* | *Sistema de Banco de Dados* — Silberschatz, Korth e Sudarshan, 7. ed., GEN LTC, 2020 | **Cap. 14** "Indexação" |
| 3 | Definição de Ajax | *JavaScript: O Guia Definitivo* — Flanagan, 6. ed., Bookman, 2013 | **Cap. 18** "HTTP com scripts" (introdução e seção 18.1 "Usando XMLHttpRequest") |
| 4 | Requisição síncrona × assíncrona | *JavaScript: O Guia Definitivo* — Flanagan, 6. ed., Bookman, 2013 | **Cap. 18** "HTTP com scripts", seção 18.1.2, subseção "Respostas síncronas" |
| 4 | *(complementar)* | *JavaScript: O Guia Definitivo* — Flanagan, 7. ed., Bookman, 2022 | **Cap. 13** "JavaScript assíncrono", seção 13.1 |
| 5 | Definição e estrutura do JSON | *O Melhor do JavaScript* — Crockford, Alta Books, 2008 | **Apêndice E** "JSON" |
| 5 | *(complementar)* | *JavaScript: O Guia Definitivo* — Flanagan, 7. ed., Bookman, 2022 | **Cap. 11** "A biblioteca-padrão de JavaScript", seção 11.6 "Serialização e análise de JSON" |
| 6 | Estados da requisição (readyState) | *JavaScript: O Guia Definitivo* — Flanagan, 6. ed., Bookman, 2013 | **Cap. 18** "HTTP com scripts", seção 18.1.2 "Recuperando a resposta" (tabela 18-1, valores de `readyState`) |
| 7 | Async, Promise e await | *JavaScript: O Guia Definitivo* — Flanagan, 7. ed., Bookman, 2022 | **Cap. 13** "JavaScript assíncrono", seções 13.2 "Promessas" e 13.3 "async e await" |
| — | Framework: BelongsToMany / Active Record (Seção 3.2) | *Padrões de Arquitetura de Aplicações Corporativas* — Fowler, Bookman, 2006 | **Cap. 10** "Padrões de arquitetura de fontes de dados" (Active Record) · **Cap. 12** "Padrões estruturais objeto-relacionais" (Association Table Mapping) |

### Parte 2 — Livros (ABNT, ordem alfabética)

1. CROCKFORD, Douglas. **O melhor do JavaScript**. Rio de Janeiro: Alta Books, 2008.
   - Apêndice E – JSON. → *Conceito 5.*

2. ELMASRI, Ramez; NAVATHE, Shamkant B. **Sistemas de banco de dados**. 7. ed. São Paulo: Pearson Education do Brasil, 2018.
   - Cap. 3 – Modelagem de dados usando o modelo Entidade-Relacionamento (ER). → *Conceito 1.*
   - Cap. 5 – O modelo de dados relacional e as restrições em bancos de dados relacionais. → *Conceito 2.*
   - Cap. 9 – Projeto de banco de dados relacional por mapeamento ER e EER para relacional. → *Conceito 1.*
   - Cap. 17 – Estruturas de indexação para arquivos e projeto físico de banco de dados. → *Conceito 2.*

3. FLANAGAN, David. **JavaScript: o guia definitivo**. 6. ed. Porto Alegre: Bookman, 2013.
   - Cap. 18 – HTTP com scripts. → *Conceitos 3, 4 e 6.*

4. FLANAGAN, David. **JavaScript: o guia definitivo**. 7. ed. Porto Alegre: Bookman, 2022.
   - Cap. 11 – A biblioteca-padrão de JavaScript (seção 11.6). → *Conceito 5 (complementar).*
   - Cap. 13 – JavaScript assíncrono. → *Conceito 7 e conceito 4 (complementar).*

5. FOWLER, Martin. **Padrões de arquitetura de aplicações corporativas**. Porto Alegre: Bookman, 2006.
   - Cap. 10 – Padrões de arquitetura de fontes de dados. Cap. 12 – Padrões estruturais objeto-relacionais. → *Seção 3.2, Framework.*

6. HEUSER, Carlos Alberto. **Projeto de banco de dados**. 6. ed. Porto Alegre: Bookman, 2009. (Série Livros Didáticos Informática UFRGS, v. 4).
   - Cap. 5 – Transformações entre modelos. → *Conceito 1 (complementar).*

7. SILBERSCHATZ, Abraham; KORTH, Henry F.; SUDARSHAN, S. **Sistema de banco de dados**. 7. ed. Rio de Janeiro: GEN LTC, 2020.
   - Cap. 14 – Indexação. → *Conceito 2 (complementar).*

### Parte 3 — Fontes complementares (não são livros)

8. GARRETT, Jesse James. **Ajax: a new approach to web applications**. Adaptive Path, 18 fev. 2005. Artigo que criou o termo Ajax. → *Conceito 3.*
9. BRAY, T. (ed.). **RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format**. IETF, 2017. Disponível em: https://www.rfc-editor.org/rfc/rfc8259. → *Conceito 5.*
10. WHATWG. **XMLHttpRequest Living Standard**. Disponível em: https://xhr.spec.whatwg.org/. → *Conceito 6.*

