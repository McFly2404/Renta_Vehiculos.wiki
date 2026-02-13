# Implementación del patrón creacional

## Módulo: Creación de reservas

### Descripción del problema

En la implementación inicial, la lógica de creación de reservas podía concentrarse en la vista, incluyendo:

- Obtención de datos del request
- Validaciones de fechas
- Creación del objeto reserva
- Notificaciones

Este enfoque generaba:

- Alto acoplamiento entre capas
- Violaciones al principio de responsabilidad única
- Código difícil de probar y mantener

El objetivo del taller fue refactorizar el flujo de creación de reservas usando una arquitectura desacoplada basada en capas y patrones creacionales.

### Solución arquitectónica aplicada

Se implementó una arquitectura por capas compuesta por:

1. Capa de interfaz: CrearReservaView
2. Capa de aplicación: ReservaService
3. Capa de dominio: ReservaBuilder
4. Capa de infraestructura: NotificadorFactory

Esta separación permite cumplir principios SOLID y mejorar la mantenibilidad del sistema.

### Estructura real del flujo en el proyecto

El flujo de creación de reserva funciona de la siguiente manera:

1. El usuario envía el formulario de reserva
2. La vista obtiene los datos del request
3. La vista llama al servicio
4. El servicio obtiene el usuario y el vehículo
5. El servicio usa el builder para crear la reserva
6. El servicio usa la factory para obtener un notificador
7. El notificador envía la confirmación
8. La reserva es retornada a la vista

### Diagrama de interacción

<img width="704" height="343" alt="Captura de pantalla 2026-02-10 a la(s) 5 42 04 p  m" src="https://github.com/user-attachments/assets/51273459-39bc-489f-817d-60e3bf0cfb63" />

## Diagrama de clases basado en el código real

<img width="516" height="494" alt="Captura de pantalla 2026-02-10 a la(s) 5 43 42 p  m" src="https://github.com/user-attachments/assets/daa7b5f7-207c-4b9f-86bb-c44a6c08f5f0" />

## Service Layer: ReservaService

El patrón Service Layer introduce una capa intermedia que contiene la lógica de negocio de la aplicación.

En el proyecto, la clase ReservaService se encarga de:

- Obtener el usuario desde la base de datos
- Obtener el vehículo desde la base de datos
- Orquestar el proceso de construcción de la reserva
- Obtener el notificador adecuado
- Enviar la confirmación de la reserva

Beneficios del Service Layer:

- La vista no contiene lógica de negocio
- Se centraliza el flujo principal en una sola clase
- Facilita pruebas unitarias
- Cumple el principio de responsabilidad única

Principios SOLID aplicados:

- SRP: la vista solo maneja la interfaz, el servicio maneja la lógica
- DIP: el servicio depende de la factory para obtener el notificador

### Patrón Builder: ReservaBuilder

El patrón Builder permite construir objetos complejos paso a paso, asegurando su validez antes de crearlos.

En el proyecto, ReservaBuilder:

- Recibe el usuario
- Recibe el vehículo
- Valida fechas
- Construye la reserva final

Validaciones implementadas en el builder:

- La fecha de inicio debe ser anterior a la fecha fin
- La fecha de inicio no puede ser una fecha pasada

Métodos del builder:

- para_usuario(usuario)
- para_vehiculo(vehiculo)
- en_fechas(fecha_inicio, fecha_fin)
- build()

El método build crea el objeto Reserva con estado CONFIRMADA.

Diagrama del flujo del builder:
<img width="682" height="86" alt="Captura de pantalla 2026-02-10 a la(s) 5 44 38 p  m" src="https://github.com/user-attachments/assets/7876124d-a354-4c86-a78c-569a75c6c9e8" />


Beneficios del Builder:

- Asegura que la reserva sea válida antes de crearse
- Encapsula las reglas de negocio
- Reduce complejidad en el servicio
- Permite extender validaciones sin modificar el servicio

Principios SOLID aplicados:

- SRP: el builder solo se encarga de construir reservas
- OCP: se pueden agregar nuevas validaciones sin modificar el servicio

### Patrón Factory: NotificadorFactory

El patrón Factory permite crear objetos sin exponer la lógica de instanciación al cliente.

En el proyecto, NotificadorFactory:

- Lee la variable de entorno ENV
- Decide qué notificador usar
- Retorna la implementación adecuada

Comportamiento actual:

- Si ENV es PROD, se usa NotificadorEmail
- En cualquier otro caso, se usa NotificadorConsola

Diagrama de decisión de la factory:


<img width="672" height="509" alt="Captura de pantalla 2026-02-10 a la(s) 5 45 21 p  m" src="https://github.com/user-attachments/assets/3d86b0ba-8f82-407f-9720-f067b076cf0c" />

