# AndesStay

Sistema de gestión de reservas de alojamiento con arquitectura de microservicios. Autenticación con Microsoft Entra ID, mensajería asíncrona con un clúster RabbitMQ de dos nodos, persistencia en Oracle Autonomous Database y despliegue en AWS con Docker Compose.

## Arquitectura

```
Navegador (React + MSAL)
        │  HTTPS + Bearer JWT
        ▼
 nginx (front estático + proxy /api/)
        │
        ▼
      BFF :8080 ──► catalog :8081
        │      ├──► reservations :8082 ──► Oracle
        │      ├──► report :8084         ──► Oracle
        │      └──► audit :8085          ──► Oracle
        │
 reservations ──publica──► RabbitMQ (2 nodos) ──consume──► notify :8083
 admin-rabbit :8086 ──API de gestión──► RabbitMQ
```

| Componente | Puerto | Responsabilidad |
|---|---|---|
| `andesstay-frontend` | 80 / 443 | Interfaz React, login con MSAL, rutas protegidas por rol |
| `bff` | 8080 | Punto de entrada único; valida el JWT y reenvía a los microservicios |
| `catalog` | 8081 | Unidades y su disponibilidad |
| `reservations` | 8082 | Lógica de reservas y publicación de mensajes en RabbitMQ |
| `notify` | 8083 | Declara la topología RabbitMQ y consume las colas (email, housekeeping, voucher) |
| `report` | 8084 | Indicadores (KPIs) y unidades más reservadas |
| `audit` | 8085 | Trazabilidad de cambios en reservas |
| `admin-rabbit` | 8086 | Administración de colas, exchanges y bindings por API REST |

## Tecnologías

- **Backend:** Java 17, Spring Boot, Spring Security (OAuth2 Resource Server), Spring Data JPA, Spring AMQP.
- **Frontend:** React 19, TypeScript, Vite, Material UI, Axios, `@azure/msal-browser` y `@azure/msal-react`.
- **Identidad:** Microsoft Entra ID (OAuth 2.0 y OpenID Connect, Authorization Code con PKCE).
- **Datos:** Oracle Autonomous Database (conexión con wallet).
- **Mensajería:** RabbitMQ 4 con colas quorum.
- **Infraestructura:** AWS (EC2), Docker y Docker Compose, nginx con TLS.

## Estructura del repositorio

```
andesstay-frontend/   Aplicación React
microservicios/       Microservicios Spring Boot (cada uno con su mvnw)
infra/
  apps/               compose.yml de las aplicaciones, Dockerfiles, nginx.conf, script de despliegue
  mq/                 compose.yml del clúster RabbitMQ y su configuración
```

## Seguridad

**Identidad.** El frontend inicia sesión con MSAL y solicita el scope `access_as_user` de la API. Entra ID emite un JWT firmado que incluye el claim `roles`.

**Validación.** El BFF y cada microservicio validan el token: firma (JWKS de Entra), emisor y audiencia. Los roles se leen del claim `roles`.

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
| Administración de RabbitMQ | Admin |

Una petición sin token o con token inválido responde **401**. Con token válido pero rol insuficiente responde **403**.

> Las rutas protegidas del frontend solo mejoran la experiencia de usuario. La autorización real se aplica en el backend.

## Flujo de una reserva

1. El usuario inicia sesión en Entra ID y el frontend obtiene el token.
2. Crea una reserva: se guarda en Oracle con estado `CREADA`.
3. Un Operador o Admin la pasa a `CONFIRMADA`:
   - `reservations` marca la unidad como `OCUPADA` en `catalog`.
   - Publica tres mensajes en RabbitMQ (email, housekeeping y voucher).
4. `notify` consume los mensajes y los confirma (ack) al procesarlos.

Estados de una reserva: `CREADA`, `CONFIRMADA`, `CHECKIN_PENDIENTE`, `EN_ESTADIA`, `CHECKOUT`, `CANCELADA`. No se permite hacer check-in si la reserva no está confirmada.

Si RabbitMQ no está disponible, la reserva no se ve afectada: el error se registra y el flujo principal continúa.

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

**`infra/mq/.env`** (copiar desde `.env.example`): `RABBIT_USER`, `RABBIT_PASS`, `RABBITMQ_ERLANG_COOKIE`.

**Otros archivos que no se suben al repositorio:**

- `infra/apps/wallet/`: wallet de Oracle (se monta en solo lectura en los contenedores).
- `infra/apps/certs/`: `cert.pem` y `key.pem` para HTTPS.

**Frontend** (`andesstay-frontend/.env`, desde `.env.example`): `VITE_AZURE_CLIENT_ID`, `VITE_AZURE_TENANT_ID`, `VITE_BFF_URL`.

## Ejecución local

**Requisitos:** Java 17, Node.js, acceso a la base Oracle (wallet) y un RabbitMQ disponible.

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

Se usan dos instancias EC2: una para las aplicaciones y otra para el clúster RabbitMQ.

**Clúster RabbitMQ** (instancia de mensajería):

```bash
cd infra/mq
cp .env.example .env   # completar credenciales
docker compose up -d
```

**Aplicaciones** (instancia de aplicaciones):

1. En la máquina local, ejecutar `infra/apps/preparar-despliegue.ps1`. Empaqueta los microservicios, compila el frontend y deja todo listo en `infra/apps/`.
2. Copiar la carpeta a la instancia (por ejemplo con `scp`) junto con `wallet/`, `certs/` y el `.env`.
3. En la instancia:

```bash
cd ~/apps
docker compose up -d --build
docker compose ps
```

Los contenedores tienen política `restart: unless-stopped`. nginx redirige el puerto 80 a HTTPS y reenvía `/api/` al BFF.

## Autores

Proyecto académico, Evaluación Final Transversal. Bastian rojas.
