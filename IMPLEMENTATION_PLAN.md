# API Gateway Practice - Implementation Plan

## Overview

Build 3 Spring Boot microservices and practice API Gateway patterns using **Spring Cloud Gateway** and **Kong Gateway**. Covers routing, load balancing, role-based admin access, monitoring, and logging.

### Architecture

```
                        ┌─────────────────────────────┐
                        │        API Gateway           │
                        │  (Spring Cloud / Kong)       │
                        │                              │
                        │  ┌──────────────────────┐    │
   Client ──────────────┤  │  Routes / LB / Auth  │    │
                        │  └──────────────────────┘    │
                        └──────┬───────┬───────┬───────┘
                               │       │       │
                 ┌─────────────┘       │       └─────────────┐
                 ▼                     ▼                     ▼
        ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
        │  User Service  │   │  Order Service  │   │ Product Service │
        │  :8081 / :8082 │   │  :8083 / :8084  │   │  :8085 / :8086 │
        └────────────────┘   └────────────────┘   └────────────────┘
```

### Microservices Summary

| Service         | Purpose                          | Instances | Ports       |
|-----------------|----------------------------------|-----------|-------------|
| User Service    | User management & authentication | 2         | 8081, 8082  |
| Order Service   | Order CRUD operations            | 2         | 8083, 8084  |
| Product Service | Product catalog management       | 2         | 8085, 8086  |

### Admin Roles

| Role            | Scope                                       |
|-----------------|---------------------------------------------|
| Super Admin     | Manage all routes, services, and configs    |
| User Admin      | Manage User Service routes only             |
| Order Admin     | Manage Order Service routes only            |
| Product Admin   | Manage Product Service routes only          |

---

## Phase 1: Build the 3 Spring Boot Microservices

### Step 1.1 - Project Setup

Create a multi-module Maven project structure:

```
kong-gateway/
├── pom.xml                          (parent POM)
├── user-service/
│   ├── pom.xml
│   └── src/main/java/com/practice/user/
├── order-service/
│   ├── pom.xml
│   └── src/main/java/com/practice/order/
├── product-service/
│   ├── pom.xml
│   └── src/main/java/com/practice/product/
├── spring-cloud-gateway/
│   ├── pom.xml
│   └── src/main/java/com/practice/gateway/
└── docker-compose.yml
```

**Parent POM dependencies:**
- Spring Boot 3.2.x (latest stable)
- Java 17+
- Spring Web, Spring Data JPA, H2 (for simplicity), Lombok, Spring Boot Actuator

### Step 1.2 - User Service

**Endpoints:**

| Method | Path               | Description           | Auth Required |
|--------|--------------------|-----------------------|---------------|
| POST   | `/api/users`       | Create user           | USER_ADMIN    |
| GET    | `/api/users`       | List all users        | Authenticated |
| GET    | `/api/users/{id}`  | Get user by ID        | Authenticated |
| PUT    | `/api/users/{id}`  | Update user           | USER_ADMIN    |
| DELETE | `/api/users/{id}`  | Delete user           | USER_ADMIN    |
| GET    | `/api/users/health`| Health check          | None          |

**Key classes:**
- `User` entity (id, username, email, role, createdAt)
- `UserController`, `UserService`, `UserRepository`
- `application.yml` with profile-based port config (`--server.port=8081` or `8082`)

### Step 1.3 - Order Service

**Endpoints:**

| Method | Path                 | Description           | Auth Required |
|--------|----------------------|-----------------------|---------------|
| POST   | `/api/orders`        | Create order          | Authenticated |
| GET    | `/api/orders`        | List all orders       | ORDER_ADMIN   |
| GET    | `/api/orders/{id}`   | Get order by ID       | Authenticated |
| PUT    | `/api/orders/{id}`   | Update order          | ORDER_ADMIN   |
| DELETE | `/api/orders/{id}`   | Delete order          | ORDER_ADMIN   |
| GET    | `/api/orders/health` | Health check          | None          |

**Key classes:**
- `Order` entity (id, userId, productId, quantity, status, createdAt)
- `OrderController`, `OrderService`, `OrderRepository`
- `application.yml` with profile-based port config (`--server.port=8083` or `8084`)

### Step 1.4 - Product Service

**Endpoints:**

| Method | Path                    | Description           | Auth Required   |
|--------|-------------------------|-----------------------|-----------------|
| POST   | `/api/products`         | Create product        | PRODUCT_ADMIN   |
| GET    | `/api/products`         | List all products     | None            |
| GET    | `/api/products/{id}`    | Get product by ID     | None            |
| PUT    | `/api/products/{id}`    | Update product        | PRODUCT_ADMIN   |
| DELETE | `/api/products/{id}`    | Delete product        | PRODUCT_ADMIN   |
| GET    | `/api/products/health`  | Health check          | None            |

**Key classes:**
- `Product` entity (id, name, description, price, stock, createdAt)
- `ProductController`, `ProductService`, `ProductRepository`
- `application.yml` with profile-based port config (`--server.port=8085` or `8086`)

