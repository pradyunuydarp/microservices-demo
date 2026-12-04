# Recording the two demo videos

Two videos, about 12 to 15 minutes each, in the chapter order of Chris Richardson's *Microservices Patterns*.
Video 1 is the design (chapters 1 to 3 and 8). Video 2 makes it production-ready (chapters 9 to 12).
The lecture puts Securing before Testing; the videos follow the book, so Testing comes first.

## Before you record (both videos)

**Start the system.** The first time takes a few minutes; after that about 1 minute.

```bash
./mvnw -q package -DskipTests && docker compose up -d --build --wait
```

- Expect: it returns when every container is `Healthy` (about 1 minute after the jars are built).

**Reset between takes.** Empty databases, fresh circuit breakers, new signing keys.

```bash
docker compose down -v
docker compose up -d --build --wait
```

- Then run the setup block below again: the old token no longer works.

**Have open**

- The Microservices deck in present mode. Its slide numbers are not the lecture's numbers in [SLIDES.md](SLIDES.md).
- A terminal at about 22 pt, in the repo root, running bash (on macOS, type `bash` first).
- A second terminal for logs (video 1, segment 5).
- The IDE with the repo. Each segment says which file and lines to open.
- A browser for video 2: github.com/pradyunuydarp/microservices-demo/actions and the repo's Packages.

**Setup block.** Run it off camera in the recording terminal, after every start or reset.

- It puts a token in `$TOKEN`, registers customer 1, and defines `order` (2 x Masala Dosa + 1 x Filter Coffee).
- `canteen-app` / `canteen-app-secret` is a dev-only client from auth-service's `application.yml`, not a real secret.

```bash
TOKEN=$(curl -s -u canteen-app:canteen-app-secret -d grant_type=client_credentials \
  -d "scope=orders customers" http://localhost:8080/oauth2/token \
  | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p')
echo "token: ${#TOKEN} characters"
curl -s -X POST http://localhost:8080/api/customers -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"name": "Asha", "email": "asha@campus.edu"}'; echo
order() {
  curl -s -w '\n%{http_code} in %{time_total}s\n' -X POST http://localhost:8080/api/orders \
    -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
    -d '{"customerId": 1, "items": [{"menuItemId": 1, "quantity": 2}, {"menuItemId": 3, "quantity": 1}]}'
}
```

- Expect: `token: 692 characters` (about 690) and `{"id":1,"name":"Asha","email":"asha@campus.edu"}`.

---

## Video 1: Designing the architecture

Goal: show how the canteen was split into services, how they talk, and what each choice costs.

| # | Segment | Book | Deck slide | Time |
|---|---|---|---|---|
| 0 | Hook: one order | - | 1 | 0:45 |
| 1 | Escaping the monolith | ch. 1 | 2 | 1:30 |
| 2 | Decompose by business capability | ch. 2 | 3-4 | 2:00 |
| 3 | Database per service | ch. 1 | 5 | 1:30 |
| 4 | REST between services | ch. 3 | 6 | 2:00 |
| 5 | Timeouts and circuit breaker | ch. 3 | 8 | 3:00 |
| 6 | Service discovery | ch. 3 | 3 | 0:30 |
| 7 | API gateway | ch. 8 | 6 | 1:30 |
| | Wrap-up | | 3 | 0:30 |
| | **Total** | | | **about 13 min** |

### 0. Hook: one order through the gateway (slide 1)

**Say**
- A campus canteen, built as five small services. Watch one order go through.
- The order enters at port 8080, the gateway. order-service asks customer-service and menu-service, then saves it.
- This is the *Microservice architecture* pattern. This video: why it is split like this.
- Cost: one click now crosses four services; any of them can fail (segment 5).

**Show**

```bash
curl -i -X POST http://localhost:8080/api/orders -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"customerId": 1, "items": [{"menuItemId": 1, "quantity": 2}, {"menuItemId": 3, "quantity": 1}]}'
```

