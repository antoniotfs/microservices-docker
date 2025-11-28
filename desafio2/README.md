# Desafio 2 - Volumes e Persistência

## Visão Geral

Este desafio explora um dos conceitos mais importantes do Docker: persistência de dados através de volumes. Você aprenderá como garantir que dados importantes não sejam perdidos quando containers são removidos ou recriados, usando volumes nomeados do Docker.

## O Que Você Vai Aprender

- Diferença entre volumes e bind mounts
- Como criar e gerenciar volumes Docker
- Persistência de dados de banco de dados
- Scripts de inicialização automática
- Verificação de persistência de dados

## Tecnologias Utilizadas

| Tecnologia | Versão | Propósito |
|------------|--------|-----------|
| PostgreSQL | 15-alpine | Banco de dados relacional |
| Docker Volumes | - | Persistência de dados |
| SQL | - | Scripts de inicialização |

## Por Que Volumes São Importantes?

Por padrão, quando um container Docker é removido, todos os dados dentro dele são perdidos. Volumes resolvem esse problema permitindo que dados sejam armazenados fora do ciclo de vida do container, garantindo persistência mesmo após remoção e recriação.

## Como Funciona

### Ciclo de Vida dos Dados

```
┌─────────────────┐
│ Container Criado│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Volume Montado  │
│ em /var/lib/    │
│ postgresql/data │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Dados Salvos    │
│ no Volume       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Container       │
│ Removido        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Volume Permanece│
│ com Dados       │
└─────────────────┘
```

### Volume vs Bind Mount

**Volume (usado neste desafio):**
- ✅ Gerenciado pelo Docker
- ✅ Portável entre sistemas
- ✅ Melhor performance
- ✅ Isolado do sistema host

**Bind Mount:**
- Útil para desenvolvimento
- Menos portável
- Acesso direto ao sistema de arquivos

## Começando

### Requisitos

- Docker instalado e funcionando
- Docker Compose disponível

### Executando o Projeto

```bash
# 1. Entre no diretório
cd desafio2

# 2. Inicie o banco de dados
docker-compose up -d --build

# 3. Aguarde a inicialização (5-10 segundos)
sleep 5

# 4. Verifique os dados iniciais
docker exec desafio2-db psql -U admin -d desafio2_db \
  -c "SELECT * FROM usuarios;"
```

## Estrutura do Projeto

```
desafio2/
│
├── Dockerfile              # Extensão da imagem PostgreSQL
├── init.sql                # Script de inicialização do banco
├── docker-compose.yml      # Definição do serviço e volume
├── test-persistence.sh      # Script de teste automatizado
└── README.md               # Esta documentação
```

## Entendendo os Arquivos

### Dockerfile

Estende a imagem oficial `postgres:15-alpine` e configura:
- Nome do banco de dados
- Usuário e senha
- Script de inicialização (`init.sql`)

O script `init.sql` é copiado para `/docker-entrypoint-initdb.d/`, um diretório especial onde o PostgreSQL executa automaticamente qualquer script SQL na primeira inicialização.

### init.sql

Este script cria a estrutura inicial do banco:

**Tabela `usuarios`:**
- `id`: Identificador único (auto-incremento)
- `nome`: Nome completo do usuário
- `email`: Email único
- `data_criacao`: Timestamp automático

**Tabela `produtos`:**
- `id`: Identificador único
- `nome`: Nome do produto
- `preco`: Valor decimal
- `estoque`: Quantidade disponível

O script também insere dados de exemplo para demonstração.

### docker-compose.yml

Define:
- **Serviço postgres**: Container do PostgreSQL
- **Volume postgres_data**: Volume nomeado para persistência
- **Montagem**: Volume montado em `/var/lib/postgresql/data`

## Trabalhando com Dados

### Consultar Dados

```bash
# Listar todos os usuários
docker exec desafio2-db psql -U admin -d desafio2_db \
  -c "SELECT * FROM usuarios;"

# Listar produtos
docker exec desafio2-db psql -U admin -d desafio2_db \
  -c "SELECT * FROM produtos;"

# Contar registros
docker exec desafio2-db psql -U admin -d desafio2_db \
  -c "SELECT COUNT(*) as total_usuarios FROM usuarios;"
```