### Step 1.5 - Run Multiple Instances

Each service runs 2 instances for load balancing practice:

```bash
# Terminal 1 & 2
java -jar user-service.jar --server.port=8081
java -jar user-service.jar --server.port=8082

# Terminal 3 & 4
java -jar order-service.jar --server.port=8083
java -jar order-service.jar --server.port=8084

# Terminal 5 & 6
java -jar product-service.jar --server.port=8085
java -jar product-service.jar --server.port=8086
```

Or use Docker Compose (defined in Phase 4).

---

## Phase 2: Spring Cloud Gateway

### Step 2.1 - Gateway Project Setup

**Dependencies (pom.xml):**
```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-gateway</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-loadbalancer</artifactId>
    </dependency>
</dependencies>
```

Gateway runs on port **8080**.

### Step 2.2 - Route Configuration

**`application.yml`:**

```yaml
server:
  port: 8080

spring:
  cloud:
    gateway:
      routes:
        # ── User Service ──
        - id: user-service
          uri: lb://user-service
          predicates:
            - Path=/api/users/**
          filters:
            - StripPrefix=0
            - AddRequestHeader=X-Gateway-Source, spring-cloud-gateway
            - name: CircuitBreaker
              args:
                name: userServiceCB
                fallbackUri: forward:/fallback/user

        # ── Order Service ──
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/orders/**
          filters:
            - StripPrefix=0
            - AddRequestHeader=X-Gateway-Source, spring-cloud-gateway
            - name: CircuitBreaker
              args:
                name: orderServiceCB
                fallbackUri: forward:/fallback/order

        # ── Product Service ──
        - id: product-service
          uri: lb://product-service
          predicates:
            - Path=/api/products/**
          filters:
            - StripPrefix=0
            - AddRequestHeader=X-Gateway-Source, spring-cloud-gateway
            - name: CircuitBreaker
              args:
                name: productServiceCB
                fallbackUri: forward:/fallback/product
```

### Step 2.3 - Load Balancing Configuration

Since we're not using a service discovery tool (Eureka/Consul), configure static service instances:

```yaml
spring:
  cloud:
    discovery:
      client:
        simple:
          instances:
            user-service:
              - uri: http://localhost:8081
              - uri: http://localhost:8082
            order-service:
              - uri: http://localhost:8083
              - uri: http://localhost:8084
            product-service:
              - uri: http://localhost:8085
              - uri: http://localhost:8086
    loadbalancer:
      ribbon:
        enabled: false
```

This uses Spring Cloud LoadBalancer with **round-robin** by default. Each request alternates between the two instances of each service.

**Verification:** Add a response header in each service showing which port handled the request:

```java
@RestController
public class InfoController {
    @Value("${server.port}")
    private String port;

    @GetMapping("/api/{service}/instance-info")
    public Map<String, String> instanceInfo() {
        return Map.of("port", port, "timestamp", Instant.now().toString());
    }
}
```

### Step 2.4 - Role-Based Access Control (RBAC)

**Roles:**

```java
public enum Role {
    SUPER_ADMIN,    // Full access to all services and gateway config
    USER_ADMIN,     // Manage user-service routes/data
    ORDER_ADMIN,    // Manage order-service routes/data
    PRODUCT_ADMIN,  // Manage product-service routes/data
    USER            // Basic authenticated access
}
```

**Security Configuration:**

