# Migración híbrida de monolito a microservicios

---

## 1. Matriz de Decisión

| Módulo   | Frecuencia de Cambio | Consumo de Recursos | Acoplamiento | Decisión             |
|----------|---------------------|---------------------|--------------|-----------------------|
| Reservas | Media               | Baja                | Alto         | Mantener en Django    |
| Pagos    | Alta                | Media-Alta          | Medio        | Estrangular (Flask)   |


El módulo de pagos fue seleccionado para ser migrado a un microservicio utilizando el Strangler Pattern debido a las siguientes razones:

- **Frecuencia de cambio:** El módulo de pagos está sujeto a constantes modificaciones, ya que puede involucrar cambios en reglas de negocio, validaciones, métodos de pago o integraciones externas. Esto lo convierte en un candidato ideal para desacoplarlo del monolito.

- **Consumo de recursos:** Aunque actualmente no es intensivo, el procesamiento de pagos puede escalar en complejidad (validaciones, notificaciones, lógica de negocio), lo que podría afectar el rendimiento del sistema monolítico si no se aísla.

- **Acoplamiento:** El módulo de pagos presenta un acoplamiento medio con el resto del sistema. Aunque depende de reservas, su lógica de negocio está relativamente bien encapsulada en capas (`services`, `domain`, `infra`), lo que facilita su extracción sin afectar significativamente otros módulos.

Por otro lado, el módulo de reservas presenta un alto acoplamiento con el núcleo del sistema, ya que gestiona la lógica principal del negocio. Migrarlo implicaría un mayor riesgo y complejidad, por lo que se decide mantenerlo dentro del monolito.

En conclusión, el módulo de pagos representa un punto óptimo para aplicar el patrón estrangulador, permitiendo una migración progresiva, controlada y con bajo impacto en el sistema existente.

Adicionalmente, el módulo de pagos ya sigue principios de separación de responsabilidades, lo que facilita su transición hacia una arquitectura basada en microservicios.

---

## 2. Solución Arquitectónica

### Diagrama de la nueva topología

```mermaid
graph TD
    Cliente["Cliente (Browser / Postman)"]
    Nginx["Nginx :80\nOrquestador de Tráfico"]
    Django["Django :8000\nMonolito Legacy\n/api/ · /admin/ · HTML"]
    Flask["Flask :5000\nMicroservicio Pagos\n/api/v2/pagos/"]
    DB[("PostgreSQL :5432\nBase de Datos Compartida")]

    Cliente --> Nginx
    Nginx -- "/api/v2/pagos/*" --> Flask
    Nginx -- "todo lo demás" --> Django
    Django --> DB
    Flask --> DB
```

### Configuración Nginx (bifurcación de tráfico)

```nginx
server {
    listen 80;

    # Microservicio Nuevo: Pagos (Strangler)
    location /api/v2/pagos/ {
        proxy_pass http://flask_pagos:5000;
    }

    # Monolito Legacy: Django
    location / {
        proxy_pass http://django_web:8000;
    }
}
```

### Estructura de archivos nueva

```
DriveNow/                   ← raíz del proyecto
├── flask_pagos/            ← Microservicio Flask
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── nginx/                  ← Configuración del proxy
│   └── nginx.conf
├── docker-compose.yml      ← Orquestación completa
├── Dockerfile              ← Imagen Django
├── requirements.txt        ← Deps Django
└── DriveNow/
    └── settings.py         ← Modificado: PostgreSQL + ALLOWED_HOSTS
```

---

## 3. Endpoints del Microservicio

| Método | Ruta                        | Descripción                    |
|--------|-----------------------------|--------------------------------|
| `POST` | `/api/v2/pagos/`            | Registrar un nuevo pago        |
| `GET`  | `/api/v2/pagos/`            | Listar todos los pagos         |
| `GET`  | `/api/v2/pagos/<id>/`       | Detalle de un pago             |
| `GET`  | `/api/v2/health/`           | Health check del microservicio |

### Ejemplo de request

```bash
POST http://localhost/api/v2/pagos/
Content-Type: application/json

{
  "reserva_id": 1,
  "monto": 250000,
  "metodo_pago": "TARJETA_CREDITO",
  "fecha_pago": "2026-04-13"
}
```

### Ejemplo de respuesta exitosa (201)

```json
{
  "id": 1,
  "reserva_id": 1,
  "monto": "250000.00",
  "estado_pago": "APROBADO",
  "metodo_pago": "TARJETA_CREDITO",
  "fecha_pago": "2026-04-13",
  "fecha_creacion": "2026-04-13 10:30:00",
  "codigo_transaccion": "A3F2B1C9"
}
```

---

## 4. Impacto Esperado en el Sistema

| Aspecto              | Antes (Monolito)                             | Después (Strangler)                              |
|----------------------|----------------------------------------------|--------------------------------------------------|
| **Disponibilidad**   | Un pago lento bloqueaba otras reservas       | El monolito sigue respondiendo independientemente |
| **Escalabilidad**    | Escalar Django para soportar más pagos       | Escalar solo `flask_pagos` si hay pico de pagos  |
| **Despliegue**       | Redeployar todo el sistema al cambiar pagos  | Desplegar solo el microservicio de pagos          |
| **Resiliencia**      | Error en pagos podía tumbar todo el sistema  | Fallo en pagos aislado; reservas siguen activas   |

---

## 5. Decisiones Técnicas

- **DB compartida**: En esta fase del Strangler Pattern se comparte la misma PostgreSQL para simplificar la migración. El paso siguiente sería separar la tabla `pagos_pago` en su propia base de datos.
- **Flask + psycopg2**: Se eligió conectar directamente a PostgreSQL para mantener la lógica de negocio ligera sin el overhead de un ORM completo.
- **Gunicorn**: El microservicio corre con Gunicorn en producción (dentro del contenedor) para mayor estabilidad que el servidor de desarrollo de Flask.

