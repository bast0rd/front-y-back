# AndesStay

Sistema de gestión de reservas de alojamiento con arquitectura de microservicios. Autenticación con Microsoft Entra ID, validación de JWT en AWS API Gateway y en el backend, mensajería asíncrona con un clúster RabbitMQ de dos nodos, streaming de eventos con un clúster Apache Kafka (3 ZooKeeper y 3 brokers), persistencia en Oracle Autonomous Database y despliegue en AWS con Docker Compose.

## Arquitectura

```
Navegador (React + MSAL)
        │  HTTPS + Bearer JWT
        ├──────────────► nginx (front estático, EC2 apps)
        │
        ▼
AWS API Gateway (HTTP API)  ── JWT authorizer (Entra ID) ──┐
        │  proxy                                           │ 401 si el token falta o es inválido
        ▼                                                  │
      BFF :8080 (valida JWT otra vez) ◄────────────────────┘
        ├──► catalog :8081
        ├──► reservations :8082 ──► Oracle
        ├──► report :8084       ──► Oracle
        └──► audit :8085        ──► Oracle

reservations ──comandos──► RabbitMQ (2 nodos) ──► notify :8083
reservations ──eventos───► Kafka tópico reservations.events ──► report (report-group)
                                                            └──► audit  (audit-service) ──► audit.timeline
admin-rabbit :8086 ──API de gestión──► RabbitMQ
admin-kafka  :8087 ──AdminClient─────► Kafka
```

| Componente | Puerto | Responsabilidad |
|---|---|---|
| `andesstay-frontend` | 80 / 443 | Interfaz React, login con MSAL, rutas protegidas por rol |
| `bff` | 8080 | Punto de entrada al backend; valida el JWT y reenvía a los microservicios |
| `catalog` | 8081 | Unidades y su disponibilidad |
| `reservations` | 8082 | Lógica de reservas; publica comandos en RabbitMQ y eventos en Kafka |
| `notify` | 8083 | Declara la topología RabbitMQ y consume las colas (email, housekeeping, voucher) |
| `report` | 8084 | Consume eventos de Kafka; expone indicadores (KPIs) y unidades más reservadas |
| `audit` | 8085 | Consume eventos de Kafka, guarda la trazabilidad y publica en `audit.timeline` |
| `admin-rabbit` | 8086 | Administración de colas, exchanges y bindings por API REST |
| `admin-kafka` | 8087 | Consulta y administración de tópicos y consumer groups por API REST |

## Tecnologías

- **Backend:** Java 17, Spring Boot, Spring Security (OAuth2 Resource Server), Spring Data JPA, Spring AMQP, Spring for Apache Kafka.
- **Frontend:** React 19, TypeScript, Vite, Material UI, Axios, `@azure/msal-browser` y `@azure/msal-react`.
- **Identidad:** Microsoft Entra ID (OAuth 2.0 y OpenID Connect, Authorization Code con PKCE).
- **Datos:** Oracle Autonomous Database (conexión con wallet).
- **Mensajería:** RabbitMQ 4 con colas quorum (clúster de 2 nodos).
- **Streaming:** Apache Kafka 3.6 (Confluent 7.6.1), 3 nodos ZooKeeper, 3 brokers y Kafka UI.
- **Infraestructura:** AWS (EC2, API Gateway), Docker y Docker Compose, nginx con TLS.

## Estructura del repositorio

```
andesstay-frontend/   Aplicación React
microservicios/       Microservicios Spring Boot (cada uno con su mvnw)
infra/
  apps/               compose.yml de las aplicaciones, Dockerfiles, nginx.conf, script de despliegue
  mq/                 compose.yml del clúster RabbitMQ y su configuración
  kafka/              compose.yml del clúster Kafka, Kafka UI (compose.ui.yml) y create-topics.sh
```

## Seguridad

**Identidad.** El frontend inicia sesión con MSAL y solicita el scope `access_as_user` de la API. Entra ID emite un JWT firmado que incluye el claim `roles`.

**Defensa en profundidad.** El token se valida en dos capas:

1. **AWS API Gateway** (borde): un JWT authorizer comprueba firma, emisor (`issuer`) y audiencia (`aud`) antes de reenviar la petición. Sin token o con un token inválido responde **401** y la solicitud nunca llega al backend.
2. **Backend** (BFF y cada microservicio): vuelven a validar firma (JWKS de Entra), emisor y audiencia, y aplican la autorización por rol leyendo el claim `roles`.

**Roles de aplicación:** `Admin`, `Operador`, `Cliente`, `Auditor`.