```java
@Configuration
@EnableWebFluxSecurity
public class SecurityConfig {

    @Bean
    public SecurityWebFilterChain securityFilterChain(ServerHttpSecurity http) {
        return http
            .csrf(csrf -> csrf.disable())
            .authorizeExchange(exchanges -> exchanges
                // Gateway admin endpoints - super admin only
                .pathMatchers("/actuator/**").hasRole("SUPER_ADMIN")
                .pathMatchers("/gateway/**").hasRole("SUPER_ADMIN")

                // Service-specific admin operations
                .pathMatchers(HttpMethod.POST, "/api/users/**").hasAnyRole("SUPER_ADMIN", "USER_ADMIN")
                .pathMatchers(HttpMethod.PUT, "/api/users/**").hasAnyRole("SUPER_ADMIN", "USER_ADMIN")
                .pathMatchers(HttpMethod.DELETE, "/api/users/**").hasAnyRole("SUPER_ADMIN", "USER_ADMIN")

                .pathMatchers(HttpMethod.POST, "/api/orders/**").hasAnyRole("SUPER_ADMIN", "ORDER_ADMIN")
                .pathMatchers(HttpMethod.PUT, "/api/orders/**").hasAnyRole("SUPER_ADMIN", "ORDER_ADMIN")
                .pathMatchers(HttpMethod.DELETE, "/api/orders/**").hasAnyRole("SUPER_ADMIN", "ORDER_ADMIN")

                .pathMatchers(HttpMethod.POST, "/api/products/**").hasAnyRole("SUPER_ADMIN", "PRODUCT_ADMIN")
                .pathMatchers(HttpMethod.PUT, "/api/products/**").hasAnyRole("SUPER_ADMIN", "PRODUCT_ADMIN")
                .pathMatchers(HttpMethod.DELETE, "/api/products/**").hasAnyRole("SUPER_ADMIN", "PRODUCT_ADMIN")

                // Read access for authenticated users
                .pathMatchers(HttpMethod.GET, "/api/**").authenticated()

                // Health endpoints are public
                .pathMatchers("/api/*/health").permitAll()

                .anyExchange().authenticated()
            )
            .httpBasic(Customizer.withDefaults())
            .build();
    }

    @Bean
    public MapReactiveUserDetailsService userDetailsService() {
        UserDetails superAdmin = User.withDefaultPasswordEncoder()
            .username("superadmin").password("superpass").roles("SUPER_ADMIN").build();
        UserDetails userAdmin = User.withDefaultPasswordEncoder()
            .username("useradmin").password("userpass").roles("USER_ADMIN").build();
        UserDetails orderAdmin = User.withDefaultPasswordEncoder()
            .username("orderadmin").password("orderpass").roles("ORDER_ADMIN").build();
        UserDetails productAdmin = User.withDefaultPasswordEncoder()
            .username("productadmin").password("productpass").roles("PRODUCT_ADMIN").build();
        UserDetails regularUser = User.withDefaultPasswordEncoder()
            .username("user").password("password").roles("USER").build();
        return new MapReactiveUserDetailsService(
            superAdmin, userAdmin, orderAdmin, productAdmin, regularUser);
    }
}
```

### Step 2.5 - Custom Gateway Filters

Practice writing custom filters:

**1. Logging Filter** - Logs every request/response:

```java
@Component
public class LoggingGlobalFilter implements GlobalFilter, Ordered {
    private static final Logger log = LoggerFactory.getLogger(LoggingGlobalFilter.class);

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        log.info("Request: {} {}", exchange.getRequest().getMethod(),
                 exchange.getRequest().getURI());
        long startTime = System.currentTimeMillis();
        return chain.filter(exchange).then(Mono.fromRunnable(() -> {
            long duration = System.currentTimeMillis() - startTime;
            log.info("Response: {} | Duration: {}ms",
                     exchange.getResponse().getStatusCode(), duration);
        }));
    }

    @Override
    public int getOrder() { return -1; }
}
```

**2. Rate Limiting Filter:**

```yaml
# In route config
filters:
  - name: RequestRateLimiter
    args:
      redis-rate-limiter.replenishRate: 10
      redis-rate-limiter.burstCapacity: 20
      key-resolver: "#{@userKeyResolver}"
```

### Step 2.6 - Dynamic Route Management (Admin Feature)

Expose endpoints for super admin to manage routes at runtime:

```java
@RestController
@RequestMapping("/gateway/routes")
@PreAuthorize("hasRole('SUPER_ADMIN')")
public class GatewayRouteController {

    @Autowired
    private RouteDefinitionWriter routeDefinitionWriter;

    @Autowired
    private ApplicationEventPublisher publisher;

    @PostMapping
    public Mono<ResponseEntity<String>> addRoute(@RequestBody RouteDefinition route) {
        routeDefinitionWriter.save(Mono.just(route)).subscribe();
        publisher.publishEvent(new RefreshRoutesEvent(this));
        return Mono.just(ResponseEntity.ok("Route added: " + route.getId()));
    }

    @DeleteMapping("/{id}")
    public Mono<ResponseEntity<String>> deleteRoute(@PathVariable String id) {
        routeDefinitionWriter.delete(Mono.just(id)).subscribe();
        publisher.publishEvent(new RefreshRoutesEvent(this));
        return Mono.just(ResponseEntity.ok("Route deleted: " + id));
    }
}
```

### Step 2.7 - Testing the Spring Cloud Gateway

**Test matrix:**

| Test Case                              | Expected Result                                   |
|----------------------------------------|---------------------------------------------------|
| GET `localhost:8080/api/users`         | Routed to user-service, alternates 8081/8082      |
| GET `localhost:8080/api/orders`        | Routed to order-service, alternates 8083/8084     |
| GET `localhost:8080/api/products`      | Routed to product-service, alternates 8085/8086   |
| POST `/api/users` as `user`           | 403 Forbidden                                     |
| POST `/api/users` as `useradmin`      | 200 OK                                            |
| POST `/api/users` as `superadmin`     | 200 OK                                            |
| POST `/api/orders` as `useradmin`     | 403 Forbidden                                     |
| GET `/actuator/gateway/routes` as `superadmin` | Lists all routes                         |
| Kill one instance, send requests       | All requests go to surviving instance             |

---

## Phase 3: Kong Gateway

### Step 3.1 - Kong Setup with Docker Compose

