# nexus-services

Sistema distribuído baseado em microsserviços com API Gateway centralizado.

## Sobre o projeto

O nexus-services representa a evolução arquitetural da trilha, aplicando conceitos de sistemas distribuídos com serviços independentes, comunicação híbrida (síncrona e assíncrona) e isolamento total de domínios. Cada serviço possui seu próprio banco de dados e pode ser desenvolvido, testado e escalado de forma independente.

## Tecnologias

- Python & Django (por serviço)
- Django REST Framework
- PostgreSQL (por serviço)
- RabbitMQ
- Redis
- Nginx (API Gateway)
- Docker & Docker Compose
- React (frontend unificado)
- Pytest

## Serviços

| Serviço         | Responsabilidade                              | Porta |
|-----------------|-----------------------------------------------|-------|
| gateway         | Nginx — roteamento e entrada única da API     | 80    |
| auth-service    | Autenticação, tokens e sessões                | 8001  |
| user-service    | Perfis e dados dos usuários                   | 8002  |
| domain-service  | Lógica de negócio principal                   | 8003  |
| frontend        | Interface React                               | 3000  |

## Arquitetura

```
Cliente (React)
      ↓
   Nginx Gateway
      ↓
┌─────────────────────────────────┐
│  auth-service  │  user-service  │
│  (PostgreSQL)  │  (PostgreSQL)  │
└─────────────────────────────────┘
         ↕ RabbitMQ
┌─────────────────┐
│  domain-service │
│  (PostgreSQL)   │
└─────────────────┘
```

- **Comunicação síncrona:** HTTP entre gateway e serviços
- **Comunicação assíncrona:** RabbitMQ para eventos entre serviços
- **Autenticação:** JWT validado no gateway antes de chegar aos serviços

## Como rodar

```bash
git clone https://github.com/sua-org/nexus-services
cd nexus-services
cp .env.example .env
docker compose up --build
```

Todos os serviços sobem via Docker Compose. A API estará disponível em `http://localhost` e o frontend em `http://localhost:3000`.

## Estrutura do repositório

```
nexus-services/
├── gateway/             # Configuração Nginx
├── auth-service/        # Serviço de autenticação
├── user-service/        # Serviço de usuários
├── domain-service/      # Serviço de domínio
├── frontend/            # Aplicação React
├── docker-compose.yml
└── README.md
```

## Status

🚧 Em desenvolvimento
