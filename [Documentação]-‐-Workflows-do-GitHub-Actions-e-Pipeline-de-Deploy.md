# 🚀 Workflows do GitHub Actions e Pipeline de Deploy — PageFlow

Este documento descreve como funciona o pipeline de integração contínua (CI) e entrega contínua (CD) do projeto **PageFlow**, utilizando o GitHub Actions e deploy em ambiente Kubernetes.

---
<br>

## 1. Estrutura Geral dos Workflows

| Workflow             | Função Principal                                      |
|----------------------|--------------------------------------------------------|
| **Backend CI**       | Build, teste e cobertura do backend                   |
| **Frontend CI**      | Build e lint do frontend                              |
| **PageFlow CI**      | Integração backend + frontend + banco (Docker Compose) |
| **Main CI**          | Validação integrada para produção                     |
| **PageFlow CD**      | Build, push e deploy no Kubernetes                    |

---
<br>

## 2. Workflows Detalhados

### 🔹 **Backend CI (`backend-ci.yml`)**
Esse workflow é responsável por garantir a qualidade do backend antes de prosseguir para outros pipelines, logo tem como objetivo validar a saúde do backend (compilação, testes e qualidade) e gerar visibildiade contínua sobre cobertura de testes diretamente no README (através dos badges). E contém as seguintes etapas:

1. **Checkout do código** - onde baixa o código fonte da branch acionada.
2. **Setup da JDK** - instala a versão do Java (temurin 21) necessária para rodar a aplicação Spring Boot.
3. **Cache do Maven** - utiliza cache local para dependências Maven, acelerando as execuções futuras.
4. **Instalação de dependências** - executa `mvn dependency:resolve` para garantir que todas as dependências estão disponíveis.
5. **Execução dos testes** - roda `mvn clean verify` com cobertura de testes habilitada, garantindo que:
  - Todos os testes unitários sejam executados.
  - O build só prossegue se os testes passarem.
6. **Geração de relatório de cobertura com JaCoCo** - cria relatórios de cobertura e gera automaticamente badges (jacoco.svg e branches.svg) que indicam a cobertura atual de código e branches.
7. **Commit dos badges** - faz commit automático dos arquivos .svg atualizados na pasta .github/badges. Se não houver mudança, o commit é ignorado.



---

### 🔹 **Frontend CI (`frontend-ci.yml`)**
Esse workflow é responsável por garantir que o frontend está saudável, segue boas práticas e gera um build válido. Contém como objetivo a prevenção de problemas de código através de linting e garante que o frontend é capaz de ser buildado corretamente. As etapas desse workflow, são:

1. **Checkout do código** - clona o código da branch que acionou o workflow
2. **Setup do Node.js:** - instala o Node.js (versão 20.x) com cache de dependências npm.
3. **Instalação de dependências** - executa `npm install` no diretório /PageFlow-front.
4. **Execução do Lint** - roda `npm run lint` para garantir que o código está dentro dos padrões definidos (evita más práticas, erros comuns e inconsistências).
5. **Build da aplicação** - executa `npm run build` para gerar o build de produção da aplicação Next.js.


---

### 🔹 **PageFlow CI (`pageflow-ci.yml`)**
Pipeline de integração contínua para o ambiente de desenvolvimento, utilizado na branch dev. Portanto, valida todas as partes (backend, frontend e banco de dados) para garantir que estão todas funcionando corretamente, detecta problemas de integração antes do merge para produção e não realiza deploy (é apenas para validação e testes integrados).

✔️ Quando roda:
  - Push na branch dev.
  - Pull Request direcionado para a branch dev.

Suas etapas executadas, são:

1. **Build & Test Backend** - executa o workflow `backend-ci.yml`.
2. **Build & Test Frontend** - após concluir backend com sucesso, executa o workflow `frontend-ci.yml`.
3. **Validação com Docker Compose** - sobe todo o ambiente localmente: API, frontend, banco de dados.
  - Usa variáveis (vars) e segredos (secrets) para configuração dinâmica dos containers.
  - Executa docker-compose up --build -d.

---

### 🔹 **Main CI (`main-ci.yml`)**
Pipeline de validação pré-deploy, utilizado na branch de produção (main). Onde, é validado que a branch main está estável e funcional, além disso, atua como um Quality Gate, permitindo que apenas código saudável prossiga para o deploy.

✔️ Quando roda:
  - Push na branch main.
  - Pull Request direcionado para a branch main.

Suas etapas executadas, são:

1. **Build & Test Backend** - executa o workflow `backend-ci.yml`.
2. **Build & Test Frontend** - executa o workflow `frontend-ci.yml`.
3. **Validação com Docker Compose** - sobe todo o ambiente localmente: API, frontend, banco de dados.
  - Usa secrets e vars específicos do ambiente de produção (environment: production).

---

### 🔹 **PageFlow CD - Production (`pageflow-cd.yml`)**
Pipeline de Deploy Contínuo (CD) utilizado após merge na branch main. Onde, é publicado as novas imagens no GitHub Container Registry, é implementado automaticamente no cluster Kubernetes e garantido que o backend, frontend e banco de dados estejam atualizados e operando corretamente.