| Recurso | Roles permitidos |
|---|---|
| Crear reservas | Cliente, Operador, Admin |
| Cambiar estado de una reserva | Operador, Admin |
| Consultar reservas | Admin, Operador, Cliente (el Cliente solo ve las suyas) |
| Consultar unidades | Admin, Operador, Cliente, Auditor |
| Crear o editar unidades | Admin |
| Auditoría | Admin, Auditor |
| Reportería | Admin |
| Administración de RabbitMQ y de Kafka | Admin |

Una petición sin token o con token inválido responde **401**. Con token válido pero rol insuficiente responde **403**.

> Las rutas protegidas del frontend solo mejoran la experiencia de usuario. La autorización real se aplica en el Gateway y en el backend.

### AWS API Gateway

API HTTP con una integración HTTP proxy hacia el BFF (`http://<IP_EC2_APPS>:8080/{proxy}`).

| Ruta | Autorizador | Motivo |
|---|---|---|
| `ANY /{proxy+}` | JWT (Entra ID) | Todas las llamadas de negocio exigen token |
| `OPTIONS /{proxy+}` | Ninguno | El preflight de CORS del navegador no lleva token |

Configuración del autorizador JWT:

- **Origen de identidad:** `$request.header.Authorization`
- **Issuer:** `https://login.microsoftonline.com/<TENANT_ID>/v2.0`
- **Audiencia:** el client ID de la aplicación registrada, con y sin el prefijo `api://`.

**CORS** configurado en el Gateway: origen del frontend, métodos `GET, POST, PUT, PATCH, DELETE, OPTIONS`, encabezados `authorization` y `content-type`, sin credenciales (se usa Bearer token, no cookies).

### Microsoft Entra ID (IDaaS)

- Registro de aplicación de tipo "Aplicación de página única" con los URI de redireccionamiento del frontend.
- Roles de aplicación `Admin`, `Operador`, `Cliente` y `Auditor`, asignados a los usuarios del tenant.
- Usuarios de prueba, uno por rol.

## Flujo de una reserva

1. El usuario inicia sesión en Entra ID y el frontend obtiene el token.
2. Crea una reserva: pasa por el Gateway (valida JWT) y el BFF, y se guarda en Oracle con estado `CREADA`.
3. Un Operador o Admin la pasa a `CONFIRMADA`:
   - `reservations` marca la unidad como `OCUPADA` en `catalog`.
   - Publica tres comandos en RabbitMQ (email, housekeeping y voucher), que `notify` consume y confirma (ack).
   - Publica un evento en Kafka (`reservations.events`), que consumen `report` (métricas) y `audit` (trazabilidad).

Estados de una reserva: `CREADA`, `CONFIRMADA`, `CHECKIN_PENDIENTE`, `EN_ESTADIA`, `CHECKOUT`, `CANCELADA`. No se permite hacer check-in si la reserva no está confirmada.

Si RabbitMQ o Kafka no están disponibles, la reserva no se ve afectada: el error se registra y el flujo principal continúa.

## RabbitMQ y Kafka: por qué los dos

| | RabbitMQ | Kafka |
|---|---|---|
| Modelo | Cola de mensajes: se entrega a un consumidor y se elimina al confirmar | Log distribuido: los eventos se conservan según la retención |
| Uso en el proyecto | **Comandos** que alguien debe ejecutar una vez (enviar email, crear ticket, generar voucher) | **Eventos** que varios servicios leen de forma independiente (reportes, auditoría) |
| Reintentos y fallos | Reintentos con backoff y DLQ por cola | Reintentos y tópico `.DLT` por tópico |
| Escalado | Más consumidores sobre la misma cola | Particiones y consumer groups |
| Relectura | No: el mensaje confirmado desaparece | Sí: cada grupo tiene su propio offset |

## RabbitMQ

**Clúster:** dos nodos (`rabbit1` y `rabbit2`) con la misma Erlang cookie y descubrimiento `classic_config`. Consola de administración en los puertos 15672 y 15673.

**Topología** (declarada por `notify` al arrancar):

| Elemento | Detalle |
|---|---|
| Exchanges | `cmd.direct` (direct), `cmd.topic` (topic), `cmd.dead.dlx` (direct, para mensajes muertos) |
| Colas de trabajo | `q.cmd.email`, `q.cmd.housekeeping`, `q.cmd.voucher` |
| Colas DLQ | `q.cmd.email.dlq`, `q.cmd.housekeeping.dlq`, `q.cmd.voucher.dlq` |
| Routing keys (direct) | `email.send`, `housekeeping.ticket`, `voucher.gen` |
| Patrones (topic) | `email.*`, `housekeeping.#`, `voucher.*` |

