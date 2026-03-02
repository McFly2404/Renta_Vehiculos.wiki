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


## 2. Diagrama de Secuencia — Funcionalidad más Compleja

<img width="705" height="475" alt="image" src="https://github.com/user-attachments/assets/2cb96a10-f41b-4e75-9ebc-810b26998eac" />

# Preparación del Sistema para un API Gateway

## ¿Qué es un API Gateway?

Un **API Gateway** es un servidor que actúa como punto de entrada único para todos los clientes. Se encarga de tareas transversales como autenticación, rate limiting, logging, balanceo de carga y enrutamiento hacia los microservicios internos.

## Cómo está preparado este sistema

### 1. Endpoints RESTful con URLs versionadas

Todas las rutas de la API siguen el patrón `/api/v1/recurso/`, lo que permite:
- Que el Gateway enrute por prefijo de versión.
- Introducir nuevas versiones (`/api/v2/`) sin romper clientes existentes.
```python
# config/urls.py
urlpatterns = [
    path('api/v1/', include('vehicles.urls')),
    path('api/v1/', include('rentals.urls')),
    path('api/v1/', include('customers.urls')),
]
```

### 2. Autenticación basada en tokens (stateless)

Se usa **JWT / Token Authentication** de DRF, lo cual es fundamental para un Gateway:
- No hay sesiones del lado del servidor (stateless).
- El Gateway puede validar el token antes de reenviar la petición al servicio.
- Compatible con herramientas como Kong, AWS API Gateway, o NGINX.

### 3. Serializers como contratos de API

Los `Serializers` de DRF definen el **contrato de entrada/salida** de cada endpoint. Esto facilita:
- Generar documentación automática (Swagger/OpenAPI) que el Gateway puede consumir.
- Establecer esquemas estables que el Gateway usa para validación upstream.

### 4. Separación en módulos de dominio

Cada app Django (`vehicles`, `rentals`, `customers`) puede evolucionar hacia un **microservicio independiente** sin cambiar la interfaz HTTP:
- El Gateway simplemente cambia la URL de destino del enrutamiento.
- Los serializers garantizan que el contrato no cambia.

## Diagrama de arquitectura futura con API Gateway
```
                    ┌─────────────────────────────┐
                    │        API GATEWAY           │
                    │  (Kong / AWS GW / NGINX)     │
                    │                              │
                    │  • Autenticación JWT         │
                    │  • Rate Limiting             │
                    │  • Logging centralizado      │
                    │  • Enrutamiento por prefijo  │
                    └──────────┬──────────────────-┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
    ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
    │ /api/v1/     │  │ /api/v1/     │  │ /api/v1/     │
    │  vehicles/   │  │  rentals/    │  │  customers/  │
    │              │  │              │  │              │
    │ Django App   │  │ Django App   │  │ Django App   │
    │ (o MS futuro)│  │ (o MS futuro)│  │ (o MS futuro)│
    └──────────────┘  └──────────────┘  └──────────────┘
              │                │                │
              └────────────────┼────────────────┘
                               ▼
                    ┌─────────────────┐
                    │   Base de Datos │
                    │   PostgreSQL    │
                    └─────────────────┘


| Decisión de diseño | Beneficio para el Gateway |
|---|---|
| URLs versionadas `/api/v1/` | Enrutamiento por prefijo y versionado |
| Autenticación stateless (JWT) | El Gateway valida tokens sin consultar sesiones |
| Serializers como contratos | Documentación OpenAPI automática consumible por el GW |
| Apps Django independientes | Migración futura a microservicios sin cambiar interfaz |
| Service Layer desacoplado | Lógica de negocio portable a cualquier framework/transporte |

# Patrones Creacionales: Factory Method y Builder

## Factory Method — VehicleFactory

El patrón **Factory Method** centraliza la creación de objetos `Vehicle` según su tipo, evitando lógica condicional dispersa en las vistas o servicios.

### Problema que resuelve
Sin Factory, cada parte del sistema haría:
```python
# ❌ Malo — lógica de creación dispersa
if tipo == "sedan":
    vehicle = Vehicle(tipo="sedan", capacidad=5, ...)
elif tipo == "suv":
    vehicle = Vehicle(tipo="suv", capacidad=7, ...)
```

### Solución con Factory Method
```python
# factories/vehicle_factory.py

class VehicleFactory:
    @staticmethod
    def create(vehicle_type: str, **kwargs) -> Vehicle:
        creators = {
            "sedan":  VehicleFactory._create_sedan,
            "suv":    VehicleFactory._create_suv,
            "truck":  VehicleFactory._create_truck,
        }
        creator = creators.get(vehicle_type)
        if not creator:
            raise ValueError(f"Tipo de vehículo desconocido: {vehicle_type}")
        return creator(**kwargs)

    @staticmethod
    def _create_sedan(**kwargs) -> Vehicle:
        return Vehicle(tipo="sedan", capacidad=5, **kwargs)

    @staticmethod
    def _create_suv(**kwargs) -> Vehicle:
        return Vehicle(tipo="suv", capacidad=7, **kwargs)

    @staticmethod
    def _create_truck(**kwargs) -> Vehicle:
        return Vehicle(tipo="truck", capacidad=2, **kwargs)
```

**Ventaja:** Para agregar un nuevo tipo de vehículo solo se añade un método, sin modificar código existente (**Principio Abierto/Cerrado — OCP**).

---

## Builder — RentalBuilder

El patrón **Builder** resuelve la creación de objetos `Rental` que requieren múltiples pasos de configuración opcional (fechas, descuentos, seguros, accesorios).

### Problema que resuelve
Constructores con demasiados parámetros opcionales son frágiles y difíciles de leer.

### Solución con Builder
```python
# factories/rental_builder.py

class RentalBuilder:
    def __init__(self):
        self._rental = Rental()

    def set_vehicle(self, vehicle: Vehicle) -> "RentalBuilder":
        self._rental.vehicle = vehicle
        return self

    def set_customer(self, customer: Customer) -> "RentalBuilder":
        self._rental.customer = customer
        return self

    def set_dates(self, start: date, end: date) -> "RentalBuilder":
        self._rental.start_date = start
        self._rental.end_date = end
        return self

    def apply_discount(self, discount_pct: float) -> "RentalBuilder":
        self._rental.discount = discount_pct
        return self

    def add_insurance(self) -> "RentalBuilder":
        self._rental.has_insurance = True
        return self

    def build(self) -> Rental:
        self._rental.total_cost = self._calculate_cost()
        self._rental.save()
        return self._rental

    def _calculate_cost(self) -> float:
        days = (self._rental.end_date - self._rental.start_date).days
        base = self._rental.vehicle.daily_rate * days
        if self._rental.has_insurance:
            base += base * 0.15
        return base * (1 - self._rental.discount)
```

### Uso en el servicio
```python
# services/rental_service.py

class RentalService:
    def create_rental(self, data: dict) -> Rental:
        builder = RentalBuilder()
        rental = (
            builder
            .set_vehicle(data["vehicle"])
            .set_customer(data["customer"])
            .set_dates(data["start_date"], data["end_date"])
            .apply_discount(data.get("discount", 0))
        )
        if data.get("with_insurance"):
            builder.add_insurance()
        return builder.build()
```

**Ventaja:** Legibilidad máxima, construcción paso a paso y sin constructores sobrecargados.