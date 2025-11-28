# Desafio 1 - Containers em Rede

## Visão Geral

Neste desafio, exploramos como containers Docker podem se comunicar através de redes customizadas. A implementação demonstra a criação de uma rede isolada onde dois containers interagem: um servidor web Nginx e um cliente que realiza requisições HTTP periódicas.

## O Que Você Vai Aprender

- Como criar e gerenciar redes Docker customizadas
- Comunicação entre containers usando DNS interno
- Configuração de serviços com Docker Compose
- Monitoramento de comunicação via logs

## Tecnologias Utilizadas

| Tecnologia | Versão | Propósito |
|------------|--------|-----------|
| Nginx | Alpine | Servidor web para servir conteúdo estático |
| Alpine Linux | Latest | Base mínima para container cliente |
| Docker Compose | 2.0+ | Orquestração dos containers |
| curl | - | Ferramenta para requisições HTTP |

## Como Funciona

### Conceito de Rede Docker

Docker permite criar redes isoladas onde containers podem se comunicar usando seus nomes como hostnames. Isso elimina a necessidade de conhecer IPs específicos e facilita a descoberta de serviços.

### Fluxo de Comunicação

1. Uma rede bridge customizada é criada automaticamente
2. Ambos os containers são conectados a esta rede
3. O cliente usa o nome do serviço (`web-server`) para acessar o servidor
4. O Docker resolve o nome para o IP correto automaticamente
5. Requisições HTTP são feitas periodicamente a cada 5 segundos

### Por Que Usar Redes Customizadas?

- **Isolamento**: Containers em redes diferentes não se comunicam
- **DNS Automático**: Resolução de nomes sem configuração manual
- **Segurança**: Controle fino sobre quais containers podem se comunicar
- **Organização**: Agrupar serviços relacionados na mesma rede

## Começando

### Requisitos

Certifique-se de ter instalado:
- Docker (20.10+)
- Docker Compose (2.0+)

### Executando o Projeto

```bash
# 1. Entre no diretório do desafio
cd desafio1

# 2. Inicie os containers
docker-compose up --build

# 3. Em outro terminal, acompanhe os logs
docker logs -f desafio1-client

# 4. Acesse o servidor no navegador
# http://localhost:8080
```

### Verificando a Rede

Para inspecionar a rede criada:

```bash
# Listar todas as redes
docker network ls

# Detalhes da rede customizada
docker network inspect desafio1-network
```

## Estrutura do Projeto

```
desafio1/
│
├── Dockerfile.server      # Imagem do servidor Nginx
├── Dockerfile.client      # Imagem do cliente
├── index.html             # Página web servida
├── nginx.conf             # Configuração do Nginx
├── client.sh              # Script de requisições periódicas
├── docker-compose.yml     # Definição dos serviços
└── README.md              # Documentação
```

## Entendendo os Arquivos

### Servidor Web (Dockerfile.server)

O servidor utiliza a imagem `nginx:alpine` como base, que é extremamente leve. A configuração customizada do Nginx permite que o servidor escute na porta 8080 ao invés da porta padrão 80, facilitando o uso em ambientes onde a porta 80 pode estar ocupada.

**Características:**
- Imagem base: `nginx:alpine` (~23MB)
- Porta exposta: 8080
- Conteúdo estático servido de `/usr/share/nginx/html`

### Cliente (Dockerfile.client)

O container cliente é baseado em Alpine Linux e possui apenas o essencial: curl para fazer requisições HTTP. O script `client.sh` executa um loop infinito que faz requisições a cada 5 segundos, registrando informações detalhadas sobre cada requisição.

**Características:**
- Imagem base: `alpine:latest` (~5MB)
- Ferramenta: curl
- Comportamento: Loop infinito com requisições periódicas

### Orquestração (docker-compose.yml)

O arquivo define dois serviços principais:

- **web-server**: Constrói e executa o servidor Nginx
- **client**: Constrói e executa o container cliente

Ambos são conectados à rede `desafio1-network`, que é criada automaticamente como uma rede bridge.

## Testando a Comunicação

### Teste Manual

Execute dentro do container cliente:

```bash
docker exec desafio1-client curl -s http://web-server:8080
```

### Verificar Logs

Os logs do cliente mostram informações detalhadas:

```bash
docker logs desafio1-client
```

Exemplo de saída:
```
==========================================
Fazendo requisição HTTP para o servidor...
Timestamp: 2025-11-23 21:15:30
Status Code: 200
Tempo de Resposta: 0.005s
==========================================
```

### Verificar Containers na Rede

```bash
docker network inspect desafio1-network \
  --format '{{range .Containers}}{{.Name}} {{end}}'
```

## Comandos Importantes

### Gerenciamento de Containers

```bash
# Ver status dos containers
docker-compose ps

# Parar containers
docker-compose down

# Reiniciar containers
docker-compose restart
```

### Inspeção de Rede

```bash
# Ver detalhes completos da rede
docker network inspect desafio1-network

# Ver IPs dos containers na rede
docker network inspect desafio1-network \
  --format '{{range .Containers}}{{.Name}}: {{.IPv4Address}}{{"\n"}}{{end}}'
```

### Logs

```bash
# Logs do servidor
docker logs desafio1-web-server

# Logs do cliente (seguir em tempo real)
docker logs -f desafio1-client

# Logs de ambos via compose
docker-compose logs -f
```

## Resultados Esperados

Após executar o projeto, você deve observar:

1. ✅ Servidor respondendo em `http://localhost:8080`
2. ✅ Cliente fazendo requisições a cada 5 segundos
3. ✅ Logs mostrando comunicação bem-sucedida (HTTP 200)
4. ✅ Rede `desafio1-network` criada e ativa
5. ✅ Containers se comunicando via hostname `web-server`

## Limpeza

Para remover todos os recursos criados:

```bash
# Parar e remover containers
docker-compose down

# Remover rede (se não for removida automaticamente)
docker network rm desafio1-network

# Limpeza completa de redes não utilizadas
docker network prune -f
```

## Dicas e Troubleshooting

### Problema: Container não consegue se comunicar

**Solução:** Verifique se ambos os containers estão na mesma rede:
```bash
docker network inspect desafio1-network
```

### Problema: Porta 8080 já em uso

**Solução:** Altere a porta no `docker-compose.yml`:
```yaml
ports:
  - "8081:8080"  # Use outra porta
```

### Problema: Cliente não inicia

**Solução:** Verifique se o servidor está rodando primeiro:
```bash
docker-compose ps
```

## Próximos Passos

Após dominar este desafio, você estará pronto para:
- Desafio 2: Trabalhar com volumes e persistência de dados
- Desafio 3: Orquestrar múltiplos serviços interdependentes
- Desafio 4: Implementar comunicação entre microsserviços
