# Projeto Docker e Microsserviços

Uma jornada prática através de 5 desafios progressivos que exploram Docker, orquestração de containers e arquitetura de microsserviços. Este projeto foi desenvolvido como parte de uma avaliação acadêmica, demonstrando conceitos fundamentais através de implementações práticas e funcionais.

## 🎓 Sobre Este Projeto

Este repositório apresenta uma progressão didática de conceitos, começando com fundamentos de Docker e evoluindo até arquiteturas complexas de microsserviços. Cada desafio é independente e pode ser executado separadamente, mas juntos formam uma compreensão completa do ecossistema Docker e microsserviços.

## 🗺️ Jornada de Aprendizado

Os desafios foram organizados em uma sequência progressiva:

1. **Fundamentos** → Comunicação entre containers
2. **Persistência** → Gerenciamento de dados
3. **Orquestração** → Múltiplos serviços trabalhando juntos
4. **Microsserviços** → Arquitetura distribuída
5. **Gateway** → Padrões avançados de arquitetura

## 📦 O Que Você Precisa

### Requisitos Mínimos

| Software | Versão Mínima | Onde Obter |
|----------|---------------|------------|
| Docker | 20.10+ | [docker.com](https://www.docker.com/products/docker-desktop) |
| Docker Compose | 2.0+ | Incluído no Docker Desktop |

### Instalação no Windows

**Passo 1:** Baixe o Docker Desktop
- Acesse: https://www.docker.com/products/docker-desktop
- Baixe a versão para Windows

**Passo 2:** Instalação
- Execute o instalador
- Siga o assistente de instalação
- Reinicie o computador se solicitado

**Passo 3:** Configuração Inicial
- Abra o Docker Desktop
- Aguarde a inicialização completa (ícone na bandeja do sistema)
- Verifique se está rodando (ícone verde)

**Passo 4:** Validação
Abra o PowerShell ou CMD e execute:

```powershell
docker --version
docker-compose --version
docker run hello-world
```

Se todos os comandos funcionarem, você está pronto!

## 🚀 Início Rápido

### Executando Seu Primeiro Desafio

```bash
# 1. Escolha um desafio (comece pelo Desafio 1)
cd desafio1

# 2. Inicie os containers
docker-compose up --build

# 3. Siga as instruções no README específico do desafio
```

### Comandos Universais

Estes comandos funcionam em todos os desafios:

```bash
# Iniciar serviços
docker-compose up -d --build

# Ver logs em tempo real
docker-compose logs -f

# Parar serviços
docker-compose down

# Parar e remover volumes (apaga dados!)
docker-compose down -v
```

## 📚 Desafios Disponíveis

### Desafio 1: Containers em Rede
**Objetivo:** Aprender comunicação entre containers via redes Docker

- [📖 Ver Documentação](./desafio1/README.md)
- **Porta:** 8080
- **Tecnologias:** Nginx, Alpine Linux, curl
- **Tempo estimado:** 15 minutos

**O que você vai fazer:**
- Criar uma rede Docker customizada
- Configurar dois containers que se comunicam
- Observar comunicação via DNS interno

---

### Desafio 2: Volumes e Persistência
**Objetivo:** Entender persistência de dados em containers

- [📖 Ver Documentação](./desafio2/README.md)
- **Porta:** 5432
- **Tecnologias:** PostgreSQL
- **Tempo estimado:** 20 minutos

**O que você vai fazer:**
- Criar volumes Docker nomeados
- Configurar banco de dados com persistência
- Testar que dados sobrevivem à remoção de containers

---

### Desafio 3: Docker Compose Orquestrando Serviços
**Objetivo:** Orquestrar múltiplos serviços interdependentes

- [📖 Ver Documentação](./desafio3/README.md)
- **Portas:** 5000, 5433, 6379
- **Tecnologias:** Flask, PostgreSQL, Redis
- **Tempo estimado:** 25 minutos

**O que você vai fazer:**
- Configurar três serviços trabalhando juntos
- Implementar health checks
- Usar cache Redis para performance
- Gerenciar dependências entre serviços

---

### Desafio 4: Microsserviços Independentes
**Objetivo:** Implementar arquitetura de microsserviços básica

- [📖 Ver Documentação](./desafio4/README.md)
- **Portas:** 8001, 8002
- **Tecnologias:** Flask, Python
- **Tempo estimado:** 30 minutos

**O que você vai fazer:**
- Criar dois microsserviços independentes
- Implementar comunicação HTTP entre serviços
- Entender isolamento e independência
- Testar resiliência de serviços

---

### Desafio 5: Microsserviços com API Gateway
**Objetivo:** Implementar padrão API Gateway completo

- [📖 Ver Documentação](./desafio5/README.md)
- **Porta:** 8080
- **Tecnologias:** Flask, Python
- **Tempo estimado:** 35 minutos

**O que você vai fazer:**
- Implementar API Gateway como ponto único de entrada
- Configurar proxy reverso
- Isolar serviços backend
- Implementar tratamento de erros robusto

## 📊 Comparação Rápida

| Desafio | Complexidade | Serviços | Conceito Principal |
|---------|--------------|----------|-------------------|
| 1 | ⭐ | 2 | Redes Docker |
| 2 | ⭐⭐ | 1 | Volumes |
| 3 | ⭐⭐⭐ | 3 | Orquestração |
| 4 | ⭐⭐⭐⭐ | 2 | Microsserviços |
| 5 | ⭐⭐⭐⭐⭐ | 3 | API Gateway |

## ✅ Verificando Sua Instalação

Antes de começar, certifique-se de que tudo está funcionando:

### Teste Básico

```bash
# Verificar versões
docker --version
docker-compose --version

# Testar execução
docker run hello-world
```

### Verificar Recursos

```bash
# Containers em execução
docker ps

# Imagens disponíveis
docker images

# Redes criadas
docker network ls

# Volumes existentes
docker volume ls
```

### Status do Docker Desktop

No Windows, verifique:
- Ícone do Docker na bandeja do sistema está verde
- Docker Desktop está rodando
- Não há erros na interface do Docker Desktop

## 🛠️ Solução de Problemas Comuns

### ❌ Docker não inicia

**Sintomas:** Docker Desktop não abre ou fica em "Starting..."

**Soluções:**
1. Verifique se a virtualização está habilitada no BIOS
2. Reinicie o Docker Desktop
3. Reinicie o computador
4. Verifique se o WSL 2 está instalado (Windows)

### ❌ Porta já em uso

**Sintomas:** Erro "port is already allocated"

**Soluções:**
1. Identifique qual aplicação está usando a porta:
   ```powershell
   netstat -ano | findstr :8080
   ```
2. Pare a aplicação ou altere a porta no `docker-compose.yml`
3. Reinicie os containers

### ❌ Erro de permissão

**Sintomas:** "permission denied" ou "access denied"

**Soluções:**
1. Execute o terminal como Administrador
2. Verifique configurações do Docker Desktop
3. Certifique-se de que o usuário está no grupo Docker

### ❌ Container não inicia

**Sintomas:** Container para imediatamente após iniciar

**Soluções:**
1. Verifique logs:
   ```bash
   docker-compose logs [nome-do-servico]
   ```
2. Verifique se todas as dependências estão rodando
3. Reconstrua as imagens:
   ```bash
   docker-compose build --no-cache
   ```

## 🧹 Limpeza e Manutenção

### Limpeza Seletiva

```bash
# Parar containers de um desafio específico
cd desafio[N]
docker-compose down

# Remover volumes de um desafio (apaga dados!)
docker-compose down -v
```

### Limpeza Completa (Cuidado!)

```powershell
# Parar todos os containers
docker stop $(docker ps -aq)

# Remover todos os containers
docker rm $(docker ps -aq)

# Remover todas as imagens
docker rmi $(docker images -q)

# Limpeza completa do sistema
docker system prune -a --volumes
```

⚠️ **ATENÇÃO:** O último comando remove TUDO: containers, imagens, volumes e redes não utilizados!

### Verificar Uso de Espaço

```bash
# Ver uso de disco
docker system df

# Ver detalhes
docker system df -v
```

## 📖 Estrutura do Repositório

```
projeto-docker-microsservicos-main/
│
├── desafio1/              # Containers em Rede
│   ├── README.md         # Documentação completa
│   ├── docker-compose.yml
│   └── ...
│
├── desafio2/              # Volumes e Persistência
│   ├── README.md
│   ├── docker-compose.yml
│   └── ...
│
├── desafio3/              # Docker Compose
│   ├── README.md
│   ├── docker-compose.yml
│   └── ...
│
├── desafio4/              # Microsserviços Independentes
│   ├── README.md
│   ├── docker-compose.yml
│   └── ...
│
├── desafio5/              # API Gateway
│   ├── README.md
│   ├── docker-compose.yml
│   └── ...
│
└── README.md              # Este arquivo
```

## 🎯 Próximos Passos

1. **Comece pelo Desafio 1** - É o mais simples e estabelece os fundamentos
2. **Siga em ordem** - Cada desafio constrói sobre o anterior
3. **Leia os READMEs** - Cada desafio tem documentação detalhada
4. **Experimente** - Modifique os arquivos e veja o que acontece
5. **Consulte a documentação** - Docker tem excelente documentação oficial

## 📚 Recursos Adicionais

- [Documentação Oficial do Docker](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Best Practices for Docker](https://docs.docker.com/develop/dev-best-practices/)

## 💡 Dicas Finais

- **Não tenha pressa:** Cada desafio foi projetado para ser compreendido completamente
- **Experimente:** Modifique configurações e veja os resultados
- **Leia os logs:** Eles contêm informações valiosas sobre o que está acontecendo
- **Use o Docker Desktop:** A interface gráfica ajuda a visualizar containers, imagens e volumes
- **Faça backup:** Se estiver trabalhando com dados importantes, faça backup dos volumes

## 📝 Notas Finais

Este projeto foi desenvolvido com foco educacional, priorizando clareza e compreensão sobre otimização extrema. Cada desafio foi cuidadosamente projetado para demonstrar conceitos específicos de forma prática e acessível.

**Boa jornada de aprendizado! 🚀**
