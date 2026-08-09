
# Definición del Producto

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


LINK : [BACKLOG](https://trello.com/invite/b/6a77b974358cdccca25cb532/ATTI5eceba539bdad3e655960b02a666d4b1437DB456/product-backlog-leasing-bikes)


***


### Sprint 1 Planning


***
# Diseño de la Arquitectura

### Alcance

Se refiere al alcance que tendrá el MVP a desarrollar con respecto a la solución completa planteada.


***


### Dimensiones del sistema y Requisitos no funcionales

Descripción de tiempos esperados en el sistema, cantidad de usuarios que lo usaran, peticiones a recibir por segundo, y otras dimensiones y medidas que den claridad sobre el tamaño de los escenarios donde será usado el sistema.Adicionar cualesquiera otros requisitos no funcionales a tener en cuenta, como seguridad, accesibilidad, usabilidad, etc.

***

### Modelado del dominio

Enumerar y describir las principales entidades que componen el dominio del negocio y la solución planteada.Incluir algún diagrama que muestre cómo se relacionan estas entidades. Por ejemplo: diagrama de clases, diagrama entidad relación, diagrama de contextos acotados, etc.

***

### Descripción de los componentes

Enumerar y describir los componentes y subsistemas de la arquitectura del proyecto. Especificar las tecnologías que se van a utilizar para implementar dicho componente.
Un componente es una parte modular, que desempeña una función específica dentro de un sistema y puede interactuar con otros componentes a través de interfaces.

***

### Diagrama de componentes del sistema

Diagrama que muestre la solución arquitectónica del sistema.
Justifique el diseño propuesto, acorde al tipo de aplicación y los requisitos no funcionales prioritarios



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




