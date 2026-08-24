El proyecto se construyo para abandonar el enfoque monolítico tradicional de Django y adoptar una arquitectura modular (basada en módulos como catalogo, social y transaccional). 
Dentro del módulo transaccional, establecimos una separación estricta en capas para cumplir con los principios SOLID (específicamente SRP) y garantizar el desacoplamiento:  

Raíz del módulo (views.py y services.py): La capa de presentación (views.py) se limita exclusivamente a recibir la petición HTTP, validar con el Serializer y retornar los códigos de estado (201, 400, 409).
Toda la orquestación se delega inmediatamente a ReservasService, garantizando que no exista lógica de negocio en la vista.  

Carpeta domain/: Contiene la lógica central. Aquí alojamos las entidades (models.py) con sus reglas de validación internas y el reserva_builder.py, el cual se encarga de aplicar el Patrón Builder obligatorio para construir la reserva de manera segura e íntegra. 

 Carpeta infra/: Aisla las dependencias externas. Aquí ubicamos el notificador_factory.py, aplicando el Patrón Factory obligatorio para instanciar la lógica de notificaciones (Mock o Real) dependiendo del entorno de ejecución, sin contaminar el núcleo del sistema. 