```yaml
# docker-compose-kong.yml
version: '3.8'

services:
  kong-database:
    image: postgres:15
    environment:
      POSTGRES_USER: kong
      POSTGRES_DB: kong
      POSTGRES_PASSWORD: kongpass
    ports:
      - "5432:5432"
    volumes:
      - kong-db-data:/var/lib/postgresql/data

  kong-migration:
    image: kong:3.6
    command: kong migrations bootstrap
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-database
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kongpass
    depends_on:
      - kong-database

  kong:
    image: kong:3.6
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-database
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kongpass
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
      KONG_PROXY_ERROR_LOG: /dev/stderr
      KONG_ADMIN_ERROR_LOG: /dev/stderr
      KONG_ADMIN_LISTEN: 0.0.0.0:8001
      KONG_ADMIN_GUI_URL: http://localhost:8002
    ports:
      - "8000:8000"   # Proxy (client requests)
      - "8443:8443"   # Proxy SSL
      - "8001:8001"   # Admin API
      - "8444:8444"   # Admin API SSL
      - "8002:8002"   # Kong Manager GUI
    depends_on:
      - kong-migration

volumes:
  kong-db-data:
```

**Ports:**
- **8000** - Kong Proxy (where clients send requests)
- **8001** - Kong Admin API (manage routes/services)
- **8002** - Kong Manager (web UI)

### Step 3.2 - Register Services in Kong

Use Kong Admin API to register the 3 microservices:

```bash
# ── Register User Service ──
curl -i -X POST http://localhost:8001/services \
  --data name=user-service \
  --data url=http://host.docker.internal:8081

# ── Register Order Service ──
curl -i -X POST http://localhost:8001/services \
  --data name=order-service \
  --data url=http://host.docker.internal:8083

# ── Register Product Service ──
curl -i -X POST http://localhost:8001/services \
  --data name=product-service \
  --data url=http://host.docker.internal:8085
```

### Step 3.3 - Create Routes in Kong

```bash
# ── User Service Route ──
curl -i -X POST http://localhost:8001/services/user-service/routes \
  --data name=user-route \
  --data 'paths[]=/api/users' \
  --data strip_path=false

# ── Order Service Route ──
curl -i -X POST http://localhost:8001/services/order-service/routes \
  --data name=order-route \
  --data 'paths[]=/api/orders' \
  --data strip_path=false

# ── Product Service Route ──
curl -i -X POST http://localhost:8001/services/product-service/routes \
  --data name=product-route \
  --data 'paths[]=/api/products' \
  --data strip_path=false
```

### Step 3.4 - Load Balancing with Kong Upstreams

Kong uses **Upstreams** and **Targets** for load balancing:

```bash
# ── Create Upstreams ──
curl -i -X POST http://localhost:8001/upstreams \
  --data name=user-service-upstream

curl -i -X POST http://localhost:8001/upstreams \
  --data name=order-service-upstream

curl -i -X POST http://localhost:8001/upstreams \
  --data name=product-service-upstream

# ── Add Targets (instances) to each upstream ──
# User Service targets
curl -i -X POST http://localhost:8001/upstreams/user-service-upstream/targets \
  --data target=host.docker.internal:8081 \
  --data weight=100

curl -i -X POST http://localhost:8001/upstreams/user-service-upstream/targets \
  --data target=host.docker.internal:8082 \
  --data weight=100

# Order Service targets
curl -i -X POST http://localhost:8001/upstreams/order-service-upstream/targets \
  --data target=host.docker.internal:8083 \
  --data weight=100

curl -i -X POST http://localhost:8001/upstreams/order-service-upstream/targets \
  --data target=host.docker.internal:8084 \
  --data weight=100

# Product Service targets
curl -i -X POST http://localhost:8001/upstreams/product-service-upstream/targets \
  --data target=host.docker.internal:8085 \
  --data weight=100

curl -i -X POST http://localhost:8001/upstreams/product-service-upstream/targets \
  --data target=host.docker.internal:8086 \
  --data weight=100
```

**Update services to use upstreams instead of direct URLs:**

```bash
curl -i -X PATCH http://localhost:8001/services/user-service \
  --data host=user-service-upstream

curl -i -X PATCH http://localhost:8001/services/order-service \
  --data host=order-service-upstream

curl -i -X PATCH http://localhost:8001/services/product-service \
  --data host=product-service-upstream
```

**Load balancing algorithms available:**
- `round-robin` (default) - distributes evenly
- `consistent-hashing` - same client always goes to same target
- `least-connections` - sends to least busy target
- `latency` - sends to fastest responding target

```bash
# Change algorithm example
curl -i -X PATCH http://localhost:8001/upstreams/user-service-upstream \
  --data algorithm=least-connections
```

### Step 3.5 - RBAC with Kong (Using Consumers + ACL Plugin)

**Create Consumers:**

```bash
# Super Admin
curl -i -X POST http://localhost:8001/consumers \
  --data username=superadmin

# Service-specific admins
curl -i -X POST http://localhost:8001/consumers \
  --data username=useradmin

curl -i -X POST http://localhost:8001/consumers \
  --data username=orderadmin

curl -i -X POST http://localhost:8001/consumers \
  --data username=productadmin

# Regular user
curl -i -X POST http://localhost:8001/consumers \
  --data username=regularuser
```

