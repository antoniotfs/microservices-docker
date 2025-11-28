# Desafio 5 - Microsserviços com API Gateway

## Visão Geral

Este desafio apresenta uma arquitetura completa de microsserviços com API Gateway como ponto único de entrada. O Gateway centraliza o acesso aos microsserviços backend, implementando o padrão de proxy reverso e demonstrando uma arquitetura pronta para produção.

## O Que Você Vai Aprender

- Padrão API Gateway
- Proxy reverso e roteamento
- Isolamento de serviços backend
- Tratamento de erros em Gateway
- Health checks distribuídos
- Segurança através de isolamento

## Por Que API Gateway?

### Benefícios

1. **Ponto Único de Entrada**: Cliente conhece apenas um endpoint
2. **Segurança**: Serviços backend não expostos externamente
3. **Orquestração**: Gateway pode combinar respostas de múltiplos serviços
4. **Controle Centralizado**: Autenticação, rate limiting, logging
5. **Versionamento**: Gerenciar versões de API em um lugar

### Quando Usar

- ✅ Múltiplos microsserviços backend
- ✅ Necessidade de controle de acesso centralizado
- ✅ Requisitos de segurança
- ✅ Simplificação para clientes

## Arquitetura

```
                    Cliente
                       │
                       ▼
              ┌──────────────┐
              │ API Gateway  │ ← Ponto Único de Entrada
              │   :8080      │
              └──────┬───────┘
                     │
          ┌──────────┴──────────┐
          │                     │
          ▼                     ▼
    ┌──────────┐         ┌──────────┐
    │  Users   │         │  Orders  │
    │ Service  │         │ Service  │
    │  :8001   │         │  :8002   │
    │(isolado) │         │(isolado) │
    └──────────┘         └──────────┘
```

### Características de Segurança

- **Microsserviços isolados**: Não têm portas expostas externamente
- **Acesso apenas via Gateway**: Controle centralizado
- **Rede interna**: Comunicação apenas dentro da rede Docker

## Stack Tecnológica

| Componente | Tecnologia | Porta | Acesso |
|------------|------------|-------|--------|
| API Gateway | Flask (Python) | 8080 | Público |
| Users Service | Flask (Python) | 8001 | Interno |
| Orders Service | Flask (Python) | 8002 | Interno |

## Começando

### Requisitos

- Docker 20.10+
- Docker Compose 2.0+

### Executando o Projeto

```bash
# 1. Entre no diretório
cd desafio5

# 2. Inicie todos os serviços
docker-compose up --build

# Para background:
docker-compose up -d --build

# 3. Aguarde inicialização
docker-compose ps

# 4. Teste o Gateway
curl http://localhost:8080/health
```

## Estrutura do Projeto

```
desafio5/
│
├── gateway/
│   ├── Dockerfile          # Imagem do Gateway
│   ├── requirements.txt    # Dependências
│   └── app.py              # Lógica de proxy
│
├── users-service/
│   ├── Dockerfile          # Imagem do Users Service
│   ├── requirements.txt    # Dependências
│   └── app.py              # API de usuários
│
├── orders-service/
│   ├── Dockerfile          # Imagem do Orders Service
│   ├── requirements.txt    # Dependências
│   └── app.py              # API de pedidos
│
├── docker-compose.yml      # Orquestração completa
└── README.md               # Documentação
```

## Entendendo os Componentes

### API Gateway

O coração da arquitetura, implementando proxy reverso.

**Funcionalidades:**
- Roteamento baseado em path
- Proxy de requisições para serviços backend
- Tratamento de erros (timeout, conexão)
- Health check agregado
- Logging de requisições

**Roteamento:**
```
/users          → Users Service
/users/:id      → Users Service
/orders         → Orders Service
/orders/:id     → Orders Service
/orders/user/:id → Orders Service
```

### Users Service

Fornece dados de usuários.

**Endpoints:**
- `GET /users` - Lista usuários
- `GET /users/<id>` - Detalhes de usuário
- `GET /health` - Status do serviço

**Características:**
- Não exposto externamente
- Acessível apenas via Gateway
- Independente e isolado

### Orders Service

Fornece dados de pedidos.

**Endpoints:**
- `GET /orders` - Lista pedidos
- `GET /orders/<id>` - Detalhes de pedido
- `GET /orders/user/<user_id>` - Pedidos de um usuário
- `GET /health` - Status do serviço

**Características:**
- Não exposto externamente
- Acessível apenas via Gateway
- Independente e isolado

## Testando o Gateway

### Health Check Agregado

```bash
curl http://localhost:8080/health
```

Resposta:
```json
{
  "gateway": "online",
  "users_service": "online",
  "orders_service": "online"
}
```

### Acessar Usuários via Gateway

```bash
# Lista de usuários
curl http://localhost:8080/users

# Detalhes de um usuário
curl http://localhost:8080/users/1
```

### Acessar Pedidos via Gateway

```bash
# Lista de pedidos
curl http://localhost:8080/orders

# Detalhes de um pedido
curl http://localhost:8080/orders/1

# Pedidos de um usuário
curl http://localhost:8080/orders/user/1
```

## Funcionamento do Proxy

### Função proxy_request

