# Justificación de la Estructura de Carpetas

El proyecto sigue una arquitectura orientada a **dominio + capas de servicio**, alineada con los principios SOLID y las buenas prácticas de Django REST Framework.
```
Renta_Vehiculos/
├── manage.py
├── config/                        # Configuración global del proyecto
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── vehicles/                      # Módulo de dominio: Vehículos
│   ├── models/                    # Modelos de datos (dominio puro)
│   ├── serializers/               # Representación de datos para la API
│   ├── views/                     # APIViews (solo orquestación, sin lógica)
│   ├── services/                  # Lógica de negocio inyectable (Service Layer)
│   ├── factories/                 # Patrones Factory y Builder
│   └── urls.py
├── rentals/                       # Módulo de dominio: Rentas
│   ├── models/
│   ├── serializers/
│   ├── views/
│   ├── services/
│   └── urls.py
├── customers/                     # Módulo de dominio: Clientes
│   ├── models/
│   ├── serializers/
│   ├── views/
│   └── services/
└── requirements.txt
```

## Justificación por capa

### `models/`
Contiene únicamente la definición de entidades del dominio. **No incluyen lógica de negocio**, respetando el principio de Responsabilidad Única (SRP). Esto evita el antipatrón "Fat Models".

### `services/`
Toda la lógica de negocio reside en clases de servicio **inyectables**. Esto permite:
- Testear la lógica de forma aislada (sin HTTP ni base de datos).
- Cumplir con el principio de Inversión de Dependencias (DIP).
- Evitar el antipatrón "Fat Views".

### `views/`
Las vistas actúan como **controladores delgados**: reciben la petición, delegan al servicio correspondiente y retornan la respuesta serializada. No contienen `if`, `for` ni lógica de negocio.

### `serializers/`
Responsables exclusivamente de la **validación y transformación** de datos entre la representación HTTP (JSON) y los objetos Python/Django.

### `factories/`
Centraliza la **creación de objetos complejos** usando los patrones Factory Method y Builder, evitando constructores sobrecargados y facilitando la extensión sin modificar código existente (OCP).
```

---

## 2. Diagrama de Secuencia — Funcionalidad más Compleja

> La funcionalidad más compleja es **Crear una Renta** (involucra validación de disponibilidad del vehículo, cálculo de costos, creación del registro y actualización de estado del vehículo).

**Pega esto en [Mermaid Live Editor](https://mermaid.live):**
```
sequenceDiagram
    actor Cliente
    participant View as RentalCreateView<br/>(APIView)
    participant Serializer as RentalSerializer
    participant Service as RentalService
    participant VehicleService as VehicleService
    participant Factory as RentalFactory
    participant DB as Base de Datos

    Cliente->>View: POST /api/rentals/ (vehicle_id, customer_id, dates)
    View->>Serializer: Validar datos de entrada
    Serializer-->>View: datos validados

    View->>Service: create_rental(validated_data)
    Service->>VehicleService: check_availability(vehicle_id, start_date, end_date)
    VehicleService->>DB: SELECT vehicle WHERE id = vehicle_id
    DB-->>VehicleService: Vehicle object
    VehicleService-->>Service: is_available = True/False

    alt Vehículo no disponible
        Service-->>View: raise VehicleNotAvailableException
        View-->>Cliente: 400 Bad Request {"detail": "Vehículo no disponible"}
    else Vehículo disponible
        Service->>Service: calculate_total_cost(vehicle, days)
        Service->>Factory: RentalFactory.create(vehicle, customer, dates, cost)
        Factory->>DB: INSERT INTO rentals (...)
        DB-->>Factory: Rental object creado
        Factory-->>Service: rental_instance

        Service->>VehicleService: update_status(vehicle_id, status="RENTED")
        VehicleService->>DB: UPDATE vehicle SET status = 'RENTED'
        DB-->>VehicleService: OK

        Service-->>View: rental_instance
        View->>Serializer: Serializar respuesta
        Serializer-->>View: JSON response
        View-->>Cliente: 201 Created {rental data}
    end