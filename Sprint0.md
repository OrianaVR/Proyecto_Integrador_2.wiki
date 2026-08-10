
# Definición del Producto

## Sección 1. Generalidades del Proyecto

### Descripción del problema y su solución software

La empresa con la que trabajamos ofrece leasing de motocicletas a personas que trabajan como repartidores o conductores para plataformas como Rappi y Didi. Actualmente, todo el proceso de cobro y control de estos leasings se gestiona de forma manual y descentralizada: cada semana el equipo administrativo revisa una hoja de Excel para determinar cuánto le corresponde pagar a cada cliente (cuota semanal fija, más multas de tránsito o excedentes cuando aplica), notifica manualmente el cobro, verifica de forma manual si el pago se realizó, apaga la moto desde la aplicación de GPS si el cliente no paga, la vuelve a encender una vez recibido el pago, y registra cada transacción a mano. 

Este proceso es lento, propenso a errores humanos, y depende completamente de que un operador esté disponible para ejecutar cada paso.La solución de software que proponemos automatiza este flujo de extremo a extremo: envía recordatorios de pago automáticos, identifica con precisión cuánto debe pagar cada cliente, registra los pagos en tiempo real en un módulo financiero consultable tanto por la empresa como por el cliente, y controla el encendido/apagado del vehículo según el estado del pago, integrándose con el sistema de GPS que la empresa ya utiliza. De esta forma, se elimina la dependencia de procesos manuales, se reduce el margen de error y se agiliza la gestión de cobro y cartera.


***


### Personas y roles del proyecto

| Nombre | Correo institucional | Foto | Rol |
|---|---|---|---|
| Santiago Agudelo Burgos | rentamotosbc@gmail.com |<img src="https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/PHOTO-2026-08-08-17-48-54.jpg" width="80">  | Product Owner |
| Yan Frank Ríos López | yfriosl@eafit.edu.co |<img src="https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/PHOTO-2026-08-10-17-49-18.jpg" width="80">  | Developer |
| Oriana Nawal | novaloyesr@eafit.edu.co |<img src="https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/IMG_3158.JPG" width="80">  | Scrum Master |
| Ana Sofía Angarita Barrios | asangaritb@eafit.edu.co | <img src="https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/WhatsApp%20Image%202026-08-08%20at%2017.44.34.jpeg" width="80"> | UI Designer |
| Estefania Ramirez Gómez | eramirezg2@eafit.edu.co | <img src="https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/WhatsApp%20Image%202026-08-09%20at%2013.14.09.jpeg" width="80">| QA |
| Luis Miguel Mira Mejia | lmmiram@eafit.edu.co | <img src="https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/WhatsApp%20Image%202026-08-08%20at%2017.48.28.jpeg" width="80"> | Developer |


***

### Público objetivo y contexto

El sistema interactúa con los siguientes tipos de usuarios y sistemas externos:

**Usuarios humanos:**

* **Cliente / Arrendatario (rider):** persona natural que trabaja con plataformas de domicilios o transporte (Rappi, Didi, etc.) y ha adquirido una motocicleta bajo la modalidad de leasing con la empresa. Interactúa con el sistema para recibir notificaciones de cobro, realizar el pago de su cuota semanal, y consultar el estado de su leasing (cuotas pagadas, pendientes, multas o excedentes).

* **Administrador / Operador de la empresa:** empleado de la empresa de leasing encargado de supervisar la cartera de clientes, verificar pagos, gestionar excepciones (como acuerdos de pago o casos especiales), y consultar reportes financieros generales del negocio.

**Sistemas de software y hardware externos:**

* **Plataforma de GPS de terceros:** aplicación externa que la empresa utiliza para rastrear las motocicletas y que permite, a través de comandos, encender o apagar remotamente el vehículo. El sistema se integrará con esta plataforma mediante automatización (n8n), dado que no ofrece una API pública.

* **Sistema/canal de notificaciones:** herramienta mediante la cual se envían los recordatorios automáticos de pago a los clientes (ej. WhatsApp, SMS o correo electrónico).

* **Pasarela o registro de pagos:** mecanismo mediante el cual se confirma que un cliente realizó su pago (ej. comprobante de transferencia, integración con una pasarela de pagos, o registro manual validado).

* **Base de datos financiera:** repositorio donde se almacena el historial de cuotas, pagos, multas y excedentes de cada cliente, y que alimenta el módulo de consulta tanto para la empresa como para el cliente.



***

### Descripción del proceso de interacción