Beneficios de la Factory:

- Desacopla el servicio de implementaciones concretas
- Permite cambiar comportamiento según el entorno
- Facilita pruebas con notificador de consola
- Cumple el principio de inversión de dependencias

Principios SOLID aplicados:

- DIP: el servicio no depende de una implementación concreta
- OCP: se pueden agregar nuevos notificadores sin modificar el servicio

### Cumplimiento de la rúbrica del taller

Service Layer y SOLID
- La vista solo recibe datos y llama al servicio
- La lógica de negocio reside en ReservaService

Patrón Builder
- Implementado en reservas/domain/reserva_builder.py
- Construye la reserva con validaciones

Patrón Factory
- Implementado en reservas/infra/notificador_factory.py
- Cambia comportamiento según variable ENV

### Conclusión

La refactorización del flujo de creación de reservas permitió separar responsabilidades en distintas capas, aplicando los patrones Service Layer, Builder y Factory. Esto reduce el acoplamiento, mejora la mantenibilidad del sistema y cumple los principios SOLID solicitados en el taller de arquitectura de software.

 
## Módulo: Gestión de pagos

---

### Descripción del problema

Inicialmente, la creación de pagos podía resolverse directamente desde la vista, incluyendo:

- Obtención de datos del request
- Creación del objeto `Pago`
- Validaciones de negocio
- Notificación del pago registrado

Este enfoque generaba:

- Alto acoplamiento entre la capa de interfaz y la lógica de negocio
- Violación del principio de responsabilidad única (SRP)
- Dificultad para extender validaciones
- Dificultad para realizar pruebas unitarias

Siguiendo la arquitectura aplicada en el módulo de reservas, se decidió implementar el mismo enfoque desacoplado para el módulo de pagos.

---

### Solución arquitectónica aplicada

Se implementó una arquitectura por capas compuesta por:

- **Capa de interfaz:** `CrearPagoView`
- **Capa de aplicación:** `PagoService`
- **Capa de dominio:** `PagoBuilder`
- **Capa de infraestructura:** `NotificadorFactory` (reutilizado)

Esta estructura mantiene coherencia arquitectónica entre módulos y asegura bajo acoplamiento.

---

### Estructura real del flujo en el proyecto

El flujo de creación de pago funciona de la siguiente manera:

1. El usuario envía el formulario de pago.
2. La vista obtiene los datos del request.
3. La vista llama a `PagoService`.
4. El servicio orquesta la creación del pago.
5. El servicio utiliza `PagoBuilder` para construir el objeto.
6. El servicio obtiene un notificador desde `NotificadorFactory`.
7. El notificador envía confirmación del pago.
8. El pago es retornado a la vista.

Este flujo mantiene la separación clara entre capas y evita que la vista contenga lógica de negocio.

---

### Service Layer: PagoService

El patrón **Service Layer** encapsula la lógica de aplicación y coordina el flujo principal.

En el proyecto, `PagoService` se encarga de:

- Orquestar la creación del pago
- Invocar el builder
- Obtener el notificador adecuado
- Enviar la confirmación del pago

### Beneficios del Service Layer en Pagos

- La vista no contiene lógica de negocio.
- El flujo está centralizado.
- Permite pruebas unitarias aisladas.
- Mantiene coherencia con el módulo de reservas.

### Principios SOLID aplicados

SRP (Single Responsibility Principle): La vista maneja HTTP, el servicio maneja lógica.

DIP (Dependency Inversion Principle): El servicio depende de una abstracción (factory), no de una implementación concreta.

### Cumplimiento de la rúbrica del taller
#### Service Layer

- Implementado en pagos/services.py
- Contiene la lógica de aplicación.
- La vista solo orquesta la llamada.

#### Patrón Builder

- Implementado en pagos/domain/pago_builder.py
- Construcción paso a paso con validaciones.

#### Patrón Factory

- Reutilización de reservas/infra/notificador_factory.py
- Desacoplamiento de la infraestructura.

#### Arquitectura por capas

Separación clara entre:
- Interfaz
- Aplicación
- Dominio
- Infraestructura

### Coherencia arquitectónica entre módulos

El módulo de pagos replica la arquitectura aplicada en reservas, lo que demuestra:

- Consistencia de diseño.
- Reutilización de infraestructura.
- Aplicación uniforme de patrones creacionales.
- Diseño escalable para futuros módulos (ej. contratos).

### Conclusión

La implementación del módulo de pagos mantiene la arquitectura desacoplada basada en Service Layer, Builder y Factory. Esto asegura bajo acoplamiento, alta cohesión y cumplimiento de principios SOLID.

El sistema ahora cuenta con dos módulos que aplican la misma estructura arquitectónica, fortaleciendo la mantenibilidad, extensibilidad y claridad del diseño.
