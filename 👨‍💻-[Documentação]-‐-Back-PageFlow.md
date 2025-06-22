📜 Documentação do Backend - PageFlow

Este documento descreve a organização, funcionamento, padrões e testes do backend do **PageFlow**, desenvolvido em Java utilizando o framework **Spring Boot**.

---

## 1. Estrutura Geral do Backend

O backend está localizado na pasta `PageFlow-api` e segue uma arquitetura baseada em camadas, altamente coesa e com responsabilidade bem definida.

### 🔍 Estrutura de Diretórios
![image](https://github.com/user-attachments/assets/a0874bb9-ab69-4ad2-9f50-c3c76d590d7e)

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

### 📄 Pasta `main/resources`

- **application.properties** - Configurações da aplicação (porta, credenciais do banco, JWT, etc).

### 🧪 Pasta `test/java/br.edu.infnet.pageflow`

| Pasta/Arquivo      | Descrição                                                                 |
|--------------------|---------------------------------------------------------------------------|
| **controller**     | Contém os testes dos endpoints REST, simulando chamadas HTTP (GET, POST, PUT, DELETE). Valida o status HTTP, o corpo da resposta, se as autenticações estão funcionando corretamente e se as validações estão sendo respeitadas.    |
| **dto**            | Testa se os objetos de transferência de dados (DTOs) estão corretamente estruturados. Verifica se os getters, setters, construtores e, principalmente, as validações com @NotBlank, @NotNull, @Size estão funcionando.    |
| **entities**       | Valida o comportamento das entidades JPA. Testa se os mapeamentos de relacionamentos estão corretos (@ManyToOne, @OneToMany), se os constraints como @NotNull ou @Unique estão funcionando e se as entidades podem ser persistidas e recuperadas corretamente no banco.                    |
| **repository**     | Testes das operações de CRUD diretamente nos repositórios.               |
| **TestSecurityConfig.java** | Classe de configuração especial para testes. Cria um contexto de segurança mockado ou simplificado, permitindo que testes rodem sem exigir autenticação real ou conexão com o mecanismo completo de segurança da aplicação.   |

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

A estrutura de testes do PageFlow garante que cada camada do backend (controller, DTO, entity, repository e segurança) seja validada de forma isolada e precisa.
O backend não depende apenas de testes manuais: há cobertura para as regras de negócio, persistência, segurança, contratos de dados e funcionamento dos endpoints.

### 📂 Pasta `test/controller`

| Classe de Teste | O que os testes validam/verificam             
|-----------------|------------------------|
|PostControllerTest  | - Valida se os endpoints /api/v1/posts estão funcionando corretamente.
- Testa operações como listar posts e criar posts.
- Verifica os status HTTP (200 OK, 201 Created), o formato e o conteúdo da resposta JSON.
- Testa a integração do controller com o serviço (mockado).
- Valida se o JWT está sendo exigido e interpretado corretamente no header.  |
|UserControllerTest  | - Testa os endpoints relacionados aos usuários, como /register e /login.
- Verifica se o cadastro de usuário funciona corretamente e se o login gera um token válido.
- Valida respostas HTTP (201 Created, 200 OK, 400 Bad Request para dados inválidos).  |
|CategoryControllerTest  | - Testa os endpoints de categorias (/api/v1/categories).
- Verifica a criação de uma nova categoria e a listagem.
- Valida a resposta, status HTTP e se as categorias retornadas estão corretas.  |
|CommentControllerTest| - Testa os endpoints de comentários (/api/v1/comments).
- Valida a criação e deleção de comentários.
- Verifica os retornos HTTP e se as regras de permissão estão sendo aplicadas corretamente (ex.: não permitir deletar comentário de outro usuário).  |
|TagControllerTest  | - Testa a criação e listagem de tags (/api/v1/tags).
- Verifica status HTTP e formato das respostas.
- Garante que as tags são corretamente criadas e retornadas na API. |

### 📂 Pasta `test/dto`

| Classe de Teste | O que os testes validam/verificam             
|-----------------|------------------------|
|PostRequestTest  | - Valida constraints aplicadas no DTO PostRequest.
- Garante que campos como title, content e categoryId não estejam nulos ou em branco.
- Verifica se erros são lançados corretamente quando dados inválidos são fornecidos.  |
|LoginRequestTest  | - Valida as restrições de dados no DTO LoginRequest.
- Testa se e-mails inválidos e senhas vazias são corretamente rejeitados.  |
|RegisterRequestTest  | - Testa se o DTO para cadastro de usuário (RegisterRequest) possui validações como @Email, @NotBlank nos campos name, email e password.
- Garante que usuários não podem ser cadastrados com dados inválidos.  |
|CategoryRequestTest  | - Valida se a criação de categorias exige um nome válido e não permite nome vazio ou nulo.  |
|CommentRequestTest  | - Garante que comentários não sejam criados com campos vazios (ex.: texto do comentário).
- Verifica a integridade dos dados no DTO.  |

### 📂 Pasta `test/entities`

| Classe de Teste | O que os testes validam/verificam             
|-----------------|------------------------|
|BlogUserTests  | - Valida a integridade dos dados na entidade User.
- Testa geração de IDs válidos, usernames e e-mails válidos.
- Garante que não sejam aceitos usernames vazios e e-mails fora do padrão.
- Usa testes baseados em propriedades (Property-based testing) para gerar uma ampla gama de dados.  |
|PostEntityTest  | - Testa se a entidade Post é corretamente persistida.
- Valida relacionamentos com User e Category.
- Verifica se constraints como @NotNull estão funcionando.
- Testa se operações básicas (salvar, buscar) funcionam corretamente no banco.  |
|CommentEntityTest  | - Testa persistência da entidade Comment.
- Verifica se o comentário está corretamente associado a um Post e a um User.
- Valida constraints e integridade dos dados.  |
|CategoryEntityTest  | - Valida que categorias são corretamente salvas e associadas aos posts.
- Testa constraints (nome obrigatório, tamanho).  |
|TagEntityTest  | - Testa a persistência da entidade Tag.
- Verifica se a entidade está corretamente relacionada com os posts.
- Valida as constraints básicas da entidade.  |

### 📂 Pasta `test/repository`

| Classe de Teste | O que os testes validam/verificam             
|-----------------|------------------------|
|PostRepositoryTest  | - Testa métodos como findByTitleContaining.
- Valida se é possível salvar, buscar, atualizar e deletar posts.
- Verifica integridade dos dados na camada de persistência.  |
|UserRepositoryTest  | - Valida operações básicas no repositório de usuários.
- Testa busca por e-mail (findByEmail) e verifica unicidade de e-mails.  |
|CategoryRepositoryTest  | - Testa persistência de categorias.
- Verifica se categorias podem ser corretamente buscadas por nome, ID ou listadas.  |
|CommentRepositoryTest  | - Valida se é possível salvar, buscar e deletar comentários.
- Testa métodos específicos para buscar comentários por post ou por usuário.  |
|TagRepositoryTest  | - Testa CRUD da entidade Tag.
- Verifica persistência e busca de tags associadas a posts.  |

### 📂 Pasta `test/TestSecurityConfig.java`

| Classe de Teste | O que os testes validam/verificam             
|-----------------|------------------------|
|TestSecurityConfig.java  | - Configura um ambiente de segurança simplificado para testes.
- Desativa filtros reais de segurança como autenticação JWT.
- Permite que os testes foquem no comportamento dos endpoints, DTOs e entidades sem a complexidade da autenticação real.
- Usado principalmente nos testes de controller e integração.  |

<br>
<br>

## ✅ Conclusão

O backend do **Page Flow** foi desenvolvido utilizando boas práticas de desenvolvimento Java e Spring Boot, garantindo segurança, escalabilidade e manutenibilidade. Sua arquitetura é modular e bem definida, permitindo fácil evolução e manutenção. Os testes garantem robustez e confiabilidade nas entregas.
