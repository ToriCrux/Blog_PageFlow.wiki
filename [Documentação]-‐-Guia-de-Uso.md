# 🚀 Guia de Execução do Sistema — PageFlow

Este guia fornece instruções completas para executar o sistema **PageFlow**, incluindo como subir a aplicação, rodar os testes automatizados e interpretar os resultados.

---
<br>

## 1. Pré-requisitos

Para rodar o projeto, você precisa ter instalado na sua máquina:

- [Docker](https://www.docker.com/) e [Docker Compose](https://docs.docker.com/compose/)
- Git (para clonar o repositório, opcional)
- (Opcional para execução local)  
  - JDK 17+  
  - Maven 3.8+

---
<br>

## 2. Executando com Docker

### 1️⃣ Build e execução do projeto

É preciso acessar a raiz do projeto. Para isso você pode executar o seguinte comando, no PowerShell da sua máquina:

```
path\para\acessar\oprojeto\Blog_PageFlow-main
```

Uma vez dentro da raiz do projeto, execute:

```
docker-compose up --build
```

Ao executar esse comando, as instruções irão:
- Criar a imagem do backend Spring Boot (pageflow-api).
- Criar e subir o container da API.
- Subir o banco de dados e outros serviços necessários.

### 2️⃣ Acessando o sistema

Uma vez que os passos anteriores forem realizados e aparecer a mensagem abaixo no PowerShell, será possível acessar tanto a API quanto o FrontEnd do projeto.

![image](https://github.com/user-attachments/assets/3bcccd29-ee83-4da2-b93c-86a13aa511d0)

- Para acessar a API, ela fica disponível em: [API](http://localhost:8080)
- E para acessar o FrontEnd e começar a experiência de navegação pelo blog, o acesso fica disponível na porta: [FrontEnd PageFlow](http://localhost:3000/Cadastro)

### 3️⃣ Parar os containers

E ao finalizar todo o uso do blog e explorar as funcionalidade, para encerrar os containers, basta executar o seguinte comando:

```
docker-compose down
```

---
<br>

## 3. Executando os Testes

### 1️⃣ Acessando a pasta do backend

Abra um novo terminal e navegue até a pasta `PageFlow-api`:

```
cd path\para\acessar\oprojeto\Blog_PageFlow-main\PageFlow-api
```

### 2️⃣ Executando os testes

No terminal, execute o comando:

```
mvn verify
```

Esse comando irá:
- Executar todos os testes unitários e de integração configurados no backend.
- Gerar um relatório de cobertura dos testes utilizando o JaCoCo.

### 3️⃣ Parar os containers

O relatório de cobertura é gerado em: **PageFlow-api\target\site\jacoco\index.html**.

Abra o arquivo index.html no seu navegador para visualizar a cobertura de código, incluindo:
- Porcentagem de cobertura por pacote, classe e método.
- Quais linhas de código estão cobertas pelos testes e quais não estão.



---
<br>

## 4. Interpretando os Resultados dos Testes

Depois de todo o processo de desenvolvimento do projeto, é esperado que todos os teste retornem um resultado de sucesso. Portanto, ao finalizar a execução dos testes, o console exibirá a mensagem de sucesso, sendo ela: **BUILD SUCESS**. Indicando assim que todos os testes passaram.

Caso haja algum erro, o teste apresentará falha exibindo a mensagem: **BUILD FAILURE**. Junto com essa mensagem é apresentado um log detalhado indicando o nome da classe onde o teste falhou, além de exibir o método que apresentou essa falha e a razão do erro, o que facilita a identificação de um erro de sintaxe de código ou possível má estruturação de lógica ou entradas.

### 📊 Interpretação do relatório de cobertura

Ao acessar o arquivo index.html do JaCoCo, será exibida uma tabela com as seguintes informações:

- **Coverage (Cov.) de Instruções** - Percentual de linhas de código efetivamente executadas durante os testes.
- **Coverage (Cov.) de Branches** - Cobertura de estruturas condicionais (if/else, switch, etc.).
- **Missed Instructions / Branches** - Quantidade de instruções e ramificações não testadas.
- **Missed Lines / Methods / Classes** - Quantidade de linhas, métodos ou classes que não foram executados durante os testes.

De forma geral, os percentuais podem ser interpretados assim:

| Faixa de Cobertura | Interpretação                                                                                                                                         |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| **0% a 45%**       | Cobertura **baixa** — Testes insuficientes para garantir a qualidade do código. É um indicativo de risco técnico, especialmente em componentes críticos. |
| **46% a 65%**      | Cobertura **razoável** — Há testes cobrindo os fluxos principais, mas pontos secundários, exceções ou ramificações podem não estar validados.          |
| **66% a 85%**      | Cobertura **boa** — A maior parte do código está testada, incluindo cenários principais e vários cenários alternativos ou de erro.                    |
| **86% a 100%**     | Cobertura **excelente** — Quase todo o código é exercitado pelos testes. Porém, é essencial garantir que os testes não sejam apenas quantitativos (cobertura), mas também qualitativos (assertivas corretas). |

> ⚠️ **Atenção Importante:**  
> A cobertura deve ser interpretada junto com o **nível de criticidade e complexidade do código**.  
> Se uma classe possui responsabilidade simples (ex.: apenas um getter ou formatação de resposta) e, mesmo assim, sua cobertura estiver apenas razoável ou baixa, isso acende um alerta.

---
<br>

## 5. Logs no Docker

Durante a execução no Docker, os logs de execução da API, erros e testes podem ser visualizados com:

```
docker-compose logs
```

---
<br>

## Considerações Finais

Para desenvolvimento, é recomendado utilizar o Docker para garantir o mesmo ambiente entre diferentes máquinas.

Para execução de testes durante o desenvolvimento, o uso do Maven localmente é mais rápido.
