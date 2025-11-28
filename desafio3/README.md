# Desafio 3 - Docker Compose Orquestrando Serviços

## Visão Geral

Este desafio apresenta uma aplicação completa com três serviços interdependentes orquestrados pelo Docker Compose. Você verá na prática como gerenciar dependências, health checks e comunicação entre múltiplos containers trabalhando juntos.

## O Que Você Vai Aprender

- Orquestração de múltiplos serviços com Docker Compose
- Health checks e dependências entre serviços
- Implementação de cache com Redis
- Comunicação entre serviços via rede interna
- Gerenciamento de variáveis de ambiente

## Stack Tecnológica

| Serviço | Tecnologia | Porta | Função |
|---------|------------|-------|--------|
| Web API | Flask (Python) | 5000 | API REST com cache |
| Database | PostgreSQL 15 | 5433 | Armazenamento persistente |
| Cache | Redis 7 | 6379 | Cache em memória |

## Arquitetura da Solução

A aplicação segue um padrão de três camadas:

```
Cliente
  │
  ▼
┌─────────────┐
│  Web API    │ ← Camada de Apresentação
│  (Flask)    │
└──────┬──────┘
       │
   ┌───┴───┐
   │       │
   ▼       ▼
┌─────┐ ┌──────┐
│Redis│ │Postgres│ ← Camada de Dados
│Cache│ │  DB   │
└─────┘ └──────┘
```

### Fluxo de Dados

1. Cliente faz requisição para a API
2. API verifica se dados estão no cache Redis
3. Se cache hit: retorna dados do cache
4. Se cache miss: consulta PostgreSQL
5. Armazena resultado no cache (TTL: 30s)
6. Retorna dados ao cliente

## Por Que Esta Arquitetura?

### Cache com Redis

- **Performance**: Reduz carga no banco de dados
- **Escalabilidade**: Permite lidar com mais requisições
- **Custo**: Menos consultas ao banco = menos recursos

### Health Checks

Garantem que serviços estejam realmente prontos antes de outros tentarem se conectar, evitando erros de inicialização.

### Dependências Ordenadas

O serviço web só inicia após banco e cache estarem saudáveis, garantindo uma inicialização ordenada e confiável.

## Começando

### Requisitos

- Docker 20.10+
- Docker Compose 2.0+

### Executando o Projeto

```bash
# 1. Entre no diretório
cd desafio3

# 2. Inicie todos os serviços
docker-compose up --build

# Para executar em background:
docker-compose up -d --build

# 3. Aguarde inicialização completa
docker-compose ps

# 4. Teste a API
curl http://localhost:5000/health
```

## Estrutura do Projeto

```
desafio3/
│
├── web/
│   ├── Dockerfile          # Imagem da API Flask
│   ├── requirements.txt    # Dependências Python
│   └── app.py              # Aplicação principal
│
├── db/
│   └── init.sql            # Schema e dados iniciais
│
├── docker-compose.yml      # Orquestração completa
└── README.md               # Documentação
```

## Entendendo os Serviços

### Web Service (Flask API)

Aplicação Python que expõe endpoints REST:

**Características:**
- Framework: Flask (leve e rápido)
- Cache: Redis com TTL de 30 segundos
- Database: PostgreSQL para dados persistentes
- Health checks: Verifica conexão com DB e Cache

**Endpoints disponíveis:**
- `GET /` - Informações da API
- `GET /health` - Status de todos os serviços
- `GET /users` - Lista de usuários (com cache)
- `GET /products` - Lista de produtos (com cache)
- `GET /cache/stats` - Estatísticas do cache

### Database Service (PostgreSQL)

Banco de dados relacional para armazenamento persistente:

**Configuração:**
- Versão: 15 Alpine (leve)
- Porta host: 5433 (evita conflito com PostgreSQL local)
- Volume: Dados persistidos em volume Docker
- Init script: Criação automática de tabelas e dados

### Cache Service (Redis)

Sistema de cache em memória:

**Configuração:**
- Versão: 7 Alpine
- Persistência: AOF (Append Only File) habilitado
- Health check: Verifica se Redis responde a comandos

## Testando a Aplicação

### Verificar Saúde dos Serviços

```bash
curl http://localhost:5000/health
```

Resposta esperada:
```json
{
  "web": "online",
  "database": "online",
  "cache": "online"
}
```

### Testar Cache

