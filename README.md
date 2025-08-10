# App Auth Keycloak

Aplicação Spring Boot para demonstrar autenticação e autorização usando Keycloak como servidor de identidade.

## 🚀 Tecnologias

- Java 21
- Spring Boot 3.5.4
- Spring Security
- OAuth2 Resource Server
- Keycloak
- Maven

## 📋 Pré-requisitos

- Java 21+
- Maven 3.6+
- Keycloak Server rodando na porta 8080

## ⚙️ Configuração do Keycloak

1. Acesse o Keycloak Admin Console: `http://localhost:8080`
2. Crie um novo realm chamado `youtube`
3. Configure um client para a aplicação
4. Defina as roles necessárias (USER, ADMIN)

## 🔧 Configuração da Aplicação

A aplicação está configurada para:
- Rodar na porta `8081`
- Conectar com Keycloak no realm `youtube`
- Validar tokens JWT automaticamente

### application.yml
```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8080/realms/youtube
          jwk-set-uri: ${spring.security.oauth2.resourceserver.jwt.issuer-uri}/protocol/openid-connect/certs

server:
  port: 8081
```

## 🏃‍♂️ Como executar

1. Clone o repositório
2. Certifique-se que o Keycloak está rodando
3. Execute a aplicação:

```bash
mvn spring-boot:run
```

Ou compile e execute o JAR:

```bash
mvn clean package
java -jar target/app_auth_keycloak-0.0.1-SNAPSHOT.jar
```

## 🔐 Endpoints

### Autenticação
- `POST /auth/token` - Obter token de acesso

### Produtos (Protegido)
- `GET /products` - Listar produtos (requer autenticação)

## 🛡️ Segurança

A aplicação implementa:
- Validação automática de tokens JWT
- Conversão de roles do Keycloak para authorities do Spring Security
- Proteção de endpoints baseada em roles

### Estrutura de Roles
- `ROLE_USER` - Acesso básico
- `ROLE_ADMIN` - Acesso administrativo

## 📁 Estrutura do Projeto

```
src/
├── main/
│   ├── java/
│   │   └── br/com/fernando/app_auth_keycloak/
│   │       ├── auth/
│   │       │   └── TokenController.java
│   │       ├── controller/
│   │       │   └── ProductController.java
│   │       ├── security/
│   │       │   ├── JWTConverter.java
│   │       │   └── SecurityConfig.java
│   │       └── AppAuthKeycloakApplication.java
│   └── resources/
│       └── application.yml
```

## 🔄 Fluxo de Autenticação

1. Cliente solicita token no endpoint `/auth/token`
2. Aplicação valida credenciais com Keycloak
3. Keycloak retorna JWT token
4. Cliente usa token no header `Authorization: Bearer <token>`
5. Spring Security valida token automaticamente
6. Roles são convertidas para authorities do Spring

## 🐛 Troubleshooting

### Aplicação não sobe
- Verifique se o Keycloak está rodando na porta 8080
- Confirme se o realm `youtube` existe
- Verifique se a porta 8081 está disponível

### Token inválido
- Verifique se o issuer-uri está correto
- Confirme se o realm está configurado corretamente
- Verifique se o token não expirou

## 📝 Licença

Este projeto é para fins educacionais.