**Procesamiento de mensajes:**

- Confirmación manual (ack) con `prefetch` de 10.
- Idempotencia: un `eventId` repetido se ignora.
- Error recuperable: hasta 3 intentos con espera creciente (1 s, luego el doble).
- Error no recuperable o intentos agotados: `nack` sin reencolar, el mensaje va a la DLQ y se registra en los logs con `eventId`, `correlationId`, `traceId` y motivo.

**Modo demostración:** si el payload de un mensaje incluye `simulateFailure: true` va directo a la DLQ. Con `simulateTransientFailure: true` reintenta y luego llega a la DLQ.

### API de administración (`admin-rabbit`, solo Admin)

Base: `/api/admin/rabbit`

| Método | Ruta | Acción |
|---|---|---|
| GET | `/queues`, `/queues/{name}` | Listar o consultar colas |
| POST | `/queues` | Crear cola |
| DELETE | `/queues/{name}` | Eliminar cola |
| DELETE | `/queues/{name}/messages` | Vaciar cola |
| GET / POST | `/exchanges` | Listar o crear exchanges |
| DELETE | `/exchanges/{name}` | Eliminar exchange |
| GET / POST | `/bindings` | Listar o crear bindings |
| DELETE | `/bindings?exchange=&queue=&routingKey=` | Eliminar binding |

## Kafka

**Clúster** (`infra/kafka/compose.yml`): 3 nodos ZooKeeper (`zookeeper1`, `zookeeper2`, `zookeeper3`) formando un quórum, y 3 brokers (`kafka1`, `kafka2`, `kafka3`). Cada broker expone dos listeners: `INTERNAL` (puerto 29092, comunicación entre brokers) y `EXTERNAL` (9092, 9093 y 9094, para las aplicaciones). La creación automática de tópicos está desactivada: los tópicos se crean a propósito con `create-topics.sh`.

**Alta disponibilidad:** factor de replicación 3 y `min.insync.replicas=2`. El clúster tolera la caída de un broker y de un nodo ZooKeeper sin perder mensajes ni disponibilidad.

**Tópicos** (3 particiones y factor de replicación 3 en todos):

| Tópico | Productor | Consumidor | Retención |
|---|---|---|---|
| `reservations.events` | `reservations` | `report` (grupo `report-group`) y `audit` (grupo `audit-service`) | 7 días |
| `audit.timeline` | `audit` | — | 30 días |
| `reservations.events.DLT` | recuperador de errores | — | 30 días |
| `audit.timeline.DLT` | recuperador de errores | — | 30 días |

Los dos tópicos de negocio son `reservations.events` y `audit.timeline`. Los `.DLT` reciben los eventos que no se pudieron procesar.

**Conceptos aplicados:**

- **Clave de mensaje:** el `reservationId`. Garantiza que todos los eventos de una misma reserva caen en la misma partición y se procesan en orden.
- **Particiones y consumer groups:** `report` y `audit` leen el mismo tópico con grupos distintos, así que cada uno recibe todos los eventos. Dentro de un grupo, las particiones se reparten entre sus instancias.
- **Offsets y consumer lag:** cada grupo guarda su posición por partición. El lag (eventos pendientes de leer) se observa en Kafka UI, sección Consumers.
- **Resiliencia:** `DefaultErrorHandler` con 3 reintentos separados por 1 s; si se agotan, `DeadLetterPublishingRecoverer` publica el evento en `<tópico>.DLT` conservando la partición.

**Kafka UI:** administración y monitoreo del clúster (brokers, tópicos, mensajes, consumer groups y lag). Se levanta con `compose.ui.yml` y pide usuario y contraseña definidos en el `.env`.

### API de administración (`admin-kafka`, solo Admin)

Base: `/api/admin/kafka`

| Método | Ruta | Acción |
|---|---|---|
| GET | `/topics` | Listar tópicos con sus particiones y réplicas |
| GET | `/consumer-groups` | Listar consumer groups |
| DELETE | `/topics/{name}` | Eliminar un tópico |

## Principios de diseño

- **Seguridad:** JWT validado en el Gateway y en el backend, autorización por rol, credenciales fuera del repositorio.
- **Escalabilidad:** servicios sin estado, consumo en paralelo con particiones de Kafka y consumidores concurrentes sobre las colas de RabbitMQ.
- **Resiliencia:** clústeres replicados, reintentos con backoff, DLQ y DLT, y aislamiento de fallos (la reserva no depende de que el broker esté disponible).
- **Idempotencia:** cada mensaje lleva un `eventId`; los consumidores de RabbitMQ descartan duplicados.
- **Reproducibilidad:** toda la infraestructura se levanta con Docker Compose y variables de entorno (`.env.example` en cada carpeta).

