# Wiki Técnica - Arquitectura MeetU2

## 1. Justificación de la Estructura de Carpetas

La arquitectura de MeetU2 sigue un modelo de **Monolito Modular** estructurado en **Contextos Acotados (Bounded Contexts)**. La razón principal de esta decisión es alinear el diseño del software con las fronteras del negocio, asegurando alta cohesión interna y bajo acoplamiento externo, preparándonos para una futura migración a microservicios si la escalabilidad lo exige.

Dentro de cada contexto (ej. `catalogo`, `reservas`, `identidad`), se implementa una **Arquitectura Hexagonal (Puertos y Adaptadores)** / **Clean Architecture** estructurada de la siguiente manera:

*   **`domain/` (Capa de Dominio):** Contiene la lógica de negocio pura, entidades (`models.py`), excepciones, políticas de negocio (ej. `PoliticaAforo`) y enums. No depende de ningún otro módulo externo ni framework. Aquí viven las reglas fundamentales que nunca cambian a menos que cambie el negocio.
*   **`application/` (Capa de Aplicación):** Contiene los casos de uso (ej. `services.py`), DTOs, Builders y las interfaces de los puertos (`ports.py`). Orquesta el flujo de negocio pero delega los detalles técnicos a la infraestructura.
*   **`infrastructure/` (Capa de Infraestructura):** Contiene las implementaciones concretas de los puertos: repositorios que hablan con la base de datos de Django, adaptadores de notificaciones o adaptadores que cruzan contextos de manera segura.
*   **`api/` (Capa de Presentación):** Contiene los endpoints HTTP (Views) y Serializadores de Django Rest Framework (DRF). Su única responsabilidad es recibir peticiones, mapearlas a DTOs, entregarlas a la Capa de Aplicación, y devolver la respuesta con el código HTTP correspondiente. No hay rastro de lógica de negocio en esta capa (prohibición de "Fat Views").

**Ventaja:** Esta estricta segregación respeta el Principio de Responsabilidad Única (SRP) de SOLID y nos permite cambiar el ORM, la interfaz de presentación o el canal de notificaciones (vía Factories) sin tocar ni una línea del código de negocio central.

### La estructura elegida

```
MeetU2/
├── config/                    # Configuración del proyecto (settings, urls, wsgi)
├── apps/
│   ├── shared/                # Núcleo compartido (kernel)
│   ├── identidad/             # Contexto acotado: personas y reputación
│   ├── catalogo/              # Contexto acotado: qué se ofrece, dónde y con qué aforo
│   ├── reservas/              # Contexto acotado: cupos comprometidos y asistencia
│   ├── notificaciones/        # Módulo de soporte (sin dominio propio)
│   ├── pagos/  social/        # Contextos previstos para la Entrega 2
│   └── frontend/              # Capa de presentación web (consume la API)
├── docs/wiki/                 # Esta documentación
├── conftest.py  pytest.ini    # Configuración de pruebas
└── manage.py  requirements.txt
```

**Eje vertical — un paquete por contexto acotado.** Los tres módulos de negocio
salen directamente del *Strangler Test* de la Actividad 1: Identidad/Social,
Experiencias y Transaccional. Cada uno es autocontenido: sus entidades, reglas,
casos de uso, persistencia, endpoints y pruebas viven juntos.

**Eje horizontal — arquitectura hexagonal dentro de cada contexto.**

```
apps/reservas/
├── domain/              # El negocio. No importa Django salvo models.Model
│   ├── models.py        #   entidades: estructura e integridad de datos
│   ├── enums.py         #   vocabulario cerrado (estados)
│   ├── policies.py      #   REGLAS: montos, reembolsos, transiciones, ventanas
│   └── exceptions.py    #   errores de negocio con su código HTTP
├── application/         # Los casos de uso
│   ├── ports.py         #   interfaces de lo que el caso de uso necesita
│   ├── dtos.py          #   contratos de entrada/salida, inmutables
│   └── services.py      #   orquestación: un caso de uso, una clase
├── infrastructure/      # Los detalles reemplazables
│   ├── repositories.py  #   implementación de los puertos con el ORM
│   └── adapters.py      #   traducción hacia otros contextos
├── api/                 # La entrega HTTP
│   ├── serializers.py   #   validación de forma y formato de salida
│   ├── views.py         #   APIView: validar → delegar → responder
│   └── urls.py
├── container.py         # Composition Root: qué implementación recibe cada servicio
└── tests/
```


---

## 2. Diagrama de Secuencia: Funcionalidad Más Compleja

La funcionalidad más compleja del sistema es el **Caso de Uso de Solicitar Reserva** (`SolicitarReservaService`), ya que coordina tres contextos diferentes (Identidad, Catálogo, Reservas), maneja control de concurrencia y transaccionalidad (Unit of Work), e interactúa con un servicio externo (Notificador).

A continuación se muestra el diagrama de secuencia para este flujo:

