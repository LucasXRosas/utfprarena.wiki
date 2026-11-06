# Entrega — Imagens e Arquivos (Relação 1xN)

| | |
|---|---|
| **Vídeo Entrega**| **** |
| **Pull Request** | **** |
| **Branch** | `feature/imagens-arquivos` |
| **Funcionalidades** | Galeria de fotos das quadras (1xN) · Foto de perfil (avatar) |

---

## 1. Apresentação da Funcionalidade

### 1.1 Propósito

O **UTFPR Arena** gerencia uma arena de Beach Tennis: alunos, mensalidades, controle de acesso e quadras. Até a entrega anterior, todas as informações do sistema eram texto. Nesta entrega o sistema passou a trabalhar com **imagens**, em duas funcionalidades:

**Galeria de fotos das quadras (relação 1xN)**
Cada quadra da arena possui uma galeria com **várias fotos**: uma quadra (`courts`) para N imagens (`court_images`).
- O **administrador** cadastra quadras, envia fotos com legenda, vê os detalhes de cada arquivo (nome original, tipo, tamanho, local no servidor) e remove fotos ou a quadra inteira.
- O **aluno** vê, na Área do Aluno, a foto de capa de cada quadra e abre a galeria completa em modo somente leitura.

**Foto de perfil (avatar)**
Na nova aba **"Meu Perfil"**, qualquer usuário logado envia, troca ou remove a própria foto. Ela aparece na barra de navegação, na credencial da Área do Aluno e na ficha do atleta vista pelo administrador.

### 1.2 Importância no sistema

- **Para o aluno:** ver as fotos ajuda a escolher a quadra (areia, estrutura, iluminação) antes de treinar ou jogar, e a foto de perfil torna a credencial de acesso mais pessoal.
- **Para a gestão:** a foto do atleta na ficha facilita a **identificação na entrada da arena**, ligada ao controle de acesso por inadimplência que já existia. A galeria também serve de vitrine das instalações.
- **Para a integridade dos dados:** a relação 1xN é protegida por **chave estrangeira com `ON DELETE CASCADE`**. Ao excluir uma quadra, suas fotos somem do banco e também do disco do servidor, sem deixar arquivos órfãos. Não é possível registrar foto para uma quadra inexistente.
- **Para a segurança:** upload de arquivo é uma das portas de entrada mais comuns de ataques. Todo arquivo é validado no backend:
  - só aceita **JPG/JPEG, PNG e WEBP**, até **2MB**;
  - o tipo real é conferido pelo **conteúdo** do arquivo, e não pelo nome ou pelo que o navegador informa;
  - bloqueia **arquivos maliciosos**, como `foto.php.jpg`, scripts disfarçados de imagem e imagens com código embutido;
  - renomeia cada arquivo com um nome aleatório antes de salvar.

---

## 2. Informações da Entrega

### 2.1 Descrição geral

| Item | O que foi entregue |
|---|---|
| **Upload, apresentação e remoção** | Galeria das quadras e avatar, com o arquivo salvo em `public/assets/uploads/` e os dados do arquivo no banco |
| **Arquivo no filesystem** | Cada quadra tem sua pasta `uploads/courts/{id}/` e cada usuário a sua `uploads/users/{id}/`. A mensagem de sucesso mostra onde o arquivo foi salvo ou de onde foi apagado |
| **Validações no backend** | Formato, tamanho máximo de 2MB, tipo real pelo conteúdo e tratamento de upload malicioso (`app/Services/ImageValidator.php`) |
| **Integridade das relações** | Tabela `court_images` com FK `court_id → courts.id` e `ON DELETE CASCADE`. A exclusão da quadra apaga as fotos do banco e do disco. Imagem para galeria inexistente é barrada pela aplicação e pelo MySQL |
| **Framework** | Uso de `HasMany` (`Court::images()`) e `BelongsTo` (`CourtImage::court()`) do ActiveRecord, serviço `ProfileAvatar` e suporte a `$_FILES` no `Request` |
| **Testes automatizados** | Aceitação (upload, visualização, remoção e validações), unitários (models, serviço de upload e validações) e de acesso (rotas de imagens bloqueadas para visitantes): 22 de aceitação, 131 unitários e 51 de integração passando |