**Add Key Authentication:**

```bash
# Enable key-auth plugin globally
curl -i -X POST http://localhost:8001/plugins \
  --data name=key-auth \
  --data config.key_names=apikey

# Create API keys for each consumer
curl -i -X POST http://localhost:8001/consumers/superadmin/key-auth \
  --data key=superadmin-key-123

curl -i -X POST http://localhost:8001/consumers/useradmin/key-auth \
  --data key=useradmin-key-123

curl -i -X POST http://localhost:8001/consumers/orderadmin/key-auth \
  --data key=orderadmin-key-123

curl -i -X POST http://localhost:8001/consumers/productadmin/key-auth \
  --data key=productadmin-key-123

curl -i -X POST http://localhost:8001/consumers/regularuser/key-auth \
  --data key=regularuser-key-123
```

**Assign ACL Groups:**

```bash
# Super admin gets all groups
curl -i -X POST http://localhost:8001/consumers/superadmin/acls \
  --data group=super-admin
curl -i -X POST http://localhost:8001/consumers/superadmin/acls \
  --data group=user-admin
curl -i -X POST http://localhost:8001/consumers/superadmin/acls \
  --data group=order-admin
curl -i -X POST http://localhost:8001/consumers/superadmin/acls \
  --data group=product-admin

# Service admins get their respective group + basic access
curl -i -X POST http://localhost:8001/consumers/useradmin/acls \
  --data group=user-admin
curl -i -X POST http://localhost:8001/consumers/orderadmin/acls \
  --data group=order-admin
curl -i -X POST http://localhost:8001/consumers/productadmin/acls \
  --data group=product-admin

# Regular user gets basic group
curl -i -X POST http://localhost:8001/consumers/regularuser/acls \
  --data group=basic-user
```

**Apply ACL Plugin per Route:**

```bash
# User route - allow super-admin, user-admin, and basic-user (read only via separate route)
curl -i -X POST http://localhost:8001/routes/user-route/plugins \
  --data name=acl \
  --data config.allow=super-admin \
  --data config.allow=user-admin \
  --data config.allow=basic-user

# Order route
curl -i -X POST http://localhost:8001/routes/order-route/plugins \
  --data name=acl \
  --data config.allow=super-admin \
  --data config.allow=order-admin \
  --data config.allow=basic-user

# Product route
curl -i -X POST http://localhost:8001/routes/product-route/plugins \
  --data name=acl \
  --data config.allow=super-admin \
  --data config.allow=product-admin \
  --data config.allow=basic-user
```

### Step 3.6 - Testing Kong Gateway

```bash
# Test routing
curl http://localhost:8000/api/users -H "apikey: superadmin-key-123"
curl http://localhost:8000/api/orders -H "apikey: orderadmin-key-123"
curl http://localhost:8000/api/products -H "apikey: regularuser-key-123"

# Test load balancing (run multiple times, check response port)
for i in {1..10}; do
  curl -s http://localhost:8000/api/users/instance-info -H "apikey: superadmin-key-123" | jq .port
done

# Test ACL (should fail - orderadmin accessing user route write ops)
curl -X POST http://localhost:8000/api/users \
  -H "apikey: orderadmin-key-123" \
  -H "Content-Type: application/json" \
  -d '{"username":"test"}'
```

---

## Phase 4: Monitoring & Logging

### Step 4.1 - Spring Cloud Gateway Monitoring

**Enable Actuator endpoints:**

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,gateway,prometheus
  endpoint:
    gateway:
      enabled: true
  metrics:
    export:
      prometheus:
        enabled: true
```

**Key metrics to monitor:**
- `spring.cloud.gateway.requests` - Total gateway requests (tagged by route, status, method)
- `http.server.requests` - HTTP request durations
- `jvm.memory.used` - JVM memory
- `system.cpu.usage` - CPU usage

**Add Micrometer + Prometheus dependency:**

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

### Step 4.2 - Kong Gateway Monitoring

**Enable Prometheus plugin:**

```bash
curl -i -X POST http://localhost:8001/plugins \
  --data name=prometheus
```

Prometheus metrics available at: `http://localhost:8001/metrics`

**Key Kong metrics:**
- `kong_http_requests_total` - Total requests by service/route/status
- `kong_request_latency_ms` - Request latency histogram
- `kong_upstream_latency_ms` - Upstream response time
- `kong_bandwidth_bytes` - Bandwidth by direction (ingress/egress)
- `kong_nginx_connections_total` - Active connections

### Step 4.3 - Prometheus + Grafana Stack

Add to Docker Compose:

```yaml
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
    extra_hosts:
      - "host.docker.internal:host-gateway"

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana-data:/var/lib/grafana
    depends_on:
      - prometheus
```

