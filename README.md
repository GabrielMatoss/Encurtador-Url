# 🔗 Encurtador de URL

Uma aplicação completa para encurtamento de URLs desenvolvida com **ASP.NET Core Web API**, **Entity Framework Core** e **PostgreSQL**, contendo uma interface web simples para utilização da API, documentação automática com Swagger e suporte completo a **Docker**.

---

# Sobre o Projeto

Este projeto foi desenvolvido com o objetivo de consolidar conhecimentos no ecossistema **.NET**, aplicando conceitos utilizados no desenvolvimento de APIs REST.

Durante o desenvolvimento foram utilizados conceitos como:

- ASP.NET Core Web API
- Entity Framework Core
- PostgreSQL
- Migrations (com aplicação automática via Docker)
- DTOs (Data Transfer Objects)
- Swagger / OpenAPI
- User Secrets e Variáveis de Ambiente (`.env`)
- Operações Assíncronas (Async/Await)
- Containerização com Docker e Docker Compose
- Front-End com HTML, CSS e JavaScript
- Consumo de API utilizando Fetch API
- Redirecionamento HTTP (302 Found)

A aplicação permite criar URLs encurtadas, consultar registros, atualizar informações, excluir URLs e redirecionar automaticamente para a URL original através de um código curto.

---

# Tecnologias Utilizadas

- C#
- ASP.NET Core 10 (.NET 10)
- Entity Framework Core
- PostgreSQL
- Docker & Docker Compose
- Swagger (Swashbuckle)
- HTML5
- CSS3
- JavaScript
- User Secrets
- Git

---

# Funcionalidades

- ✅ Criar URLs encurtadas
- ✅ Listar URLs cadastradas
- ✅ Buscar URL pelo código
- ✅ Atualizar URL
- ✅ Excluir URL
- ✅ Redirecionar automaticamente para a URL original
- ✅ Interface Web para utilização da API
- ✅ Documentação automática com Swagger
- ✅ Ambiente isolado com Docker e PostgreSQL

---

# Interface

## Tela Inicial

<img width="1918" height="836" alt="image" src="https://github.com/user-attachments/assets/308578d1-892b-450f-9e2f-1d23c35b90c8" />

---

## Swagger

<img width="1912" height="947" alt="image" src="https://github.com/user-attachments/assets/81f1e9a8-c64a-4744-ad91-a3d7ccb08951" />

---

# Estrutura da API

| Método | Endpoint | Descrição |
|----------|----------|----------|
| POST | `/api/ShortCutUrls` | Criar URL |
| GET | `/api/ShortCutUrls` | Listar URLs |
| GET | `/api/ShortCutUrls/{code}` | Buscar URL |
| PUT | `/api/ShortCutUrls/{code}` | Atualizar URL |
| DELETE | `/api/ShortCutUrls/{code}` | Remover URL |
| GET | `/r/{code}` | Redirecionar para a URL original |

---

# Interface Web

A página inicial permite:

- Inserir uma URL
- Gerar uma URL encurtada
- Copiar a URL gerada para a área de transferência

> **Nota sobre as portas:** Rodando via **Docker**, a aplicação responde em `http://localhost:8080`. Rodando localmente via **`dotnet run`**, ela responde em `http://localhost:5120`.

---

# Documentação da API

Todos os endpoints podem ser testados diretamente pelo navegador utilizando a interface do Swagger:

- **Via Docker:** `http://localhost:8080/swagger`
- **Via `dotnet run`:** `http://localhost:5120/swagger`

---

# Exemplo de Requisição

## Criar URL

```http
POST /api/ShortCutUrls
```

### Body

```json
{
    "url": "[https://www.google.com](https://www.google.com)"
}
```

### Resposta

```json
{
    "shortCode": "abc123",
    "shortUrl": "http://localhost:8080/r/abc123"
}
```

---

# Como Executar o Projeto

Você pode rodar a aplicação de duas formas: usando **Docker** (sem precisar instalar .NET ou PostgreSQL na máquina) ou **localmente**.

## Opção 1: Com Docker e Docker Compose (Recomendado)

### Pré-requisitos
- [Docker](https://www.docker.com/) e Docker Compose instalados

### 1. Clonar o repositório e entrar na pasta

```bash
git clone [https://github.com/GabrielMatoss/Encurtador-Url.git](https://github.com/GabrielMatoss/Encurtador-Url.git)
cd Encurtador-Url
```

### 2. Configurar as variáveis de ambiente

Copie o arquivo de exemplo `.env.example` para criar o seu `.env` local (edite as senhas se desejar):

```bash
cp .env.example .env
```

### 3. Subir os containers (API + PostgreSQL)

```bash
docker compose up -d --build
```

> As *migrations* do Entity Framework Core são aplicadas automaticamente na inicialização da API.

Após iniciar, acesse:

```text
Aplicação:
http://localhost:8080

Swagger:
http://localhost:8080/swagger
```

Para parar os containers e liberar memória:

```bash
docker compose down
```

---

## Opção 2: Execução Local (Sem Docker)

### Pré-requisitos
- [.NET 10 SDK](https://dotnet.microsoft.com/)
- PostgreSQL rodando localmente

### 1. Clonar o repositório e entrar na pasta

```bash
git clone [https://github.com/GabrielMatoss/Encurtador-Url.git](https://github.com/GabrielMatoss/Encurtador-Url.git)
cd Encurtador-Url
```

### 2. Restaurar dependências

```bash
dotnet restore
```

### 3. Configurar User Secrets

Inicialize o User Secrets:

```bash
dotnet user-secrets init
```

Configure sua string de conexão:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=shortcuturls;Username=postgres;Password=SUA_SENHA"
```

### 4. Aplicar as Migrations

```bash
dotnet ef database update
```

### 5. Executar a aplicação

```bash
dotnet run
```

Após iniciar, acesse:

```text
Aplicação:
http://localhost:5120

Swagger:
http://localhost:5120/swagger
```

---

### Este projeto foi desenvolvido para praticar:

- Desenvolvimento de APIs REST
- Comunicação entre Front-End e Back-End
- Persistência de dados utilizando Entity Framework Core
- Integração com PostgreSQL
- Containerização de aplicações .NET e bancos de dados com Docker
- Organização de projetos ASP.NET Core
- Versionamento com Git
- Documentação automática utilizando Swagger