✔️ Quando roda:
  - Push na branch main.

Suas etapas executadas, são:

1. **Build e Push das Imagens Docker** 
  - Backend (PageFlow-api) - tag com latest e com o SHA do commit (ghcr.io/owner/pageflow-api).
  - Frontend (PageFlow-front) - tag com latest e com o SHA do commit (ghcr.io/owner/pageflow-front).
2. **Login no GitHub Container Registry (ghcr.io)** - Feito com GITHUB_TOKEN.
3. **Conexão no cluster Kubernetes** - utiliza o secret KUBE_CONFIG_DATA.
4. **Criação ou Atualização de Secrets no Kubernetes** - Secret db-secret com: POSTGRES_USER e POSTGRES_PASSWORD.
5. **Substituição dinâmica das tags das imagens nos manifestos** - atualiza os arquivos: api-deployment.yml e front-deployment.yml, onde é feito a troca da imagem de:

```
image: ghcr.io/owner/pageflow-api:latest
```

para:

```
image: ghcr.io/owner/pageflow-api:${{ github.sha }}
```

6. **Aplicação dos manifestos no cluster** - 

```
kubectl apply -f k8s/
```

7. **Validação do rollout** - garante que os deployments (pageflow-api-deployment e pageflow-front-deployment) foram atualizados e estão rodando corretamente:

```
kubectl rollout status deployment/pageflow-api-deployment
kubectl rollout status deployment/pageflow-front-deployment
```


---
<br>

## 3. Gestão de Ambientes, Variáveis e Secrets

### 🔸 **Ambientes Configurados**
- **development**
- **production**

Utilizados para separar contextos nos workflows (`environment: development` ou `environment: production`).

---

### 🔸 **Repository Secrets**

| Nome                       | Descrição                                   |
|----------------------------|----------------------------------------------|
| `PGADMIN_DEFAULT_PASSWORD` | Senha do PgAdmin.                            |
| `POSTGRES_PASSWORD`        | Senha do banco Postgres.                     |
| `SPRING_DATASOURCE_PASSWORD` | Senha da datasource do Spring Boot.        |
| `KUBE_CONFIG_DATA`         | Configuração do cluster Kubernetes.          |

---

### 🔸 **Repository Variables**

| Nome                              | Valor                                   | Descrição                            |
|-----------------------------------|-----------------------------------------|---------------------------------------|
| `NEXT_PUBLIC_API_URL`             | http://api:8080                        | URL da API para o frontend.            |
| `PGADMIN_DEFAULT_EMAIL`           | admin@example.com                      | E-mail padrão do PgAdmin.              |
| `POSTGRES_DB`                     | pageflow                               | Nome do banco.                         |
| `POSTGRES_USER`                   | user                                   | Usuário do banco.                      |
| `SPRING_DATASOURCE_URL`           | jdbc:postgresql://db:5432/pageflow     | URL de conexão do backend com o banco. |
| `SPRING_DATASOURCE_USERNAME`      | user                                   | Usuário da datasource do backend.      |
| `SPRING_JPA_HIBERNATE_DDL_AUTO`   | create                                 | Estratégia DDL da JPA.                 |

---

## 4. Deploy no Kubernetes (K8s)

O deploy do **PageFlow** é realizado em um cluster Kubernetes. Toda a infraestrutura necessária para rodar o backend, frontend e banco de dados está definida por meio de manifests YAML versionados no repositório.

---

### 📂 Estrutura dos arquivos K8s

Localizados na pasta `/k8s/`:

| Arquivo                 | Função                                                      |
|-------------------------|-------------------------------------------------------------|
| `api-deployment.yml`    | Deployment da API (backend Spring Boot).                    |
| `api-service.yml`       | Service da API, tipo `ClusterIP` para comunicação interna.   |
| `db-deployment.yml`     | Deployment do banco de dados PostgreSQL.                     |
| `db-service.yml`        | Service do banco, tipo `ClusterIP`.                          |
| `front-deployment.yml`  | Deployment do frontend (Next.js).                            |
| `front-service.yml`     | Service do frontend, tipo `LoadBalancer` (acesso externo).   |

---

### 🔧 Recursos K8s utilizados

| Recurso    | Descrição                                                                                  |
|-------------|--------------------------------------------------------------------------------------------|
| **Deployment** | Define como as aplicações (pods) são criadas, atualizadas e escaladas.                  |
| **Service**    | Cria pontos de rede para acessar os deployments.                                        |
| **Secrets**    | Armazena informações sensíveis como usuário e senha do banco (`db-secret`).             |
| **LoadBalancer** | Usado no frontend para permitir acesso externo ao cluster Kubernetes.                |
| **ClusterIP**  | Usado na API e no banco para comunicação interna dentro do cluster.                     |

---

### 🌐 Comunicação entre serviços

- **Frontend → API:**  
  Usa o DNS interno `http://pageflow-api-service:8080` para se comunicar.

- **API → Banco:**  
  Usa o DNS interno `jdbc:postgresql://postgres-service:5432/pageflow` para conectar ao banco de dados.