## Configuración

Las credenciales no se versionan. Se entregan por variables de entorno.

**`infra/apps/.env`** (copiar desde `.env.example`):

| Variable | Descripción |
|---|---|
| `DB_PASSWORD` | Contraseña de Oracle |
| `RABBIT_ADDRESSES` | Nodos RabbitMQ, separados por coma |
| `RABBIT_MGMT_URL` | URL de la API de gestión de RabbitMQ |
| `RABBIT_USER`, `RABBIT_PASS`, `RABBIT_VHOST` | Credenciales y virtual host |
| `RABBIT_QUORUM` | `true` para colas quorum (requiere clúster) |
| `KAFKA_BOOTSTRAP_SERVERS` | Brokers de Kafka, separados por coma (puertos 9092, 9093 y 9094) |
| `APP_KAFKA_ENABLED` | `true` para activar la publicación y el consumo de eventos |

**`infra/mq/.env`** (copiar desde `.env.example`): `RABBIT_USER`, `RABBIT_PASS`, `RABBITMQ_ERLANG_COOKIE`.

**`infra/kafka/.env`** (copiar desde `.env.example`): `KAFKA_HOST` (IP privada de la instancia de Kafka, la que anuncian los brokers), `KAFKA_UI_USER` y `KAFKA_UI_PASSWORD`.

**Otros archivos que no se suben al repositorio:**

- `infra/apps/wallet/`: wallet de Oracle (se monta en solo lectura en los contenedores).
- `infra/apps/certs/`: `cert.pem` y `key.pem` para HTTPS.

**Frontend** (`andesstay-frontend/.env`, desde `.env.example`): `VITE_AZURE_CLIENT_ID`, `VITE_AZURE_TENANT_ID`, `VITE_BFF_URL` (URL del API Gateway).

## Ejecución local

**Requisitos:** Java 17, Node.js, acceso a la base Oracle (wallet), un RabbitMQ y un Kafka disponibles.

**Backend** (PowerShell, desde `microservicios/`):

```powershell
$env:DB_PASSWORD = "..."
./prender_todos.ps1
```

Lanza cada microservicio en su propia ventana con `./mvnw spring-boot:run`.

**Frontend:**

```bash
cd andesstay-frontend
cp .env.example .env   # completar los valores
npm install
npm run dev
```

## Despliegue en AWS

Se usan tres instancias EC2 (aplicaciones, RabbitMQ y Kafka) más AWS API Gateway como punto de entrada.

**Clúster RabbitMQ** (instancia de mensajería):

```bash
cd infra/mq
cp .env.example .env   # completar credenciales
docker compose up -d
```

**Clúster Kafka** (instancia de Kafka):

```bash
cd infra/kafka
cp .env.example .env   # completar KAFKA_HOST y credenciales de Kafka UI
docker compose up -d                      # 3 ZooKeeper + 3 brokers + creación de tópicos
docker compose -f compose.ui.yml up -d    # Kafka UI en el puerto 8090
docker compose ps
```

Verificación del quórum de ZooKeeper y de los brokers:

```bash
for i in 1 2 3; do docker logs zookeeper$i 2>&1 | grep -E "LEADING|FOLLOWING" | tail -1; done
docker exec kafka1 zookeeper-shell zookeeper1:2181 ls /brokers/ids    # [1, 2, 3]
```

Para reiniciar el clúster desde cero (borra tópicos y mensajes): `docker compose down -v`.

**Aplicaciones** (instancia de aplicaciones):

1. En la máquina local, ejecutar `infra/apps/preparar-despliegue.ps1`. Empaqueta los microservicios, compila el frontend y deja todo listo en `infra/apps/`.
2. Copiar la carpeta a la instancia (por ejemplo con `scp`) junto con `wallet/`, `certs/` y el `.env`.
3. En la instancia:

```bash
cd ~/apps
docker compose --profile kafka up -d --build
docker compose ps
```

El perfil `kafka` incluye `admin-kafka`. Los contenedores tienen política `restart: unless-stopped`. nginx redirige el puerto 80 a HTTPS y reenvía `/api/` al BFF.

**API Gateway:** crear una API HTTP, una integración HTTP proxy hacia el BFF, las rutas `ANY /{proxy+}` (con el autorizador JWT) y `OPTIONS /{proxy+}` (sin autorizador), configurar CORS y desplegar la etapa.

## Autores

Proyecto académico, Evaluación Final Transversal. Bastian Rojas.
