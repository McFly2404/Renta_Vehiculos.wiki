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



<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wiki: Arquitectura SOLID - Sistema de Pagos</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
            background: #f5f5f5;
        }
        h1 {
            color: #2c3e50;
            border-bottom: 3px solid #3498db;
            padding-bottom: 10px;
        }
        h2 {
            color: #34495e;
            margin-top: 40px;
        }
        .diagram-container {
            background: white;
            padding: 30px;
            margin: 20px 0;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        .layer {
            border: 2px solid #333;
            border-radius: 8px;
            padding: 20px;
            margin: 15px 0;
            text-align: center;
            font-weight: bold;
        }
        .interface-layer {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        .application-layer {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
        }
        .domain-layer {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: white;
        }
        .infra-layer {
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            color: white;
        }
        .arrow {
            text-align: center;
            font-size: 30px;
            color: #3498db;
            margin: 10px 0;
        }
        .side-by-side {
            display: flex;
            gap: 20px;
            margin: 20px 0;
        }
        .box {
            flex: 1;
            border: 2px solid #3498db;
            border-radius: 8px;
            padding: 15px;
            background: #ecf0f1;
        }
        .sequence-diagram {
            background: white;
            padding: 20px;
            border-radius: 8px;
        }
        .sequence-step {
            display: flex;
            align-items: center;
            margin: 10px 0;
            padding: 10px;
            border-left: 4px solid #3498db;
            background: #ecf0f1;
        }
        .step-number {
            background: #3498db;
            color: white;
            border-radius: 50%;
            width: 30px;
            height: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 15px;
            font-weight: bold;
        }
        .code-block {
            background: #2c3e50;
            color: #ecf0f1;
            padding: 15px;
            border-radius: 5px;
            font-family: 'Courier New', monospace;
            margin: 10px 0;
            overflow-x: auto;
        }
        .benefit-table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }
        .benefit-table th {
            background: #3498db;
            color: white;
            padding: 12px;
            text-align: left;
        }
        .benefit-table td {
            border: 1px solid #ddd;
            padding: 12px;
        }
        .benefit-table tr:nth-child(even) {
            background: #f9f9f9;
        }
        .highlight {
            background: #fff3cd;
            padding: 15px;
            border-left: 4px solid #ffc107;
            margin: 15px 0;
            border-radius: 4px;
        }
        .class-diagram {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 20px;
        }
        .class-box {
            border: 2px solid #2c3e50;
            border-radius: 8px;
            padding: 15px;
            background: white;
            min-width: 250px;
        }
        .class-header {
            font-weight: bold;
            font-size: 18px;
            border-bottom: 2px solid #3498db;
            padding-bottom: 10px;
            margin-bottom: 10px;
            text-align: center;
        }
        .class-content {
            font-size: 14px;
            line-height: 1.6;
        }
        .connection-line {
            width: 2px;
            height: 40px;
            background: #3498db;
            margin: 0 auto;
        }
    </style>
</head>
<body>
    <h1>📚 Wiki: Arquitectura SOLID - Sistema de Pagos</h1>
    
    <div class="highlight">
        <strong>📌 Objetivo:</strong> Este documento explica cómo interactúan las diferentes capas del sistema de pagos siguiendo los principios SOLID y patrones de diseño creacionales (Builder y Factory).
    </div>

    <h2>🏗️ Diagrama de Arquitectura General</h2>
    <div class="diagram-container">
        <div class="layer interface-layer">
            <div style="font-size: 20px;">CAPA DE INTERFAZ</div>
            <div style="font-size: 14px; margin-top: 10px;">views.py - Class Based View (CBV)</div>
            <div style="font-size: 12px; margin-top: 5px; font-weight: normal;">Responsabilidad: Capturar datos HTTP y retornar respuesta</div>
        </div>
        
        <div class="arrow">⬇️</div>
        <div style="text-align: center; color: #666;">1. Llama con datos (reserva_id, monto)</div>
        
        <div class="layer application-layer">
            <div style="font-size: 20px;">CAPA DE APLICACIÓN</div>
            <div style="font-size: 14px; margin-top: 10px;">application/pago_service.py</div>
            <div style="font-size: 12px; margin-top: 5px; font-weight: normal;">Responsabilidad: Orquestar la lógica de negocio</div>
        </div>
        
        <div class="side-by-side">
            <div>
                <div class="arrow">⬇️</div>
                <div style="text-align: center; color: #666;">2. Usa Builder</div>
            </div>
            <div>
                <div class="arrow">⬇️</div>
                <div style="text-align: center; color: #666;">4. Usa Factory</div>
            </div>
        </div>
        
        <div class="side-by-side">
            <div class="layer domain-layer">
                <div style="font-size: 18px;">CAPA DE DOMINIO</div>
                <div style="font-size: 14px; margin-top: 10px;">domain/pago_builder.py</div>
                <div style="font-size: 12px; margin-top: 10px; font-weight: normal;">
                    • Construye objeto Pago<br>
                    • Valida datos antes de crear
                </div>
            </div>
            
            <div class="layer infra-layer">
                <div style="font-size: 18px;">CAPA DE INFRAESTRUCTURA</div>
                <div style="font-size: 14px; margin-top: 10px;">infra/notificador_factory.py</div>
                <div style="font-size: 12px; margin-top: 10px; font-weight: normal;">
                    • Crea Notificadores<br>
                    • Email, SMS, WhatsApp
                </div>
            </div>
        </div>
        
        <div class="side-by-side">
            <div>
                <div class="arrow">⬇️</div>
                <div style="text-align: center; color: #666;">3. Retorna Pago</div>
            </div>
            <div>
                <div class="arrow">⬇️</div>
                <div style="text-align: center; color: #666;">5. Retorna Notificador</div>
            </div>
        </div>
        
        <div class="side-by-side">
            <div class="box" style="background: #d5f4e6;">
                <div style="text-align: center; font-weight: bold;">📄 Objeto Pago</div>
                <div style="font-size: 12px; margin-top: 5px;">Listo para guardar en BD</div>
            </div>
            
            <div class="box" style="background: #fff4e6;">
                <div style="text-align: center; font-weight: bold;">📧 Notificador</div>
                <div style="font-size: 12px; margin-top: 5px;">Listo para enviar mensaje</div>
            </div>
        </div>
    </div>

    <h2>🔄 Flujo de Ejecución Paso a Paso</h2>
    <div class="diagram-container">
        <div class="sequence-diagram">
            <div class="sequence-step">
                <div class="step-number">1</div>
                <div>
                    <strong>Usuario → Vista:</strong> Envía POST /pagos/procesar/ con reserva_id y monto
                </div>
            </div>
            
            <div class="sequence-step">
                <div class="step-number">2</div>
                <div>
                    <strong>Vista → PagoService:</strong> Crea instancia del servicio
                    <div class="code-block">service = PagoService()</div>
                </div>
            </div>
            
            <div class="sequence-step">
                <div class="step-number">3</div>
                <div>
                    <strong>Vista → PagoService:</strong> Llama procesar_pago(reserva, monto)
                </div>
            </div>
            
            <div class="sequence-step">
                <div class="step-number">4</div>
                <div>
                    <strong>PagoService → PagoBuilder:</strong> Construye el pago paso a paso
                    <div class="code-block">
pago = (self.builder<br>
&nbsp;&nbsp;&nbsp;&nbsp;.set_reserva(reserva)<br>
&nbsp;&nbsp;&nbsp;&nbsp;.set_monto(monto)<br>
&nbsp;&nbsp;&nbsp;&nbsp;.set_estado_pago('completado')<br>
&nbsp;&nbsp;&nbsp;&nbsp;.build())
                    </div>
                </div>
            </div>
            
            <div class="sequence-step">
                <div class="step-number">5</div>
                <div>
                    <strong>PagoBuilder:</strong> Valida que reserva existe y monto > 0
                </div>
            </div>
            
            <div class="sequence-step">
                <div class="step-number">6</div>
                <div>
                    <strong>PagoBuilder → PagoService:</strong> Retorna objeto Pago válido
                </div>
            </div>
            
            <div class="sequence-step">
                <div class="step-number">7</div>
                <div>
                    <strong>PagoService → Base de Datos:</strong> Guarda el pago
                    <div class="code-block">pago.save()</div>
                </div>
            </div>
            
            <div class="sequence-step">
                <div class="step-number">8</div>
                <div>
                    <strong>PagoService → NotificadorFactory:</strong> Solicita notificador
                    <div class="code-block">notificador = self.factory.crear_notificador('email')</div>
                </div>
            </div>
            
            <div class="sequence-step">
                <div class="step-number">9</div>
                <div>
                    <strong>NotificadorFactory → PagoService:</strong> Retorna NotificadorEmail
                </div>
            </div>
            
            <div class="sequence-step">
                <div class="step-number">10</div>
                <div>
                    <strong>PagoService:</strong> Envía notificación
                    <div class="code-block">notificador.enviar_notificacion(pago)</div>
                </div>
            </div>
            
            <div class="sequence-step">
                <div class="step-number">11</div>
                <div>
                    <strong>PagoService → Vista:</strong> Retorna pago guardado
                </div>
            </div>
            
            <div class="sequence-step">
                <div class="step-number">12</div>
                <div>
                    <strong>Vista → Usuario:</strong> Retorna JSON con éxito
                    <div class="code-block">{"success": true, "pago_id": 123, "monto": "250000.00"}</div>
                </div>
            </div>
        </div>
    </div>

    <h2>🎯 Responsabilidades de Cada Capa</h2>
    <div class="diagram-container">
        <div class="side-by-side">
            <div class="box" style="border-color: #667eea;">
                <h3 style="color: #667eea; margin-top: 0;">1️⃣ Vista (CBV)</h3>
                <div class="code-block" style="font-size: 12px;">
def post(self, request):<br>
&nbsp;&nbsp;# ✅ Captura datos HTTP<br>
&nbsp;&nbsp;reserva_id = request.POST.get('reserva_id')<br>
&nbsp;&nbsp;monto = request.POST.get('monto')<br>
&nbsp;&nbsp;<br>
&nbsp;&nbsp;# ✅ Delega al servicio<br>
&nbsp;&nbsp;service = PagoService()<br>
&nbsp;&nbsp;pago = service.procesar_pago(...)<br>
&nbsp;&nbsp;<br>
&nbsp;&nbsp;# ✅ Retorna JSON<br>
&nbsp;&nbsp;return JsonResponse({'success': True})
                </div>
                <div style="margin-top: 10px; font-weight: bold; color: #667eea;">
                    Responsabilidad única: Manejar HTTP
                </div>
            </div>
            
            <div class="box" style="border-color: #f5576c;">
                <h3 style="color: #f5576c; margin-top: 0;">2️⃣ Servicio</h3>
                <div class="code-block" style="font-size: 12px;">
def procesar_pago(self, reserva, monto):<br>
&nbsp;&nbsp;# ✅ Orquesta Builder<br>
&nbsp;&nbsp;pago = self.builder.set_reserva(...).build()<br>
&nbsp;&nbsp;<br>
&nbsp;&nbsp;# ✅ Guarda en BD<br>
&nbsp;&nbsp;pago.save()<br>
&nbsp;&nbsp;<br>
&nbsp;&nbsp;# ✅ Orquesta Factory<br>
&nbsp;&nbsp;notif = self.factory.crear_notificador('email')<br>
&nbsp;&nbsp;notif.enviar_notificacion(pago)<br>
&nbsp;&nbsp;<br>
&nbsp;&nbsp;return pago
                </div>
                <div style="margin-top: 10px; font-weight: bold; color: #f5576c;">
                    Responsabilidad única: Orquestar lógica
                </div>
            </div>
        </div>
        
        <div class="side-by-side">
            <div class="box" style="border-color: #4facfe;">
                <h3 style="color: #4facfe; margin-top: 0;">3️⃣ Builder</h3>
                <div class="code-block" style="font-size: 12px;">
def build(self):<br>
&nbsp;&nbsp;# ✅ Valida antes de crear<br>
&nbsp;&nbsp;if not self._reserva:<br>
&nbsp;&nbsp;&nbsp;&nbsp;raise ValueError("Reserva requerida")<br>
&nbsp;&nbsp;<br>
&nbsp;&nbsp;if self._monto <= 0:<br>
&nbsp;&nbsp;&nbsp;&nbsp;raise ValueError("Monto inválido")<br>
&nbsp;&nbsp;<br>
&nbsp;&nbsp;# ✅ Crea objeto válido<br>
&nbsp;&nbsp;return Pago(reserva=..., monto=...)
                </div>
                <div style="margin-top: 10px; font-weight: bold; color: #4facfe;">
                    Responsabilidad única: Construir objetos válidos
                </div>
            </div>
            
            <div class="box" style="border-color: #43e97b;">
                <h3 style="color: #43e97b; margin-top: 0;">4️⃣ Factory</h3>
                <div class="code-block" style="font-size: 12px;">
@staticmethod<br>
def crear_notificador(tipo='email'):<br>
&nbsp;&nbsp;# ✅ Decide qué crear<br>
&nbsp;&nbsp;if tipo == 'email':<br>
&nbsp;&nbsp;&nbsp;&nbsp;return NotificadorEmail()<br>
&nbsp;&nbsp;elif tipo == 'sms':<br>
&nbsp;&nbsp;&nbsp;&nbsp;return NotificadorSMS()<br>
&nbsp;&nbsp;elif tipo == 'whatsapp':<br>
&nbsp;&nbsp;&nbsp;&nbsp;return NotificadorWhatsApp()
                </div>
                <div style="margin-top: 10px; font-weight: bold; color: #43e97b;">
                    Responsabilidad única: Crear dependencias
                </div>
            </div>
        </div>
    </div>

    <h2>📊 Diagrama de Clases</h2>
    <div class="diagram-container">
        <div class="class-diagram">
            <div class="class-box" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white;">
                <div class="class-header">ProcesarPagoView</div>
                <div class="class-content">
                    + post(request)<br>
                    ─────────────────<br>
                    Captura datos HTTP y delega
                </div>
            </div>
            
            <div class="connection-line"></div>
            <div style="text-align: center; color: #666;">usa</div>
            <div class="connection-line"></div>
            
            <div class="class-box" style="background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); color: white;">
                <div class="class-header">PagoService</div>
                <div class="class-content">
                    - builder: PagoBuilder<br>
                    - factory: NotificadorFactory<br>
                    ─────────────────<br>
                    + procesar_pago(reserva, monto)
                </div>
            </div>
            
            <div style="display: flex; gap: 100px; justify-content: center; margin-top: 20px;">
                <div>
                    <div class="connection-line"></div>
                    <div style="text-align: center; color: #666;">usa</div>
                    <div class="connection-line"></div>
                </div>
                <div>
                    <div class="connection-line"></div>
                    <div style="text-align: center; color: #666;">usa</div>
                    <div class="connection-line"></div>
                </div>
            </div>
            
            <div style="display: flex; gap: 40px; justify-content: center;">
                <div class="class-box" style="background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%); color: white;">
                    <div class="class-header">PagoBuilder</div>
                    <div class="class-content">
                        - _reserva<br>
                        - _monto<br>
                        - _estado_pago<br>
                        ─────────────────<br>
                        + set_reserva(reserva)<br>
                        + set_monto(monto)<br>
                        + build() → Pago
                    </div>
                </div>
                
                <div class="class-box" style="background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%); color: white;">
                    <div class="class-header">NotificadorFactory</div>
                    <div class="class-content">
                        + crear_notificador(tipo)<br>
                        ─────────────────<br>
                        Retorna:<br>
                        • NotificadorEmail<br>
                        • NotificadorSMS<br>
                        • NotificadorWhatsApp
                    </div>
                </div>
            </div>
        </div>
    </div>

    <h2>✅ Beneficios - Principios SOLID</h2>
    <div class="diagram-container">
        <table class="benefit-table">
            <thead>
                <tr>
                    <th>Principio SOLID</th>
                    <th>Implementación en el Sistema</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>S</strong>ingle Responsibility</td>
                    <td>Cada clase tiene UNA responsabilidad: Vista maneja HTTP, Servicio orquesta, Builder construye, Factory crea</td>
                </tr>
                <tr>
                    <td><strong>O</strong>pen/Closed</td>
                    <td>Puedes agregar nuevos notificadores (WhatsApp, Telegram) sin modificar código existente</td>
                </tr>
                <tr>
                    <td><strong>L</strong>iskov Substitution</td>
                    <td>Cualquier NotificadorPago (Email, SMS, WhatsApp) puede usarse intercambiablemente</td>
                </tr>
                <tr>
                    <td><strong>I</strong>nterface Segregation</td>
                    <td>Interfaces pequeñas y específicas (NotificadorPago solo tiene enviar_notificacion)</td>
                </tr>
                <tr>
                    <td><strong>D</strong>ependency Inversion</td>
                    <td>El servicio depende de la abstracción NotificadorPago, no de implementaciones concretas</td>
                </tr>
            </tbody>
        </table>
    </div>

    <h2>🚀 Extensibilidad - Ejemplo Real</h2>
    <div class="diagram-container">
        <h3>¿Cómo agregar notificación por WhatsApp?</h3>
        
        <div class="highlight" style="background: #d4edda; border-color: #28a745;">
            <strong>✅ Solo necesitas modificar 1 archivo:</strong> infra/notificador_factory.py
        </div>
        
        <div style="margin-top: 20px;">
            <strong>Paso 1:</strong> Crear nueva clase NotificadorWhatsApp
            <div class="code-block">
class NotificadorWhatsApp(NotificadorPago):<br>
&nbsp;&nbsp;&nbsp;&nbsp;def enviar_notificacion(self, pago):<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Integración con API de WhatsApp<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print(f"WhatsApp: Pago de ${pago.monto} confirmado")<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return True
            </div>
        </div>
        
        <div style="margin-top: 20px;">
            <strong>Paso 2:</strong> Actualizar Factory
            <div class="code-block">
def crear_notificador(tipo='email'):<br>
&nbsp;&nbsp;&nbsp;&nbsp;if tipo == 'email':<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return NotificadorEmail()<br>
&nbsp;&nbsp;&nbsp;&nbsp;elif tipo == 'sms':<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return NotificadorSMS()<br>
&nbsp;&nbsp;&nbsp;&nbsp;elif tipo == 'whatsapp':  # ← NUEVA LÍNEA<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return NotificadorWhatsApp()  # ← NUEVA LÍNEA
            </div>
        </div>
        
        <div class="highlight" style="background: #fff3cd; border-color: #ffc107; margin-top: 20px;">
            <strong>🎯 NO necesitas modificar:</strong>
            <ul>
                <li>✅ views.py (Vista)</li>
                <li>✅ application/pago_service.py (Servicio)</li>
                <li>✅ domain/pago_builder.py (Builder)</li>
            </ul>
            <strong>Esto es el principio Open/Closed en acción!</strong>
        </div>
    </div>

    <h2>📝 Ejemplo de Uso Completo</h2>
    <div class="diagram-container">
        <div style="background: #e8f4f8; padding: 20px; border-radius: 8px; border-left: 4px solid #3498db;">
            <h3 style="margin-top: 0;">Request HTTP del Usuario</h3>
            <div class="code-block">
POST /pagos/procesar/<br>
Content-Type: application/json<br>
<br>
{<br>
&nbsp;&nbsp;"reserva_id": 123,<br>
&nbsp;&nbsp;"monto": 250000.00,<br>
&nbsp;&nbsp;"tipo_notificacion": "email"<br>
}
            </div>
        </div>
        
        <div style="background: #f0f9ff; padding: 20px; border-radius: 8px; border-left: 4px solid #10b981; margin-top: 20px;">
            <h3 style="margin-top: 0;">Response HTTP al Usuario</h3>
            <div class="code-block">
HTTP/1.1 201 Created<br>
Content-Type: application/json<br>
<br>
{<br>
&nbsp;&nbsp;"success": true,<br>
&nbsp;&nbsp;"pago_id": 456,<br>
&nbsp;&nbsp;"monto": "250000.00",<br>
&nbsp;&nbsp;"estado": "completado"<br>
}
            </div>
        </div>
    </div>

    <div class="highlight" style="margin-top: 40px; background: #e3f2fd; border-color: #2196f3;">
        <h3 style="margin-top: 0;">🎓 Conclusión</h3>
        <p>Esta arquitectura separa claramente las responsabilidades haciendo el código:</p>
        <ul>
            <li><strong>Mantenible:</strong> Cambios en una capa no afectan a otras</li>
            <li><strong>Testeable:</strong> Cada componente se puede probar aisladamente</li>
            <li><strong>Escalable:</strong> Fácil agregar nuevas funcionalidades</li>
            <li><strong>Profesional:</strong> Sigue las mejores prácticas de la industria</li>
        </ul>
    </div>

</body>
</html>
