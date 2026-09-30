# Migración a Microservicios (Strangler Pattern)

> Taller 02 · Arquitectura de Software 2026 · Grupo 4 — MeetU2
>
> **Módulo estrangulado: Pagos** → microservicio **Flask** servido en
> `/api/v2/pagos`, detrás de **Nginx**, orquestado con **Docker Compose**.

---

## 1. Contexto

MeetU2 nació como un **monolito modular** en Django: un proyecto con un módulo
por contexto acotado (`identidad`, `catalogo`, `reservas`, `notificaciones`,
`pagos`, `social`) y arquitectura hexagonal dentro de cada uno. Esa
organización es justo la que hace viable el **Strangler Pattern**: cada
contexto ya se comunica con los demás a través de *puertos*, así que podemos
sacar uno del proceso de Django y reemplazar su adaptador por una llamada HTTP
sin reescribir el resto.

El patrón consiste en poner una **fachada** (Nginx) delante del sistema
legado y desviar, ruta por ruta, el tráfico hacia servicios nuevos. El
monolito se va "estrangulando" hasta que ya no queda nada que migrar, sin
un *big-bang rewrite* y sin que los clientes cambien de URL.

---

## 2. Matriz de decisión

No todo debe ser un microservicio. Evaluamos los seis contextos del sistema con
los tres criterios del taller más dos complementarios. Escala 1 (bajo) – 5
(alto). Para **Acoplamiento**, un valor alto significa *mucho* acoplamiento
(malo para extraer), por eso puntúa en contra.

| Criterio | Peso | Pregunta que responde |
|---|:-:|---|
| **Frecuencia de cambio** | 25 % | ¿Requiere despliegues frecuentes e independientes? |
| **Consumo de recursos** | 25 % | ¿Es pesado o lento, al punto de bloquear el monolito? |
| **Acoplamiento a la BD** | 25 % *(inverso)* | ¿Cuántas tablas/FK de otros contextos toca? |
| Aislamiento de fallos / riesgo | 15 % | ¿Una falla aquí (o de un tercero) debería tumbar todo? |
| Requisitos de seguridad/cumplimiento | 10 % | ¿Maneja datos sensibles que conviene aislar (PCI)? |

Puntaje = 0.25·Cambio + 0.25·Recursos + 0.25·(6 − Acoplamiento) + 0.15·Riesgo + 0.10·Seguridad

| Módulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento BD | Aislamiento de fallos | Seguridad | **Puntaje** | Decisión |
|---|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Identidad (usuarios, organizadores) | 2 · Baja | 1 · Baja | 4 · Alto (todos lo referencian) | 2 | 3 | 1.85 | Mantener en Django |
| Catálogo (experiencias, cupos) | 3 · Media | 2 · Media | 5 · Muy alto (inventario ↔ reservas, transacción compartida) | 2 | 1 | 1.90 | Mantener en Django |
| Reservas (núcleo transaccional) | 3 · Media | 2 · Media | 5 · Muy alto (bloquea cupo en la misma transacción) | 3 | 2 | 2.15 | Mantener en Django |
| Notificaciones (correo/push) | 2 · Baja | 3 · Media | 1 · Nulo (no tiene tablas) | 3 | 1 | 3.05 | Candidato futuro (asíncrono) |
| Social (reseñas) | 2 · Baja | 1 · Baja | 3 · Medio (depende de CHECK_IN) | 1 | 1 | 1.75 | Mantener (aún no implementado) |
| **Pagos (cobro, reembolso, liquidación)** | **5 · Alta** | **4 · Alta** | **1 · Bajo** (solo UUID de la reserva) | **5** | **5** | **4.75** | **Estrangular (Flask)** |

### Justificación de la elección