**Expect**
- `HTTP/1.1 201 Created` and `Location: http://localhost:8080/api/orders/1` (the gateway, not the container).
- Body: Masala Dosa `"lineTotal":120.00`, Filter Coffee `"lineTotal":20.00`, then `"total":140.00`.

### 1. Escaping the monolith (ch. 1, slide 2)

**Say**
- The book starts with the *Monolithic architecture* pattern: one app, one jar, one database, one deploy. Fine while small.
- It grows into "monolithic hell": slow builds, every change redeploys everything, you cannot scale only the busy part, one stack forever.
- The *Microservice architecture* pattern: services you build, deploy and scale on their own.
- Slide 2: what we gain here: loose coupling, CI/CD per service, one module per team, own stack.
- Cost: it is now a distributed system. Calls fail, data is spread out, 8 containers to run instead of 1.

**Show**: slide 2 only, no terminal.

### 2. Decompose by business capability (ch. 2, slides 3-4)

**Say**
- *Decompose by business capability*: what the canteen does. A menu, customers, orders: one service each. (The other option in the book: *Decompose by subdomain*.)
- Each service is its own Maven module, so its own jar and image.
- Each one is a bounded context. To menu-service a menu item is an entity you edit; to order-service it is a snapshot in an order line.
- `OrderLine` copies name and price at order time. Old orders keep the price you paid; order-service never asks about the past.
- Cost: data is copied, and a wrong boundary is expensive to move later.

**Show**

```bash
ls -d */
grep -n -A6 '<modules>' pom.xml
```

- Open side by side: `menu-service/src/main/java/com/example/canteen/menu/domain/MenuItem.java` lines 11-30 and
  `order-service/src/main/java/com/example/canteen/order/domain/OrderLine.java` lines 8-18.

**Expect**
- Folders: `api-gateway/ auth-service/ customer-service/ docs/ menu-service/ order-service/ scripts/`.
- Five `<module>` lines: menu-service, customer-service, order-service, auth-service, api-gateway.

### 3. Database per service (ch. 1, slide 5)

**Say**
- *Database per service*: each service's data is private. Others get it only through the service's API.
- Three PostgreSQL containers, each with its own user. None publishes a port.
- `Order.customerId` is a plain number, not a foreign key: the customer table is in another database.
- order-db holds its own copy of name and price (the snapshot from segment 2).
- Cost: no joins or foreign keys across services. Changing data in two services needs a saga (ch. 4); a query across them needs API composition (ch. 7).

**Show**

```bash
docker compose ps --format 'table {{.Service}}\t{{.Status}}\t{{.Ports}}'
docker compose exec menu-db psql -U menu -d menu -c '\dt'
docker compose exec order-db psql -U orders -d orders -c '\dt'
docker compose exec order-db psql -U orders -d orders -c 'select * from menu_item'
docker compose exec order-db psql -U orders -d orders -c 'select * from order_lines'
```

- Open `docker-compose.yml` lines 133-134 and `order-service/src/main/java/com/example/canteen/order/domain/Order.java` lines 20-33.

**Expect**
- 8 rows, all `(healthy)`. The three `-db` rows show only `5432/tcp`; the five services show `0.0.0.0:...->.../tcp`.
- menu-db: one table, `menu_item`. order-db: `order_lines` and `orders`, owner `orders`.
- `ERROR:  relation "menu_item" does not exist`.
- `1 | 1 | Masala Dosa | 60.00 | 2 | 0` and `1 | 3 | Filter Coffee | 20.00 | 1 | 1`.

### 4. REST between services (ch. 3, slide 6)

**Say**
- *Remote procedure invocation*, here REST: synchronous HTTP and JSON with Spring's `RestClient`.
- order-service is the only caller: "does customer 1 exist?", then "give me items 1 and 3".
- One batch call, `GET /menu?ids=1,3`, not one call per item. REST makes "several things in one request" awkward; a batch read fixes it.
- Each client reads only the fields it needs, in its own small DTO.
- Cost: synchronous calls tie availability together. If menu-service is down, nobody can order.

**Show**