**Novas rotas**

| Rota | Quem acessa | Função |
|---|---|---|
| `GET /admin/courts` | Administrador | Lista de quadras com foto de capa e quantidade de fotos |
| `GET /admin/courts/{id}` | Administrador | Galeria da quadra com envio e remoção de fotos |
| `POST /admin/courts/{court_id}/images` | Administrador | Enviar foto |
| `DELETE /admin/courts/{court_id}/images/{id}` | Administrador | Remover foto |
| `DELETE /admin/courts/{id}` | Administrador | Excluir a quadra e toda a galeria |
| `GET /courts/{id}` | Usuário logado | Ver a galeria da quadra |
| `GET /profile` | Usuário logado | Aba "Meu Perfil" |
| `POST` / `DELETE /profile/avatar` | Usuário logado | Enviar/trocar ou remover a foto de perfil |

**Como testar**

```bash
git checkout feature/imagens-arquivos
cp .env.example .env
./run composer install && ./run up -d
./run db:reset && ./run db:populate
```

Acesse `http://localhost:8000`:
- **Administrador** `admin@arena.com` / `admin123`: menu **"Quadras e Galerias"**.
- **Aluno** `aluno@arena.com` / `aluno123`: botão **"Ver galeria"** na Área do Aluno e menu **"Meu Perfil"**.

### 2.2 Link para o Pull Request