1. **Consumo de recursos y bloqueo del monolito.** Cobrar implica llamadas de
   red a una pasarela externa (Wompi/PSE/Nequi) con latencias de segundos y
   *timeouts*. En Django esas llamadas ocupan un worker de gunicorn por pago;
   en un pico (p. ej. apertura de cupos de un evento popular) los workers se
   agotan y **todo** el sitio (catálogo, registro, check‑in) deja de responder.
   Aislado, el cuello de botella queda confinado a su propio proceso y se
   escala horizontalmente sin tocar el monolito.
2. **Frecuencia de cambio alta.** Pasarelas nuevas, medios de pago, reglas de
   comisión y conciliación cambian por motivos comerciales y regulatorios, no
   por el producto. Un servicio propio se despliega sin redeplegar Django.
3. **Acoplamiento mínimo con la base de datos.** Pagos no necesita ninguna
   tabla ajena: solo el **UUID** de la reserva, su monto y su estado. Esa
   información se obtiene por la API pública del monolito, así que la
   extracción no rompe ninguna `ForeignKey` (la entidad `Reserva` ya
   referenciaba otros contextos solo por ID).
4. **Aislamiento de fallos y seguridad.** Una pasarela caída no debe tumbar el
   catálogo, y los datos de cobro (tokens, referencias de la pasarela) deben
   vivir en un perímetro reducido y auditable (principio de alcance PCI‑DSS).
5. **Era el siguiente paso natural.** El contexto Pagos estaba *previsto* pero
   vacío en la Entrega 1 (`apps/pagos/`). Implementarlo directamente como
   microservicio evita escribir código en el monolito que luego habría que
   migrar: es la variante del Strangler que **construye lo nuevo afuera**.

**¿Por qué no los demás?** Catálogo y Reservas comparten una transacción
(bloquear cupo + crear reserva) que hoy es atómica gracias a la base de datos
común; separarlos exigiría una saga distribuida con alto costo y poco
beneficio. Identidad es referenciada por todos. Notificaciones es buen
candidato, pero su extracción natural es asíncrona (cola de mensajes), fuera
del alcance del taller.

---

## 3. Nueva arquitectura

```mermaid
flowchart LR
    U([Navegador / cliente]) -->|:8080| N[Nginx<br/>fachada Strangler]

    subgraph docker-compose
        N -->|"/api/v1/*  ·  /  ·  /admin"| D[Django monolito<br/>gunicorn :8000]
        N -->|"/api/v2/pagos*"| F[Flask pagos<br/>gunicorn :5000]
        N -.->|"/static/*"| S[(volumen static)]

        F -->|"HTTP · ACL<br/>GET reserva / POST confirmacion"| D
        D -->|"HTTP · verificar referencia<br/>GET /api/v2/pagos/referencias/:ref"| F

        D --> DB1[(PostgreSQL<br/>BD meetu2)]
        F --> DB2[(PostgreSQL<br/>BD meetu2_pagos)]
        F --> P{{Pasarela<br/>fake / wompi sandbox}}
    end
```

| Servicio (compose) | Imagen | Responsabilidad |
|---|---|---|
| `nginx` | `nginx:1.27-alpine` | Único punto de entrada, bifurca por URL, sirve estáticos |
| `django` | `Dockerfile` (raíz) | Monolito legado: identidad, catálogo, reservas, front |
| `pagos` | `services/pagos/Dockerfile` | Microservicio nuevo: cobro, reembolso, liquidación |
| `db` | `postgres:17-alpine` | Un servidor, **una base de datos por servicio** |

### Flujo de pago (secuencia)