**Cliente (rider):**

>  1. Recibe una notificación automática recordándole el pago de su cuota semanal (incluyendo el valor exacto a pagar, sumando multas o excedentes si aplica).
>  2. Realiza el pago por el medio establecido.
>  3. El sistema confirma el pago y, si la moto había sido apagada por mora, la enciende automáticamente.
>  4. Puede ingresar en cualquier momento al módulo de consulta para ver su historial de pagos, cuotas pendientes y detalle de cargos adicionales.

**Administrador / Operador de la empresa:**

> 1. Consulta el panel administrativo para ver el estado general de la cartera (clientes al día, en mora, con pagos pendientes de verificar).
> 2. En caso de que el sistema no logre verificar un pago automáticamente (por ejemplo, comprobantes ambiguos), el operador puede revisar y confirmar manualmente.
> 3. Gestiona casos excepcionales, como acuerdos de pago o ajustes en el valor de la cuota de un cliente específico.
> 4. Consulta reportes financieros generales del negocio.

**Sistema (procesos automáticos):**

> 1. Todos los miércoles (o el día de cobro establecido), identifica automáticamente a cada cliente y el valor exacto que debe pagar.
> 2. Envía la notificación de cobro correspondiente a cada cliente.
> 3. Verifica si el pago fue realizado dentro del plazo establecido.
> 4. Si el cliente no paga, a la hora definida envía automáticamente el comando de apagado a la plataforma de GPS.
> 5. Cuando detecta el pago, envía el comando de encendido y actualiza el registro financiero del cliente.



***


### Glosario de términos

* **Leasing:** modalidad de financiamiento mediante la cual la empresa entrega una motocicleta al cliente a cambio de pagos periódicos, manteniendo la propiedad del vehículo hasta el cumplimiento del contrato.

* **Cuota:** valor fijo semanal que el cliente debe pagar por el uso de la motocicleta bajo el contrato de leasing.

* **Excedente:** valor adicional a la cuota fija que un cliente debe pagar por conceptos distintos al leasing (ej. daños, servicios adicionales).

* **Mora:** situación en la que un cliente no realiza el pago de su cuota dentro del plazo establecido.

* **Bloqueo/apagado remoto:** acción de desactivar el motor de la motocicleta a distancia mediante un comando enviado a través del sistema de GPS.

* **Rider:** persona que trabaja como repartidor o conductor para plataformas de domicilios o transporte bajo demanda (ej. Rappi, Didi).

* **Gig economy (economía de plataformas):** modelo laboral en el que las personas trabajan de forma independiente y flexible a través de plataformas digitales, recibiendo pagos periódicos (usualmente semanales) por su labor.

* **n8n:** herramienta de automatización de flujos de trabajo (workflow automation) de código abierto, utilizada para conectar sistemas o aplicaciones que no cuentan con una API pública disponible, mediante la automatización de acciones dentro de su interfaz.

* **API (Application Programming Interface):** interfaz que permite que dos sistemas de software se comuniquen entre sí de forma directa; en este proyecto, es relevante porque la plataforma de GPS utilizada por la empresa no ofrece una API pública.

* **Cartera:** conjunto total de clientes y contratos de leasing activos que administra la empresa.


***

## Sección 2. Determinación de necesidades

### Requisitos Funcionales

**Técnicas de elicitación empleadas:**

> 1. Entrevista con el cliente (representante de la empresa de leasing): se indagó sobre el proceso actual de cobro, cómo se calcula la cuota semanal, cómo se maneja el registro de multas y excedentes, y cómo se ejecuta hoy el apagado/encendido remoto de la moto vía la plataforma de GPS.

> 2. Análisis de documentación existente: se revisó la hoja de Excel que el equipo administrativo usa actualmente para calcular los pagos semanales, con el fin de identificar los datos, cálculos y pasos que el sistema debe reproducir o automatizar.

**Lista de requisitos funcionales** 

> **RF01** El sistema debe permitir registrar clientes (riders) con sus datos personales y su contrato de leasing. 

> **RF02** El sistema debe permitir registrar cada motocicleta y asociarla a su cliente correspondiente. 

> **RF03** El sistema debe calcular automáticamente el valor a pagar cada semana por cliente, incluyendo la cuota fija más multas de tránsito o excedentes cuando apliquen. 

> **RF04** El sistema debe enviar notificaciones automáticas de cobro a cada cliente indicando el valor exacto a pagar. 

> **RF05** El sistema debe permitir registrar el pago realizado por el cliente (de forma manual o mediante validación de comprobante).

