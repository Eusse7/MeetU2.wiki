# Arquitectura del Sistema — Entregable No. 2

**MeetU2 — Sistema de Experiencias y Conexiones Locales**

| | |
|---|---|
| **Proyecto de curso** | Arquitectura de Software 2026-II |
| **Docente** | Prof. Nicolás Ramírez Vélez |
| **Estudiantes** | Yesid Hurtado, Jhon Pulgarín, Andrés Eusse |

---

## 1. Visión general de la arquitectura

La arquitectura de **MeetU2** evolucionó hacia un **ecosistema distribuido de microservicios** con *Database-per-Service* y comunicación asíncrona. Está orquestada con **Docker Compose** y preparada para desplegarse en **AWS Academy (EC2)**.

Se cumple con creces el **Bono de Excelencia Arquitectónica (>70 % migrado)**: 4 de los 5 dominios de negocio centrales operan como microservicios autónomos.

```mermaid
flowchart TD
    subgraph AWS_EC2["Instancia EC2 (AWS Academy)"]
        Client["Cliente Web / Navegador"] -->|HTTP:80 / 8080| Gateway["API Gateway (Nginx)"]

        Gateway -->|/api/v2/pagos/*| MS_Pagos["MS Pagos (Flask:5000)"]
        Gateway -->|/api/v2/social/*| MS_Social["MS Social (Flask:5001)"]
        Gateway -->|/api/v2/notificaciones/*| MS_Notif["MS Notificaciones (Flask:5002)"]
        Gateway -->|/api/v2/catalogo/*| MS_Cat["MS Catálogo (Flask:5003)"]
        Gateway -->|/, /api/v1/*, /static/| Monolith["Monolito Core (Django:8000)"]

        subgraph Data_Storage["Almacenamiento persistente (Database-per-Service)"]
            DB_Django[("PostgreSQL: meetu2")]
            DB_Pagos[("PostgreSQL: meetu2_pagos")]
            DB_Social[("PostgreSQL: meetu2_social")]
            DB_Notif[("PostgreSQL: meetu2_notificaciones")]
            DB_Cat[("PostgreSQL: meetu2_catalogo")]
        end

        subgraph Async_Broker["Eventos y comunicación asíncrona"]
            Redis[("Message Broker (Redis 7)")]
            Celery["Worker asíncrono (Celery)"]
        end

        Monolith --> DB_Django
        MS_Pagos --> DB_Pagos
        MS_Social --> DB_Social
        MS_Notif --> DB_Notif
        MS_Cat --> DB_Cat

        MS_Pagos -.->|ACL HTTP| Monolith
        MS_Social -.->|ACL HTTP| Monolith

        Monolith -->|Encolar tareas / eventos| Redis
        Redis --> Celery
        Celery -->|Actualizar auditoría / estado| DB_Django
    end

    subgraph External_Services["Servicios externos y red de aliados"]
        OpenMeteo["API externa de clima (Open-Meteo REST)"]
        AlliedTeam["Servicio del equipo aliado (REST JSON)"]
    end

    Monolith -->|Adapter: ClimaPort| OpenMeteo
    Monolith -->|Adapter: ServicioAliadoPort| AlliedTeam
    AlliedTeam -.->|Servicio a proveer: /api/v1/integracion/experiencias-publicas/| Monolith
```

---

## 2. Cumplimiento del Bono de Excelencia Arquitectónica

El entregable estipula:

> *"Aquellos equipos que logren llevar su arquitectura más allá del requerimiento mínimo y migren **más del 70 % de sus servicios y lógica de negocio** a microservicios funcionales e independientes, quedarán automáticamente eximidos de presentar el Parcial 02 de la asignatura."*

### 2.1. Matriz de dominios y estado de migración

| Dominio de negocio | Tipo de servicio | Base de datos | Ruta en el gateway | Estado |
|---|---|---|---|---|
| **Pagos** | Microservicio Flask (`services/pagos/`) | `meetu2_pagos` | `/api/v2/pagos/` | **Migrado (100 %)** |
| **Social** (reseñas y reputación) | Microservicio Flask (`services/social/`) | `meetu2_social` | `/api/v2/social/` | **Migrado (100 %)** |
| **Notificaciones** (multicanal) | Microservicio Flask (`services/notificaciones/`) | `meetu2_notificaciones` | `/api/v2/notificaciones/` | **Migrado (100 %)** |
| **Catálogo** (experiencias, taxonomía, sedes) | Microservicio Flask (`services/catalogo/`) | `meetu2_catalogo` | `/api/v2/catalogo/` | **Migrado (100 %)** |
| **Reservas e Identidad** | Monolito core Django (`apps/identidad`, `apps/reservas`) | `meetu2` | `/api/v1/` | **Core orquestador** |

> **Resultado: 80 % de migración (4 de 5 dominios).** Cada microservicio tiene su propia base de datos, modelos SQLAlchemy, suite de pruebas unitarias y de integración, y rutas v2 enrutadas por Nginx.

---

## 3. Cumplimiento de requerimientos técnicos

