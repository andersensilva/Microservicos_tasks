# Microserviço Tasks

Um sistema de microserviços robusto desenvolvido com Spring Boot e Spring Cloud para gerenciamento de tarefas e notificações.

## 📋 Visão Geral do Projeto

Este projeto implementa uma arquitetura de microserviços que fornece funcionalidades para gerenciamento de tarefas e envio de notificações. O sistema é projetado para ser escalável, resiliente e fácil de manter, utilizando as melhores práticas da indústria.

## 🏗️ Arquitetura

O projeto segue uma arquitetura de microserviços com service discovery centralizado usando Eureka:

```
┌─────────────────────────────────────────────────────┐
│         Config Server (service-main)                │
│  Centraliza configurações dos microserviços         │
└─────────────────────────────────────────────────────┘
              ↓
┌──────────────────────────────────────────────────────┐
│  Eureka Server (service-main)                        │
│  Service Discovery e Registry                        │
└──────────────────────────────────────────────────────┘
      ↓                              ↓
┌──────────────────────┐  ┌──────────────────────────┐
│  service-task        │  │  service-notification    │
│  Gerenciamento de    │  │  Envio de notificações   │
│  tarefas             │  │                          │
│  (H2 Database)       │  │                          │
└──────────────────────┘  └──────────────────────────┘
```

## 🛠️ Tecnologias Utilizadas

- **Java 21**: Linguagem de programação
- **Spring Boot**: Framework principal
- **Spring Cloud**: Componentes de cloud-native (Eureka, Config Server)
- **Eureka**: Service Discovery
- **H2**: Banco de dados em memória
- **Docker**: Containerização
- **Docker Compose**: Orquestração de containers
- **Maven**: Gerenciamento de dependências

## 📁 Estrutura do Projeto

```
.
├── config-server/                      # Configurações centralizadas
│   ├── service-notification.properties # Config do serviço de notificação
│   └── service-tasks.properties        # Config do serviço de tarefas
├── service-main/                       # Serviço principal (Eureka + Config Server)
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── service-task/                       # Microserviço de tarefas
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── service-notification/               # Microserviço de notificações
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── docker-compose.yml                  # Orquestração dos containers
└── README.md                          # Esta documentação
```

## 🚀 Como Executar Localmente

### Pré-requisitos

- Java 21 instalado
- Maven 3.8+
- Spring Boot 3.4
- Spring Cloud 4.0
- Git

### Passos

1. **Clone o repositório**
   ```bash
   git clone <seu-repositório>
   cd Microserviço\ Tasks
   ```

2. **Build do projeto**
   ```bash
   # Build de todos os projetos Maven
   cd service-main
   ./mvnw clean install
   
   cd ../service-task
   ./mvnw clean install
   
   cd ../service-notification
   ./mvnw clean install
   ```

3. **Execute na ordem correta**
   ```bash
   # Terminal 1 - Config Server + Eureka
   cd service-main
   ./mvnw spring-boot:run

   # Terminal 2 - Serviço de Notificações
   cd service-notification
   ./mvnw spring-boot:run
   
   # Terminal 3 - Serviço de Tarefas
   cd service-task
   ./mvnw spring-boot:run
   
   
   ```

4. **Acesse os serviços**
   - Eureka Dashboard: http://localhost:8761
   - Config Server: http://localhost:8888
   - Service Task: http://localhost:8081
   - Service Notification: http://localhost:8082

## 🐳 Como Executar com Docker

### Pré-requisitos

- Docker instalado
- Docker Compose instalado

### Passos

1. **Build das imagens**
   ```bash
   docker-compose build
   ```

2. **Inicie os containers**
   ```bash
   docker-compose up -d
   ```

3. **Verifique o status**
   ```bash
   docker-compose ps
   ```

4. **Acesse os serviços**
   - Eureka Dashboard: http://localhost:8761
   - Service Task: http://localhost:8081
   - Service Notification: http://localhost:8082

5. **Pare os containers**
   ```bash
   docker-compose down
   ```

## 📡 Endpoints da API

### Service Task (Gerenciamento de Tarefas)

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| POST | `/api/tasks` | Cria uma nova tarefa |

**Exemplo de requisição POST:**
```json
{
	"id": 1,
	"title": "Teste das tasks",
	"email": "usuario@exemplo.com.br",
	"dueDate": "2026-03-05T12:00:00",
	"notified": false
}
```

### Service Notification (Notificações)

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| POST | `/api/notifications` | Lista notificações |


## 🔧 Variáveis de Ambiente

### Service Main (Eureka + Config Server)

```properties
# Porta
SERVER_PORT=8888

# Eureka
EUREKA_CLIENT_REGISTER_WITH_EUREKA=false
EUREKA_CLIENT_FETCH_REGISTRY=false
EUREKA_SERVER_ENABLE_SELF_PRESERVATION=false
```

### Service Task

```properties
# Porta
SERVER_PORT=8081

# Banco de dados H2
SPRING_DATASOURCE_URL=jdbc:h2:mem:taskdb
SPRING_DATASOURCE_DRIVER_CLASS_NAME=org.h2.Driver
SPRING_JPA_DATABASE_PLATFORM=org.hibernate.dialect.H2Dialect

# Eureka
EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://service-main:8888/eureka
SPRING_APPLICATION_NAME=service-task
```

### Service Notification

```properties
# Porta
SERVER_PORT=8082


# Eureka
EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://service-main:8888/eureka
SPRING_APPLICATION_NAME=service-notification
```

## 🔮 Melhorias Futuras

- [ ] **Autenticação e Autorização**: Implementar Spring Security com JWT
- [ ] **API Gateway**: Adicionar Spring Cloud Gateway para roteamento centralizado
- [ ] **Circuit Breaker**: Implementar Resilience4j para resiliência
- [ ] **Message Queue**: Integrar RabbitMQ para comunicação assíncrona
- [ ] **Logging Centralizado**: ELK Stack (Elasticsearch, Logstash, Kibana)
- [ ] **Monitoramento**: Prometheus + Grafana para métricas
- [ ] **Testes**: Aumentar cobertura de testes unitários e de integração
- [ ] **Documentação API**: Swagger/Springdoc-OpenAPI
- [ ] **Banco de Dados**: Migrar de H2 para PostgreSQL em produção
- [ ] **Cache**: Implementar Redis para caching
- [ ] **Validação**: Adicionar validações mais robustas com Bean Validation
- [ ] **Tratamento de Erros**: Melhorar estratégia de error handling global

## 📚 Referências

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Cloud Documentation](https://spring.io/projects/spring-cloud)
- [Netflix Eureka](https://github.com/Netflix/eureka)
- [Docker Documentation](https://docs.docker.com/)

---
