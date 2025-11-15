# Eureka Server - Service Discovery

This is the Eureka Server for the Quiz microservices architecture. It provides service discovery and registration for all microservices.

## What is Eureka Server?

Eureka Server is a Netflix OSS service registry that allows microservices to:
- Register themselves at startup
- Discover other services dynamically
- Enable load balancing across multiple instances
- Monitor service health

## Technology Stack

- **Java**: 21
- **Spring Boot**: 3.4.0
- **Spring Cloud**: Netflix Eureka Server
- **Port**: 8761 (default)

## Running the Service

### Prerequisites
- Java 21 or higher
- Maven 3.6+

### Start the Server

```bash
./mvnw spring-boot:run
```

Or build and run the JAR:

```bash
./mvnw clean package
java -jar target/eureka-server-0.0.1-SNAPSHOT.jar
```

### Access the Dashboard

Once running, access the Eureka Dashboard at:
```
http://localhost:8761
```

The dashboard shows:
- All registered services
- Number of instances per service
- Service health status
- Last heartbeat received

## Configuration

### Application Configuration (`application.yml`)

```yaml
server:
  port: 8761

eureka:
  client:
    register-with-eureka: false  # Don't register itself
    fetch-registry: false         # Don't fetch registry
  server:
    enable-self-preservation: false  # Disabled in development
```

### Key Settings

- **Port**: 8761 (standard Eureka port)
- **Self-Registration**: Disabled (Eureka server doesn't register with itself)
- **Self-Preservation**: Disabled in development for easier testing

## How Services Register

Other microservices register with Eureka by:

1. Adding the Eureka Client dependency:
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

2. Configuring `application.yml`:
```yaml
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
    register-with-eureka: true
    fetch-registry: true
  instance:
    prefer-ip-address: true
```

3. Services automatically register at startup!

## Registered Services

The following services should register with this Eureka Server:

- **api-gateway** (Port 8080)
- **auth-service** (Port 8081)
- **question-service** (Port 8082)
- **quiz-service** (Port 8083)

## Health Check

Check if Eureka is running:

```bash
curl http://localhost:8761/actuator/health
```

Response:
```json
{
  "status": "UP"
}
```

## API Endpoints

- **Dashboard**: `http://localhost:8761`
- **Eureka API**: `http://localhost:8761/eureka/apps`
- **Health**: `http://localhost:8761/actuator/health`
- **Metrics**: `http://localhost:8761/actuator/metrics`

## Development vs Production

### Development (Current Setup)
- Self-preservation disabled for faster eviction
- Logs minimized for Netflix packages
- Single instance

### Production Recommendations
- Enable self-preservation
- Run multiple Eureka Server instances for high availability
- Configure peer awareness (Eureka clustering)
- Enable security (username/password)

## Troubleshooting

### Services Not Appearing in Dashboard
1. Check service configuration has correct `eureka.client.service-url.defaultZone`
2. Ensure service has Eureka Client dependency
3. Check service logs for registration errors
4. Verify Eureka Server is running on port 8761

### "Emergency! Eureka may be incorrectly claiming instances are up"
- This is self-preservation mode
- Occurs when < 85% of services send heartbeats
- Disabled in development via `enable-self-preservation: false`

## Project Structure

```
eureka-server/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/quizz/eureka/
│       │       └── EurekaServerApplication.java  # @EnableEurekaServer
│       └── resources/
│           └── application.yml                    # Configuration
├── pom.xml                                        # Dependencies
└── README.md
```

## Architecture

See [ARCHITECTURE.md](./ARCHITECTURE.md) for complete microservices architecture documentation.

## Related Services

- [Frontend](https://github.com/justinGirot/Quizz_frontend)
- [API Gateway](https://github.com/justinGirot/quizz-api-gateway)
- [Auth Service](https://github.com/justinGirot/quizz-auth-service)
- [Question Service](https://github.com/justinGirot/quizz-question-service)
- [Quiz Service](https://github.com/justinGirot/quizz-quiz-service)

## License

Part of the Quiz Application microservices project.