```mermaid
sequenceDiagram
    actor Cliente
    participant Vista as APIView (Reservas)
    participant Servicio as SolicitarReservaService
    participant PerfilPort as PerfilUsuarioPort
    participant CatalogoPort as CatalogoPort
    participant Politicas as Políticas de Dominio
    participant UoW as UnitOfWork (BD)
    participant ReservaRepo as ReservaRepository
    participant Notificador as NotificadorPort (Factory)

    Cliente->>Vista: POST /api/reservas (dto)
    Vista->>Servicio: ejecutar(dto)
    
    Servicio->>PerfilPort: obtener(id_usuario)
    PerfilPort-->>Servicio: Usuario
    
    Servicio->>CatalogoPort: obtener_experiencia(id_experiencia)
    CatalogoPort-->>Servicio: Experiencia
    
    Servicio->>Politicas: validar_cantidad() / calcular_total()
    Politicas-->>Servicio: Montos validados
    
    Servicio->>UoW: Iniciar Transacción (with)
    activate UoW
    
    Servicio->>CatalogoPort: bloquear_cupo(id_experiencia, cantidad)
    Note right of CatalogoPort: Valida aforo atomícamente
    
    Servicio->>ReservaRepo: guardar(reserva)
    ReservaRepo-->>Servicio: Reserva (estado: PENDIENTE_PAGO)
    
    UoW-->>Servicio: Commit exitoso
    deactivate UoW
    
    Note right of Servicio: El evento se envía fuera de la transacción para no fallar el negocio si falla el envío.
    Servicio->>Notificador: reserva_creada(reserva, usuario, experiencia)
    Notificador-->>Servicio: OK
    
    Servicio-->>Vista: Reserva
    Vista-->>Cliente: 201 Created (JSON Reserva)
```

**Justificación del diseño en este caso:**
El descuento de cupos en el `Catalogo` y la creación de la `Reserva` ocurren dentro del mismo `UnitOfWork` atómico. Si por alguna razón la reserva no se puede guardar, el bloqueo del cupo se revierte automáticamente (rollback). Por otro lado, la notificación se envía a través del `NotificadorPort` resuelto mediante el `NotificadorFactory` **fuera** del bloque transaccional, asegurando que un fallo en el servidor de correo o push no deje a la base de datos inconsistente.

---

## 3. Visión de Escalabilidad: Preparación para un API Gateway

El sistema está arquitectónicamente listo para escalar y ser expuesto a través de un **API Gateway** y migrar progresivamente a microservicios, apoyado en las siguientes decisiones:

1. **Ausencia de dependencias cruzadas de base de datos:** Como se observa en los modelos de dominio, las entidades de diferentes contextos no tienen un `ForeignKey` directo entre sí a nivel ORM. Por ejemplo, `Reserva` o `Experiencia` apuntan a `organizador_id` / `usuario_id` usando identificadores puros (`UUIDField`) y no `models.ForeignKey` cruzando apps.
2. **Puertos como fachadas (Anti-Corruption Layers):** Cuando el contexto `Reservas` necesita hablar con `Catálogo`, lo hace a través de un `CatalogoPort` abstracto y un adaptador, en lugar de consultar la base de datos del Catálogo directamente.
3. **Punto de Inserción para API Gateway (Patrón BFF):** En la actualidad, servicios como `ListarReservasUsuarioService` funcionan encolando llamadas a los repositorios para hacer la composición de los datos (BFF interno). Si el sistema evoluciona, el API Gateway será quien absorba esta responsabilidad de composición (BFF - Backend for Frontend), enrutando las peticiones a los distintos microservicios extraídos (Catálogo y Reservas) y combinando el JSON de salida sin necesidad de reescribir la lógica pura.
4. **Resiliencia distribuida:** La manera en la que los módulos están aislados permite que el módulo de notificaciones y pagos (eventualmente de terceros) sean llamados de manera asíncrona, tolerando fallos parciales requeridos al estar orquestados por un Gateway empresarial en el futuro.

### Qué asume el Gateway y qué asume cada servicio

| Responsabilidad | Gateway | Servicio |
|---|---|---|
| Enrutamiento por prefijo, versionado | sí | |
| Autenticación y emisión/validación de token | sí | consume la identidad ya validada |
| Rate limiting, CORS, TLS | sí | |
| Agregación de respuestas (BFF) | sí | |
| Trazas distribuidas (`X-Request-ID`) | sí, propaga | sí, registra |
| Reglas de negocio, invariantes | | sí |
| Autorización fina (¿es *este* organizador?) | | sí |

Un detalle: **la autorización de negocio no se delega al Gateway**.
Que el titular sea el único que puede cancelar su reserva, o que solo el
organizador propietario valide un ticket, se comprueba dentro del caso de uso
(`UsuarioNoAutorizado`). El Gateway dice *quién eres*; el servicio decide *qué
puedes hacer*.

---

## 4. Patrones Creacionales

Los dos patrones exigidos están implementados donde resuelven un problema real
del sistema, no como demostración académica.

| Patrón | Clase | Archivo | Problema que resuelve |
|---|---|---|---|
| **Builder** | `ExperienciaBuilder` | `apps/catalogo/application/builders.py` | Construir la entidad más compleja del sistema con validación por pasos |
| **Factory** | `NotificadorFactory` | `apps/notificaciones/infrastructure/factories.py` | Elegir el canal de notificación por configuración, no por código |

### Builder — `ExperienciaBuilder`

#### Por qué `Experiencia` es la entidad más compleja

Trece campos, de los cuales cinco son opcionales y **tres son derivados**:

- `cupo_disponible` nace del `cupo_maximo` (invariante: al publicar, todo el cupo
  está libre);
- `estado` depende de si se publica de inmediato o queda en borrador;
- `precio` puede resultar de aplicar un descuento sobre el precio base.

Además agrega organizador, ubicación, agenda, aforo y clasificación, y cada uno
tiene su propia regla de validez.

#### Por qué Builder y no un constructor

Un `Experiencia(...)` con trece argumentos falla tarde y con un mensaje pobre:
"algo está mal". El Builder valida **en el paso culpable**, invocando la política
de dominio que corresponde:

### Factory — `NotificadorFactory`

#### El problema

Al crear, confirmar o cancelar una reserva hay que avisar al asistente. El canal
depende del entorno: consola en desarrollo, correo en producción, push en la app
móvil. **Ningún servicio de negocio debería enterarse de esa decisión.**. Por ello, se creó el Factory.
