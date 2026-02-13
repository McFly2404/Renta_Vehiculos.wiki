# Implementación del patrón creacional

## Módulo: Creación de reservas

## Descripción del problema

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

## Solución arquitectónica aplicada

Se implementó una arquitectura por capas compuesta por:

1. Capa de interfaz: CrearReservaView
2. Capa de aplicación: ReservaService
3. Capa de dominio: ReservaBuilder
4. Capa de infraestructura: NotificadorFactory

Esta separación permite cumplir principios SOLID y mejorar la mantenibilidad del sistema.

## Estructura real del flujo en el proyecto

El flujo de creación de reserva funciona de la siguiente manera:

1. El usuario envía el formulario de reserva
2. La vista obtiene los datos del request
3. La vista llama al servicio
4. El servicio obtiene el usuario y el vehículo
5. El servicio usa el builder para crear la reserva
6. El servicio usa la factory para obtener un notificador
7. El notificador envía la confirmación
8. La reserva es retornada a la vista

## Diagrama de interacción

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

## Patrón Builder: ReservaBuilder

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

## Patrón Factory: NotificadorFactory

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

## Cumplimiento de la rúbrica del taller

Service Layer y SOLID
- La vista solo recibe datos y llama al servicio
- La lógica de negocio reside en ReservaService

Patrón Builder
- Implementado en reservas/domain/reserva_builder.py
- Construye la reserva con validaciones

Patrón Factory
- Implementado en reservas/infra/notificador_factory.py
- Cambia comportamiento según variable ENV

## Conclusión

La refactorización del flujo de creación de reservas permitió separar responsabilidades en distintas capas, aplicando los patrones Service Layer, Builder y Factory. Esto reduce el acoplamiento, mejora la mantenibilidad del sistema y cumple los principios SOLID solicitados en el taller de arquitectura de software.

## Modulo de creación de Pagos

Explicación de cómo interactúan las diferentes capas del sistema de pagos siguiendo los principios SOLID y patrones de diseño creacionales (Builder y Factory).

┌─────────────────────────────────────────────────────────────┐
│                      CAPA DE INTERFAZ                       │
│                    (views.py - CBV)                         │
│  Responsabilidad: Capturar datos HTTP y retornar respuesta  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         │ 1. Llama con datos
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  CAPA DE APLICACIÓN                         │
│              (application/pago_service.py)                  │
│    Responsabilidad: Orquestar la lógica de negocio          │
└──────────┬─────────────────────────────┬────────────────────┘
           │                             │
           │ 2. Usa                      │ 4. Usa
           ▼                             ▼
┌─────────────────────┐      ┌──────────────────────────┐
│   CAPA DE DOMINIO   │      │  CAPA DE INFRAESTRUCTURA │
│ (domain/builder.py) │      │   (infra/factory.py)     │
│                     │      │                          │
│  PagoBuilder        │      │  NotificadorFactory      │
│  - Construye Pago   │      │  - Crea Notificadores    │
│  - Valida datos     │      │                          │
└──────────┬──────────┘      └──────────┬───────────────┘
           │                             │
           │ 3. Retorna objeto           │ 5. Retorna instancia
           ▼                             ▼
      ┌─────────┐                  ┌──────────────┐
      │  Pago   │                  │ Notificador  │
      └─────────┘                  └──────────────┘

### Flujo de ejecución detallado

Usuario          Vista (CBV)       PagoService      PagoBuilder    NotificadorFactory    BD
  │                 │                   │                │                 │              │
  │─POST /pagos/──>│                   │                │                 │              │
  │ procesar/      │                   │                │                 │              │
  │                │                   │                │                 │              │
  │                │─new()──────────>│                │                 │              │
  │                │                   │                │                 │              │
  │                │─procesar_pago()─>│                │                 │              │
  │                │ (reserva, monto)  │                │                 │              │
  │                │                   │                │                 │              │
  │                │                   │─set_reserva()─>│                 │              │
  │                │                   │                │                 │              │
  │                │                   │─set_monto()──>│                 │              │
  │                │                   │                │                 │              │
  │                │                   │─set_estado()─>│                 │              │
  │                │                   │                │                 │              │
  │                │                   │─build()──────>│                 │              │
  │                │                   │                │                 │              │
  │                │                   │                │─valida()        │              │
  │                │                   │                │                 │              │
  │                │                   │<─Pago objeto──│                 │              │
  │                │                   │                │                 │              │
  │                │                   │─────────save()────────────────────────────────>│
  │                │                   │                │                 │              │
  │                │                   │─crear_notif.()─────────────────>│              │
  │                │                   │  (tipo='email')│                 │              │
  │                │                   │                │                 │              │
  │                │                   │<────NotificadorEmail─────────────│              │
  │                │                   │                │                 │              │
  │                │                   │─enviar_notif()────────────────>│              │
  │                │                   │                │                 │              │
  │                │<──Pago guardado───│                │                 │              │
  │                │                   │                │                 │              │
  │<─JSON response─│                   │                │                 │              │
  │ {success:true} │                   │                │                 │              │