```mermaid
sequenceDiagram
    autonumber
    actor A as Asistente
    participant N as Nginx
    participant F as Flask (pagos)
    participant G as Pasarela
    participant D as Django (reservas)

    A->>N: POST /api/v2/pagos {id_reserva, medio_pago}
    N->>F: proxy_pass flask_pagos
    F->>D: GET /api/v1/reservas/reservas/{id}
    D-->>F: monto, comisión, estado PENDIENTE_PAGO
    F->>G: cobrar(referencia, monto, token)
    G-->>F: aprobado
    F->>F: guardar Pago APROBADO (BD meetu2_pagos)
    F->>D: POST /api/v1/reservas/reservas/{id}/confirmacion {referencia_pago}
    D->>F: GET /api/v2/pagos/referencias/{ref}
    F-->>D: APROBADO · misma reserva · mismo monto
    D-->>F: 200 CONFIRMADA
    F-->>A: 201 {estado: APROBADO, reserva_confirmada: true}

    Note over F,D: Si Django responde 409 (p. ej. la reserva expiró<br/>mientras se cobraba) Flask compensa con un reembolso total (saga).
```

---

## 4. Cómo se logró la separación técnica

### 4.1 Microservicio Flask (`services/pagos/`)

```
services/pagos/
├── Dockerfile               imagen independiente (python:3.14-slim + gunicorn)
├── requirements.txt         Flask · SQLAlchemy · psycopg · requests · gunicorn
├── wsgi.py                  punto de entrada
├── pagos_service/
│   ├── __init__.py          create_app(): Application Factory / Composition Root
│   ├── api.py               Blueprint /api/v2/pagos (solo HTTP ⇄ casos de uso)
│   ├── services.py          ProcesarPago, ReembolsarPago, Liquidación, Consultas
│   ├── domain.py            Pago, EstadoPago, PoliticaPago, CalculadoraLiquidacion
│   ├── gateways.py          PasarelaPort + FakeGateway / WompiSandbox + Factory
│   ├── repository.py        SQLAlchemy Core, BD propia (database-per-service)
│   ├── reservas_client.py   Anti-Corruption Layer hacia la API de Django
│   ├── errors.py            jerarquía de errores de negocio
│   └── errors_http.py       manejadores → JSON estructurado 400/402/404/409/500/503
└── tests/                   37 pruebas (dominio + API) sin Django corriendo
```

Se mantuvo la **misma arquitectura hexagonal** del monolito (dominio puro,
servicios con dependencias inyectadas, adaptadores en el borde), así el equipo
no cambia de modelo mental al pasar de Django a Flask.

**API REST (JSON nativo):**

| Método y ruta | Descripción | Éxito | Errores |
|---|---|:-:|---|
| `GET /api/v2/pagos/salud` | Estado del servicio | 200 | — |
| `POST /api/v2/pagos` | Cobra una reserva y la confirma en Django | 201 | 400, 402, 404, 409, 503 |
| `GET /api/v2/pagos?id_reserva=&id_usuario=&id_organizador=` | Lista pagos | 200 | 400 |
| `GET /api/v2/pagos/{id}` | Detalle | 200 | 400, 404 |
| `GET /api/v2/pagos/referencias/{ref}` | Verifica un comprobante (lo usa Django) | 200 | 404 |
| `POST /api/v2/pagos/reembolsos` | Reembolsa según la política de cancelación de Django | 200 | 404, 409 |
| `GET /api/v2/pagos/organizadores/{id}/liquidacion` | Neto a desembolsar al organizador | 200 | 400 |

**Resiliencia — errores estructurados.** Todo error, incluso uno no previsto,
sale con el **mismo contrato que el monolito**, de modo que el front no
distingue quién respondió:

```json
{ "error": { "codigo": "pago_rechazado", "mensaje": "Tarjeta rechazada por el emisor",
             "detalle": { "id_pago": "…", "referencia": "PAG-7K2M…" } } }
```

| Situación | Status | `codigo` |
|---|:-:|---|
| Cuerpo no JSON / campo faltante / UUID inválido / medio no soportado | 400 | `json_invalido`, `datos_pago_invalidos`, `medio_pago_invalido` |
| Pasarela declina | 402 | `pago_rechazado` |
| Reserva o pago inexistente, ruta inexistente | 404 | `reserva_no_encontrada`, `pago_no_encontrado`, `not_found` |
| Pago duplicado, reserva no pagable, sin derecho a reembolso | 409 | `pago_duplicado`, `reserva_no_pagable`, `sin_reembolso` |
| Excepción inesperada (sin filtrar la traza) | 500 | `error_interno` |
| Django no responde (timeout/conexión) | 503 | `servicio_no_disponible` |