```bash
# Primeira requisição (vem do banco)
curl http://localhost:5000/users | jq '.source'
# Resultado: "database"

# Segunda requisição imediata (vem do cache)
curl http://localhost:5000/users | jq '.source'
# Resultado: "cache"
```

### Listar Dados

```bash
# Usuários
curl http://localhost:5000/users

# Produtos
curl http://localhost:5000/products

# Estatísticas do cache
curl http://localhost:5000/cache/stats
```

## Comandos Importantes

### Gerenciamento de Serviços

```bash
# Ver status de todos os serviços
docker-compose ps

# Iniciar serviços
docker-compose up -d

# Parar serviços
docker-compose down

# Reiniciar um serviço específico
docker-compose restart web

# Ver logs de todos os serviços
docker-compose logs -f

# Logs de um serviço específico
docker-compose logs -f web
docker-compose logs -f db
docker-compose logs -f cache
```

### Acesso aos Containers

```bash
# Acessar shell do container web
docker exec -it desafio3-web sh

# Acessar PostgreSQL
docker exec -it desafio3-db psql -U admin -d desafio3_db

# Acessar Redis CLI
docker exec -it desafio3-cache redis-cli

# Comandos úteis no Redis
docker exec desafio3-cache redis-cli KEYS "*"
docker exec desafio3-cache redis-cli FLUSHALL
```

### Inspeção de Rede

```bash
# Ver detalhes da rede
docker network inspect desafio3-network

# Ver containers conectados
docker network inspect desafio3-network \
  --format '{{range .Containers}}{{.Name}} {{end}}'
```

## Health Checks em Detalhes

### Como Funcionam

Cada serviço possui um health check que verifica se está realmente pronto:

**Database:**
```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U admin"]
  interval: 5s
  timeout: 3s
  retries: 5
```

**Cache:**
```yaml
healthcheck:
  test: ["CMD", "redis-cli", "ping"]
  interval: 5s
  timeout: 3s
  retries: 5
```

**Web:**
- Depende de DB e Cache estarem saudáveis
- Só inicia após ambos passarem nos health checks

## Estratégia de Cache

### Time-to-Live (TTL)

O cache tem TTL de 30 segundos, o que significa:
- Dados ficam em cache por 30 segundos
- Após expirar, próxima requisição busca no banco
- Balanceia performance e atualização de dados

### Cache Keys

As chaves usadas no Redis:
- `users:cache` - Cache de usuários
- `products:cache` - Cache de produtos

### Verificar Cache

```bash
# Ver todas as chaves
docker exec desafio3-cache redis-cli KEYS "*"

# Ver valor de uma chave
docker exec desafio3-cache redis-cli GET "users:cache"

# Limpar cache
docker exec desafio3-cache redis-cli FLUSHALL
```

## Variáveis de Ambiente

O docker-compose.yml define variáveis que permitem configurar conexões:

```yaml
environment:
  DB_HOST: db
  DB_PORT: 5432
  REDIS_HOST: cache
  REDIS_PORT: 6379
```

Isso permite que a aplicação encontre os serviços usando seus nomes na rede Docker.

## Resultados Esperados

Após executar o projeto:

1. ✅ Todos os três serviços iniciando corretamente
2. ✅ Health checks passando
3. ✅ API respondendo em `http://localhost:5000`
4. ✅ Cache funcionando (primeira req do banco, segunda do cache)
5. ✅ Dados persistindo após reiniciar containers
6. ✅ Logs mostrando comunicação entre serviços

## Limpeza

### Remover Tudo

```bash
# Parar e remover containers, volumes e rede
docker-compose down -v

# Limpar redes não utilizadas
docker network prune -f
```

### Remover Apenas Containers

```bash
# Mantém volumes (dados preservados)
docker-compose down
```

## Dicas e Troubleshooting

### Problema: Web não inicia

**Solução:** Verifique se DB e Cache estão saudáveis:
```bash
docker-compose ps
docker-compose logs db
docker-compose logs cache
```

### Problema: Cache não funciona

**Solução:** Verifique conexão com Redis:
```bash
docker exec desafio3-web python -c "import redis; r=redis.Redis(host='cache'); r.ping()"
```

### Problema: Dados não persistem

**Solução:** Verifique se volume está montado:
```bash
docker-compose down
docker-compose up -d
# Dados devem estar lá
```

## Próximos Passos

Agora que você domina orquestração:
- Desafio 4: Implementar microsserviços independentes
- Desafio 5: Adicionar API Gateway à arquitetura
