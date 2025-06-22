📜 Documentação do Backend - PageFlow

Este documento descreve a organização, funcionamento, padrões e testes do backend do **PageFlow**, desenvolvido em Java utilizando o framework **Spring Boot**.

---

## 🏗️ 1. Estrutura Geral do Backend

O backend está localizado na pasta `PageFlow-api` e segue uma arquitetura baseada em camadas, altamente coesa e com responsabilidade bem definida.

### 🔍 Estrutura de Diretórios
![image](https://github.com/user-attachments/assets/a0874bb9-ab69-4ad2-9f50-c3c76d590d7e)

---
<br>

## 🚀 2. Tecnologias e Bibliotecas Utilizadas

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

## 📂 3. Detalhamento das Pastas `main` e `test`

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

### 📄 Pasta `main/resources`

- **application.properties**: Configurações da aplicação (porta, credenciais do banco, JWT, etc).

### 🧪 Pasta `test/java/br.edu.infnet.pageflow`

| Pasta/Arquivo      | Descrição                                                                 |
|--------------------|---------------------------------------------------------------------------|
| **controller**     | Testes dos endpoints HTTP (testa retorno, status, autenticação, etc).    |
| **dto**            | Validação das estruturas de dados utilizadas na troca de informações.    |
| **entities**       | Testes de persistência e comportamento das entidades.                    |
| **repository**     | Testes das operações de CRUD diretamente nos repositórios.               |
| **TestSecurityConfig.java** | Classe de configuração para testes simulando contexto seguro.   |

---
<br>

## 🔨 4. Funcionamento dos Códigos

- **Controllers:** Recebem as requisições HTTP, validam dados e direcionam para os serviços.  
- **DTOs:** Isolam as entidades do transporte de dados, garantindo segurança e controle do payload.  
- **Entities:** São os modelos de dados mapeados para as tabelas no banco. Usam JPA (@Entity, @Id, etc).  
- **Repositories:** Interfaces que estendem `JpaRepository` e executam operações CRUD automaticamente.  
- **Services:** Implementam a lógica de negócio, incluindo validações, regras específicas e processamento dos dados.  
- **Security:** Implementa filtros JWT, configuração de endpoints protegidos, geração e validação de tokens.  
- **Utils:** Funções auxiliares, como manipuladores de string, validações personalizadas ou geração de dados.  

---
<br>

## ✍️ 5. Construção da API

### 🔗 Arquitetura RESTful

| Método | Endpoint              | Descrição                        |
|--------|------------------------|-----------------------------------|
| GET    | /posts                 | Lista todos os posts             |
| GET    | /posts/{id}            | Busca um post específico         |
| POST   | /posts                 | Cria um novo post                |
| PUT    | /posts/{id}            | Atualiza um post                 |
| DELETE | /posts/{id}            | Remove um post                   |
| ...    | (users, comments, tags, categories) | CRUD para demais entidades |

### 🔐 Segurança com JWT

- Endpoints como `/login` e `/register` são públicos.  
- Endpoints de posts, comentários, usuários, etc., requerem autenticação via token JWT no header `Authorization`.  

---
<br>

## 🧠 6. Padrões de Código

- **Padrão de Camadas:** controller → service → repository → database.  
- **Nomenclatura:**  
  - Classes: `PascalCase` (`PostService`, `UserController`)  
  - Variáveis e métodos: `camelCase` (`findAll()`, `postRepository`)  
- **Uso de Anotações Spring:**  
  - `@RestController`, `@Service`, `@Repository`, `@Entity`, `@Autowired`, etc.  
- **Validações:** DTOs usam `@NotBlank`, `@Size`, entre outras.  
- **Testes:** Utilização de `@SpringBootTest`, `@DataJpaTest`, `@WebMvcTest`.  

---
<br>

## 🧪 7. Sobre os Testes

- **Testes de Controller:**  
Verificam se os endpoints estão respondendo corretamente, validando status HTTP, autenticação e retorno esperado.  

- **Testes de Repository:**  
Validam se os métodos de busca, inserção, atualização e deleção estão funcionando corretamente no banco.  

- **Testes de Entities:**  
Testam o mapeamento das entidades e suas constraints (chaves, relacionamentos).  

- **Testes de Segurança:**  
Simulam cenários com usuários autenticados e não autenticados para garantir que as permissões estão funcionando corretamente.  

- **TestSecurityConfig.java:**  
Classe que permite criar contexto de segurança fictício nos testes, facilitando a execução dos testes unitários sem depender de autenticação real.  


<br>
<br>

## ✅ Conclusão

O backend do **Page Flow** foi desenvolvido utilizando boas práticas de desenvolvimento Java e Spring Boot, garantindo segurança, escalabilidade e manutenibilidade. Sua arquitetura é modular e bem definida, permitindo fácil evolução e manutenção. Os testes garantem robustez e confiabilidade nas entregas.
