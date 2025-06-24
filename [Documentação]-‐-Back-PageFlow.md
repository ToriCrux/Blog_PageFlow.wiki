📜 Documentação do Backend - PageFlow

Este documento descreve a organização, funcionamento, padrões e testes do backend do **PageFlow**, desenvolvido em Java utilizando o framework **Spring Boot**.

---

## 1. Estrutura Geral do Backend

O backend está localizado na pasta `PageFlow-api` e segue uma arquitetura baseada em camadas, altamente coesa e com responsabilidade bem definida.

### 🔍 Estrutura de Diretórios
![image](https://github.com/user-attachments/assets/e9e14747-600f-458f-b332-16cbc1001889)

---
<br>

## 2. Tecnologias e Bibliotecas Utilizadas

| Tecnologia       | Descrição                                                     |
|------------------|---------------------------------------------------------------|
| **Java 17+**     | Linguagem de programação principal. É uma linguagem robusta, segura e altamente utilizada no mercado.                        |
| **Spring Boot**  | Framework que facilita a criação de aplicações Java baseadas no ecossistema Spring. Reduz drasticamente a configuração manual, oferece um servidor embutido, além de permitir a inicialização da aplicação com poucas linhas de configuração,  seguindo princípios de produtividade, simplicidade e escalabilidade.     |
| **Spring Data JPA** | Módulo do Spring que abstrai as operações com bancos de dados relacionais.   |
| **Spring Security** | Ferramenta poderosa de autenticação e autorização, e que oferece integração com JWT.                           |
| **H2 Database**  | Banco de dados relacional embarcado, utilizado para desenvolvimento e testes.      |
| **Lombok**       | Redução de boilerplate (getters, setters, constructors), que facilita  a legibilidade do código e diminui manutenção de código repetitivo.       |
| **JUnit + Mockito** | JUnit é a biblioteca padrão para testes unitários no Java. Mockito permite criar mocks de dependências para testar isoladamente classes e serviços, simulando comportamentos sem precisar interagir com o banco ou outros serviços externos.                           |
| **Maven**        | Ferramenta de automação de builds e gerenciamento de dependências.                        |

### ⭐ Vantagens

- **Spring Boot** 
   - Reduz drasticamente o tempo de desenvolvimento eliminando configurações manuais extensas.
   - Promove suporte nativo a starters (pacotes prontos que encapsulam dependências comuns).
   - Permite rodar a aplicação diretamente (java -jar) sem necessidade de servidor externo.
   - Entrega uma arquitetura escalável e pronta para produção desde o início.

- **Spring Security**
   - Abordagem robusta para segurança de aplicações.
   - Integração direta com autenticação baseada em tokens (JWT), eliminando dependência de sessões e cookies.
   - Controle fino de permissões através de anotações (@PreAuthorize, @Secured) e configuração de filtros.
   - Proteção contra ameaças comuns na web (CSRF, brute force, injection).

- **Spring Data JPA**
   - Reduz a escrita de código SQL e DAOs manuais.
   - Permite criar consultas personalizadas apenas declarando métodos com nomes específicos (findByTitleContaining, findByAuthorAndDate).
   - Suporte a relacionamentos (@OneToMany, @ManyToOne) e transações automáticas.

- **Lombok**
   - Reduz em até 50% a quantidade de linhas de código nas classes de modelo e DTO.
   - Melhora a legibilidade e manutenção do código, mantendo foco na lógica de negócio.
   - Evita erros humanos ao gerar manualmente métodos como equals() e hashCode().
 
- **Banco H2**
   - Banco leve, rápido e fácil de configurar.
   - Ótimo para desenvolvimento local e testes automatizados, já que os dados podem ser carregados em memória e descartados a cada execução.
   - Possui console web acessível (/h2-console) para visualização e manipulação manual dos dados durante o desenvolvimento.

---
<br>

## 3. Funcionamento dos Códigos

No backend do projeto PageFlow, está toda a base lógica e estrutural que sustenta o funcionamento do blog. É aqui que são desenvolvidas e processadas todas as regras de negócio que garantem o fluxo correto das informações, desde a criação de usuários até a publicação, organização e interação com os posts.
Seu principal objetivo é oferecer uma API que permita a gestão completa do blog, incluindo funcionalidades como:

- Cadastro, autenticação e gerenciamento de usuários, garantindo acesso seguro e individualizado através de autenticação via JWT (Json Web Token).
- Publicação e gestão de posts, permitindo que usuários cadastrados possam criar, editar, listar e excluir conteúdos de forma segura.
- Classificação e organização dos posts, através da associação com categorias, possibilitando filtros temáticos dentro da plataforma.
- Gerenciamento de comentários, permitindo que usuários interajam nos posts de forma moderada.
- Sistema de tags, oferecendo maior flexibilidade na organização e busca de conteúdos.
- Controle de permissões, garantindo que apenas usuários autenticados consigam realizar operações sensíveis, como criar, editar ou deletar posts e comentários.

Além disso, o backend foi pensado para que qualquer dado que chega da interface do usuário (frontend) passe por processos de:

- **Validação** - Assegurando que os dados sejam coerentes, completos e no formato correto (ex.: e-mails válidos, campos obrigatórios preenchidos, etc.).
- **Processamento** - Aplicação das regras de negócio (ex.: garantir que um post esteja vinculado a uma categoria válida ou que só o autor de um post possa editá-lo).
- **Persistência** - Salvamento no banco de dados de forma relacional, mantendo a integridade e os relacionamentos entre os dados.
- **Retorno estruturado** - Envio das respostas para o frontend, sempre no formato de objetos claros, seguros e bem definidos.

O backend é totalmente orientado a APIs RESTful, ou seja, cada entidade possui endpoints específicos para realização de operações como criação, leitura, atualização e remoção (CRUD). Todas essas operações estão protegidas por mecanismos de segurança que garantem que apenas usuários devidamente autenticados possam acessar os dados sensíveis.
Em resumo, o backend do PageFlow é responsável por dar vida ao blog, estruturando, organizando e protegendo todos os dados, além de garantir que todas as funcionalidades sejam executadas corretamente segundo as regras definidas para o projeto.

---
<br>

## 4. Detalhamento das Pastas `main` e `test`

### 📦 Pasta `main/java/br.edu.infnet.pageflow`

| Pasta/Arquivo      | Descrição                                                                 |
|--------------------|---------------------------------------------------------------------------|
| **controller**     | Contém classes responsáveis pelos endpoints REST. Gerencia as requisições HTTP, valida dados de entrada, aciona os serviços e retorna respostas (normalmente DTOs ou entidades). Cada entidade possui seu próprio controller: PostController, UserController, CommentController, CategoryController, TagController. Usam anotações como @RestController e @RequestMapping. |
| **dto**            | Contém os Data Transfer Objects, que são objetos intermediários para entrada e saída de dados nas APIs. Servem para proteger as entidades, estruturando dados específicos para cada operação (como criação, resposta, autenticação). Exemplos: PostRequest, PostResponse, LoginRequest, LoginResponse. |
| **entities**       | Aqui estão as entidades que mapeiam as tabelas do banco de dados. Usam anotações JPA (@Entity, @Id, @GeneratedValue, @ManyToOne, @OneToMany). Cada classe representa um objeto real do domínio como: Post, User, Category, Comment, Tag. Definem também os relacionamentos (um para muitos, muitos para um, etc.). |
| **repository**     |Contém as interfaces que se comunicam diretamente com o banco de dados, utilizando Spring Data JPA.           |
| **service**        | Define as regras de negócio. É a camada intermediária entre controller e repository. As classes de serviço encapsulam lógicas como validações, processamento dos dados, verificação de existência, regras de negócio específicas e chamadas ao banco.                       |
| **security**       | Gerencia toda a parte de segurança e autenticação. Aqui estão as configurações de JWT, filtros de autenticação, geração e validação dos tokens. Inclui também o SecurityConfig.java que define regras como quais rotas são públicas (/login, /register) e quais são protegidas.                     |
| **utils**          | Classes auxiliares que executam funções de apoio à aplicação.                         |
| **DataLoader.java**| Classe utilitária que ao  iniciar a aplicação, executa uma rotina que popula o banco H2.        |
| **PageFlowApplication.java** | Classe principal do projeto. Possui a anotação @SpringBootApplication que inicia toda a aplicação Spring Boot. Este arquivo é o ponto de entrada da aplicação, responsável por escanear os pacotes, iniciar os beans, configuração do contexto e rodar a aplicação (main).          |

Segue alguns exemplos visuais de trechos dos códigos presentes na pasta `main`:

![image](https://github.com/user-attachments/assets/dcab3b84-80a5-4c54-9950-84027b2f3b48)
  <sub>(exemplo - Trecho da classe "PostController.java", presente na pasta Controller, que recebe requisições HTTP, aciona os métodos da camada service e retorna DTOs como reposta.)</sub> 

![image](https://github.com/user-attachments/assets/f70ce91e-6c88-4d0f-9807-1128515e72a7)
  <sub>(exemplo - Trecho da classe "PostRequest.java", presente na pasta DTO, que valida dados de entrada e define oo que é necessário para criar um post.)</sub> 

![image](https://github.com/user-attachments/assets/6b7a8baa-d5c1-4a3f-95be-a5cee565ebb1)
  <sub>(exemplo - Trecho da classe "PostRepository.java", presente na pasta Repository, que permite buscas, persistências e deleções no banco sem implementação manual.)</sub>

<br>

### 📄 Pasta `main/resources`

- **application.properties** - Configurações da aplicação (porta, credenciais do banco, JWT, etc).

<br>

### 🧪 Pasta `test/java/br.edu.infnet.pageflow`

| Pasta/Arquivo      | Descrição                                                                 |
|--------------------|---------------------------------------------------------------------------|
| **controller**     | Contém os testes dos endpoints REST, validando o comportamento correto das respostas HTTP, autenticação, erros e estrutura dos dados retornados.    |
| **dto**            | Verifica se os DTOs estão corretamente configurados, incluindo validações (@NotBlank, @Email, etc.), e se são capazes de gerar erros quando dados inválidos são fornecidos.    |
| **entities**       | Testa o mapeamento das entidades JPA, valida constraints (@NotNull, @Size, etc.) e garante a persistência correta no banco de dados em memória (H2).                    |
| **repository**     | Valida as operações básicas de CRUD diretamente no repositório, como salvar, buscar e deletar, além de métodos personalizados, como findByEmail.               |
| **security**     | Valida a configuração de segurança da aplicação durante os testes, utilizando uma configuração mockada (TestSecurityConfig.java), para não depender da autenticação real com JWT.               |
| **service**     | Contém testes unitários dos serviços (camada de negócio). Valida se as regras implementadas nos serviços funcionam corretamente e se as exceções esperadas são lançadas em cenários inválidos.               |
| **selenium**     | Contém testes automatizados de interface utilizando Selenium. Simula interações reais no navegador, como acessar a aplicação frontend, preencher formulários, realizar login e validar fluxos completos de ponta a ponta (end-to-end).               |
| **DataLoaderTests.java**     | Testa a classe DataLoader.java, garantindo que o carregamento inicial dos dados no banco (H2) acontece corretamente quando a aplicação inicia. Verifica se categorias, usuários, posts e outros dados foram devidamente criados.               |
| **TestSecurityConfig.java** | Cria uma configuração especial de segurança para testes. Desativa autenticação real (JWT) e filtros, permitindo testar endpoints e regras de negócio sem depender da infraestrutura de segurança completa.   |

Segue alguns exemplos visuais de trechos dos códigos presentes na pasta `test`:

![image](https://github.com/user-attachments/assets/352dbc7e-caf4-4a67-a7a5-87dd4a1c707f)
  <sub>(exemplo - Trecho da classe "PostControllerTest.java", presente na pasta controller, que realiza testes para validar o funcionamento dos endpoints da API. Na imagem, é possível ver os testes de verificação do array JSON com o número correto de posts e de confirmação que os dados enviados são recebidos corretamente pelo controller.)</sub>

![image](https://github.com/user-attachments/assets/a70ced90-f0af-4ef2-a5df-13cb97992571)
  <sub>(exemplo - Trecho da classe "BlogUserTests.java", presente na pasta entities, que realiza testes de geração e validação dos dados, bem focado no CRUD. Na imagem, é possível ver os testes de geração e validação de ID de usuário, criação de usernames com caracteres válidos e validação de emails sintaticament corretos, no código há outras validações que são feitas.)</sub>

---
<br>

## 5. Construção da API

### 🔗 Arquitetura RESTful

A API do PageFlow foi construída seguindo os princípios da arquitetura RESTful, que garante uma comunicação simples, padronizada e escalável entre o frontend e o backend.
Cada recurso do sistema (posts, usuários, comentários, categorias e tags) é representado por uma URL única e manipulado por meio dos verbos HTTP (GET, POST, PUT, DELETE), promovendo uma interface intuitiva, limpa e de fácil integração.

| Método | Endpoint              | Descrição                        |
|--------|------------------------|-----------------------------------|
| GET    | /api/v1/posts                |  Lista todos os posts existentes no sistema.            |
| GET    | /api/v1/posts/{id}            | Retorna um post específico pelo seu ID.         |
| POST   | /api/v1/posts                 | Cria um novo post. Recebe no corpo da requisição um objeto PostRequest.                |
| PUT    | /api/v1/posts/{id}            | Atualiza os dados de um post existente.                 |
| DELETE | /api/v1/posts/{id}            | Remove um post com base no seu ID.                   |
| GET    | /api/v1/users | Lista todos os usuários cadastrados. |
| GET    | /api/v1/users/{id} |  Busca informações de um usuário específico. |
| POST    | /api/v1/users/register | Registra um novo usuário no sistema. |
| POST    | /api/v1/users/login | Realiza login, gera e retorna um token JWT. |
| GET    | /api/v1/categories | Lista todas as categorias disponíveis. |
| POST    | /api/v1/categories | Cria uma nova categoria. |
| GET    | /api/v1/comments | Lista todos os comentários. |
| POST    | /api/v1/comments | Cria um novo comentário associado a um post. |
| DELETE    | /api/v1/comments/{id} | Deleta um comentário |
| GET    | /api/v1/tags | Lista todas as tags disponíveis. |
| POST    | /api/v1/tags | Cria uma nova tag. |

### 🏗️ Padrões na construção dos Endpoints

- Todos os endpoints apresentam um design limpo e semântico (/posts, /categories, /comments, /tags, /users).
- Todas as operações são claras e baseadas nos verbos HTTP.
- A API possui respostas estruturadas em objetos JSON bem definidos, com status HTTP coerentes, como:
   - 200 OK → Requisição bem-sucedida.
   - 201 Created → Registro criado com sucesso.
   - 204 No Content → Exclusão bem-sucedida, sem corpo de resposta.
   - 400 Bad Request → Dados inválidos.
   - 401 Unauthorized → Token inválido ou ausente.
   - 404 Not Found → Recurso não encontrado.
   - 500 Internal Server Error → Erro interno inesperado.


### 🔐 Segurança com JWT
A API utiliza JWT (JSON Web Token) como mecanismo de autenticação e autorização.
   - Quando um usuário realiza login (/login), ele recebe um token JWT, que representa sua identidade.
   - Esse token deve ser enviado no header de cada requisição protegida.

### 🔓 Endpoints Públicos
- /api/v1/users/register - Registro de novo usuário.
- /api/v1/users/login - Geração de token para autenticação.

### 🔐 Endpoints Protegidos
- Toda a API que envolve: gerenciamento de posts, criação de comentários, gerenciamento de categorias e tags e visualização de dados sensíveis dos usuários.
- O backend bloqueia automaticamente qualquer tentativa de acesso sem token ou com token inválido, retornando 401 Unauthorized.

<br> 

---
<br>

## 6. Sobre os Testes

O projeto PageFlow possui uma suíte robusta de testes que cobre tanto os componentes unitários (métodos, serviços e regras de negócio) quanto os testes de integração (endpoints REST) e testes de interface (Selenium). Isso garante uma cobertura eficiente dos fluxos e da estabilidade do sistema.

### 📂 Pasta `test/controller`

| Classe de Teste             | O que os testes validam/verificam                                                                                                                                                                                                                                                                                                   |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **AuthControllerTest**      | - Testa os endpoints de autenticação, como `/api/v1/auth/login` e `/api/v1/auth/register`.<br> - Valida se o processo de login gera corretamente um token JWT válido quando as credenciais estão corretas.<br> - Verifica se o cadastro de novos usuários funciona corretamente.<br> - Testa respostas HTTP (`200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`) de acordo com o cenário.<br> - Garante que erros de autenticação, como e-mail ou senha incorretos, são tratados adequadamente. |
| **PostControllerTest**      | - Valida se os endpoints `/api/v1/posts` estão funcionando corretamente.<br> - Testa operações como listar posts e criar posts.<br> - Verifica os status HTTP (`200 OK`, `201 Created`), o formato e o conteúdo da resposta JSON.<br> - Testa a integração do controller com o serviço (mockado).<br> - Valida se o JWT está sendo exigido e interpretado corretamente no header. |
| **UserControllerTest**      | - Testa os endpoints relacionados aos usuários, como `/api/v1/users`.<br> - Valida operações como listar usuários e buscar dados de um usuário específico.<br> - Verifica respostas HTTP (`200 OK`, `404 Not Found`).<br> - Garante que os dados retornados estão corretos e formatados conforme esperado.                                                            |
| **CategoryControllerTest**  | - Testa os endpoints de categorias (`/api/v1/categories`).<br> - Verifica a criação de uma nova categoria e a listagem.<br> - Valida a resposta, status HTTP e se as categorias retornadas estão corretas.<br> - Garante que não seja possível criar categorias com dados inválidos (ex.: nome vazio).                                                              |
| **CommentControllerTest**   | - Testa os endpoints de comentários (`/api/v1/comments`).<br> - Valida a criação e deleção de comentários.<br> - Verifica os retornos HTTP e se as regras de permissão estão sendo aplicadas corretamente (ex.: não permitir deletar comentário de outro usuário).<br> - Testa se comentários são corretamente associados a posts e usuários.            |
| **TagControllerTest**       | - Testa a criação e listagem de tags (`/api/v1/tags`).<br> - Verifica status HTTP e formato das respostas.<br> - Garante que as tags são corretamente criadas, listadas e associadas a posts.<br> - Valida se não é possível criar tags com dados inválidos (ex.: nome vazio ou nulo).  |

![image](https://github.com/user-attachments/assets/6d4c4171-ca99-417d-bc30-ecf84d9d5363)

<br>

### 📂 Pasta `test/dto`

| Classe de Teste                   | O que os testes validam/verificam                                                                                                                                                                                                                                                                              |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **PostRequestDtoTests**            | - Valida constraints aplicadas no DTO `PostRequest`.<br> - Garante que campos como `title`, `content` e `categoryId` não estejam nulos ou em branco.<br> - Verifica se erros são lançados corretamente quando dados inválidos são fornecidos.                                                                  |
| **LoginRequestDtoTests**           | - Valida as restrições de dados no DTO `LoginRequest`.<br> - Testa se e-mails inválidos e senhas vazias são corretamente rejeitados.<br> - Garante que os dados de login estejam no formato adequado antes de serem processados.                                                                                |
| **LoginResponseDtoTests**          | - Verifica se o DTO `LoginResponse` retorna corretamente os dados após autenticação, como token JWT, informações básicas do usuário e possíveis mensagens.<br> - Garante que todos os campos do DTO estão presentes e bem formatados para a resposta de login.                                                  |
| **SignupRequestTests**             | - Testa se o DTO de cadastro de usuário (`SignupRequest`) possui validações como `@Email`, `@NotBlank` e tamanho mínimo nos campos `name`, `email` e `password`.<br> - Garante que não é possível cadastrar usuários com dados inválidos.<br> - Verifica as mensagens de erro em caso de falha na validação. |
| **NewPasswordRequestDtoTests**     | - Valida os dados do DTO `NewPasswordRequest`, utilizado para alteração de senha.<br> - Garante que campos como `newPassword` e `confirmPassword` não estejam nulos, em branco ou inválidos.<br> - Verifica se a senha nova atende aos critérios de tamanho e formatação.                                       |
| **ResetPasswordRequestTests**      | - Testa se o DTO `ResetPasswordRequest` valida corretamente campos como `email` e tokens de redefinição de senha.<br> - Garante que e-mails inválidos ou ausentes sejam rejeitados.<br> - Valida integridade dos dados antes de permitir a redefinição da senha.                                              |

![image](https://github.com/user-attachments/assets/0a84206b-5a87-4cc1-b275-3c636f6b88ca)

<br>

### 📂 Pasta `test/entities`

| Classe de Teste                    | O que os testes validam/verificam                                                                                                                                                                                                                                                                                          |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **BlogUserTests**                   | - Valida a integridade dos dados na entidade `User`.<br> - Testa geração de IDs válidos, usernames e e-mails válidos.<br> - Garante que não sejam aceitos usernames vazios e e-mails fora do padrão.<br> - Utiliza **Property-based Testing** para gerar uma grande variedade de dados e testar robustez e consistência dos dados. |
| **PostTests**                       | - Testa se a entidade `Post` é corretamente persistida no banco.<br> - Valida os relacionamentos com `User` e `Category`.<br> - Verifica se constraints como `@NotNull` estão funcionando corretamente.<br> - Testa operações básicas como salvar, buscar e deletar registros no banco, garantindo integridade dos dados.     |
| **CommentTests**                    | - Testa a persistência da entidade `Comment`.<br> - Verifica se o comentário está corretamente associado a um `Post` e a um `User`.<br> - Valida constraints como `@NotNull` e a integridade dos dados persistidos.<br> - Garante que comentários não sejam criados sem referência a um post ou a um usuário válido.    |
| **CategoryTests**                   | - Valida que categorias são corretamente salvas no banco.<br> - Verifica se as categorias estão corretamente associadas aos posts.<br> - Testa constraints como nome obrigatório, tamanho mínimo/máximo e unicidade, garantindo a integridade e qualidade dos dados no banco.                                                   |
| **PasswordResetTokenTests**         | - Testa a entidade `PasswordResetToken`, que gerencia tokens para recuperação de senha.<br> - Valida constraints como validade do token, associação correta com o usuário (`User`) e expiração.<br> - Garante que tokens não podem ser criados sem um usuário associado.<br> - Verifica comportamento de validade e expiração.     |

![image](https://github.com/user-attachments/assets/69843162-61c9-43ee-81d1-797343ec6ded)

<br>

### 📂 Pasta `test/repository`

| Classe de Teste             | O que os testes validam/verificam                                                                                                                                                                                                                                                                                                |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **UserRepositoryTest**      | - Testa a operação de busca de usuários através do método `findByEmail`.<br> - Verifica se, ao salvar um usuário no banco, ele pode ser corretamente recuperado usando o e-mail.<br> - Valida que, quando é feita uma busca por um e-mail inexistente, o resultado retorna vazio (`Optional.empty()`), comprovando o comportamento esperado.<br> - Garante que a operação de persistência está funcionando corretamente, assegurando a integridade dos dados na camada de repositório. |

![image](https://github.com/user-attachments/assets/ebf6f5b9-ec1f-4a93-a61f-87acb14ee2b9)

<br>

### 📂 Pasta `test/security`

| Classe de Teste                  | O que os testes validam/verificam                                                                                                                                                                                                                                                                                    |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **JwtRequestFilterTests**         | - Valida se o filtro de autenticação JWT funciona corretamente.<br> - Testa se requisições com token válido são autenticadas.<br> - Garante que requisições sem token ou com token inválido são corretamente bloqueadas.<br> - Verifica se o usuário é carregado corretamente no contexto de segurança.                      |
| **JwtUtilTests**                  | - Testa a geração, validação e extração de informações dos tokens JWT.<br> - Verifica se métodos como `extractUsername` e `validateToken` funcionam corretamente.<br> - Garante que tokens expirados ou inválidos são corretamente rejeitados.                                                                       |
| **WebSecurityConfigTests**        | - Valida a configuração global de segurança da aplicação.<br> - Garante que endpoints públicos estão acessíveis sem autenticação.<br> - Verifica que os endpoints protegidos requerem autenticação.<br> - Testa se filtros e regras definidas no `SecurityConfig` são aplicadas corretamente.                         |

![image](https://github.com/user-attachments/assets/0a552427-584e-44dd-92e4-4293e01a5a26)

<br>

### 📂 Pasta `test/service`

| Classe de Teste                       | O que os testes validam/verificam                                                                                                                                                                                                                                                                                                         |
|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **AuthUserDetailsServiceTests**        | - Testa a busca de usuários por e-mail durante o processo de autenticação.<br> - Verifica se exceções são lançadas corretamente quando o usuário não existe.<br> - Garante a integração com o Spring Security para carregar detalhes do usuário.                                                                                           |
| **CategoryServiceTests**               | - Valida as operações de criação, listagem e deleção de categorias.<br> - Garante que não é possível criar categorias duplicadas.<br> - Verifica se regras como nome obrigatório estão sendo aplicadas corretamente.                                                                                                                     |
| **CommentServiceTests**                | - Testa a criação, busca e deleção de comentários.<br> - Verifica se os comentários estão sendo corretamente associados a um post e a um usuário.<br> - Garante que apenas comentários válidos são persistidos.                                                                                                                            |
| **EmailServiceTests**                  | - Valida se o envio de e-mails funciona corretamente (mockado).<br> - Verifica se os métodos de envio são chamados com os parâmetros corretos.<br> - Garante que falhas no envio de e-mails são corretamente tratadas.                                                                                                                       |
| **JwtTokenServiceTests**               | - Testa a geração e validação de tokens JWT.<br> - Verifica se o token contém as informações corretas.<br> - Garante que tokens inválidos ou expirados são detectados corretamente.                                                                                                                                                       |
| **PostServiceTests**                   | - Testa operações como criar, atualizar, listar e deletar posts.<br> - Verifica a integridade dos relacionamentos (com categorias, usuários e tags).<br> - Garante que validações como título obrigatório estão funcionando.                                                                                                               |
| **TagServiceTests**                    | - Valida operações de criação, busca e deleção de tags.<br> - Verifica se as tags são corretamente associadas aos posts.<br> - Testa regras como unicidade do nome da tag e nome não nulo.                                                                                                                                                |
| **UserServiceTests**                   | - Testa as operações de cadastro, listagem, busca e atualização de usuários.<br> - Verifica se regras como unicidade de e-mail são respeitadas.<br> - Garante que senhas estão sendo criptografadas corretamente durante o cadastro ou alteração.                                                                                          |

![image](https://github.com/user-attachments/assets/4a05fcde-9cea-45f9-9e03-49f247c7c2ec)

<br>

### 📂 Pasta `test/selenium`

| Classe de Teste                  | O que os testes validam/verificam                                                                                                                                                                                                                                                                                                |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **LoginIT**                       | - Testa o fluxo completo de login no sistema via navegador.<br> - Verifica se a interface de login carrega corretamente.<br> - Garante que, ao inserir credenciais válidas, o login é realizado com sucesso.<br> - Valida se mensagens de erro aparecem corretamente em caso de falha no login.                                     |
| **HomeIT**                         | - Verifica se a página inicial do sistema carrega corretamente após o login.<br> - Testa se os elementos principais da página estão visíveis e funcionando.<br> - Garante que navegações a partir da Home estão acessíveis e corretas.<br> - Serve como teste de regressão da interface principal do sistema.                             |

| Suporte Selenium |                                                                                                                                                                       |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **HomePage.java** e **LoginPage.java** | - Implementam o padrão Page Object Model (POM), encapsulando os elementos e ações da página de Login e Home.<br> - Facilitam a manutenção dos testes de interface e melhoram a legibilidade do código. |
| **WebDriverFactory.java**              | - Gerencia a configuração e criação do WebDriver.<br> - Permite executar os testes de interface em diferentes navegadores (Chrome, Edge, etc.).                                          |

![image](https://github.com/user-attachments/assets/31a8498c-eb89-4bc2-8e7c-49318de2dcce)

<br>

## 📂 Testes Gerais — Raiz

| Classe de Teste            | O que os testes validam/verificam                                                                                                                                                                                                                                      |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **DataLoaderTests**         | - Testa se o `DataLoader` popula corretamente os dados no banco ao iniciar a aplicação em ambiente de desenvolvimento/teste.<br> - Valida se os dados essenciais (como usuários, categorias e posts de exemplo) são criados sem erros.                                                                   |
| **TestSecurityConfig.java** | - Configuração especial para testes, que desabilita os filtros de autenticação e segurança durante a execução dos testes.<br> - Permite que testes de controllers, serviços e repositórios sejam executados sem dependência do JWT e dos filtros reais do Spring Security.                               |

<br>
<br>

## ✅ Conclusão

O backend do **Page Flow** foi desenvolvido utilizando boas práticas de desenvolvimento Java e Spring Boot, garantindo segurança, escalabilidade e manutenibilidade. Sua arquitetura é modular e bem definida, permitindo fácil evolução e manutenção. Os testes garantem robustez e confiabilidade nas entregas.
