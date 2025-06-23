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
bash
path\para\acessar\oprojeto\Blog_PageFlow-main
```

Uma vez dentro da raiz do projeto, execute:

```
bash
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
bash
docker-compose down
```

---
<br>

## 3. Executando os Testes

É possível realizar os testes via Docker. Para realizar essa ação execute o comando:

```
bash
docker-compose -f docker-compose.test.yml up --build
```

---
<br>

## 4. Executando os Testes Localmente

Para executar os testes localmente é necessário abrir a pasta do backend. Para isso é necessário seguir os seguintes passos:

### 1️⃣ Acessando o Backend

É necessário abrir o projeto na raiz através da sua IDE de preferência. Após abrir a pasta do projeto a pasta que contém o backend e a que deve ser selecionada para abrir o projeto é a 'PageFlow-api'.

### 2️⃣ Rodando os Testes Localmente

Uma vez que a pasta do backend esteja aberta na IDE, execute:

```
bash
mvn test
```

---
<br>

## 5. Interpretando os Resultados dos Testes

Depois de todo o processo de desenvolvimento do projeto, é esperado que todos os teste retornem um resultado de sucesso. Portanto, ao finalizar a execução dos testes, o console exibirá a mensagem de sucesso, sendo ela: **BUILD SUCESS**. Indicando assim que todos os testes passaram.

Caso haja algum erro, o teste apresentará falha exibindo a mensagem: **BUILD FAILURE**. Junto com essa mensagem é apresentado um log detalhado indicando o nome da classe onde o teste falhou, além de exibir o método que apresentou essa falha e a razão do erro, o que facilita a identificação de um erro de sintaxe de código ou possível má estruturação de lógica ou entradas.

---
<br>

## 6. Logs no Docker

Durante a execução no Docker, os logs de execução da API, erros e testes podem ser visualizados com:

```
bash
docker-compose logs
```

---
<br>

## 7. Considerações Finais

Para desenvolvimento, é recomendado utilizar o Docker para garantir o mesmo ambiente entre diferentes máquinas.

Para execução de testes durante o desenvolvimento, o uso do Maven localmente é mais rápido.