### 4.2 Cambios en el monolito (la "costura")

| Archivo | Cambio |
|---|---|
| `apps/reservas/application/ports.py` | Nuevo puerto `VerificadorPagoPort` |
| `apps/reservas/infrastructure/adapters.py` | `HttpVerificadorPago`: consulta `/api/v2/pagos/referencias/{ref}` y exige `APROBADO`, misma reserva y mismo monto |
| `apps/reservas/application/services.py` | `ConfirmarReservaService` recibe el verificador (opcional) → `409 pago_no_verificado` |
| `apps/reservas/container.py` | Inyecta el verificador solo si `PAGOS_SERVICE_URL` está definido (**feature toggle**) |
| `config/settings.py` | `apps.pagos` sale de `LOCAL_APPS`; PostgreSQL por variables de entorno |
| `apps/frontend/…` | `api.js` distingue `/api/v1` y `/api/v2`; "Mis reservas" paga y reembolsa vía Flask; el panel del organizador muestra la liquidación |

Con el toggle **apagado** (desarrollo con `runserver`) el monolito se comporta
exactamente como en la Entrega 1; con el toggle **encendido** (compose) ya no
acepta referencias inventadas: la única forma de confirmar una reserva es
pagarla en el microservicio. Esto permite hacer *rollback* de la migración
cambiando una variable de entorno.

### 4.3 Datos: *database-per-service*

* Django usa la base `meetu2`; Flask usa `meetu2_pagos` (creada por
  `docker/postgres/01-crear-bd-pagos.sql`). Comparten servidor por economía
  del taller, **no** esquema.
* No hay tablas compartidas ni llaves foráneas cruzadas: `pagos_pago.id_reserva`
  es un UUID lógico.
* Cada servicio es la **fuente de verdad** de lo suyo: Django decide el monto,
  el estado y el porcentaje de reembolso; Flask decide si el dinero se movió.

### 4.4 Orquestación del tráfico (`nginx/nginx.conf`)

```nginx
upstream django_monolito { server django:8000; }
upstream flask_pagos     { server pagos:5000;  }

server {
    listen 80;

    # Microservicio nuevo (Flask) — ruta estrangulada
    location /api/v2/pagos {
        add_header X-Servido-Por "flask-pagos" always;
        proxy_pass http://flask_pagos;
    }

    # Cualquier otra ruta v2 aún no existe
    location /api/v2/ { return 404 '{"error": {"codigo": "ruta_no_migrada", …}}'; }

    # Monolito legado (Django)
    location /api/v1/ { proxy_pass http://django_monolito; }
    location /static/ { alias /var/www/static/; }
    location /        { proxy_pass http://django_monolito; }

    # Backend caído -> JSON, no la página HTML de Nginx
    error_page 502 504 = @backend_caido;
}
```

La cabecera `X-Servido-Por` sirve como evidencia de la bifurcación:

```bash
curl -si http://localhost:8080/api/v1/catalogo/experiencias | grep X-Servido-Por
# X-Servido-Por: django-monolito
curl -si http://localhost:8080/api/v2/pagos/salud          | grep X-Servido-Por
# X-Servido-Por: flask-pagos
```

### 4.5 Contenedorización (`docker-compose.yml`)

```yaml
services:
  db:      # postgres:17-alpine, crea meetu2 y meetu2_pagos
  django:  # build: .               -> gunicorn config.wsgi      (PAGOS_SERVICE_URL=http://pagos:5000)
  pagos:   # build: ./services/pagos -> gunicorn wsgi:app        (MONOLITO_URL=http://django:8000)
  nginx:   # nginx:1.27-alpine, publica 8080:80, depende de django y pagos healthy
```