**`monitoring/prometheus.yml`:**

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  # Spring Cloud Gateway
  - job_name: 'spring-cloud-gateway'
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['host.docker.internal:8080']

  # Kong Gateway
  - job_name: 'kong'
    static_configs:
      - targets: ['kong:8001']
    metrics_path: /metrics

  # Microservices
  - job_name: 'user-service'
    metrics_path: /actuator/prometheus
    static_configs:
      - targets:
          - 'host.docker.internal:8081'
          - 'host.docker.internal:8082'

  - job_name: 'order-service'
    metrics_path: /actuator/prometheus
    static_configs:
      - targets:
          - 'host.docker.internal:8083'
          - 'host.docker.internal:8084'

  - job_name: 'product-service'
    metrics_path: /actuator/prometheus
    static_configs:
      - targets:
          - 'host.docker.internal:8085'
          - 'host.docker.internal:8086'
```

**Grafana Dashboards to import:**
- Kong Official Dashboard: ID `7424`
- Spring Boot Dashboard: ID `12900`
- JVM Dashboard: ID `4701`

### Step 4.4 - Centralized Logging with ELK Stack

Add to Docker Compose:

```yaml
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.12.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ports:
      - "9200:9200"

  logstash:
    image: docker.elastic.co/logstash/logstash:8.12.0
    ports:
      - "5044:5044"
    volumes:
      - ./monitoring/logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    depends_on:
      - elasticsearch

  kibana:
    image: docker.elastic.co/kibana/kibana:8.12.0
    ports:
      - "5601:5601"
    environment:
      ELASTICSEARCH_HOSTS: http://elasticsearch:9200
    depends_on:
      - elasticsearch
```

**Spring Boot logging config (`logback-spring.xml`):**

```xml
<appender name="LOGSTASH" class="net.logstash.logback.appender.LogstashTcpSocketAppender">
    <destination>localhost:5044</destination>
    <encoder class="net.logstash.logback.encoder.LogstashEncoder"/>
</appender>
```

**Kong logging plugin:**

```bash
# TCP Log plugin - sends logs to Logstash
curl -i -X POST http://localhost:8001/plugins \
  --data name=tcp-log \
  --data config.host=logstash \
  --data config.port=5044

# Or use File Log plugin for simpler setup
curl -i -X POST http://localhost:8001/plugins \
  --data name=file-log \
  --data config.path=/tmp/kong-requests.log
```

### Step 4.5 - Health Checks

**Kong active health checks:**

```bash
curl -i -X PATCH http://localhost:8001/upstreams/user-service-upstream \
  --data healthchecks.active.healthy.interval=5 \
  --data healthchecks.active.healthy.successes=2 \
  --data healthchecks.active.unhealthy.interval=5 \
  --data healthchecks.active.unhealthy.tcp_failures=2 \
  --data healthchecks.active.unhealthy.http_failures=3 \
  --data healthchecks.active.http_path=/api/users/health
```

**Spring Boot health check:**

```yaml
management:
  endpoint:
    health:
      show-details: always
  health:
    diskspace:
      enabled: true
```

---

## Phase 5: Kong Gateway Advanced Features

### Feature List & Practice Plan

| #  | Feature                  | Description                                              | Difficulty |
|----|--------------------------|----------------------------------------------------------|------------|
| 1  | Rate Limiting            | Throttle requests per consumer/IP/route                  | Easy       |
| 2  | Request Transformer      | Modify request headers/body/querystring before upstream  | Easy       |
| 3  | Response Transformer     | Modify response headers/body before client               | Easy       |
| 4  | CORS                     | Cross-Origin Resource Sharing configuration              | Easy       |
| 5  | IP Restriction           | Whitelist/blacklist IP addresses                         | Easy       |
| 6  | Bot Detection            | Detect and block bot traffic                             | Easy       |
| 7  | JWT Authentication       | Token-based authentication                               | Medium     |
| 8  | OAuth 2.0                | OAuth 2.0 authentication flows                           | Medium     |
| 9  | Request Size Limiting    | Limit request body size                                  | Easy       |
| 10 | Proxy Caching            | Cache upstream responses                                 | Medium     |
| 11 | Request Termination      | Return a fixed response without proxying                 | Easy       |
| 12 | Circuit Breaker          | Via health checks + upstream config                      | Medium     |
| 13 | Canary Release           | Route percentage of traffic to new version               | Advanced   |
| 14 | gRPC Support             | Proxy gRPC services                                      | Advanced   |
| 15 | WebSocket Support        | Proxy WebSocket connections                               | Medium     |

### Step 5.1 - Rate Limiting

```bash
# Global rate limiting
curl -i -X POST http://localhost:8001/plugins \
  --data name=rate-limiting \
  --data config.minute=100 \
  --data config.hour=1000 \
  --data config.policy=local

# Per-route rate limiting (stricter for write operations)
curl -i -X POST http://localhost:8001/routes/user-route/plugins \
  --data name=rate-limiting \
  --data config.minute=30 \
  --data config.policy=local