**[Pull Request — Imagens/Arquivos (1xN)](https://github.com/LucasXRosas/utfprarena/pulls)**

> Substituir pelo link direto do PR (`https://github.com/LucasXRosas/utfprarena/pull/<número>`) assim que ele for aberto.

---

## 3. Uso de Inteligência Artificial

### 3.1 Ferramentas utilizadas

| Ferramenta | Tipo |
|---|---|
| **Claude Code** (Anthropic) | Assistente de programação integrado ao VS Code/terminal, com acesso ao repositório e ao Docker |

### 3.2 Finalidade

- **Análise do projeto:** leitura da arquitetura existente (framework `tsi34d`, ActiveRecord, rotas, middlewares e testes) para propor uma funcionalidade 1xN aderente à rubrica.
- **Implementação:** tabela `court_images`, models, serviços de upload e validação, controllers, views e ajustes no framework (`$_FILES` no `Request`).
- **Testes:** criação dos testes de aceitação, unitários e de acesso, e diagnóstico de falhas do CI.
- **Documentação:** roteiro de gravação do vídeo (`roteiro.md`) e esta página da Wiki.

Todo o conteúdo gerado foi revisado pela equipe e validado executando a suíte de testes no Docker e no GitHub Actions.

### 3.3 Exemplos de prompts e resultados

**Prompt 1: implementação da entrega**
> *"Esse é um projeto acadêmico de gerenciamento de arena! Nossa próxima entrega consiste em Imagens/Arquivos (1xN) e essa imagem contém todos os requisitos dessa entrega, preciso que implemente todos esses requisitos sobre imagens e arquivos (1xN) no projeto, nós tivemos algumas ideias, como aba de perfil, aba de documentos das arenas, aba de upload de posts da arena e coisas assim, faça alguma ideia desse tipo seguindo os requisitos da imagem! Após alterações e implementações, no arquivo roteiro.md, crie um roteiro extenso para gravarmos nosso vídeo apresentação contendo todas as alterações/adições em cada arquivo criado/alterado!"* (junto com a imagem da rubrica)

**Resultado:** a IA propôs e implementou a **galeria de fotos das quadras** (1xN) e a **foto de perfil**, com:
- validação de upload em 8 etapas (`ImageValidator`);
- serviços `FileStorage`, `CourtGallery` e `ProfileAvatar`;
- tabela `court_images` com `ON DELETE CASCADE`;
- telas para administrador e aluno;
- testes de aceitação, unitários e de acesso;
- um roteiro de vídeo organizado pelos itens da rubrica, com a lista de todos os arquivos criados e alterados.

---

**Prompt 2: correção de falhas no CI**
> *"agora estou com docker rodando. O que houve:"* (seguido do log do GitHub Actions com 1 erro e 1 falha em `CourtGalleryCest`)

**Resultado:** a IA reproduziu as falhas no Docker local e identificou que as duas estavam **no teste**, não no sistema:
1. **Clique interceptado:** o botão "Ver galeria" ficava fora da área clicável do Chrome headless. O teste passou a seguir o link do botão.
2. **"A pasta ainda existe":** o PHP do teste guardava em cache (*stat cache*) que a pasta existia, mesmo depois de o servidor apagá-la. Resolvido com `clearstatcache()`.

Depois da correção, a suíte inteira passou.

---

**Prompt 3: página da Wiki**
> *"No arquivo wiki.md crie uma página na wiki em md, faça o que estiver na imagem de acordo com o que fizemos para a entrega na branch feature/imagens-arquivos"* (junto com a imagem dos requisitos da Wiki)

**Resultado:** esta página, organizada pelos itens exigidos: apresentação da funcionalidade, informações da entrega com link para o PR e uso de IA.

### 3.4 Observações sobre o uso

- A primeira versão foi verificada pela IA só com PHPCS, PHPStan e os testes que não dependem de banco, porque o Docker não estava rodando. As falhas de aceitação apareceram no CI e foram corrigidas na interação seguinte, o que mostra a importância de rodar a suíte completa.
- O antivírus do Windows bloqueou um arquivo de teste com código parecido com um ataque real. O conteúdo foi trocado por um script inofensivo, que testa a mesma regra de segurança.


## Referências

Referências bibliográficas usadas na explicação dos conceitos (Seção 5) e do framework (Seção 6), em formato ABNT, com os capítulos consultados.

### Livros

1. **ELMASRI, Ramez; NAVATHE, Shamkant B.** *Sistemas de Banco de Dados*. 7. ed. São Paulo: Pearson Education do Brasil, 2018.
   - **Cap. 5:** O Modelo de Dados Relacional e as Restrições em Bancos de Dados Relacionais. Seções sobre chave primária, **chave estrangeira** e **restrição de integridade referencial**.
   - **Cap. 6:** SQL Básica. Seção "Especificando restrições de chave e de integridade referencial", com as ações referenciais `ON DELETE`/`ON UPDATE`: `CASCADE`, `SET NULL`, `SET DEFAULT` e `RESTRICT`/`NO ACTION`.
   - *Usado em:* 5.1 Chave Estrangeira e 5.3 Cascade Delete, SET NULL e RESTRICT.

2. **SILBERSCHATZ, Abraham; KORTH, Henry F.; SUDARSHAN, S.** *Sistema de Banco de Dados*. 7. ed. Rio de Janeiro: GEN LTC, 2020.
   - **Cap. 4:** SQL Intermediária. Seção "Restrições de integridade", subseção "Integridade referencial" (definição e ações em cascata).
   - *Usado em:* 5.2 Integridade Referencial.

3. **DATE, C. J.** *Introdução a Sistemas de Bancos de Dados*. 8. ed. Rio de Janeiro: Elsevier/Campus, 2004.
   - **Cap. 9:** Integridade. Restrições de integridade, chaves candidatas e **chaves estrangeiras**, e regras referenciais.
   - *Usado em:* 5.2 Integridade Referencial (complementar).

4. **GOURLEY, David; TOTTY, Brian et al.** *HTTP: The Definitive Guide*. Sebastopol: O'Reilly Media, 2002.
   - **Cap. 3:** HTTP Messages. Estrutura das mensagens, cabeçalhos e o cabeçalho `Content-Type`.
   - **Cap. 15:** Entities and Encodings. **Media types (MIME types)**, `Content-Type`, `Content-Length` e **multipart form submissions** (`multipart/form-data` e *boundary*).
   - *Usado em:* 5.4 multipart/form-data e 5.5 MIME Type.

5. **WELLING, Luke; THOMSON, Laura.** *PHP and MySQL Web Development*. 5. ed. Boston: Addison-Wesley, 2016.
   - **Cap. 17:** Interacting with the File System and the Server. Seção "Uploading Files": formulário com `enctype="multipart/form-data"`, superglobal `$_FILES`, `move_uploaded_file()` e cuidados de segurança.
   - *Usado em:* 5.4 multipart/form-data (implementação em PHP) e 6.1 Fluxo de registro da imagem.

6. **FOWLER, Martin.** *Padrões de Arquitetura de Aplicações Corporativas*. Porto Alegre: Bookman, 2006.
   - **Cap. 10:** Padrões de Arquitetura de Fontes de Dados. Padrão **Active Record**, base dos models do framework (`Core\Database\ActiveRecord\Model`).
   - **Cap. 12:** Padrões Estruturais Objeto-Relacionais. Padrão **Foreign Key Mapping** (mapeamento de chave estrangeira), base das classes `BelongsTo` e `HasMany`.
   - *Usado em:* 6.3 Explicação do Funcionamento do Framework.

### Normas técnicas (IETF)

7. **FREED, N.; BORENSTEIN, N.** *RFC 2045: Multipurpose Internet Mail Extensions (MIME) Part One: Format of Internet Message Bodies*. IETF, 1996. Disponível em: https://www.rfc-editor.org/rfc/rfc2045.
   - Define o cabeçalho `Content-Type` e o formato `tipo/subtipo`. *Usado em:* 5.5 MIME Type.

8. **FREED, N.; BORENSTEIN, N.** *RFC 2046: Multipurpose Internet Mail Extensions (MIME) Part Two: Media Types*. IETF, 1996. Disponível em: https://www.rfc-editor.org/rfc/rfc2046.
   - Define os tipos de mídia (`image`, `text`, `application`…) e o tipo **multipart** com *boundary*. *Usado em:* 5.4 e 5.5.

9. **MASINTER, L.** *RFC 7578: Returning Values from Forms: multipart/form-data*. IETF, 2015. Disponível em: https://www.rfc-editor.org/rfc/rfc7578.
   - Especificação atual do `multipart/form-data` (partes, `Content-Disposition`, `filename`). *Usado em:* 5.4 multipart/form-data.

### Segurança

10. **OWASP FOUNDATION.** *File Upload Cheat Sheet*. OWASP Cheat Sheet Series. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html.
    - Validação de extensão e de tipo de conteúdo, renomeação de arquivos, limite de tamanho e armazenamento fora da área executável. *Usado em:* 2.2 Tratamento de upload malicioso e 5.5 MIME Type.

11. **OWASP FOUNDATION.** *Unrestricted File Upload*. OWASP Community. Disponível em: https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload.
    - Riscos de upload sem restrição (execução de scripts, dupla extensão, falsificação de `Content-Type`). *Usado em:* 2.2 Tratamento de upload malicioso.

### Mapa rápido: conceito → referência

| Conceito (rubrica) | Referência principal | Complementar |
|---|---|---|
| Chave Estrangeira (FK) | Elmasri; Navathe (2018), Cap. 5 | Date (2004), Cap. 9 |
| Integridade Referencial | Silberschatz; Korth; Sudarshan (2020), Cap. 4 | Date (2004), Cap. 9; Elmasri; Navathe (2018), Cap. 5 |
| Cascade Delete, SET NULL e RESTRICT | Elmasri; Navathe (2018), Cap. 6 | Silberschatz et al. (2020), Cap. 4 |
| multipart/form-data (enctype) | Gourley; Totty (2002), Cap. 15 | RFC 7578; Welling; Thomson (2016), Cap. 17 |
| MIME Type | Gourley; Totty (2002), Caps. 3 e 15 | RFC 2045; RFC 2046; OWASP |
| Active Record, BelongsTo e HasMany | Fowler (2006), Caps. 10 e 12 | — |