Cada servicio tiene *healthcheck*; Nginx solo arranca cuando ambos backends
responden.

---

## 5. Cómo ejecutarlo y verificarlo

```bash
docker compose up --build          # primera vez: migra y carga datos demo
# Front:          http://localhost:8080/
# API legada:     http://localhost:8080/api/v1/catalogo/experiencias
# Microservicio:  http://localhost:8080/api/v2/pagos/salud
```

Recorrido de demostración:

1. **Descubrir** → iniciar sesión con `andres@meetu2.co` y reservar un cupo.
2. **Mis reservas** → elegir medio de pago y *Resultado simulado*:
   * "Rechazado por el emisor" → `402 pago_rechazado` (servido por Flask).
   * "Aprobado" → `201`, la reserva pasa a `CONFIRMADA` en Django.
3. Intentar confirmar por la ruta legada con una referencia inventada:
   ```bash
   curl -X POST http://localhost:8080/api/v1/reservas/reservas/<id>/confirmacion \
        -H 'Content-Type: application/json' -d '{"referencia_pago":"TX-FAKE"}'
   # 409 {"error": {"codigo": "pago_no_verificado", ...}}
   ```
4. **Cancelar** con más de 24 h de antelación → Django calcula el porcentaje y
   Flask ejecuta el reembolso (`REEMBOLSO_PARCIAL` / `REEMBOLSADO`).
5. **Soy organizador** (`laura@meetu2.co`) → tarjeta *Liquidación* con el neto
   a desembolsar (cobrado − comisión − reembolsos).

Pruebas:

```bash
pytest                              # monolito: 117 pruebas
cd services/pagos && pytest         # microservicio: 37 pruebas
```

---

## 6. Impacto esperado en el sistema

| Dimensión | Antes (monolito) | Después (Strangler) |
|---|---|---|
| **Disponibilidad** | Una pasarela lenta agota los workers de Django y cae todo el sitio | La latencia de la pasarela solo consume workers de `pagos`; catálogo y check‑in siguen respondiendo |
| **Escalabilidad** | Se escala todo el monolito para absorber picos de cobro | `docker compose up --scale pagos=3` escala solo el cuello de botella |
| **Despliegue** | Cambiar de pasarela = redeplegar Django | Pagos se versiona y despliega de forma independiente |
| **Integridad** | Referencia de pago opaca: cualquiera podía confirmar sin pagar | Django verifica cada referencia contra el microservicio (`409 pago_no_verificado`) |
| **Seguridad** | Datos de cobro mezclados con el resto | Perímetro reducido: solo `pagos` y su BD tocan datos de la pasarela |
| **Contrato con el cliente** | — | Sin cambios: mismo formato de error, Nginx como único origen (sin CORS) |

**Costos asumidos (trade‑offs):**

* **Latencia de red** adicional (Flask ⇄ Django, ~ms en la red de Docker).
* **Consistencia eventual**: si Django no responde tras un cobro aprobado, el
  pago queda `APROBADO` con `reserva_confirmada=false` y responde `503`; se
  requiere conciliación. Si Django *rechaza* la confirmación, Flask compensa
  con reembolso total (saga por compensación).
* **Más piezas que operar** (4 contenedores, 2 bases de datos, observabilidad
  distribuida).

### Próximos pasos del estrangulamiento

1. Outbox + cola (RabbitMQ) para confirmar reservas de forma asíncrona y
   eliminar el `503` por indisponibilidad.
2. Extraer **Notificaciones** como consumidor de eventos (`pago_aprobado`,
   `reserva_confirmada`).
3. Autenticación entre servicios (token de servicio / mTLS) en las llamadas
   internas.
4. Retirar definitivamente el esqueleto `apps/pagos/` del repositorio.