# Per-consumer rate limiting (higher limits for admins)
curl -i -X POST http://localhost:8001/consumers/superadmin/plugins \
  --data name=rate-limiting \
  --data config.minute=500 \
  --data config.policy=local
```

**Test:** Send rapid requests and observe `429 Too Many Requests` responses. Check `X-RateLimit-Remaining` header.

### Step 5.2 - Request/Response Transformer

```bash
# Add custom headers to requests going to user-service
curl -i -X POST http://localhost:8001/routes/user-route/plugins \
  --data name=request-transformer \
  --data 'config.add.headers=X-Custom-Source:kong-gateway' \
  --data 'config.add.headers=X-Request-Start:$(date)'

# Remove sensitive headers from responses
curl -i -X POST http://localhost:8001/routes/user-route/plugins \
  --data name=response-transformer \
  --data 'config.remove.headers=X-Powered-By' \
  --data 'config.add.headers=X-Gateway:kong'
```

### Step 5.3 - CORS

```bash
curl -i -X POST http://localhost:8001/plugins \
  --data name=cors \
  --data config.origins=http://localhost:3000 \
  --data config.methods=GET \
  --data config.methods=POST \
  --data config.methods=PUT \
  --data config.methods=DELETE \
  --data config.headers=Content-Type \
  --data config.headers=Authorization \
  --data config.headers=apikey \
  --data config.max_age=3600
```

### Step 5.4 - IP Restriction

```bash
# Whitelist only specific IPs for admin routes
curl -i -X POST http://localhost:8001/routes/user-route/plugins \
  --data name=ip-restriction \
  --data 'config.allow=127.0.0.1' \
  --data 'config.allow=192.168.1.0/24'
```

### Step 5.5 - JWT Authentication

```bash
# Enable JWT plugin on a route
curl -i -X POST http://localhost:8001/routes/order-route/plugins \
  --data name=jwt

# Create JWT credential for consumer
curl -i -X POST http://localhost:8001/consumers/superadmin/jwt \
  --data algorithm=HS256 \
  --data key=my-jwt-issuer \
  --data secret=my-jwt-secret
```

Generate a JWT token and use it:

```bash
# Use the token
curl http://localhost:8000/api/orders \
  -H "Authorization: Bearer <jwt-token>"
```

### Step 5.6 - Proxy Caching

```bash
curl -i -X POST http://localhost:8001/plugins \
  --data name=proxy-cache \
  --data config.strategy=memory \
  --data config.content_type=application/json \
  --data config.cache_ttl=300 \
  --data config.cache_control=true
```

**Test:** Make the same GET request twice. Second response should include `X-Cache-Status: Hit`.

### Step 5.7 - Request Size Limiting

```bash
curl -i -X POST http://localhost:8001/plugins \
  --data name=request-size-limiting \
  --data config.allowed_payload_size=5 \
  --data config.size_unit=megabytes
```

### Step 5.8 - Request Termination (Maintenance Mode)

```bash
# Put product-service in maintenance mode
curl -i -X POST http://localhost:8001/routes/product-route/plugins \
  --data name=request-termination \
  --data config.status_code=503 \
  --data config.message="Product Service is under maintenance. Please try again later."
```

### Step 5.9 - Circuit Breaker Pattern

Kong implements circuit breaker via upstream health checks:

```bash
curl -i -X PATCH http://localhost:8001/upstreams/order-service-upstream \
  --data healthchecks.active.healthy.interval=5 \
  --data healthchecks.active.healthy.successes=3 \
  --data healthchecks.active.unhealthy.interval=5 \
  --data healthchecks.active.unhealthy.tcp_failures=2 \
  --data healthchecks.active.unhealthy.http_failures=5 \
  --data healthchecks.active.unhealthy.timeouts=3 \
  --data healthchecks.passive.unhealthy.http_failures=5 \
  --data healthchecks.passive.unhealthy.tcp_failures=2 \
  --data healthchecks.passive.unhealthy.timeouts=3 \
  --data healthchecks.active.http_path=/api/orders/health
```

**Test:** Stop one order-service instance. Kong should automatically stop routing to it. Restart it and Kong should detect it's healthy again.

### Step 5.10 - Canary Release (Traffic Splitting)

Simulate deploying a v2 of user-service on port 8089:

```bash
# Add v2 target with lower weight (10% traffic)
curl -i -X POST http://localhost:8001/upstreams/user-service-upstream/targets \
  --data target=host.docker.internal:8089 \
  --data weight=10

# Existing targets have weight=100, so traffic split is roughly:
# 8081: 47.6%, 8082: 47.6%, 8089: 4.8%

# Gradually increase v2 weight
curl -i -X PATCH http://localhost:8001/upstreams/user-service-upstream/targets/host.docker.internal:8089 \
  --data weight=50

# Eventually full cutover
curl -i -X PATCH http://localhost:8001/upstreams/user-service-upstream/targets/host.docker.internal:8089 \
  --data weight=100
```

---

## Phase 6: Docker Compose - Full Stack

### Complete `docker-compose.yml`

```yaml
version: '3.8'