### 3.1. Despliegue e infraestructura (Docker Compose + Message Broker)

Contenedores orquestados:

| # | Contenedor | Función |
|---|---|---|
| 1 | `nginx` | Reverse proxy / API Gateway frontal (puertos 80 y 8080) |
| 2 | `django` | Monolito core (Identidad, Reservas, Integraciones, Frontend) |
| 3 | `pagos` | Microservicio Flask de dispersión y pasarelas de pago (`meetu2_pagos`) |
| 4 | `social` | Microservicio Flask de reseñas, calificaciones y reputación (`meetu2_social`) |
| 5 | `notificaciones` | Microservicio Flask de despacho multicanal (`meetu2_notificaciones`) |
| 6 | `catalogo` | Microservicio Flask de inventario, sedes y catálogo (`meetu2_catalogo`) |
| 7 | `db` | PostgreSQL 17 con 5 bases de datos dedicadas |
| 8 | `redis` | Message Broker en memoria (Redis 7) para encolado asíncrono |
| 9 | `celery` | Worker distribuido para procesamiento en segundo plano |

### 3.2. Patrón Estrangulador (Strangler Fig) y Anti-Corruption Layer

Nginx actúa como fachada unificada del sistema:

| Ruta | Destino |
|---|---|
| `/api/v2/pagos/*` | `http://pagos:5000` |
| `/api/v2/social/*` | `http://social:5001` |
| `/api/v2/notificaciones/*` | `http://notificaciones:5002` |
| `/api/v2/catalogo/*` | `http://catalogo:5003` |
| `/api/v1/*`, `/` | `http://django:8000` |
| `/static/*` | Volumen estático compartido servido directamente por Nginx |

**Anti-Corruption Layer (ACL):** los microservicios consultan las reglas del monolito por HTTP interno, con *timeouts* controlados y *fallbacks* en caso de desconexión.

### 3.3. Integración y patrones estructurales

#### A. Servicio a proveer

- **Endpoint:** `GET /api/v1/integracion/experiencias-publicas/`
- **Propósito:** expone un contrato JSON estándar con el catálogo de experiencias públicas (ubicaciones, fechas, precios y cupos disponibles) para que las plataformas aliadas consuman nuestros planes.

#### B. Servicio a consumir

- **Endpoint:** `GET /api/v1/integracion/aliados/planes/`
- **Patrón:** `ServicioAliadoPort` (puerto abstracto) → `HttpServicioAliadoAdapter` (consumidor HTTP), con delegación a `FallbackServicioAliadoAdapter` (contingencia resiliente).
- **Variable de entorno:** `SERVICIO_ALIADO_URL`.
- **Resiliencia:** si el servicio del equipo aliado no responde o está en mantenimiento, la plataforma activa el *fallback* sin lanzar excepciones no controladas.

#### C. API de terceros mediante patrón Adapter (inversión de dependencias)

- **Endpoint:** `GET /api/v1/integracion/clima/?ciudad=Medellin`
- **API consumida:** Open-Meteo REST (`https://api.open-meteo.com/v1/forecast`).
- **Diseño:**
  - `ClimaPort`: interfaz del dominio.
  - `OpenMeteoClimaAdapter`: consulta en vivo; traduce los códigos meteorológicos internacionales WMO a texto legible y recomendaciones.
  - `SimuladoClimaAdapter`: adaptador *sandbox* para pruebas unitarias sin dependencia de red.

### 3.4. Comunicación asíncrona e internacionalización (i18n)

#### A. Eventos y Message Broker (Redis / Celery)

- **Notificaciones asíncronas:** `enviar_notificacion_asincrona` encola correos y alertas en Redis, evitando bloqueos en las peticiones HTTP del usuario.
- **Reportes en segundo plano:**
  1. `POST /api/v1/integracion/reportes/asincrono/` encola la tarea `generar_reporte_sistema_async`.
  2. El cliente recibe un `task_id`.
  3. El estado se consulta en `GET /api/v1/integracion/reportes/asincrono/<task_id>/`.

#### B. Internacionalización bilingüe (gettext)

- Soporte completo para **español (`es`)** e **inglés (`en`)**.
- Catálogos de mensajes en `locale/es/LC_MESSAGES/django.po` y `locale/en/LC_MESSAGES/django.po`, compilados a binarios `.mo`.
- Selector de idioma en el encabezado (`ES | EN`), respaldado por el endpoint estándar `/i18n/setlang/` y `LocaleMiddleware`.

---

## 4. Guía de despliegue en AWS Academy (EC2)

### Paso 1: Crear la instancia EC2

1. Iniciar sesión en la consola de **AWS Academy** y entrar a **EC2**.
2. Seleccionar **Launch Instance** con la siguiente configuración:

| Parámetro | Valor |
|---|---|
| **Nombre** | `MeetU2-Server` |
| **AMI** | Ubuntu Server 24.04 LTS (HVM), SSD Volume Type |
| **Tipo de instancia** | `t2.medium` o `t3.medium` (recomendado para Django, Flask, Postgres, Redis y Celery sin saturar la RAM). Si solo hay `t2.micro`, habilitar 2 GB de swap |
| **Par de llaves** | Crear o seleccionar un `.pem` (p. ej. `meetu2-key.pem`) |