```bash
order
curl -s "http://localhost:8081/menu?ids=1,3" -H "Accept: application/json"; echo
```

- Open `order-service/src/main/java/com/example/canteen/order/client/MenuClient.java` lines 28-41.

**Expect**
- Body ends `"total":140.00}`, then `201 in 0.067332s` (about 0.07 s).
- The exact answer order-service gets (8081 is menu-service's debug port):
  `[{"id":1,"name":"Masala Dosa","price":60.00,"available":true},{"id":3,"name":"Filter Coffee","price":20.00,"available":true}]`.

### 5. Timeouts and circuit breaker (ch. 3, slide 8)

**Say**
- Any remote call can fail. The book's answer: network timeouts and the *Circuit breaker* pattern.
- Timeouts: 1 s to connect, 2 s to read. Without them a dead service holds our threads for minutes.
- The breaker judges the last 5 calls. At 50 % failures it opens: for 10 s it does not call at all and answers 503 at once.
- Then HALF_OPEN: 2 trial calls. If they work, it is CLOSED again.
- Cost: orders still fail while menu-service is down, only faster. The numbers need tuning, and the gateway has no fallback (`/api/menu` gives a plain 500).

**Show.** In the second terminal:

```bash
docker compose logs -f order-service | grep "Circuit breaker"
```

In the main terminal, one line at a time:

```bash
docker compose stop menu-service
order
for i in 1 2 3 4; do order; done
curl -s http://localhost:8083/actuator/circuitbreakers | grep -o '"menu-service":{[^}]*}'; echo
docker compose start --wait menu-service
curl -s http://localhost:8083/actuator/circuitbreakers | grep -o '"menu-service":{[^}]*}'; echo
order; order
curl -s http://localhost:8083/actuator/circuitbreakers | grep -o '"menu-service":{[^}]*}'; echo
```

- Open `order-service/src/main/java/com/example/canteen/order/client/RestClientConfig.java` lines 25-34
  and `order-service/src/main/resources/application.yml` lines 28-44.

**Expect**
- First `order`: `"detail":"menu-service is unavailable (call failed or timed out)"`, `503 in 1.053523s` (about 1 s: the connect timeout).
- Loop: two more 503s in about 1 s, then `circuit breaker is open, call not attempted` in about 0.03 s.
  It opens after 3 failures because the last 5 calls include the 2 good orders from segments 0 and 4 (3 of 5 = 60 %).
- Second terminal: `Circuit breaker 'menu-service': CLOSED -> OPEN`.
- Breaker: `"failedCalls":3,"failureRate":"60.0%",...,"state":"OPEN"`.
- `start --wait`: `Container microservices-demo-menu-service-1 Healthy` after about 10 to 20 s.
- Breaker: `"state":"HALF_OPEN"` (it moves there by itself 10 s after opening; log `OPEN -> HALF_OPEN`).
- `order; order`: `201` twice. Log `HALF_OPEN -> CLOSED`; breaker `"state":"CLOSED"`.

### 6. Service discovery (ch. 3, slide 3)

**Say**
- No registry here: the platform does discovery. Docker's DNS turns `menu-service` into the container's address
  (the book's *3rd party registration* and *Server-side discovery*, provided by the deployment platform).
- Cost: the names only work inside Docker's network (or Kubernetes, which does the same).

**Show**

```bash
grep -n SERVICE_URL docker-compose.yml
docker compose exec order-service getent hosts menu-service
```

**Expect**
- `98:      MENU_SERVICE_URL: http://menu-service:8081` (and the gateway's four URLs on lines 23-26).
- `172.18.0.6        menu-service  menu-service` (your address will differ).

### 7. API gateway (ch. 8, slide 6)

**Say**
- *API gateway*: one entry point for every client. It routes by path and strips `/api`.
- `GET /api/menu?ids=1,3` becomes `GET http://menu-service:8081/menu?ids=1,3`. Clients never learn where services live.
- Edge work lives here too: it checks every token (video 2).
- Only port 8080 is the front door. 8081-8083 and 8090 are open for class debugging only.
- Cost: one more service to build and keep running; every request takes an extra hop; if it is down, everything is.

**Show**

```bash
curl -s http://localhost:8080/actuator/gateway/routes | grep -oE 'Paths: \[[^]]*\]|"uri":"[^"]*"' | paste - -
curl -s "http://localhost:8080/api/menu?ids=1,3"; echo
grep -n -A1 'ports:' docker-compose.yml
```

- Open `api-gateway/src/main/resources/application.yml` lines 13-39.

**Expect**
- Four routes: `Paths: [/api/menu/**]  "uri":"http://menu-service:8081"`, then customers (8082), orders (8083), `/oauth2/token` (auth-service 8090).
- The same two menu items as in segment 4.
- `"8080:8080" # the only port real clients need`; the other four say `# debug only`.

### Wrap-up (slide 3)

- We split the canteen by business capability, gave each service its own database, and connected them with REST through one gateway.
- Every choice had a cost, and the circuit breaker showed one. Next video: test it, secure it, check it, ship it.

---

## Video 2: Making it production-ready

Goal: show how the same system is tested, secured, health-checked and shipped.

| # | Segment | Book | Deck slide | Time |
|---|---|---|---|---|
| 1 | Test pyramid | ch. 9 | 9 | 2:30 |
| 2 | Contract, component, integration, end-to-end tests | ch. 10 | 10 | 4:00 |
| 3 | Security at the edge | ch. 11 | 7 | 3:00 |
| 4 | Health checks | ch. 11 | - | 1:30 |
| 5 | Deploying | ch. 12 | 11 | 2:30 |
| | Wrap-up | | 13 | 0:30 |
| | **Total** | | | **about 14 min** |

Run the setup block first (it gives `$TOKEN` and customer 1 for segment 3).

### 1. Test pyramid (ch. 9, slide 9)

**Say**
- The test pyramid: many small fast tests at the bottom, a few big slow ones at the top.
- One command runs them all, no running stack needed: 75 tests in about a minute. Use `verify`, not `test`: the contract stubs are built in `package`.
- A unit test: `OrderServiceTest` checks the order rules with the other services mocked. No Spring, no HTTP, milliseconds.
- It even checks the batch call: `verify(menuClient).findItems(Set.of(1L, 3L))`.
- Cost: unit tests cannot see the network between services. Those bugs need the tests in segment 2.

**Show**

```bash
./mvnw verify
```

- Or only the totals: `./mvnw -B verify | grep -E 'Tests run:.*Skipped: [0-9]+$|BUILD|Total time'`
- While it runs, open `order-service/src/test/java/com/example/canteen/order/OrderServiceTest.java` lines 33-62.

**Expect**
- `Tests run: 10`, `12`, `22`, `6`, `25` (menu, customer, order, auth, gateway: 75), all `Failures: 0, Errors: 0, Skipped: 0`.
- `BUILD SUCCESS`, `Total time:  01:01 min` (about 1 min). One test starts PostgreSQL in Docker.

### 2. Contract, component, integration and end-to-end tests (ch. 10, slide 10)

**Say**
- *Consumer-driven contract test*: order-service wrote down what it sends and needs, in `findItemsByIds.yml`.
  That one file becomes a test menu-service must pass, and a stub for order-service's *Consumer-side contract test*.
- *Service component test*: `DownstreamCallsTest` runs all of order-service against a fake menu- and customer-service that can fail or be slow.
- Integration test: `CustomerRepositoryPostgresTest` against a real PostgreSQL. End-to-end: `scripts/smoke.sh` through the gateway.
- A real bug it caught: the contract said `Accept: application/json`, order-service sent `Accept: */*`, the stub answered 404 "Request was not matched". The fix was one line per client: `.accept(MediaType.APPLICATION_JSON)`.
- Cost: contracts must be kept current and shared (here one Maven build; in a company, a repository). End-to-end tests are slow and do not say where it broke.

**Show: break it live**

1. Open `menu-service/src/test/resources/contracts/order-service/findItemsByIds.yml` lines 6-26.
2. In the IDE, line 21: change `price: 60.00` to `amount: 60.00`. Save. Then:

```bash
git diff
./mvnw verify -pl order-service -am
```

3. Restore it and prove it is green again:

```bash
git checkout -- menu-service/src/test/resources/contracts/order-service/findItemsByIds.yml
git status --short
./mvnw verify -pl order-service -am
```

**Expect**
- `git diff`: `-      price: 60.00` / `+      amount: 60.00`.
- After about 15 s: `Order_serviceTest.validate_findItemsByIds:39 ... doesn't match the JSON path [$[*][?(@.['amount'] == 60.0)]]`.
- `menu-service ... FAILURE`, `customer-service ... SKIPPED`, `order-service ... SKIPPED`, `BUILD FAILURE`.
  Point at it: the provider's own build fails, and order-service never gets a broken stub.
- After the restore: `git status --short` prints nothing; the build ends `BUILD SUCCESS` (tests 10, 12, 22) after about 50 s.

### 3. Security at the edge (ch. 11, slide 7)

**Say**
- *Access token*: auth-service (an OAuth 2.0 authorization server) signs a JWT. The gateway checks signature, issuer, expiry and scope before any service sees the call.
- 401 means "who are you?". 403 means "I know you, but you may not": the app's token has no `menu.write` scope.
- The token is only encoded, so anyone can read it. Nobody can change it without breaking the signature.
- All the rules are a few lines in the gateway's `SecurityConfig`.
- Cost: only the edge checks (perimeter security). The debug port 8083 takes an order with no token at all. Zero trust would make every service check.

**Show**

```bash
curl -i -X POST http://localhost:8080/api/orders
cut -d. -f2 <<<"$TOKEN" | tr '_-' '/+' | base64 -d 2>/dev/null; echo
curl -i -X POST http://localhost:8080/api/menu -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"name": "Idli", "price": 30.00, "available": true}'
ADMIN_TOKEN=$(curl -s -u canteen-admin:canteen-admin-secret -d grant_type=client_credentials \
  -d "scope=menu.write" http://localhost:8080/oauth2/token \
  | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p')
curl -i -X POST http://localhost:8080/api/menu -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" -d '{"name": "Idli", "price": 30.00, "available": true}'
curl -i -X DELETE http://localhost:8080/api/menu/7 -H "Authorization: Bearer $ADMIN_TOKEN"
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://localhost:8083/orders \
  -H "Content-Type: application/json" -d '{"customerId": 1, "items": [{"menuItemId": 3, "quantity": 1}]}'
```

- Open `api-gateway/src/main/java/com/example/canteen/gateway/SecurityConfig.java` lines 22-39.

**Expect**
- `HTTP/1.1 401 Unauthorized` with `WWW-Authenticate: Bearer`.
- `{"sub":"canteen-app","aud":"canteen-app",...,"scope":["orders","customers"],"iss":"http://auth-service:8090",...}`.
- `HTTP/1.1 403 Forbidden` with `WWW-Authenticate: Bearer error="insufficient_scope", ...`.
- `HTTP/1.1 201 Created`, `Location: http://localhost:8080/api/menu/7`, `{"id":7,"name":"Idli","price":30.00,"available":true}`.
- `HTTP/1.1 204 No Content`. (If the Location said another id, delete that one.)
- `201`: the order went in through the debug port, past every check.

### 4. Health checks (ch. 11, no slide)

**Say**
- *Health check API*: every service answers `GET /actuator/health` (Spring Boot Actuator), including its database.
- Compose calls it every 5 s, shows `(healthy)`, and starts the gateway only when all four services are healthy.
- Kubernetes would call the same endpoint for its liveness and readiness probes.
- Missing, plainly: no *Distributed tracing* (nothing ties one order's calls together), no *Log aggregation* (five separate logs), no *Application metrics* (`/actuator/metrics` is not even exposed).
- Cost: "UP" only says the service is alive, not that it is fast or right. Without tracing, logs and metrics you debug by hand.

**Show**

```bash
curl -s http://localhost:8083/actuator/health; echo
curl -s http://localhost:8083/actuator/health/readiness; echo
docker compose ps --format 'table {{.Service}}\t{{.Status}}'
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8083/actuator/metrics
```

- Open `docker-compose.yml` lines 32-46 (the gateway's `depends_on` and `healthcheck`).

**Expect**
- `"db":{"details":{"database":"PostgreSQL","validationQuery":"isValid()"},"status":"UP"}`, ending in `"status":"UP"}`.
- `{"status":"UP"}`.
- 8 rows, all `(healthy)`.
- `404`.

### 5. Deploying (ch. 12, slide 11)

**Say**
- The book's four deployment patterns:
  - *Language-specific packaging format*: copy the jar to a server with a JDK. Simple, but the service is tied to that machine.
  - *Deploy a service as a VM*: one VM image per service. Well isolated, but gigabytes and minutes to start.
  - *Deploy a service as a container*: used here. One image per service, starts in seconds, runs anywhere with Docker.
  - *Serverless deployment*: upload functions; the platform runs them. No servers to manage, but cold starts and no state.
- One Dockerfile per service: a Java runtime image, the jar, a non-root user.
- CI on every push to main: test, smoke, publish. Publish pushes 5 images to ghcr.io, tagged with the commit sha and `latest`.
- Deploying one service alone: rebuild and replace only menu-service; the rest keep running.
- Cost: container bloat. 8 containers on one machine, images of 350 to 415 MB. More services and machines need an orchestrator such as Kubernetes.

**Show**

```bash
docker image ls --filter reference='microservices-demo-*' --format 'table {{.Repository}}\t{{.Size}}'
docker compose up -d --build --no-deps --force-recreate --wait menu-service
docker compose ps --format 'table {{.Service}}\t{{.Status}}'
```

- Open `menu-service/Dockerfile` lines 1-13 and `.github/workflows/ci.yml` lines 51-82 (the `publish` job).
- Browser: github.com/pradyunuydarp/microservices-demo/actions, the latest `CI` run on `main`.
  Then the repo page, Packages (right side), and one image: `ghcr.io/pradyunuydarp/microservices-demo/menu-service`.

**Expect**
- 5 images, from `microservices-demo-auth-service 349MB` to `microservices-demo-order-service 415MB`.
- `Container microservices-demo-menu-service-1 Recreated`, then `Healthy` after about 10 to 25 s.
- `menu-service  Up 10 seconds (healthy)`; every other row still says `Up ... minutes`.
- Actions: three green jobs: "Unit, component, integration and contract tests" (about 1 min),
  "End-to-end smoke test with Docker Compose" (about 1.5 min), "Push images to GitHub Container Registry" (about 1 min).
- Packages: five images, each tagged `latest` and with the full commit sha.

### Wrap-up (slide 13)

- Tests at every level, contracts that fail the provider's build, tokens checked at the edge, health checks, one image per service shipped by CI.
- Not done yet: tracing, central logs, metrics, TLS, zero trust and Kubernetes. Those are the next steps.

---

## If something goes wrong

- **`401` for a call that worked before**: the token expired (1 hour) or auth-service restarted (a reset). Run the setup block again.
- **Setup block prints `"status":409,"title":"Email already registered"`**: customer 1 already exists. Carry on.
- **The breaker opens after a different number of failures**: it judges the last 5 calls, good ones included. Still 503 after the restart? A trial call ran before menu-service was healthy; wait 10 s and `order` again.
- **`ConsumerContractTest` fails with "Failed to load ApplicationContext"**: you ran `./mvnw test`. Use `verify`, and keep ports 18081-18082 free.
  After the contract demo `git status --short` must print nothing; if not, `git checkout -- menu-service`.
- **`port is already allocated` or a container is `unhealthy`**: stop whatever uses 8080-8083 or 8090; read `docker compose logs <service>`.