services:
  # ── Microservices ──
  user-service-1:
    build: ./user-service
    ports:
      - "8081:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - SERVER_PORT=8080

  user-service-2:
    build: ./user-service
    ports:
      - "8082:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - SERVER_PORT=8080

  order-service-1:
    build: ./order-service
    ports:
      - "8083:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - SERVER_PORT=8080

  order-service-2:
    build: ./order-service
    ports:
      - "8084:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - SERVER_PORT=8080

  product-service-1:
    build: ./product-service
    ports:
      - "8085:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - SERVER_PORT=8080

  product-service-2:
    build: ./product-service
    ports:
      - "8086:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
      - SERVER_PORT=8080

  # ── Spring Cloud Gateway ──
  spring-gateway:
    build: ./spring-cloud-gateway
    ports:
      - "8080:8080"
    depends_on:
      - user-service-1
      - user-service-2
      - order-service-1
      - order-service-2
      - product-service-1
      - product-service-2

  # ── Kong Gateway ──
  kong-database:
    image: postgres:15
    environment:
      POSTGRES_USER: kong
      POSTGRES_DB: kong
      POSTGRES_PASSWORD: kongpass
    volumes:
      - kong-db-data:/var/lib/postgresql/data

  kong-migration:
    image: kong:3.6
    command: kong migrations bootstrap
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-database
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kongpass
    depends_on:
      - kong-database

  kong:
    image: kong:3.6
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-database
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kongpass
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
      KONG_PROXY_ERROR_LOG: /dev/stderr
      KONG_ADMIN_ERROR_LOG: /dev/stderr
      KONG_ADMIN_LISTEN: 0.0.0.0:8001
      KONG_ADMIN_GUI_URL: http://localhost:8002
    ports:
      - "8000:8000"
      - "8001:8001"
      - "8002:8002"
    depends_on:
      - kong-migration

  # ── Monitoring ──
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana-data:/var/lib/grafana
    depends_on:
      - prometheus

  # ── Logging ──
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.12.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ports:
      - "9200:9200"

  kibana:
    image: docker.elastic.co/kibana/kibana:8.12.0
    ports:
      - "5601:5601"
    environment:
      ELASTICSEARCH_HOSTS: http://elasticsearch:9200
    depends_on:
      - elasticsearch

volumes:
  kong-db-data:
  grafana-data:
```

---

## Execution Order

| Order | Phase | Task                                      | Depends On |
|-------|-------|-------------------------------------------|------------|
| 1     | 1     | Create parent POM and project structure   | -          |
| 2     | 1     | Build User Service                        | 1          |
| 3     | 1     | Build Order Service                       | 1          |
| 4     | 1     | Build Product Service                     | 1          |
| 5     | 1     | Test all services standalone              | 2, 3, 4    |
| 6     | 2     | Set up Spring Cloud Gateway               | 5          |
| 7     | 2     | Configure routes and load balancing       | 6          |
| 8     | 2     | Implement RBAC                            | 6          |
| 9     | 2     | Add custom filters                        | 6          |
| 10    | 2     | Test Spring Cloud Gateway end-to-end      | 7, 8, 9    |
| 11    | 3     | Set up Kong with Docker                   | 5          |
| 12    | 3     | Register services and routes              | 11         |
| 13    | 3     | Configure load balancing (upstreams)      | 12         |
| 14    | 3     | Set up RBAC (consumers + ACL)             | 12         |
| 15    | 3     | Test Kong Gateway end-to-end              | 13, 14     |
| 16    | 4     | Set up Prometheus + Grafana               | 10 or 15   |
| 17    | 4     | Set up ELK stack                          | 10 or 15   |
| 18    | 4     | Configure health checks                   | 16         |
| 19    | 5     | Practice Kong features (rate limit, etc.) | 15         |
| 20    | 6     | Full Docker Compose deployment            | All        |

---

## Port Reference

| Service/Tool             | Port  | Purpose                        |
|--------------------------|-------|--------------------------------|
| Spring Cloud Gateway     | 8080  | API Gateway (Spring)           |
| User Service Instance 1  | 8081  | Microservice                   |
| User Service Instance 2  | 8082  | Microservice                   |
| Order Service Instance 1 | 8083  | Microservice                   |
| Order Service Instance 2 | 8084  | Microservice                   |
| Product Service Inst. 1  | 8085  | Microservice                   |
| Product Service Inst. 2  | 8086  | Microservice                   |
| Kong Proxy               | 8000  | API Gateway (Kong)             |
| Kong Admin API           | 8001  | Kong configuration             |
| Kong Manager GUI         | 8002  | Kong web dashboard             |
| Prometheus               | 9090  | Metrics collection             |
| Grafana                  | 3000  | Metrics dashboards             |
| Elasticsearch            | 9200  | Log storage                    |
| Kibana                   | 5601  | Log visualization              |
| PostgreSQL (Kong)        | 5432  | Kong database                  |
