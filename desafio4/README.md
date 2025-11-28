# Desafio 4 - Microsserviços Independentes

## Visão Geral

Este desafio implementa uma arquitetura de microsserviços onde dois serviços independentes se comunicam via HTTP. O **Users Service** fornece dados de usuários, enquanto o **Aggregator Service** consome e enriquece essas informações, demonstrando os princípios fundamentais de arquitetura de microsserviços.

## O Que Você Vai Aprender

- Princípios de arquitetura de microsserviços
- Comunicação HTTP entre serviços
- Isolamento e independência de serviços
- Tratamento de erros em comunicação entre serviços
- Descoberta de serviços via DNS Docker

## Conceitos de Microsserviços

### Princípios Fundamentais

1. **Independência**: Cada serviço pode ser desenvolvido, testado e implantado separadamente
2. **Responsabilidade Única**: Cada serviço tem uma função específica e bem definida
3. **Comunicação via API**: Serviços se comunicam através de interfaces bem definidas
4. **Isolamento**: Falhas em um serviço não devem derrubar outros

### Vantagens

- ✅ Escalabilidade independente
- ✅ Tecnologias diferentes por serviço
- ✅ Deploy independente
- ✅ Facilita manutenção

## Arquitetura

```
┌─────────────────────────────────────┐
│         Cliente/Usuário             │
└──────────────┬──────────────────────┘
               │
       ┌───────┴────────┐
       │                 │
       ▼                 ▼
┌──────────────┐  ┌──────────────┐
│ Users Service│  │ Aggregator    │
│   :8001      │  │ Service       │
│              │  │   :8002       │
│ GET /users   │  │ GET /users-   │
│ GET /users/:id│ │   summary     │
└──────┬───────┘  └───────┬───────┘
       │                  │
       │ HTTP Request     │
       └─────────┬─────────┘
                 │
         ┌───────▼───────┐
         │ Docker Network│
         └───────────────┘
```

### Fluxo de Comunicação

1. Cliente acessa Aggregator Service
2. Aggregator faz requisição HTTP para Users Service
3. Users Service retorna dados em JSON
4. Aggregator processa e enriquece os dados
5. Aggregator retorna resultado final ao cliente

## Stack Tecnológica

| Serviço | Tecnologia | Porta | Responsabilidade |
|---------|------------|-------|------------------|
| Users Service | Flask (Python) | 8001 | Fornecer dados de usuários |
| Aggregator Service | Flask (Python) | 8002 | Agregar e enriquecer dados |

## Começando

### Requisitos

- Docker 20.10+
- Docker Compose 2.0+

### Executando o Projeto

```bash
# 1. Entre no diretório
cd desafio4

# 2. Inicie os serviços
docker-compose up --build

# Para background:
docker-compose up -d --build

# 3. Verifique status
docker-compose ps

# 4. Teste os serviços
curl http://localhost:8001/users
curl http://localhost:8002/users-summary
```

## Estrutura do Projeto

```
desafio4/
│
├── users-service/
│   ├── Dockerfile          # Imagem do Users Service
│   ├── requirements.txt    # Dependências
│   └── app.py              # API de usuários
│
├── aggregator-service/
│   ├── Dockerfile          # Imagem do Aggregator
│   ├── requirements.txt    # Dependências
│   └── app.py              # API agregadora
│
├── docker-compose.yml      # Orquestração
└── README.md               # Documentação
```

## Entendendo os Serviços

### Users Service

Serviço responsável por gerenciar dados de usuários.

**Endpoints:**
- `GET /` - Informações do serviço
- `GET /users` - Lista todos os usuários
- `GET /users/<id>` - Detalhes de um usuário
- `GET /health` - Status do serviço

**Características:**
- Dados em memória (poderia ser banco de dados)
- Retorna JSON estruturado
- Independente e isolado

**Exemplo de resposta:**
```json
{
  "total": 5,
  "users": [
    {
      "id": 1,
      "nome": "João Silva",
      "email": "joao@example.com",
      "ativo_desde": "2023-01-15",
      "status": "ativo"
    }
  ]
}
```

### Aggregator Service

Serviço que consome o Users Service e enriquece os dados.

**Endpoints:**
- `GET /` - Informações do serviço
- `GET /users-summary` - Resumo enriquecido de usuários
- `GET /health` - Status e conectividade

**Funcionalidades:**
- Faz requisição HTTP para Users Service
- Calcula dias ativos de cada usuário
- Gera mensagens personalizadas
- Trata erros de comunicação

**Exemplo de resposta:**
```json
{
  "total_users": 5,
  "source": "users-service",
  "summary": [
    {
      "id": 1,
      "nome": "João Silva",
      "mensagem": "Usuário João Silva está ativo desde 2023-01-15 (678 dias ativo)"
    }
  ]
}
```

