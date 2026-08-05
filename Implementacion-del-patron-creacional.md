Procesamiento de reservas:La implementacion de reservas debe validar la disponibilidad de cupos en la experiencia, orquestar la confirmacion y procesar el cobro,teniendo toda la logida de negocio ya establecida 

Solucion arquitectonica: 
Se separó el flujo de "Crear Reserva" en tres capas, siguiendo el patrón Service Layer + Builder + Factory:


-Capa de interfaz Django (View): se implemento una view basada en clase (CBV) cuya unica responsabilidad es capturar datos del request HTTP y delegar la ejecucion al servicio, manteniendose por debajo de las 15 lineas de codigo 

-Service layer: Se creo **reservasService** en services.py para centrarlizar el algoritmo del negocio y orquestar el fujo entre las entidades, No contiene lógica de validación ni de cálculo propia, delega esas responsabilidades al Builder, y la notificación a la Factory. 

-Builder(capa de dominio): Se implemento **reserva_builder** dentro de domain/ para construir la reserva paso a paso mediante una fluent interface garantizando que el objeto sea válido (ej. llamando a verificarDisponibilidad() en la Experiencia) antes de invocar el método .save().

-factory (capa de infraestructura): Se creo **notificador_factory** en infra/ para decidir si instanciar un procesador de pagos real o un mock de pruebas, dependiendo de las variables de entorno (ENV_TYPE).
Diagrama de interacion:

<img width="362" height="332" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/d77d461c-3641-482b-ba33-b5721c89d922" />

Diagrama de clases:

<img width="700" height="708" alt="Diagrama_clases drawio" src="https://github.com/user-attachments/assets/ef0fc6a7-6bd9-4fd4-aebf-9d3969ca02e6" />

<br>

**Evidencia del funcionamiento:**


<img width="525" height="481" alt="Captura de pantalla 2026-08-05 143827" src="https://github.com/user-attachments/assets/cbd9cb4e-35dc-41fe-a4ca-a6d25cf66327" />

**Muestra del Fabric Method**


<img width="849" height="330" alt="image" src="https://github.com/user-attachments/assets/dbdfa675-676c-4230-a458-a55f922d0195" />


Evidencia de los dos métodos de notificación distintos usados.

<img width="471" height="37" alt="Captura de pantalla 2026-08-05 143905" src="https://github.com/user-attachments/assets/53cf4329-5d33-4e6b-8afa-425bdfc5b061" />



<img width="463" height="65" alt="Captura de pantalla 2026-08-05 144006" src="https://github.com/user-attachments/assets/a3b6346d-b1ba-47cf-9cf4-a6b96f310615" />

**Muestra del Builder**

<img width="893" height="488" alt="image" src="https://github.com/user-attachments/assets/bd963cf1-2ca1-4397-8a7e-a02f2d79028a" />


<img width="830" height="297" alt="Captura de pantalla 2026-08-05 144805" src="https://github.com/user-attachments/assets/1940c81d-e140-48dc-ba82-ea1cc503f170" />