- **Acesso externo:**  
  Apenas o frontend é exposto publicamente via Service do tipo **`LoadBalancer`**. A API e o banco são acessíveis apenas dentro do cluster.

---

### 🏗️ Processo de Deploy no Kubernetes

O deploy é realizado automaticamente via workflow **PageFlow CD - Production**, que executa:

1. Login no cluster Kubernetes usando o secret `KUBE_CONFIG_DATA`.
2. Criação ou atualização do secret `db-secret`:
   - Armazena `POSTGRES_USER` e `POSTGRES_PASSWORD`.
3. Atualização dinâmica dos manifestos YAML:
   - Substitui a tag da imagem pelo SHA do commit atual (`${{ github.sha }}`).
4. Aplicação dos manifestos com:

```
kubectl apply -f k8s/
```

---

### 🧠 Observações sobre segurança no K8s

- As credenciais do banco são injetadas no backend e no banco via Secrets do Kubernetes (db-secret).
- Não há exposição do banco de dados e da API para fora do cluster, garantindo uma camada adicional de segurança.
- O frontend é o único ponto exposto ao público, que faz a ponte com a API através do serviço interno.

---
<br>

## 5. Fluxo Completo do Pipeline
O pipeline do projeto PageFlow foi desenhado para garantir integração contínua (CI) e entrega contínua (CD), funcionando de forma automatizada tanto para desenvolvimento quanto para produção.

### 1️⃣ **Desenvolvimento (`dev`)** - detecta falhas na integração logo no desenvolvimento para evitar que código quebrado ou com dependências incompatíveis seja integrado ao repositório principal.

🔧 O que acontece?
1. **Backend CI é executado** - build da API, realização de teste unitários e relatórios de cobertura são gerados com badges atualizados.
2. **Frontend CI é executado** - build da aplicação Next.js e execução de lint (validação de boas práticas de código).
3. **Validação Integrada** -  todos os serviços (backend, frontend e banco) são iniciados localmente utilizando Docker Compose e as variáveis e secrets específicas do ambiente de desenvolvimento (development) são carregadas automaticamente.

<br>
<br>

### 2️⃣ **Produção (`main`)** - as etapas do pipeline na produção são divididas em dois momentos:

#### 📌 Ao criar um PR ou push:

🔧 O que acontece?

1. **Backend CI é executado** - build da API, realização de teste unitários e relatórios de cobertura são gerados.
2. **Frontend CI é executado** - build da aplicação e execução de lint.
3. **Validação via Docker Compose** - sobe o ambiente completo (API + Frontend + Banco) para garantir que tudo funcione corretamente na configuração de produção e utiliza as variáveis, secrets e environment production.

🎯 Objetivo - Com isso se impede que um código quebrado ou mal configurado chegue ao deploy. E garante uma validação robusta da estabilidade do ambiente de produção antes da publicação.

<br>

#### 📌 Ao dar merge na `main`:

🔧 O que acontece?

1. **Build das Imagens Docker** - backend (pageflow-api) e frontend (pageflow-front) são versionadas com latest (sempre a última) e com o hash do commit (ghcr.io/owner/pageflow-api:${{ github.sha }}).
2. **Push das Imagens no GitHub Container Registry (GHCR)** - ambas as imagens (backend e frontend) são publicadas no registro de container do GitHub.
3. **Login no Cluster Kubernetes** - a conexão é feita usando o secret seguro KUBE_CONFIG_DATA.
4. **Criação/Atualização de Secrets no Kubernetes** - atualiza o secret db-secret com: POSTGRES_USER e POSTGRES_PASSWORD.
5. **Atualização dinâmica dos manifestos YAML** - as tags das imagens nos arquivos api-deployment.yml e front-deployment.yml são atualizadas automaticamente com o hash do commit, garantindo que o deploy sempre use a versão exata que foi buildada.
6. **Deploy no Kubernetes** - aplica todos os manifestos (kubectl apply -f k8s/). Garantindo assim que backend, front e banco de dados estejam rodando com as novas versões.
7. **Verificação do Rollout** - Executa kubectl rollout status nos deployments, confirmando que as atualizações foram aplicadas e que os serviços estão rodando corretamente no cluster.

🎯 Objetivo - Com isso realizar o deploy da nova versão automaticamente após o merge na branch main. E garante que o ambiente de produção esteja rodando a versão mais recente e validada do código.

---
<br>

## 6. Segurança

- Secrets nunca ficam expostos no código.
- Autenticação no Kubernetes ocorre via `KUBE_CONFIG_DATA`, armazenado como secret.
- As credenciais do banco, API e serviços sensíveis são isoladas por ambiente (`development` e `production`).
- Atualização de imagens e manifestos feita dinamicamente, evitando hardcode de tags ou senhas no repositório.

<br>
<br>

## ✅ Conclusão

O pipeline do projeto **PageFlow** foi desenhado para garantir:

- Segurança.
- Qualidade na entrega.
- Deploy contínuo em Kubernetes.
- Validação constante de todos os ambientes (desenvolvimento e produção).
- Alta rastreabilidade através das imagens versionadas no GitHub Container Registry.