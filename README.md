# OsFacil API — Pipeline CI/CD & CRUD Azure SQL Server

> **Projeto de DevOps — Sprint 4**
> OsFacil é um sistema de gestão de ordens de serviço para oficinas mecânicas, desenvolvido em **Java 22 + Spring Boot 3.5**. Esta sprint adiciona uma esteira CI/CD completa com Azure DevOps, containerização via Docker, deploy automatizado no Azure Web App for Containers e banco de dados Azure SQL Server em nuvem.

---

## Vídeo de Demonstração

[![Assista ao vídeo de demonstração](https://img.youtube.com/vi/tj2Yilqs7Ds/maxresdefault.jpg)](https://youtu.be/tj2Yilqs7Ds)

> Clique na imagem para assistir ao vídeo completo no YouTube.

---

## Integrantes

| Nome | RM |
|---|---|
| Renato Kenji Sugaki | RM-559810 |
| Gabriel Wu Castro | RM-560210 |
| Fabio Eduardo | RM-560416 |

---

## Links

| Recurso | Link |
|---|---|
| **Repositório GitHub** | https://github.com/Wugabriel/Os-Facil.API |
| **Repositório Original** | https://github.com/renatosgk/Os-Facil.API |
| **Azure DevOps** | https://dev.azure.com/MR560210/OsFacil |
| **API em Produção** | https://osfacil-webapp-mr560210.azurewebsites.net |
| **Swagger** | https://osfacil-webapp-mr560210.azurewebsites.net/swagger-ui/index.html |
| **Vídeo** | https://youtu.be/tj2Yilqs7Ds |

---

## Sobre o Projeto

O **OsFacil** é uma API REST desenvolvida como projeto acadêmico no curso de **Análise e Desenvolvimento de Sistemas (ADS)** na **FIAP**. O sistema permite que oficinas mecânicas gerenciem clientes, veículos, ordens de serviço, produtos, itens e pagamentos de forma integrada.

Nesta sprint, o foco foi a implantação de uma esteira de entrega contínua (CI/CD) completa, indo do código-fonte até a aplicação em produção na nuvem Azure, com banco de dados relacional, migrações automáticas via Flyway e documentação interativa via Swagger.

---

## Funcionalidades

| Módulo | Descrição |
|---|---|
| **Clientes** | Cadastro, consulta, atualização e remoção de clientes |
| **Funcionários** | Gestão de funcionários com roles de acesso |
| **Veículos** | Associação de veículos a clientes |
| **Produtos** | Controle de peças e produtos da oficina |
| **Ordens de Serviço** | Abertura, edição, acompanhamento e controle de status |
| **Itens de Produto** | Peças vinculadas a cada OS com cálculo de subtotal |
| **Pagamentos** | Registro de pagamentos por PIX, cartão ou dinheiro |
| **Autenticação** | Login com JWT e controle de acesso por roles |
| **Assistente IA** | Assistente de mecânica via API Groq (LLaMA 3.3) |

---

## Tecnologias Utilizadas

| Camada | Tecnologia |
|---|---|
| Linguagem / Framework | Java 22 + Spring Boot 3.5 |
| Segurança | Spring Security + JWT |
| Banco de Dados | Azure SQL Server |
| ORM | Hibernate + JPA |
| Migrations | Flyway |
| Container | Docker (eclipse-temurin:22-jre-alpine) |
| Registry | Azure Container Registry (ACR) |
| Deploy | Azure Web App for Containers |
| CI/CD | Azure DevOps Pipelines (Self-hosted Agent) |
| Documentação | SpringDoc OpenAPI 3.1 (Swagger) |
| IA | Groq API — LLaMA 3.3 70B |

---

## Arquitetura da Solução

```
Dev (local)
    │
    ▼ git push
Azure Repos (Os-Facil.API.git)
    │
    ▼ trigger automático na main
Pipeline CI (Self-hosted Agent — DESKTOP-1PV2NAP)
    ├── mvnw package -DskipTests
    └── Docker build + push → ACR (osfacilmr560210.azurecr.io)
    │
    ▼ sucesso → CD
Pipeline CD
    └── AzureWebAppContainer → osfacil-webapp-mr560210
    │
    ▼
Web App (osfacil-webapp-mr560210.azurewebsites.net)
    └── JDBC → Azure SQL Server (osfacil-sql / OsFacilDb)
         └── Flyway executa migrations V1–V6 no startup
```

---

## Infraestrutura Provisionada

| Recurso | Nome | Região |
|---|---|---|
| Resource Group | OSFacilSprint4 | Brazil South |
| Container Registry | osfacilmr560210 | Brazil South |
| SQL Server | osfacil-sql | Brazil South |
| Banco de Dados | OsFacilDb | Brazil South |
| App Service Plan | plan-osfacil-mr560210 | East US 2 |
| Web App | osfacil-webapp-mr560210 | East US 2 |

---

## Estrutura do Repositório

```
Os-Facil.API/
├── src/
│   └── main/
│       ├── java/com/oracle/OSfacil/
│       │   ├── controller/
│       │   ├── dto/
│       │   ├── model/
│       │   ├── repository/
│       │   ├── security/
│       │   └── service/
│       └── resources/
│           ├── db/migration/
│           │   ├── V1__baseline.sql
│           │   ├── V2__addRole.sql
│           │   ├── V3__insertAdmin.sql
│           │   ├── V4__addDataCriacao.sql
│           │   ├── V5__addCamposFuncionario.sql
│           │   └── V6__addFuncionarioOrdemServico.sql
│           └── db/migration/sqlserver/
│               ├── V1__baseline.sql
│               ├── V2__addRole.sql
│               ├── V3__insertAdmin.sql
│               ├── V4__addDataCriacao.sql
│               ├── V5__addCamposFuncionario.sql
│               └── V6__addFuncionarioOrdemServico.sql
│           ├── application.properties
│           ├── application.yml
│           └── application-sqlserver.yml
├── scripts/
│   ├── infra-sql.sh
│   ├── infra-acr.sh
│   ├── infra-webapp.sh
│   └── infra-all.sh
├── Dockerfile
├── azure-pipelines.yml
├── pom.xml
└── README.md
```

---

## Como Reproduzir do Zero

### Pré-requisitos

- Azure CLI instalado e autenticado (`az login`)
- Docker Desktop instalado e rodando
- Java 22 (Corretto ou OpenJDK)
- Maven Wrapper incluído no projeto (`mvnw.cmd`)
- Conta Azure DevOps

### 1. Clonar o repositório

```bash
git clone https://github.com/Wugabriel/Os-Facil.API.git
cd Os-Facil.API
```

### 2. Criar a infraestrutura Azure

Execute os scripts na ordem. Todos estão na pasta `scripts/`:

#### infra-sql.sh — Resource Group + SQL Server + Banco de Dados

```bash
#!/bin/bash
RESOURCE_GROUP="OSFacilSprint4"
LOCATION="brazilsouth"
SQL_SERVER="osfacil-sql"
SQL_DB="OsFacilDb"
SQL_ADMIN="osfacilsqladmin"
SQL_PASSWORD="OsFacil@2026!"

if [ $(az group exists --name $RESOURCE_GROUP) = true ]; then
    echo "Resource group $RESOURCE_GROUP já existe"
else
    az group create --name $RESOURCE_GROUP --location $LOCATION
    echo "Resource group $RESOURCE_GROUP criado"
fi

az sql server create \
  --name $SQL_SERVER \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --admin-user $SQL_ADMIN \
  --admin-password "$SQL_PASSWORD" \
  --enable-public-network true

az sql db create \
  --resource-group $RESOURCE_GROUP \
  --server $SQL_SERVER \
  --name $SQL_DB \
  --service-objective Basic \
  --backup-storage-redundancy Local \
  --zone-redundant false

az sql server firewall-rule create \
  --resource-group $RESOURCE_GROUP \
  --server $SQL_SERVER \
  --name liberaALL \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 255.255.255.255

echo "SQL Server pronto: $SQL_SERVER.database.windows.net"
```

#### infra-acr.sh — Azure Container Registry

```bash
#!/bin/bash
RESOURCE_GROUP="OSFacilSprint4"
ACR_NAME="osfacilmr560210"

if az acr show --name $ACR_NAME --resource-group $RESOURCE_GROUP &> /dev/null; then
    echo "ACR $ACR_NAME já existe"
else
    az acr create \
      --resource-group $RESOURCE_GROUP \
      --name $ACR_NAME \
      --sku Basic

    az acr update \
      --name $ACR_NAME \
      --resource-group $RESOURCE_GROUP \
      --admin-enabled true

    echo "ACR criado: $ACR_NAME.azurecr.io"
fi

ADMIN_USER=$(az acr credential show --name $ACR_NAME --query "username" -o tsv)
ADMIN_PASSWORD=$(az acr credential show --name $ACR_NAME --query "passwords[0].value" -o tsv)

echo "ACR User: $ADMIN_USER"
```

#### infra-webapp.sh — App Service Plan + Web App for Containers

```bash
#!/bin/bash
RESOURCE_GROUP="OSFacilSprint4"
PLAN_NAME="plan-osfacil-mr560210"
WEBAPP_NAME="osfacil-webapp-mr560210"
ACR_NAME="osfacilmr560210"
ACR_IMAGE="$ACR_NAME.azurecr.io/osfacil:latest"
SQL_SERVER="osfacil-sql"
SQL_DB="OsFacilDb"
SQL_ADMIN="osfacilsqladmin"
SQL_PASSWORD="OsFacil@2026!"
JWT_SECRET="osfacil-jwt-secret-512bits-sprint4-fiap-2026"
GROQ_KEY="sua-chave-groq"

if az appservice plan show --name $PLAN_NAME --resource-group $RESOURCE_GROUP &> /dev/null; then
    echo "Plano $PLAN_NAME já existe"
else
    az appservice plan create \
      --name $PLAN_NAME \
      --resource-group $RESOURCE_GROUP \
      --is-linux \
      --sku B1 \
      --location eastus2
    echo "Plano $PLAN_NAME criado"
fi

if az webapp show --name $WEBAPP_NAME --resource-group $RESOURCE_GROUP &> /dev/null; then
    echo "Web App $WEBAPP_NAME já existe"
else
    az webapp create \
      --resource-group $RESOURCE_GROUP \
      --plan $PLAN_NAME \
      --name $WEBAPP_NAME \
      --container-image-name $ACR_IMAGE
    echo "Web App $WEBAPP_NAME criado"
fi

az webapp config appsettings set \
  --resource-group $RESOURCE_GROUP \
  --name $WEBAPP_NAME \
  --settings \
    SPRING_PROFILES_ACTIVE=sqlserver \
    "DATABASE_URL=jdbc:sqlserver://$SQL_SERVER.database.windows.net:1433;database=$SQL_DB;encrypt=true;trustServerCertificate=false;" \
    DATABASE_USERNAME=$SQL_ADMIN \
    "DATABASE_PASSWORD=$SQL_PASSWORD" \
    JWT_SECRET=$JWT_SECRET \
    GROQ_API_KEY=$GROQ_KEY \
    PORT=8080 \
    WEBSITES_PORT=8080

ACR_PASSWORD=$(az acr credential show --name $ACR_NAME --query "passwords[0].value" -o tsv)

az webapp config container set \
  --resource-group $RESOURCE_GROUP \
  --name $WEBAPP_NAME \
  --container-image-name $ACR_IMAGE \
  --container-registry-url https://$ACR_NAME.azurecr.io \
  --container-registry-user $ACR_NAME \
  --container-registry-password $ACR_PASSWORD

echo "Web App pronto: https://$WEBAPP_NAME.azurewebsites.net"
```

#### infra-all.sh — Executa toda a infraestrutura em sequência

```bash
#!/bin/bash
echo "=== Iniciando infraestrutura OsFacil Sprint 4 ==="
bash scripts/infra-sql.sh
bash scripts/infra-acr.sh
bash scripts/infra-webapp.sh
echo "=== Infraestrutura completa! ==="
echo "Swagger: https://osfacil-webapp-mr560210.azurewebsites.net/swagger-ui/index.html"
```

**Executar:**

Linux/macOS/WSL:
```bash
chmod +x scripts/*.sh
bash scripts/infra-all.sh
```

Windows PowerShell (via WSL):
```powershell
wsl bash scripts/infra-all.sh
```

---

### 3. Configurar Azure DevOps

#### 3.1 Criar Service Principal

```bash
az ad sp create-for-rbac \
  --name "sp-osfacil-devops" \
  --role contributor \
  --scopes /subscriptions/<SUBSCRIPTION_ID> \
  --sdk-auth
```

Salve o JSON retornado — será usado na Service Connection.

#### 3.2 Criar projeto e importar repositório

1. Acesse [dev.azure.com](https://dev.azure.com) e crie o projeto `OsFacil` (Private)
2. Vá em **Repos → Import** e importe `https://github.com/Wugabriel/Os-Facil.API.git`

#### 3.3 Criar Service Connections

Vá em **Project Settings → Service connections → New service connection**:

| Nome | Tipo | Configuração |
|---|---|---|
| `AzureConnection` | Azure Resource Manager | JSON do Service Principal |
| `ACRConnection` | Docker Registry → Azure Container Registry | Seleciona `osfacilmr560210` |

#### 3.4 Configurar Self-hosted Agent

```powershell
mkdir C:\agent
# Extraia o zip do agente em C:\agent
cd C:\agent

.\config.cmd --unattended `
  --url https://dev.azure.com/<ORG> `
  --auth pat `
  --token <SEU_PAT> `
  --pool default `
  --agent DESKTOP-1PV2NAP

# Inicia com Java 22 no PATH
$env:JAVA_HOME = "C:\Users\<USER>\.jdks\corretto-22.0.2"
$env:PATH = "$env:JAVA_HOME\bin;" + $env:PATH
.\run.cmd
```

#### 3.5 Criar Work Item e Branch

1. **Boards → Work Items → New Work Item → Task**: `Pipeline CI/CD Sprint 4`
2. **Repos → Branches → New branch**: `feature/pipeline-ci-cd` linkada ao Work Item criado

#### 3.6 Criar e executar a Pipeline

1. **Pipelines → New Pipeline → Azure Repos Git**
2. Seleciona o repositório `Os-Facil.API.git`
3. Seleciona **Existing Azure Pipelines YAML file**
4. Branch: `main` | Path: `/azure-pipelines.yml`
5. Clica **Run**

---

## Pipeline CI/CD no Azure DevOps

O ciclo de vida completo foi gerenciado dentro do Azure DevOps:

1. **Azure Boards** — Task `Pipeline CI/CD Sprint 4` criada e acompanhada até a conclusão
2. **Branch de feature** — Desenvolvimento em `OSFacil-cicd`, isolando da `main`
3. **Pull Request** — Merge para `main` disparou o trigger de CI automaticamente
4. **Pipeline CI** — Build Maven + Docker build/push para o ACR
5. **Pipeline CD** — Deploy automático no Web App após sucesso do CI

### azure-pipelines.yml

```yaml
trigger:
  branches:
    include:
      - main

stages:
  - stage: CI
    displayName: Build and Push
    jobs:
      - job: Build
        pool:
          name: Default
        steps:
          - script: 'mvnw.cmd package -DskipTests -f pom.xml'
            displayName: Maven Build

          - task: Docker@2
            displayName: Build and Push to ACR
            inputs:
              containerRegistry: ACRConnection
              repository: osfacil
              command: buildAndPush
              Dockerfile: Dockerfile
              tags: latest

  - stage: CD
    displayName: Deploy to Azure
    dependsOn: CI
    condition: succeeded()
    jobs:
      - job: Deploy
        pool:
          name: Default
        steps:
          - task: AzureWebAppContainer@1
            displayName: Deploy Container
            inputs:
              azureSubscription: AzureConnection
              appName: osfacil-webapp-mr560210
              containers: osfacilmr560210.azurecr.io/osfacil:latest
```

---

## DDL das Tabelas (Flyway — sqlserver/V1__baseline.sql)

```sql
CREATE TABLE tb_cliente (
    id BIGINT IDENTITY(1,1) NOT NULL,
    cpf NVARCHAR(50) NOT NULL UNIQUE,
    telefone NVARCHAR(50) NOT NULL,
    email NVARCHAR(255) NOT NULL UNIQUE,
    endereco NVARCHAR(255) NOT NULL,
    nome NVARCHAR(255) NOT NULL,
    role NVARCHAR(255) CHECK (role IN ('ROLE_CLIENTE','ROLE_FUNCIONARIO','ROLE_ADMIN')),
    senha NVARCHAR(255) NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE tb_funcionario (
    salario DECIMAL(38,2) NOT NULL,
    id BIGINT IDENTITY(1,1) NOT NULL,
    cpf NVARCHAR(50) NOT NULL,
    email NVARCHAR(255) NOT NULL UNIQUE,
    login NVARCHAR(255) NOT NULL UNIQUE,
    nome NVARCHAR(255) NOT NULL,
    role NVARCHAR(255) CHECK (role IN ('ROLE_CLIENTE','ROLE_FUNCIONARIO','ROLE_ADMIN')),
    senha NVARCHAR(255) NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE tb_produto (
    preco DECIMAL(38,2) NOT NULL,
    quantidade INT NOT NULL,
    id BIGINT IDENTITY(1,1) NOT NULL,
    nome NVARCHAR(255) NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE tb_ordemservico (
    valor DECIMAL(38,2) NOT NULL,
    cliente_id BIGINT NOT NULL,
    id BIGINT IDENTITY(1,1) NOT NULL,
    descricao NVARCHAR(255) NOT NULL,
    status_ordem_servico NVARCHAR(255) NOT NULL CHECK (status_ordem_servico IN ('ABERTA','CONCLUIDA','CANCELADA','EM_ANDAMENTO')),
    status_pagamento NVARCHAR(255) NOT NULL CHECK (status_pagamento IN ('PENDENTE','PAGO','CANCELADO')),
    PRIMARY KEY (id)
);

CREATE TABLE tb_veiculo (
    ano INT NOT NULL CHECK ((ano>=1886) AND (ano<=2050)),
    cliente_id BIGINT NOT NULL,
    id BIGINT IDENTITY(1,1) NOT NULL,
    placa NVARCHAR(10) NOT NULL UNIQUE,
    cor NVARCHAR(30) NOT NULL,
    marca NVARCHAR(100) NOT NULL,
    modelo NVARCHAR(100) NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE tb_pagamento (
    valor DECIMAL(38,2) NOT NULL,
    cliente_id BIGINT,
    id BIGINT IDENTITY(1,1) NOT NULL,
    forma_pagamento NVARCHAR(50) NOT NULL CHECK (forma_pagamento IN ('PIX','CARTAO_CREDITO','CARTAO_DEBITO','DINHEIRO')),
    PRIMARY KEY (id)
);

CREATE TABLE tb_itemproduto (
    quantidade INT NOT NULL,
    subtotal DECIMAL(38,2) NOT NULL,
    valor_unitario DECIMAL(38,2) NOT NULL,
    id BIGINT IDENTITY(1,1) NOT NULL,
    ordem_servico_id BIGINT NOT NULL,
    produto_id BIGINT NOT NULL,
    PRIMARY KEY (id)
);
```

---

## Testes de CRUD via Swagger

**URL base:** `https://osfacil-webapp-mr560210.azurewebsites.net`

### 1. Autenticação

#### Registrar cliente (Create)
- **Método:** `POST` | **URL:** `/register`
```json
{
  "nome": "João Silva",
  "cpf": "111.111.111-11",
  "email": "joao@email.com",
  "senha": "1234",
  "telefone": "11999991111",
  "endereco": "Rua A, 1",
  "role": "ROLE_CLIENTE"
}
```

#### Login (Obter Token JWT)
- **Método:** `POST` | **URL:** `/login`
```json
{
  "login": "admin",
  "senha": "1234"
}
```

> Copie o token retornado → clique em **Authorize** no Swagger → cole: `Bearer <token>`

---

### 2. CRUD de Clientes

#### Criar (Create)
- **Método:** `POST` | **URL:** `/clientes`
```json
{
  "nome": "Maria Santos",
  "cpf": "222.222.222-22",
  "email": "maria@email.com",
  "senha": "1234",
  "telefone": "11999992222",
  "endereco": "Rua B, 2",
  "role": "ROLE_CLIENTE"
}
```

#### Listar todos (Read)
- **Método:** `GET` | **URL:** `/clientes`

#### Buscar por ID (Read)
- **Método:** `GET` | **URL:** `/clientes/{id}`

#### Atualizar (Update)
- **Método:** `PUT` | **URL:** `/clientes/{id}`
```json
{
  "nome": "Maria Santos Atualizada",
  "telefone": "11888882222",
  "endereco": "Rua Nova, 10"
}
```

#### Deletar (Delete)
- **Método:** `DELETE` | **URL:** `/clientes/{id}`

---

### 3. CRUD de Funcionários

#### Criar (Create)
- **Método:** `POST` | **URL:** `/register-funcionario`
```json
{
  "nome": "Fernando Souza",
  "cpf": "111.111.111-01",
  "email": "func1@osfacil.com",
  "login": "func1",
  "senha": "1234",
  "salario": 3500,
  "role": "ROLE_FUNCIONARIO"
}
```

#### Listar todos (Read)
- **Método:** `GET` | **URL:** `/funcionarios`

#### Atualizar (Update)
- **Método:** `PUT` | **URL:** `/funcionarios/{id}`

#### Deletar (Delete)
- **Método:** `DELETE` | **URL:** `/funcionarios/{id}`

---

### 4. CRUD de Veículos

#### Criar (Create)
- **Método:** `POST` | **URL:** `/veiculos`
```json
{
  "placa": "ABC1D23",
  "marca": "Toyota",
  "modelo": "Corolla",
  "ano": 2022,
  "cor": "Prata",
  "clienteId": 1
}
```

#### Listar todos (Read)
- **Método:** `GET` | **URL:** `/veiculos`

#### Atualizar (Update)
- **Método:** `PUT` | **URL:** `/veiculos/{id}`

#### Deletar (Delete)
- **Método:** `DELETE` | **URL:** `/veiculos/{id}`

---

### 5. CRUD de Produtos

#### Criar (Create)
- **Método:** `POST` | **URL:** `/produtos`
```json
{
  "nome": "Óleo Motor 5W30",
  "preco": 45.90,
  "quantidade": 50
}
```

#### Listar todos (Read)
- **Método:** `GET` | **URL:** `/produtos`

#### Atualizar (Update)
- **Método:** `PUT` | **URL:** `/produtos/{id}`

#### Deletar (Delete)
- **Método:** `DELETE` | **URL:** `/produtos/{id}`

---

### 6. CRUD de Ordens de Serviço

#### Criar (Create)
- **Método:** `POST` | **URL:** `/ordem-servicos`
```json
{
  "descricao": "Troca de óleo e filtros",
  "valor": 150.00,
  "statusOrdemServico": "ABERTA",
  "statusPagamento": "PENDENTE",
  "clienteId": 1,
  "funcionarioId": 1
}
```

#### Listar todas (Read)
- **Método:** `GET` | **URL:** `/ordem-servicos`

#### Atualizar (Update)
- **Método:** `PUT` | **URL:** `/ordem-servicos/{id}`

#### Deletar (Delete)
- **Método:** `DELETE` | **URL:** `/ordem-servicos/{id}`

---

### 7. CRUD de Pagamentos

#### Criar (Create)
- **Método:** `POST` | **URL:** `/pagamentos`
```json
{
  "valor": 150.00,
  "formaPagamento": "PIX",
  "clienteId": 1
}
```

#### Listar todos (Read)
- **Método:** `GET` | **URL:** `/pagamentos`

#### Atualizar (Update)
- **Método:** `PUT` | **URL:** `/pagamentos/{id}`

#### Deletar (Delete)
- **Método:** `DELETE` | **URL:** `/pagamentos/{id}`

---

## Evidência de Persistência no Banco (Azure SQL — Query Editor)

Execute no **Query Editor** do Azure Portal → `OsFacilDb` → Query editor:

```sql
SELECT * FROM tb_cliente;
SELECT * FROM tb_funcionario;
SELECT * FROM tb_veiculo;
SELECT * FROM tb_produto;
SELECT * FROM tb_ordemservico;
SELECT * FROM tb_itemproduto;
SELECT * FROM tb_pagamento;
```

---

## URLs da Aplicação em Nuvem

| Ambiente | URL |
|---|---|
| Azure Web App | `https://osfacil-webapp-mr560210.azurewebsites.net` |
| Swagger UI | `https://osfacil-webapp-mr560210.azurewebsites.net/swagger-ui/index.html` |
| Azure DevOps | `https://dev.azure.com/MR560210/OsFacil` |
| GitHub | `https://github.com/Wugabriel/Os-Facil.API` |
| Vídeo | https://youtu.be/tj2Yilqs7Ds |
