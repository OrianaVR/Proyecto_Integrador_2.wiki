
# Definicion del Producto

## Sección 1. Generalidades del Proyecto

### Descripción del problema y su solución software

La empresa con la que trabajamos ofrece leasing de motocicletas a personas que trabajan como repartidores o conductores para plataformas como Rappi y Didi. Actualmente, todo el proceso de cobro y control de estos leasings se gestiona de forma manual y descentralizada: cada semana el equipo administrativo revisa una hoja de Excel para determinar cuánto le corresponde pagar a cada cliente (cuota semanal fija, más multas de tránsito o excedentes cuando aplica), notifica manualmente el cobro, verifica de forma manual si el pago se realizó, apaga la moto desde la aplicación de GPS si el cliente no paga, la vuelve a encender una vez recibido el pago, y registra cada transacción a mano. 

Este proceso es lento, propenso a errores humanos, y depende completamente de que un operador esté disponible para ejecutar cada paso.La solución de software que proponemos automatiza este flujo de extremo a extremo: envía recordatorios de pago automáticos, identifica con precisión cuánto debe pagar cada cliente, registra los pagos en tiempo real en un módulo financiero consultable tanto por la empresa como por el cliente, y controla el encendido/apagado del vehículo según el estado del pago, integrándose con el sistema de GPS que la empresa ya utiliza. De esta forma, se elimina la dependencia de procesos manuales, se reduce el margen de error y se agiliza la gestión de cobro y cartera.


***


### Personas y roles del proyecto


***

### Público objetivo y contexto

El sistema interactúa con los siguientes tipos de usuarios y sistemas externos:

**Usuarios humanos:**

* **Cliente / Arrendatario (rider): **persona natural que trabaja con plataformas de domicilios o transporte (Rappi, Didi, etc.) y ha adquirido una motocicleta bajo la modalidad de leasing con la empresa. Interactúa con el sistema para recibir notificaciones de cobro, realizar el pago de su cuota semanal, y consultar el estado de su leasing (cuotas pagadas, pendientes, multas o excedentes).

* **Administrador / Operador de la empresa:** empleado de la empresa de leasing encargado de supervisar la cartera de clientes, verificar pagos, gestionar excepciones (como acuerdos de pago o casos especiales), y consultar reportes financieros generales del negocio.

**Sistemas de software y hardware externos:**

* **Plataforma de GPS de terceros:** aplicación externa que la empresa utiliza para rastrear las motocicletas y que permite, a través de comandos, encender o apagar remotamente el vehículo. El sistema se integrará con esta plataforma mediante automatización (n8n), dado que no ofrece una API pública.

* **Sistema/canal de notificaciones:** herramienta mediante la cual se envían los recordatorios automáticos de pago a los clientes (ej. WhatsApp, SMS o correo electrónico).

* **Pasarela o registro de pagos:** mecanismo mediante el cual se confirma que un cliente realizó su pago (ej. comprobante de transferencia, integración con una pasarela de pagos, o registro manual validado).

* **Base de datos financiera:** repositorio donde se almacena el historial de cuotas, pagos, multas y excedentes de cada cliente, y que alimenta el módulo de consulta tanto para la empresa como para el cliente.


***

### Descripción del proceso de interacción

**Cliente (rider):**

 1. Recibe una notificación automática recordándole el pago de su cuota semanal (incluyendo el valor exacto a pagar, sumando multas o excedentes si aplica).
 2. Realiza el pago por el medio establecido.
 3. El sistema confirma el pago y, si la moto había sido apagada por mora, la enciende automáticamente.
 4. Puede ingresar en cualquier momento al módulo de consulta para ver su historial de pagos, cuotas pendientes y detalle de cargos adicionales.

**Administrador / Operador de la empresa:**

1. Consulta el panel administrativo para ver el estado general de la cartera (clientes al día, en mora, con pagos pendientes de verificar).
2. En caso de que el sistema no logre verificar un pago automáticamente (por ejemplo, comprobantes ambiguos), el operador puede revisar y confirmar manualmente.
3. Gestiona casos excepcionales, como acuerdos de pago o ajustes en el valor de la cuota de un cliente específico.
4. Consulta reportes financieros generales del negocio.


***


### Glosario de términos

***

## Sección 2. Determinación de necesidades

### Requisitos Funcionales
### Análisis de la competencia

***
## Sección 3. User Story Mapping y Backlog del Producto

### Story Mapping
### Backlog
### Sprint 1 Planning


***
# Diseño de la Arquitectura

### Alcance
### Dimensiones del sistema y Requisitos no funcionales
### Modelado del dominio
### Descripción de los componentes
### Diagrama de componentes del sistema


***

# Diseño de Interfaces

### Prototipo
### Prueba de prototipo




