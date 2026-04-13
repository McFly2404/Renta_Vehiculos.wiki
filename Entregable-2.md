# Migración híbrida de monolito a microservicios

## Matriz de Decisión

| Módulo   | Frecuencia de Cambio | Consumo de Recursos | Acoplamiento | Decisión             |
|----------|---------------------|---------------------|--------------|-----------------------|
| Reservas | Media               | Baja                | Alto         | Mantener en Django    |
| Pagos    | Alta                | Media-Alta          | Medio        | Estrangular (Flask)   |

## Justificación

El módulo de pagos fue seleccionado para ser migrado a un microservicio utilizando el Strangler Pattern debido a las siguientes razones:

- **Frecuencia de cambio:** El módulo de pagos está sujeto a constantes modificaciones, ya que puede involucrar cambios en reglas de negocio, validaciones, métodos de pago o integraciones externas. Esto lo convierte en un candidato ideal para desacoplarlo del monolito.

- **Consumo de recursos:** Aunque actualmente no es intensivo, el procesamiento de pagos puede escalar en complejidad (validaciones, notificaciones, lógica de negocio), lo que podría afectar el rendimiento del sistema monolítico si no se aísla.

- **Acoplamiento:** El módulo de pagos presenta un acoplamiento medio con el resto del sistema. Aunque depende de reservas, su lógica de negocio está relativamente bien encapsulada en capas (`services`, `domain`, `infra`), lo que facilita su extracción sin afectar significativamente otros módulos.

Por otro lado, el módulo de reservas presenta un alto acoplamiento con el núcleo del sistema, ya que gestiona la lógica principal del negocio. Migrarlo implicaría un mayor riesgo y complejidad, por lo que se decide mantenerlo dentro del monolito.

En conclusión, el módulo de pagos representa un punto óptimo para aplicar el patrón estrangulador, permitiendo una migración progresiva, controlada y con bajo impacto en el sistema existente.

Adicionalmente, el módulo de pagos ya sigue principios de separación de responsabilidades, lo que facilita su transición hacia una arquitectura basada en microservicios.