3. **Grupo de seguridad** (*Security Group*):

| Protocolo | Puerto | Origen |
|---|---|---|
| SSH | 22 | Tu IP |
| HTTP | 80 | `0.0.0.0/0` |
| Custom TCP | 8080 | `0.0.0.0/0` |
| HTTPS | 443 | `0.0.0.0/0` |

### Paso 2: Asignar una IP elástica

1. En el menú izquierdo de EC2, ir a **Network & Security → Elastic IPs**.
2. Clic en **Allocate Elastic IP address** y confirmar.
3. Seleccionar la IP asignada → **Actions → Associate Elastic IP address**.
4. Elegir la instancia `MeetU2-Server` y confirmar.
5. **Anotar la IP elástica:** será la URL pública del sistema para la entrega y la sustentación.

### Paso 3: Conexión SSH y preparación del servidor

Desde la terminal local (PowerShell o Git Bash):

```bash
chmod 400 meetu2-key.pem
ssh -i meetu2-key.pem ubuntu@<TU_IP_ELASTICA>
```

Ya dentro de la máquina virtual:

```bash
# 1. Actualizar el sistema
sudo apt update && sudo apt upgrade -y

# 2. Instalar Docker y Docker Compose
sudo apt install -y docker.io docker-compose git

# 3. Dar permisos de Docker al usuario ubuntu
sudo usermod -aG docker ubuntu
newgrp docker

# 4. Habilitar memoria swap (vital en instancias micro/pequeñas)
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### Paso 4: Clonar el repositorio y configurar variables

```bash
# 1. Clonar el repositorio
git clone https://github.com/Eusse7/MeetU2.git
cd MeetU2

# 2. Configurar variables de entorno
cat << 'EOF' > .env
POSTGRES_USER=meetu2
POSTGRES_PASSWORD=meetu2_prod_secret_pass
DJANGO_SECRET_KEY=clave_super_secreta_produccion_meetu2_2026
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,django,<TU_IP_ELASTICA>
DJANGO_CSRF_TRUSTED_ORIGINS=http://<TU_IP_ELASTICA>:8080,http://<TU_IP_ELASTICA>
PAGOS_V2_HABILITADO=True
CANAL_NOTIFICACION=asincrono
CELERY_BROKER_URL=redis://redis:6379/0
CELERY_RESULT_BACKEND=redis://redis:6379/0
SERVICIO_ALIADO_URL=
CLIMA_PROVIDER=open_meteo
EOF
```

> **Nota de seguridad:** los valores de `POSTGRES_PASSWORD` y `DJANGO_SECRET_KEY` son de ejemplo. En un entorno real deben reemplazarse por secretos propios y el archivo `.env` no debe subirse al repositorio.

### Paso 5: Despliegue con Docker Compose

```bash
# 1. Construir y levantar todos los contenedores en segundo plano
docker compose up -d --build

# 2. Poblar la base de datos con el escenario de demostración
docker compose exec django python manage.py seed_demo --limpiar

# 3. Compilar los catálogos de traducción bilingües
docker compose exec django python manage.py compile_translations

# 4. Verificar el estado de los servicios
docker compose ps
```

### Paso 6: Verificación en vivo

Abrir `http://<TU_IP_ELASTICA>:8080/` y verificar:

| Componente | Qué verificar |
|---|---|
| Catálogo bilingüe | Carga con el selector `ES \| EN` |
| Pronóstico del clima | Widget con Open-Meteo vía Adapter |
| Red de aliados | `/api/v1/integracion/aliados/planes/` |
| MS Pagos | `/api/v2/pagos/salud` (flujo de reservas y pagos) |
| MS Social | `/api/v2/social/salud` |
| MS Notificaciones | `/api/v2/notificaciones/salud` |
| MS Catálogo | `/api/v2/catalogo/salud` |
| Reportes asíncronos | Generación desde el panel de organizador con Celery y Redis |

---

## 5. Matriz de cobertura de pruebas automatizadas

El ecosistema cuenta con **218 pruebas automatizadas**, ejecutadas de forma aislada para cada componente.

| Componente | Framework | Comando | Pruebas | Estado |
|---|---|---|---:|---|
| **Monolito Django Core** | `pytest` + `pytest-django` | `pytest` | 167 | 100 % pasando |
| **Microservicio Pagos** | `pytest` (Flask / SQLAlchemy) | `pytest services/pagos` | 37 | 100 % pasando |
| **Microservicio Social** | `pytest` (Flask / SQLAlchemy) | `pytest services/social` | 6 | 100 % pasando |
| **Microservicio Notificaciones** | `pytest` (Flask / SQLAlchemy) | `pytest services/notificaciones` | 4 | 100 % pasando |
| **Microservicio Catálogo** | `pytest` (Flask / SQLAlchemy) | `pytest services/catalogo` | 4 | 100 % pasando |
| **Total ecosistema** | | | **218** | **100 % pasando** |