O Gateway usa uma função centralizada para fazer proxy:

```python
def proxy_request(service_url, path, timeout=5):
    try:
        url = f"{service_url}{path}"
        response = requests.get(url, timeout=timeout)
        return response.json(), response.status_code
    except requests.exceptions.Timeout:
        return {'error': 'Service timeout'}, 504
    except requests.exceptions.ConnectionError:
        return {'error': 'Service unavailable'}, 503
```

### Tratamento de Erros

O Gateway trata diferentes cenários:

- **Timeout (504)**: Serviço não respondeu em 5 segundos
- **Conexão (503)**: Não conseguiu conectar ao serviço
- **Outros (500)**: Erros genéricos

## Testando Resiliência

### Simular Falha de Serviço

```bash
# Parar Users Service
docker-compose stop users-service

# Tentar acessar via Gateway
curl http://localhost:8080/users
# Deve retornar: {"error": "Service unavailable"}

# Verificar health
curl http://localhost:8080/health
# users_service deve estar "offline"

# Reiniciar serviço
docker-compose start users-service

# Aguardar e testar
sleep 2
curl http://localhost:8080/users
# Deve funcionar novamente
```

### Verificar Isolamento

```bash
# Tentar acessar serviço diretamente (deve falhar)
curl http://localhost:8001/users
# Connection refused - porta não exposta

# Gateway ainda funciona
curl http://localhost:8080/users
# Funciona normalmente
```

## Comandos Importantes

### Gerenciamento

```bash
# Status de todos os serviços
docker-compose ps

# Logs do Gateway
docker-compose logs -f gateway

# Logs de um serviço backend
docker-compose logs -f users-service
docker-compose logs -f orders-service

# Reiniciar Gateway
docker-compose restart gateway
```

### Acesso aos Containers

```bash
# Shell do Gateway
docker exec -it desafio5-gateway sh

# Testar comunicação interna
docker exec desafio5-gateway \
  wget -qO- http://users-service:8001/users

# Acessar serviço backend (se necessário)
docker exec -it desafio5-users sh
```

### Inspeção

```bash
# Ver rede
docker network inspect desafio5-network

# Verificar portas expostas
docker-compose ps
docker port desafio5-gateway    # Deve mostrar 8080
docker port desafio5-users      # Não deve ter portas
docker port desafio5-orders     # Não deve ter portas
```

## Health Checks

### Gateway Health Check

O Gateway verifica todos os serviços:

```python
@app.route('/health')
def health():
    gateway_status = "online"
    users_status = check_service("http://users-service:8001/health")
    orders_status = check_service("http://orders-service:8002/health")
    
    return {
        "gateway": gateway_status,
        "users_service": users_status,
        "orders_service": orders_status
    }
```

### Dependências

O Gateway só inicia após serviços estarem saudáveis:

```yaml
depends_on:
  users-service:
    condition: service_healthy
  orders-service:
    condition: service_healthy
```

## Segurança e Isolamento

### Por Que Isolar Serviços?

1. **Segurança**: Serviços não acessíveis externamente
2. **Controle**: Gateway pode implementar autenticação
3. **Auditoria**: Todas as requisições passam pelo Gateway
4. **Rate Limiting**: Limitar requisições por cliente

### Como Funciona

- Serviços backend não têm `ports` definidos no docker-compose
- Apenas Gateway tem porta exposta (8080)
- Comunicação interna via rede Docker
- Gateway faz proxy para serviços internos

## Extensões Possíveis

### Autenticação

```python
@app.before_request
def authenticate():
    token = request.headers.get('Authorization')
    if not validate_token(token):
        return {'error': 'Unauthorized'}, 401
```

### Rate Limiting

```python
from flask_limiter import Limiter

limiter = Limiter(app, key_func=get_remote_address)

@app.route('/users')
@limiter.limit("10 per minute")
def get_users():
    # ...
```

### Logging

```python
import logging

@app.before_request
def log_request():
    logging.info(f"{request.method} {request.path} from {request.remote_addr}")
```

## Resultados Esperados

Após executar o projeto:

1. ✅ Gateway acessível na porta 8080
2. ✅ Gateway roteia corretamente para serviços
3. ✅ Health check mostra status de todos
4. ✅ Serviços backend não acessíveis externamente
5. ✅ Tratamento de erros funciona
6. ✅ Logs mostram requisições proxy

## Limpeza

```bash
# Parar e remover tudo
docker-compose down

# Remover rede
docker network prune -f
```

## Dicas e Troubleshooting

### Problema: Gateway não inicia

**Solução:** Verifique se serviços backend estão saudáveis:
```bash
docker-compose ps
docker-compose logs users-service
docker-compose logs orders-service
```

### Problema: Gateway retorna 503

**Solução:** Verifique se serviço backend está rodando:
```bash
docker-compose ps
curl http://localhost:8080/health
```

### Problema: Roteamento incorreto

**Solução:** Verifique logs do Gateway:
```bash
docker-compose logs gateway | grep -i "route\|proxy"
```

## Próximos Passos

Agora que você domina API Gateway:
- Implementar autenticação JWT
- Adicionar rate limiting
- Implementar circuit breaker
- Adicionar métricas e monitoramento