> **RF06** El sistema debe verificar automáticamente si el pago fue realizado dentro del plazo establecido. 

> **RF07** El sistema debe enviar, mediante integración con la plataforma de GPS (vía n8n), el comando de apagado remoto de la moto cuando el cliente no pague a tiempo. 
> RF08 El sistema debe enviar el comando de encendido remoto de la moto una vez se confirme el pago. 

> **RF09** El sistema debe permitir al cliente consultar su historial de pagos, cuotas pendientes y cargos adicionales (multas/excedentes). 

> **RF10** El sistema debe ofrecer un panel administrativo donde el operador consulte el estado general de la cartera (clientes al día, en mora, pagos pendientes de verificar). 

> **RF11** El sistema debe permitir al operador confirmar manualmente pagos cuando la verificación automática no sea concluyente. 

> **RF12** El sistema debe permitir gestionar casos excepcionales, como acuerdos de pago o ajustes en el valor de la cuota de un cliente específico. 

> **RF13** El sistema debe generar reportes financieros generales del negocio para la empresa. 


***


### Análisis de la competencia

LeaseControl: La primera solución identificada es LeaseControl, desarrollada por Gurtam sobre su plataforma Wialon, cuyo costo se maneja bajo cotización empresarial y no está publicado. Esta solución está pensada específicamente para vehículos arrendados o financiados, y permite bloquear el motor de forma remota y enviar notificaciones cuando el vehículo sale de una zona definida o cuando el cliente se atrasa en los pagos. Sin embargo, no calcula automáticamente cuotas semanales, multas o excedentes, ni ofrece un módulo donde el cliente pueda consultar su historial de pagos, ya que solo actúa sobre el estado del contrato que la empresa registra manualmente.

Navixy: La segunda solución es Navixy, una plataforma de gestión de flotas (MRM) cuyo costo también se maneja bajo cotización, que ofrece bloqueo remoto del encendido del vehículo desde web o aplicación móvil como herramienta preventiva. No obstante, es una solución genérica de rastreo de flotas que no está diseñada para el negocio de leasing por cuotas, por lo que no calcula pagos, no notifica cobros ni gestiona cartera de clientes, limitándose únicamente al control del vehículo. 

GPS Movil Col: La tercera solución es GPS Movil Col, de la empresa Skytech Logic SAS, una aplicación gratuita (aunque el hardware y el servicio de rastreo tienen costo aparte) que permite administrar flotas con apagado y encendido remoto, alarmas y estadísticas gerenciales. Sin embargo, al igual que las anteriores, está orientada a la gestión general de activos y no al ciclo específico de leasing con riders, por lo que no maneja cuotas semanales, multas ni un módulo de autoconsulta para el cliente final. 


***

## Sección 3. User Story Mapping y Backlog del Producto

### Story Mapping

<img width="986" height="1013" alt="Story_Mapping_BikeLeasing" src="https://github.com/user-attachments/assets/8cfd9117-ebb6-4f37-9cb3-f9465e4d96fc" />


