# Infraestrutura — Sistema de Gestão Veterinária

Docker Compose que sobe o sistema completo: quatro microsserviços Spring Boot (identidade, clínico, agendamento e faturamento), frontend React, API Gateway em Nginx, um PostgreSQL por serviço, RabbitMQ e Mailpit.

## Como rodar

Requisitos: Docker Desktop com Compose v2.

```bash
cd vet-infrastructure
cp .env.example .env
docker compose up -d --build
```

No PowerShell, use `Copy-Item .env.example .env` no lugar do `cp`.

A primeira execução baixa dependências Maven/npm e demora alguns minutos. Para acompanhar:

```bash
docker compose ps
docker compose logs -f
```

O `docker-compose.override.yml` publica as portas de acesso local e é carregado automaticamente.

## Acessos

| O que | URL |
|---|---|
| Aplicação (frontend + API) | http://localhost:8000 |
| RabbitMQ Management | http://localhost:15672 |
| Mailpit (e-mails de teste) | http://localhost:8025 |

Bancos, para acesso com cliente SQL: `localhost:5431` (identidade), `5435` (clínico), `5433` (agendamento), `5434` (faturamento). Usuário e senha vêm de `POSTGRES_USER` / `POSTGRES_PASSWORD`.

Em uso normal, chame a API pelo gateway: `http://localhost:8000/api/v1/...`.

## Variáveis de ambiente

Todas ficam no `.env` (copiado de `.env.example`). Os valores do exemplo funcionam para desenvolvimento local.

### Banco de dados

| Variável | Padrão | Descrição |
|---|---|---|
| `POSTGRES_USER` | `vet_user` | Usuário criado em todos os bancos |
| `POSTGRES_PASSWORD` | `vet_password` | Senha desse usuário |
| `POSTGRES_DB_IDENTIDADE` | `db_identidade` | Banco do serviço de identidade |
| `POSTGRES_DB_CLINICO` | `db_clinico` | Banco do serviço clínico |
| `POSTGRES_DB_AGENDAMENTO` | `db_agendamento` | Banco do serviço de agendamento |
| `POSTGRES_DB_FATURAMENTO` | `db_faturamento` | Banco do serviço de faturamento |
| `POSTGRES_PORT_*` | `5431`–`5435` | Porta de cada banco no host |

### Mensageria

| Variável | Padrão | Descrição |
|---|---|---|
| `RABBITMQ_USER` / `RABBITMQ_PASSWORD` | `guest` | Credenciais do RabbitMQ |
| `RABBITMQ_AMQP_PORT` | `5672` | Porta AMQP no host |
| `RABBITMQ_MANAGEMENT_PORT` | `15672` | Porta da interface de administração |

O serviço clínico publica eventos de atendimento no exchange `vet.events`; o agendamento consome.

### Autenticação

| Variável | Padrão | Descrição |
|---|---|---|
| `JWT_SECRET` | (chave de exemplo) | Segredo HMAC compartilhado por todos os serviços. Mínimo de 32 bytes |
| `JWT_ACCESS_TOKEN_EXPIRATION_MS` | `900000` | Validade do access token (15 min) |
| `JWT_REFRESH_TOKEN_EXPIRATION_MS` | `604800000` | Validade do refresh token (7 dias) |

O `JWT_SECRET` precisa ser igual em identidade, clínico, agendamento e faturamento. A identidade assina os tokens e os demais validam.

### Rede e frontend

| Variável | Padrão | Descrição |
|---|---|---|
| `GATEWAY_PORT` | `8000` | Porta do gateway no host |
| `CORS_ALLOWED_ORIGIN` | `http://localhost:8000` | Origem liberada no CORS |
| `FRONTEND_URL` | `http://localhost:8000` | URL usada nos links enviados por e-mail |

### E-mail

| Variável | Padrão | Descrição |
|---|---|---|
| `MAIL_HOST` | `mailpit` | Servidor SMTP |
| `MAIL_PORT` | `1025` | Porta SMTP |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | vazio | Credenciais SMTP |
| `MAIL_SMTP_AUTH` | `false` | Exige autenticação |
| `MAIL_SMTP_STARTTLS` | `false` | Usa STARTTLS (porta 587) |
| `MAIL_SMTP_SSL` | `false` | Usa SSL direto (porta 465) |
| `MAIL_FROM` | `noreply@vet.local` | Remetente das mensagens |

Por padrão os e-mails caem no Mailpit. Para envio real com Gmail, siga o passo a passo comentado no `.env.example` (senha de app + porta 465 com SSL).

### Portas opcionais de acesso direto

Definidas no `docker-compose.override.yml`: `MAILPIT_SMTP_PORT` (1025), `MAILPIT_UI_PORT` (8025), `IDENTIDADE_PORT` (8081), `CLINICO_PORT` (8082), `AGENDAMENTO_PORT` (8084) e `FATURAMENTO_PORT` (8085).

## Roteamento no gateway

| Prefixo | Destino |
|---|---|
| `/` | frontend |
| `/api/v1/auth`, `/tutores`, `/admin`, `/recepcionista`, `/veterinario` | identidade |
| `/api/v1/atendimentos`, `/medicamentos`, `/catalogo-itens` | clínico |
| `/api/v1/atendimentos/{id}/pagamentos` | faturamento |
| `/api/v1/agendamentos`, `/disponibilidades` | agendamento |

O faturamento não guarda cópia dos atendimentos: consulta o valor no clínico e, ao registrar o pagamento, conclui o agendamento via HTTP. As chamadas internas repassam o header `Authorization` recebido pelo gateway.

## Teste rápido

```bash
curl -i http://localhost:8000/api/actuator/health   # 200
curl -i http://localhost:8000/api/v1/tutores/me     # 401 sem token
```

## Comandos úteis

```bash
docker compose stop                     # parar mantendo os dados
docker compose down                     # remover containers e rede
docker compose down -v                  # apagar também os volumes (bancos)
docker compose logs -f servico-clinico  # logs de um serviço
docker compose up -d --build servico-clinico
```

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| `401` em todos os serviços | `JWT_SECRET` diferente entre containers |
| `502` no gateway | microsserviço ainda subindo ou com erro — veja os logs |
| Agendamento não encontra tutor | `IDENTIDADE_BASE_URL` deve ser `http://servico-identidade:8080` dentro do Docker |
| Faturamento recusa pagamento | atendimento ainda não está `FINALIZADO` |
| Frontend chamando `localhost:8080` | build antigo; rode `docker compose build --no-cache interface-web` |

## Estrutura dos repositórios

Os serviços ficam em repositórios irmãos a este, e o Compose os referencia via `../`:

```text
workspace-vet/
├── vet-infrastructure/
├── vet-frontend-web/
├── vet-api-gateway/
├── vet-identidade-service/
├── vet-clinico-service/
├── vet-agendamento-service/
└── vet-faturamento-service/
```

## Segurança

O `.env` contém credenciais locais.