## Comunicação Entre Serviços

### Descoberta de Serviços

O Docker fornece DNS interno que resolve nomes de serviços:

```python
# No Aggregator Service
users_service_url = "http://users-service:8001"
```

O nome `users-service` é resolvido automaticamente para o IP do container.

### Tratamento de Erros

O Aggregator implementa tratamento robusto:

```python
try:
    response = requests.get(users_service_url + "/users")
    # Processa resposta
except requests.exceptions.ConnectionError:
    return {"error": "Users Service unavailable"}, 503
```

### Health Check

O Aggregator verifica conectividade:

```bash
curl http://localhost:8002/health
```

Resposta:
```json
{
  "status": "online",
  "users_service": "online"
}
```

## Testando os Serviços

### Testar Users Service Isoladamente

```bash
# Informações do serviço
curl http://localhost:8001/

# Lista de usuários
curl http://localhost:8001/users

# Usuário específico
curl http://localhost:8001/users/1

# Health check
curl http://localhost:8001/health
```

### Testar Aggregator Service

```bash
# Resumo agregado
curl http://localhost:8002/users-summary

# Health check (verifica Users Service também)
curl http://localhost:8002/health
```

### Testar Comunicação

```bash
# Verificar que Aggregator consegue acessar Users
curl http://localhost:8002/health | jq '.users_service'
# Deve retornar: "online"
```

## Testando Resiliência

### Simular Falha do Users Service

```bash
# Parar Users Service
docker-compose stop users-service

# Tentar acessar Aggregator
curl http://localhost:8002/users-summary
# Deve retornar erro 503

# Verificar health
curl http://localhost:8002/health
# users_service deve estar "offline"

# Reiniciar Users Service
docker-compose start users-service

# Aguardar e testar novamente
sleep 2
curl http://localhost:8002/users-summary
# Deve funcionar novamente
```

## Comandos Importantes

### Gerenciamento

```bash
# Status dos serviços
docker-compose ps

# Logs de todos os serviços
docker-compose logs -f

# Logs de um serviço específico
docker-compose logs -f users-service
docker-compose logs -f aggregator-service

# Reiniciar um serviço
docker-compose restart users-service
```

### Acesso aos Containers

```bash
# Shell do Users Service
docker exec -it desafio4-users sh

# Shell do Aggregator
docker exec -it desafio4-aggregator sh

# Testar comunicação de dentro do container
docker exec desafio4-aggregator \
  wget -qO- http://users-service:8001/users
```

### Inspeção de Rede

```bash
# Ver rede e containers conectados
docker network inspect desafio4-network

# Ver IPs dos containers
docker network inspect desafio4-network \
  --format '{{range .Containers}}{{.Name}}: {{.IPv4Address}}{{"\n"}}{{end}}'
```

## Isolamento e Independência

### Dockerfiles Separados

Cada serviço tem seu próprio Dockerfile, permitindo:
- Dependências independentes
- Build separado
- Deploy independente
- Escalabilidade individual

### Rede Compartilhada

Ambos os serviços estão na mesma rede Docker, mas:
- Podem ser escalados independentemente
- Podem ser atualizados separadamente
- Falhas não se propagam

## Variáveis de Ambiente

O docker-compose.yml configura:

```yaml
environment:
  USERS_SERVICE_URL: http://users-service:8001
```

Isso permite configurar a URL do serviço dependente sem hardcoding.

## Resultados Esperados

Após executar o projeto:

1. ✅ Users Service acessível na porta 8001
2. ✅ Aggregator Service acessível na porta 8002
3. ✅ Aggregator consegue consumir Users Service
4. ✅ Endpoints retornam dados corretos
5. ✅ Health checks funcionam
6. ✅ Tratamento de erros quando Users Service está offline
7. ✅ Logs mostram comunicação HTTP

## Limpeza

```bash
# Parar e remover containers
docker-compose down

# Remover rede
docker network prune -f
```

## Dicas e Troubleshooting

### Problema: Aggregator não consegue acessar Users

**Solução:** Verifique se estão na mesma rede:
```bash
docker network inspect desafio4-network
```

### Problema: Serviço não responde

**Solução:** Verifique logs:
```bash
docker-compose logs users-service
docker-compose logs aggregator-service
```

### Problema: Erro de conexão

**Solução:** Verifique se Users Service está rodando:
```bash
docker-compose ps
curl http://localhost:8001/health
```

## Próximos Passos

Agora que você entende microsserviços:
- Desafio 5: Adicionar API Gateway para centralizar acesso
- Implementar autenticação entre serviços
- Adicionar service discovery mais robusto