LINK : [STORY MAPPING](https://miro.com/welcomeonboard/VEhCT29VdHFka2lsSFpzTjYxSWIrK3A0RW1mMXM5TXdVSVM5eHV2UjA0NGo4My9iUDJRYjM1b2RTaktrbjFjRjM3c2thRHJpVlJxV2lBeVg0ejdJK3hnK1ZMNmJSOEhrNUVKU25GdEU5UitlVW9BSWdtekxWSkprOXlsTEwxNFlNakdSWkpBejJWRjJhRnhhb1UwcS9BPT0hdjE=?share_link_id=15960086887)

***

### Backlog

<img width="1294" height="560" alt="image" src="https://github.com/user-attachments/assets/8ddd6121-18da-4e12-bb3f-e2894f2c6920" />

LINK PRINCIPAL : [BACKLOG](https://github.com/users/OrianaVR/projects/5)


***


### Sprint 1 Planning


***
# Diseño de la Arquitectura

### Alcance

El MVP se enfoca en resolver el flujo operativo central del leasing (cálculo, cobro y control del vehículo), dejando para fases posteriores las funcionalidades de mayor complejidad o menor urgencia.
 
**Incluido en el MVP:**
- Registro y gestión de clientes, motocicletas y contratos de leasing.
- Cálculo automático de la cuota semanal (cuota fija + multas/recargos cuando existan).
- Envío automático de recordatorios de pago por WhatsApp, respetando el ciclo semanal (cobro los miércoles).
- Registro de pagos y actualización del estado de cuenta en tiempo real.
- Integración con el GPS existente para encender/apagar la moto según estado de pago, con modo semiautomático de respaldo si la automatización completa no puede validarse a tiempo.
- Módulo financiero básico: consulta de historial de pagos y estado del contrato, tanto para la empresa como para el cliente.
**Fuera del alcance del MVP (fases futuras):**
- Módulo de inteligencia artificial para scoring de riesgo de incumplimiento.
- Integraciones con software contable externo (Siigo, Alegra).
- Pasarela de pagos automatizada (en el MVP la verificación puede requerir confirmación manual del comprobante).
- Soporte multiempresa (multi-tenant) — el MVP se diseña para una sola empresa cliente.
- Aplicación móvil nativa (el MVP es una aplicación web responsive).

***


### Dimensiones del sistema y Requisitos no funcionales

**Dimensiones esperadas:**
 
| Dimensión | Valor esperado |
|---|---|
| Usuarios administrativos/cobranza concurrentes | 3 – 15 |
| Clientes / motocicletas gestionadas | 100 – 1.000 |
| Carga de trabajo | Concentrada entre martes en la noche y miércoles (día de cobro) |
| Peticiones por segundo | Bajas (decenas de operaciones concurrentes, no miles) |
| Tiempo de respuesta esperado | < 2 segundos en consultas y registros del panel administrativo |
 
**Requisitos no funcionales:**
- **Seguridad:** autenticación con JWT, control de acceso basado en roles (administrador, cobranza, cliente), cifrado de datos en tránsito (HTTPS) y en reposo.
- **Disponibilidad:** operatividad garantizada especialmente el día de cobro (miércoles); uptime objetivo cercano al 99%.
- **Usabilidad:** interfaz simple y clara para personal no necesariamente técnico.
- **Accesibilidad:** diseño responsive para computador y dispositivos móviles, ya que el personal de cobranza puede operar en campo.
- **Auditabilidad:** registro histórico (logs) de cada acción financiera y de cada cambio de estado de la motocicleta, para trazabilidad ante disputas.
- **Escalabilidad:** arquitectura modular que permita crecer en número de clientes/motos sin rediseño mayor, y que facilite añadir el módulo de IA más adelante.
- **Mantenibilidad:** separación clara de responsabilidades entre frontend, backend, automatización e integración con terceros.

***

### Modelado del dominio

| Entidad | Descripción |
|---|---|
| **Cliente** | Persona que arrienda la motocicleta; incluye datos de contacto y estado general de la relación. |
| **Contrato** | Acuerdo de leasing entre cliente y empresa; define el valor de la cuota fija y la vigencia. |
| **Motocicleta** | Vehículo arrendado, con su identificador y el dispositivo GPS asociado. |
| **Cuota** | Obligación semanal derivada del contrato, con periodo, valor y estado (pendiente, pagada, vencida). |
| **Multa / Recargo** | Cargo adicional asociado a una cuota específica (por ejemplo, una multa de tránsito). |
| **Pago** | Transacción registrada que abona a una o varias cuotas. |
| **Estado Moto** | Histórico de encendido/apagado de la motocicleta, vinculado a la razón (pago/incumplimiento). |
| **Usuario** | Personal interno del sistema (administrador, cobranza) con su rol asociado. |
 
<img width="1139" height="2069" alt="image" src="https://github.com/user-attachments/assets/a2148c64-5439-48c2-8bc8-da40635fd137" />


***

### Descripción de los componentes

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| **Frontend web** | Next.js + Tailwind CSS | Panel administrativo para el personal de cobranza/operaciones y portal de consulta para el cliente final. Consume la API del backend vía HTTP. |
| **Backend / API** | Node.js con NestJS | Contiene la lógica de negocio (cálculo de cuotas, gestión de pagos, clientes, motos, contratos) y expone endpoints REST consumidos por el frontend y por n8n. |
| **Base de datos** | PostgreSQL | Almacena de forma relacional toda la información del dominio, garantizando integridad y trazabilidad. |
| **Motor de automatización** | n8n (self-hosted) | Orquesta procesos programados (cálculo semanal de cuotas, disparo de recordatorios) y la integración con la app del proveedor de GPS. |
| **Servicio de notificaciones** | WhatsApp Business API / Email | Canal por el cual se entregan los recordatorios de pago y confirmaciones, invocado desde n8n. |
| **Integración GPS** | Flujo dentro de n8n | Interactúa con la app del proveedor de GPS para encender/apagar la motocicleta; incluye el flujo de respaldo semiautomático. |
| **Módulo de autenticación y autorización** | JWT | Gestiona el acceso mediante roles diferenciados (administrador, cobranza, cliente), integrado en el backend. |
| **Infraestructura cloud** | Railway / Render / DigitalOcean | Hospeda backend, base de datos y n8n. |

***

### Diagrama de componentes del sistema

<img width="2200" height="1848" alt="image" src="https://github.com/user-attachments/assets/a18cd962-3194-4776-900f-fd958a5ab3a7" />

- **Arquitectura por capas en lugar de microservicios:** dado el volumen esperado (decenas de operaciones concurrentes, cientos de clientes), una arquitectura modular pero desplegada como una unidad reduce la complejidad operativa y el costo, sin sacrificar la posibilidad de separar componentes en el futuro (por ejemplo, aislar el módulo de IA como servicio independiente).
- **PostgreSQL como base de datos relacional:** las entidades del dominio (cliente, contrato, cuota, multa, pago) tienen relaciones fuertes entre sí y requieren integridad transaccional, algo que un motor relacional garantiza mejor que uno NoSQL para este tipo de información financiera.
- **n8n como capa de automatización separada del backend:** aísla el punto de mayor riesgo técnico del proyecto —la integración con el proveedor de GPS sin API pública— del núcleo del sistema. Si esta automatización falla o debe ajustarse, no compromete la disponibilidad del backend ni de la base de datos, y permite implementar el flujo de respaldo semiautomático sin rediseñar el resto de la arquitectura.
- **Autenticación basada en JWT con roles diferenciados:** responde directamente al requisito no funcional de seguridad, separando claramente lo que puede hacer el personal administrativo de lo que puede ver el cliente final.
- **Infraestructura cloud liviana:** al no requerir alta concurrencia ni procesamiento intensivo, un proveedor como Railway o Render ofrece el balance adecuado entre costo, simplicidad de despliegue y disponibilidad para una empresa pyme.
- **Separación entre notificaciones y lógica de negocio:** el servicio de notificaciones se invoca desde n8n en lugar de estar embebido en el backend, lo que facilita cambiar de proveedor de mensajería en el futuro sin tocar la lógica central del sistema.



***

# Diseño de Interfaces

### Prototipo

<img width="1364" height="627" alt="image" src="https://github.com/user-attachments/assets/58642c86-6dcb-483d-8eb3-7af2ad543e54" />
<img width="1360" height="626" alt="image" src="https://github.com/user-attachments/assets/eee11a70-7f2e-49d0-87c5-d758b569542e" />
<img width="1354" height="587" alt="image" src="https://github.com/user-attachments/assets/5af4429b-9848-4ee5-b875-2bdc04c46f86" />
<img width="1359" height="630" alt="image" src="https://github.com/user-attachments/assets/ca388a45-11c2-45d0-afef-be6bfec6803d" />
<img width="1362" height="612" alt="image" src="https://github.com/user-attachments/assets/e8216ea4-7ec1-4f62-8503-150731ae79fe" />
<img width="1329" height="628" alt="image" src="https://github.com/user-attachments/assets/22dbe6f1-1e5f-4087-a37b-1500a6f714e9" />



LINK : [MOCKUP INTERACTIVO](https://www.figma.com/make/Qbc0kAjPMiWhV6mZoB8KAB/Dashboard-de-administraci%C3%B3n-de-leasing?fullscreen=1&t=tO6DPTELmYABXXdq-1&code-node-id=0-6)

### Prueba de prototipo
No fue posible presentar el prototipo de diseño al product owner ya que este se encuentra en un viaje. No tenemos la potestad de decir si los diseños fueron aceptados o no. Para la próxima reunión con el product owner se espera presentarle los diseños y determinar cual sera el diseño definitivo


# Ceremonias

Nos reunimos en diferentes plataformas para planear la solucion de nuestro proyecto, dividiendonos en diferentes roles y tareas.

<img width="1170" height="617" alt="image" src="https://github.com/user-attachments/assets/18a382d9-5dda-4ac2-a0d3-e87fa1b4bafa" />
<img width="739" height="1600" alt="image" src="https://github.com/user-attachments/assets/c4ee7349-2587-467f-bc96-ebf25678c034" />
<img width="739" height="1600" alt="image" src="https://github.com/user-attachments/assets/e6acc3e9-241f-4e65-b0af-62e67c0c995a" />

