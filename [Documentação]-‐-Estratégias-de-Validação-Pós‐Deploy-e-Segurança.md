# 🔐 Estratégias de Validação Pós-Deploy e Segurança

## 1. Validação Pós-Deploy

Após o processo de deploy, o pipeline executa mecanismos automáticos para garantir que o sistema foi entregue corretamente no ambiente Kubernetes.


### ✔️ Verificação Automática de Rollout
- Nos workflows (`PageFlow CD - Production`), após aplicar os manifestos Kubernetes, ocorre a execução dos comandos:

```
kubectl rollout status deployment/pageflow-api-deployment
kubectl rollout status deployment/pageflow-front-deployment
```

- Isso garante que os deployments da API e do Frontend foram aplicados corretamente, sem erros.
- Se qualquer rollout falhar (ex.: crash, erro de configuração ou de container), o workflow retorna erro, interrompendo o processo.

<br>

### ✔️ Logs de Execução

- Todo o processo de build, deploy e rollout é registrado nos logs do GitHub Actions.
- Esses logs ficam disponíveis para rastreamento e auditoria no repositório.
- O status do badge no README (Main CI passing) reflete diretamente se o pipeline e o deploy passaram com sucesso.

<br>

### ✔️ Ambientes Controlados
- São definidos dois ambientes:
  - development — utilizado para testes de integração no pipeline de desenvolvimento.
  - production — executa o deploy real.
- O uso de ambientes permite aplicar regras específicas, além de isolar variáveis e secrets sensíveis.

<br>
<br>

## 2. Segurança Implementada

### ✔️ Gestão de Secrets e Variáveis Sensíveis

- As credenciais sensíveis (senhas, tokens, dados do cluster) são armazenadas com segurança nos GitHub Secrets, como: POSTGRES_PASSWORD, SPRING_DATASOURCE_PASSWORD, PGADMIN_DEFAULT_PASSWORD e KUBE_CONFIG_DATA.

- As variáveis públicas e de ambiente ficam em Repository Variables, como: NEXT_PUBLIC_API_URL, POSTGRES_DB, SPRING_DATASOURCE_URL e SPRING_JPA_HIBERNATE_DDL_AUTO.

<br>

### ✔️ Isolamento por Ambiente

- Variáveis e secrets são configurados separadamente para: development e production.
- Isso garante que dados sensíveis de produção não sejam utilizados em ambientes de teste.

<br>

### ✔️ Pipeline Seguro

- Publicação de imagens no GitHub Container Registry (GHCR) com autenticação via GITHUB_TOKEN.
- As imagens são versionadas de forma rastreável:
  - **latest** — sempre a versão mais recente.
  - **${{ github.sha }}** — atrelada diretamente ao commit responsável pela build.

<br>

### ✔️ Proteção dos Workflows

- Permissões mínimas garantidas no pipeline (contents: read / write, packages: write).
- O deploy só ocorre na branch main, impedindo deploys acidentais a partir da branch de desenvolvimento.

<br>

### ✔️ Validação do Código Antes do Deploy

- Pipeline executa:
  - Testes unitários do backend (JUnit + JaCoCo).
  - Lint do frontend (Next.js).
  - Validação do ambiente completo (backend + frontend + banco) usando Docker Compose.
- Somente após a aprovação de todas essas etapas o deploy é permitido.