### Inserir Dados

```bash
docker exec desafio2-db psql -U admin -d desafio2_db \
  -c "INSERT INTO usuarios (nome, email) VALUES \
      ('Maria Santos', 'maria@example.com');"
```

### Atualizar Dados

```bash
docker exec desafio2-db psql -U admin -d desafio2_db \
  -c "UPDATE produtos SET estoque = 50 WHERE id = 1;"
```

## Testando a Persistência

### Teste Automatizado

Execute o script de teste:

```bash
chmod +x test-persistence.sh
./test-persistence.sh
```

### Teste Manual Passo a Passo

1. **Inserir dados:**
   ```bash
   docker exec desafio2-db psql -U admin -d desafio2_db \
     -c "INSERT INTO usuarios (nome, email) VALUES \
         ('Teste Persistencia', 'teste@example.com');"
   ```

2. **Verificar dados:**
   ```bash
   docker exec desafio2-db psql -U admin -d desafio2_db \
     -c "SELECT * FROM usuarios WHERE email = 'teste@example.com';"
   ```

3. **Parar e remover container:**
   ```bash
   docker-compose down
   ```

4. **Verificar que volume existe:**
   ```bash
   docker volume ls | grep desafio2
   ```

5. **Recriar container:**
   ```bash
   docker-compose up -d
   sleep 5
   ```

6. **Verificar que dados persistiram:**
   ```bash
   docker exec desafio2-db psql -U admin -d desafio2_db \
     -c "SELECT * FROM usuarios WHERE email = 'teste@example.com';"
   ```

## Gerenciando Volumes

### Listar Volumes

```bash
# Todos os volumes
docker volume ls

# Volumes do projeto
docker volume ls | grep desafio2
```

### Inspecionar Volume

```bash
docker volume inspect desafio2_postgres_data
```

Isso mostra:
- Localização física do volume
- Driver usado
- Data de criação
- Escopo (local, global)

### Ver Uso de Espaço

```bash
# Uso detalhado de volumes
docker system df -v
```

### Backup de Volume

```bash
# Criar backup
docker run --rm \
  -v desafio2_postgres_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/backup.tar.gz /data
```

## Comandos Importantes

### Gerenciamento de Container

```bash
# Status do container
docker-compose ps

# Logs do banco
docker-compose logs db

# Reiniciar serviço
docker-compose restart db
```

### Gerenciamento de Volume

```bash
# Remover volume (CUIDADO: apaga dados!)
docker volume rm desafio2_postgres_data

# Remover volumes não utilizados
docker volume prune
```

### Acesso ao Banco

```bash
# Shell interativo do PostgreSQL
docker exec -it desafio2-db psql -U admin -d desafio2_db

# Executar query específica
docker exec desafio2-db psql -U admin -d desafio2_db \
  -c "SELECT version();"
```

## Resultados Esperados

Após executar o projeto:

1. ✅ Volume `desafio2_postgres_data` criado automaticamente
2. ✅ Tabelas criadas com dados iniciais
3. ✅ Dados persistem após remover container
4. ✅ Dados restaurados ao recriar container
5. ✅ Script de inicialização executado apenas na primeira vez

## Limpeza

### Remover Container (mantém dados)

```bash
docker-compose down
```

### Remover Container e Volume (apaga dados!)

```bash
docker-compose down -v
```

⚠️ **ATENÇÃO**: O comando acima remove permanentemente todos os dados!

## Dicas e Troubleshooting

### Problema: Dados não persistem

**Solução:** Verifique se o volume está montado corretamente:
```bash
docker inspect desafio2-db | grep -A 10 Mounts
```

### Problema: Script init.sql não executa

**Solução:** O script só executa na primeira inicialização. Para reexecutar:
```bash
docker-compose down -v
docker-compose up -d
```

### Problema: Volume não é criado

**Solução:** Verifique permissões do Docker:
```bash
docker volume create --name test
docker volume rm test
```

## Próximos Passos

Agora que você domina volumes, você pode:
- Desafio 3: Usar volumes com múltiplos serviços
- Desafio 4: Implementar persistência em microsserviços
- Desafio 5: Gerenciar dados em arquitetura de Gateway
