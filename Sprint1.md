# Caso de Negocio — rentamotosbc

## Sección 1. Descripción del Negocio

| | |
|---|---|
| **Descripción del Negocio** | rentamotosbc es una empresa que ofrece **leasing de motocicletas** a personas que trabajan como repartidores o conductores para plataformas de economía gig (Rappi, Didi, entre otras). Bajo este modelo, la empresa entrega una motocicleta al cliente (rider) a cambio de una cuota semanal fija, conservando la propiedad del vehículo hasta el cumplimiento del contrato. Actualmente, todo el proceso de cobro y control de cartera se gestiona de forma **manual y descentralizada**: el equipo administrativo revisa semanalmente una hoja de Excel para calcular cuánto debe pagar cada cliente (cuota fija + multas de tránsito o excedentes cuando aplica), notifica el cobro manualmente, verifica el pago manualmente, apaga la moto vía GPS si no hay pago y la enciende de nuevo al recibirlo, y registra cada transacción a mano. Este proceso es lento, propenso a errores humanos y depende de la disponibilidad de un operador para cada paso. |
| **Misión y Visión**| **Misión:** Facilitar el acceso a herramientas de trabajo —como motocicletas— para las personas que hacen parte de la economía de plataformas (riders), mediante un modelo de leasing simple, transparente y con una gestión de cartera automatizada, eficiente y libre de errores. **Visión:** Ser la solución de referencia en la gestión de leasing de vehículos para trabajadores de plataformas digitales en Colombia, reconocida por automatizar de punta a punta el ciclo de cobro y control de flota. **Coherencia con la solución propuesta:** la solución automatiza justamente el cuello de botella operativo descrito arriba (cobro, verificación de pago, control remoto del vehículo), permitiendo escalar la cartera sin escalar el equipo administrativo, y dando a los riders visibilidad clara de su situación financiera. |

## Sección 2. Análisis del Mercado

| | |
|---|---|
| **Investigación de mercado** | Se identificaron tres soluciones existentes que abordan parcialmente el problema (gestión de flotas con bloqueo remoto), pero ninguna cubre el ciclo específico de leasing por cuotas para riders:<br><br>**LeaseControl** (Gurtam/Wialon, costo bajo cotización): pensada para vehículos arrendados/financiados, con bloqueo remoto y notificaciones por atraso en pagos; no calcula cuotas/multas automáticamente ni ofrece autoconsulta al cliente.<br><br>**Navixy** (MRM, costo bajo cotización): bloqueo remoto de encendido vía web/app; es una plataforma genérica de rastreo de flotas, no diseñada para leasing por cuotas, no notifica cobros ni gestiona cartera.<br><br>**GPS Movil Col** (Skytech Logic SAS, app gratuita, hardware aparte): apagado/encendido remoto, alarmas, estadísticas gerenciales; orientada a gestión general de activos, no al ciclo de leasing con riders.<br><br>**Conclusión:** el mercado tiene herramientas maduras de rastreo/bloqueo remoto, pero ninguna integra ese control con el cálculo automático de cuotas, cobro, verificación de pago y autoconsulta financiera propios de un leasing por cuotas semanales — ese es el espacio de oportunidad del producto. |
| **Segmentación del Mercado** | **1. Empresas de leasing de vehículos de dos ruedas para economía gig** (segmento primario, representado hoy por rentamotosbc): pymes con carteras de decenas a cientos de clientes, procesos de cobro manuales, necesidad de control remoto como garantía.<br><br>**2. Riders/trabajadores de plataformas** (Rappi, Didi, etc.): dependen de un vehículo arrendado para generar ingresos diarios; necesitan claridad sobre cuánto y cuándo pagar, y recuperar rápido el uso del vehículo tras pagar.<br><br>**3. (Fuera del alcance inicial) Otras empresas de leasing de activos con GPS** (bicicletas eléctricas, patinetas, carga liviana): oportunidad de expansión futura.<br><br>El segmento 1 necesita reducir carga operativa y riesgo de mora; el segmento 2 necesita transparencia y rapidez en la confirmación de pago. |
| **Clientes Objetivo** | **Administrador/Operador de la empresa de leasing** (primario): personal de cobranza/administración; necesita eliminar el cálculo manual en Excel y tener visibilidad centralizada de la cartera. Preferiría esta solución sobre LeaseControl/Navixy/GPS Movil Col porque cierra el ciclo completo (cálculo → cobro → verificación → bloqueo/desbloqueo) que hoy se hace a mano.<br><br>**Cliente/Rider** (secundario): trabaja para Rappi/Didi y arrienda su moto; necesita saber exactamente cuánto debe pagar cada semana y recuperar el uso de la moto de inmediato tras pagar, sin depender de que un operador esté disponible. |

## Sección 3. Producto o Servicio

| | |
|---|---|
| **Descripción del Producto / Servicio** | rentamotosbc es una **aplicación web responsive** que automatiza de extremo a extremo el ciclo de cobro y control de flota de un negocio de leasing de motocicletas, apoyando directamente el servicio central del cliente (el arrendamiento de motos). Funcionalidades del MVP: registro y gestión de clientes/motos/contratos; cálculo automático de la cuota semanal (fija + multas/excedentes); notificaciones automáticas de cobro por WhatsApp; registro y verificación de pagos con actualización en tiempo real; integración con la plataforma de GPS (vía n8n) para encender/apagar la moto según el estado del pago, con flujo semiautomático de respaldo; módulo financiero de autoconsulta para empresa y cliente; gestión de excepciones (confirmación manual de pagos ambiguos, acuerdos de pago). Fuera del alcance del MVP: scoring de riesgo con IA, integración contable externa, pasarela de pagos automatizada, multiempresa y app móvil nativa. |
| **Propuesta de Valor** | **Elimina el cálculo y cobro manual** (cuota automática + recordatorios automáticos — RF03, RF04). **Reduce el riesgo de mora y error humano** (verificación automática de pago, confirmación manual solo en casos ambiguos — RF05, RF06, RF11). **Control del vehículo sin depender de un operador 24/7** (integración GPS para encendido/apagado automático — RF07, RF08). **Transparencia y trazabilidad para ambas partes** (autoconsulta para el cliente + panel administrativo con reportes — RF09, RF10, RF12, RF13). En resumen: rentamotosbc convierte un proceso manual, lento y propenso a errores en un flujo automatizado de cobro y control de flota, sin sacrificar la intervención humana donde realmente se necesita. |


### Tabla de Casos de Prueba - Sprint 1:
- A continuación se muestran los respectivos casos de prueba y las evidencias únicamente para cada una de las historias de usuario que fueron implementadas en este sprint 1 , sin embargo , se encuentran todas las HU con sus criterios de aceptación y casos de prueba en la página respectiva del backlog: https://github.com/users/OrianaVR/projects/5


| HU | CP ID | Caso de Prueba | Resultado Esperado | Estado |
| :--- | :--- | :--- | :--- | :---: |
| **HU-01** Notificación de cobro | CP-HU01-01 | Ejecución del job automático de cobro para cuotas que vencen en ≤24 horas | Creación automática de la notificación de cobro en el sistema | ✅ Exitoso |
| **HU-01** Notificación de cobro | CP-HU01-02 | Reejecución del job automático sobre cuotas que ya poseen notificación enviada | Prevención de duplicación manteniendo el conteo original | ✅ Exitoso |
| **HU-06** Iniciar sesión seguro | CP-HU06-01 | Autenticación e inicio de sesión con credenciales válidas y cuenta activa | Redirección exitosa al panel según el rol y generación del token | ✅ Exitoso |
| **HU-06** Iniciar sesión seguro | CP-HU06-02 | Intento de inicio de sesión ingresando una contraseña incorrecta | Denegación de acceso y despliegue del mensaje "Credenciales inválidas" | ✅ Exitoso |
| **HU-07** Registrar clientes y asociar motos | CP-HU07-01 | Registro completo de datos únicos de cliente, vehículo y contrato por el administrador | Creación unificada de cliente, motocicleta y contrato en la base de datos | ✅ Exitoso |
| **HU-07** Registrar clientes y asociar motos | CP-HU07-02 | Intento de registro utilizando una placa de vehículo que ya existe en el sistema | Rechazo inmediato de la operación retornando el error `PLATE_EXISTS` | ✅ Exitoso |
| **HU-08** Gestionar roles y permisos | CP-HU08-01 | Petición a ruta administrativa autenticada mediante token con rol de administrador | Aprobación de la solicitud con respuesta exitosa `200 OK` | ✅ Exitoso |
| **HU-08** Gestionar roles y permisos | CP-HU08-02 | Petición a la API de clientes autenticada mediante token con rol de cliente/rider | Bloqueo de la petición retornando estado `403` por falta de permisos | ✅ Exitoso |
| **HU-09** Registrar cuota semanal | CP-HU09-01 | Registro de una nueva cuota semanal asignada a un contrato existente | Creación de la cuota en backend y actualización del saldo del contrato | ✅ Exitoso |
| **HU-09** Registrar cuota semanal | CP-HU09-02 | Intento de registro duplicado para un número de cuota existente en el contrato | Rechazo de la transacción retornando la validación `FEE_EXISTS` | ✅ Exitoso |
| **HU-12** Calcular total semanal | CP-HU12-01 | Invocar la calculadora del total del contrato enviando monto y cuotas válidas | Retorno del cálculo matemático consolidado exacto en la API | ✅ Exitoso |
| **HU-12** Calcular total semanal | CP-HU12-02 | Invocar la calculadora enviando un monto igual a cero (`montoSemanal: 0`) | Rechazo de la solicitud devolviendo una respuesta con código `400` | ✅ Exitoso |
| **HU-13** Registrar pago con comprobante | CP-HU13-01 | Registro de pago adjuntando un archivo de comprobante PDF en tamaño permitido | Confirmación de pago y almacenamiento del archivo adjunto en servidor | ✅ Exitoso |
| **HU-13** Registrar pago con comprobante | CP-HU13-02 | Intento de subida de un comprobante que supera el tamaño máximo de 5MB | Rechazo automático de la carga notificando exceso de tamaño | ✅ Exitoso |
| **HU-16** Registrar fecha y hora | CP-HU16-01 | Verificación de persistencia de marca de tiempo tras registrar un nuevo pago | Inclusión de la fecha y hora exacta con marca de tiempo ISO en el registro | ✅ Exitoso |
| **HU-16** Registrar fecha y hora | CP-HU16-02 | Comprobación de la inmutabilidad de los registros de pagos almacenados | Ausencia total de rutas de edición (`PUT`/`PATCH`) en el servidor | ✅ Exitoso |
| **HU-17** Apagado automático de motos | CP-HU17-01 | Ejecución del job automático de corte sobre contratos con mora ≥7 días | Envío del comando de apagado al GPS y generación de la alerta | ✅ Exitoso |
| **HU-17** Apagado automático de motos | CP-HU17-02 | Reejecución del job automático sobre un vehículo que ya se encuentra apagado | Omisión de envío de comandos repetidos y no duplicación de alertas | ✅ Exitoso |
| **HU-19** Control manual de moto | CP-HU19-01 | Envío del comando manual encender/apagar desde el panel de administración | Cambio inmediato del estado del vehículo reflejado visualmente en la UI | ✅ Exitoso |
| **HU-19** Control manual de moto | CP-HU19-02 | Intento de envío de comando remoto hacia una moto que figura sin señal | Rechazo de la instrucción retornando el error `GPS_NO_SIGNAL` | ✅ Exitoso |
| **HU-20** Alerta por fallo remoto | CP-HU20-01 | Consulta del módulo de desactivaciones tras la generación de alertas del sistema | Despliegue de la alerta en la lista indicando su nivel de urgencia | ✅ Exitoso |
| **HU-20** Alerta por fallo remoto | CP-HU20-02 | Acción del administrador para marcar una alerta pendiente como atendida | Remoción de la alerta activa y actualización del estado en base de datos | ✅ Exitoso |
| **HU-21** Consultar historial de pagos | CP-HU21-01 | Consulta de la sección de estado por parte de un cliente con pagos registrados | Despliegue de la lista histórica de transacciones en orden descendente | ✅ Exitoso |
| **HU-21** Consultar historial de pagos | CP-HU21-02 | Consulta de la sección de estado por parte de un cliente nuevo sin pagos | Despliegue del mensaje amigable "Sin historial." en la interfaz | ✅ Exitoso |
| **HU-22** Consultar próxima cuota | CP-HU22-01 | Consulta de la API del cliente para obtener la proyección de la cuota | Retorno de la respuesta JSON conteniendo el campo `proximaCuota` | ✅ Exitoso |
| **HU-23** Consultar estado de cartera | CP-HU23-01 | Carga del panel principal de administración para revisión de métricas general | Visualización de las 4 tarjetas de KPIs (motos, mora, recaudos) | ✅ Exitoso |
| **HU-23** Consultar estado de cartera | CP-HU23-02 | Filtrado dinámico de la tabla de cartera mediante el campo de búsqueda | Actualización inmediata en tiempo real de los resultados en la interfaz | ✅ Exitoso |

---

### Evidencias de Ejecución de Pruebas (Sprint 1)

#### CP-HU01-01: Notificación automática de cobro
![CP-HU01-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2015.png)

---

#### CP-HU01-02: Control de notificaciones duplicadas
![CP-HU01-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2016.png)

---

#### CP-HU06-01: Autenticación e inicio de sesión exitoso
![CP-HU06-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%201.png)

---

#### CP-HU06-02: Bloqueo por credenciales inválidas
![CP-HU06-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%202.jpg)

---

#### CP-HU07-01: Registro completo de cliente y motocicleta
![CP-HU07-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%203.jpg)

---

#### CP-HU07-02: Rechazo de placa duplicada
![CP-HU07-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%204.jpg)

---

#### CP-HU08-01: Verificación de permisos de administrador
![CP-HU08-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2024.png)

---

#### CP-HU08-02: Bloqueo de acceso no autorizado (403 Forbidden)
![CP-HU08-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2025.png)

---

#### CP-HU09-01: Registro de cuota semanal fija
![CP-HU09-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2014.png)

---

#### CP-HU09-02: Validación de cuota duplicada
![CP-HU09-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2017.png)

---

#### CP-HU12-01: Cálculo automático de total semanal
![CP-HU12-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2018.png)

---

#### CP-HU12-02: Rechazo de cálculo con valor cero
![CP-HU12-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2019.png)

---

#### CP-HU13-01: Registro de pago con comprobante válido
![CP-HU13-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2020.png)

---

#### CP-HU13-02: Rechazo por archivo de peso excesivo (>5MB)
![CP-HU13-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2021.png)

---

#### CP-HU16-01: Auditoría y marca de tiempo ISO en pagos
![CP-HU16-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2020.png)

---

#### CP-HU16-02: Comprobación de inmutabilidad de pagos
![CP-HU16-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2022.png)

---

#### CP-HU17-01: Apagado automático de motocicleta por mora
![CP-HU17-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%207%20.png)

---

#### CP-HU17-02: Prevención de envío duplicado de apagado
![CP-HU17-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2026.png)

---

#### CP-HU19-01: Control manual de encendido/apagado en interfaz
![CP-HU19-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%205.2.jpg)

---

#### CP-HU19-02: Control de error por falta de señal GPS
![CP-HU19-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%206%20.png)

---

#### CP-HU20-01: Despliegue de alertas de control remoto
![CP-HU20-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%208.png)

---

#### CP-HU20-02: Gestión y remoción de alertas por el administrador
![CP-HU20-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%209.png)

---

#### CP-HU21-01: Consulta de historial de pagos del cliente
![CP-HU21-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2010.png)

---

#### CP-HU21-02: Despliegue de estado sin historial
![CP-HU21-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2011.png)

---

#### CP-HU22-01: Proyección de próxima cuota en API
![CP-HU22-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2023.png)

---

#### CP-HU23-01: Dashboard de estado de cartera
![CP-HU23-01](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2012.png)

---

#### CP-HU23-02: Filtro dinámico en tiempo real
![CP-HU23-02](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Imagen%2013.png)


# Reporte de Errores (Bugs) — Sprint 1

| ID Bug | HU Relacionada | CP Relacionado | Título | Severidad | Estado |
|---|---|---|---|---|---|
| BUG-001 | HU-09 (#21) | CP-HU09-02 | `POST /api/cuotas` no valida montos negativos | Media | Abierto |
| BUG-002 | HU-13 (#25) | CP-HU13-02 | `POST /api/pagos` no valida el tipo de archivo del comprobante | Media | Abierto |
| BUG-003 | HU-07 (#19) | — | No se valida duplicidad del dispositivo GPS al registrar cliente | Baja | Abierto |
| BUG-004 | HU-07 (#19) | CP-HU07-02 | Errores de duplicado devuelven HTTP 500 con mensaje interno en inglés | Baja | Abierto |
| BUG-005 | HU-07 (#19) | — | Los documentos del wizard (Paso 3) no se envían al backend | Media | Abierto |
| BUG-006 | HU-17 (#29) / HU-20 (#32) | CP-HU19-02 | El job de apagado automático sobrescribe el estado "sin_señal" a "apagado" | Baja-Media | Abierto |
| BUG-007 | HU-07 (#19) / HU-21 (#33) | CP-HU21-02 | Cliente recién registrado muestra ficha incompleta (sin score inicial) | Media | Abierto |

---

## BUG-001 — `POST /api/cuotas` no valida montos negativos

**HU relacionada:** HU-09 (#21)
**CP relacionado:** CP-HU09-02
**Severidad:** Media

**Pasos para reproducir:**
1. `POST http://localhost:3001/api/cuotas`
2. Body: `{ "contratoId": "ct1", "numeroCuota": 101, "monto": -50000, "fechaVencimiento": "2026-09-12" }`

**Resultado actual:** El sistema acepta el monto negativo y crea la cuota (200 OK).
**Resultado esperado:** Debe rechazar el monto con un error 400.

---

## BUG-002 — `POST /api/pagos` no valida el tipo de archivo del comprobante

**HU relacionada:** HU-13 (#25)
**CP relacionado:** CP-HU13-02
**Severidad:** Media

**Pasos para reproducir:**
1. `POST http://localhost:3001/api/pagos` (form-data)
2. Adjuntar un archivo `.txt` en el campo `comprobante`

**Resultado actual:** El sistema acepta el archivo sin validar su formato.
**Resultado esperado:** Debe rechazar formatos distintos a PDF/JPG/PNG.

---

## BUG-003 — No se valida duplicidad del dispositivo GPS al registrar cliente

**HU relacionada:** HU-07 (#19)
**Severidad:** Baja

**Descripción:** `POST /api/clientes` valida email, documentoId y placa duplicados, pero no el campo `dispositivoGPS`. Dos motos podrían terminar con el mismo GPS asignado.

**Resultado esperado:** Debe rechazarse si el `dispositivoGPS` ya está asignado a otro cliente activo.

---

## BUG-004 — Errores de duplicado devuelven HTTP 500 con mensaje interno en inglés

**HU relacionada:** HU-07 (#19)
**CP relacionado:** CP-HU07-02
**Severidad:** Baja

**Pasos para reproducir:**
1. `POST http://localhost:3001/api/clientes` con una placa ya existente (ej. `ABC123`)

**Resultado actual:** Responde 500 con `error: "PLATE_EXISTS"`.
**Resultado esperado:** Debe responder 400/409 con un mensaje amigable en español.

---

## BUG-005 — Los documentos del wizard (Paso 3) no se envían al backend

**HU relacionada:** HU-07 (#19)
**Severidad:** Media

**Pasos para reproducir:**
1. Registrar un cliente subiendo archivos en el Paso 3 "Documentos"
2. Guardar

**Resultado actual:** El cliente se registra bien, pero los archivos subidos se pierden silenciosamente.
**Resultado esperado:** Los documentos deben guardarse asociados al cliente, o la pantalla no debería sugerir que se están guardando.

---

## BUG-006 — El job de apagado automático sobrescribe el estado "sin_señal" a "apagado"

**HU relacionada:** HU-17 (#29) / HU-20 (#32)
**CP relacionado:** CP-HU19-02
**Severidad:** Baja-Media

**Descripción:** `autoShutdownMotos()` apaga cualquier moto en mora que no esté ya "apagado", incluyendo las que están en "sin_señal", perdiendo esa distinción de estado.

**Resultado esperado:** Una moto sin señal no debería recibir (ni simular recibir) comandos de apagado remoto.

---

## BUG-007 — Cliente recién registrado muestra ficha incompleta (sin score inicial)

**HU relacionada:** HU-07 (#19) / HU-21 (#33)
**CP relacionado:** CP-HU21-02
**Severidad:** Media

**Pasos para reproducir:**
1. Registrar un cliente nuevo vía el wizard
2. Ver su ficha en `/admin/clientes/[id]`

**Resultado actual:** La ficha se muestra incompleta/con datos faltantes.
**Resultado esperado:** Debe crearse un registro de score inicial para que la ficha cargue completa.




## Sección 4. Calidad del Software

### Estándares de nombramiento

El proyecto seguirá un estándar de nombramiento claro, consistente y conciso, basado en las convenciones oficiales de **TypeScript**, **React** y **Next.js**. Esta elección permite que el código sea familiar para la comunidad que mantiene estas tecnologías, reduce ambigüedades y facilita la lectura, el mantenimiento y la colaboración.

| Elemento | Convención | Ejemplo |
|---|---|---|
| Variables y funciones | `camelCase`, con nombres descriptivos y verbos para acciones | `calculateWeeklyPayment`, `clientBalance` |
| Componentes React, tipos, interfaces y clases | `PascalCase` | `PaymentSummary`, `LeaseContract` |
| Archivos de componentes | `PascalCase` cuando contienen un componente principal | `PaymentSummary.tsx` |
| Archivos auxiliares, utilidades y módulos | `kebab-case` | `payment-calculator.ts`, `date-utils.ts` |
| Constantes | `UPPER_SNAKE_CASE` para valores globales e inmutables | `MAX_PAYMENT_DAYS` |
| Rutas y directorios | `kebab-case`, respetando las convenciones de enrutamiento de Next.js | `app/payment-history/page.tsx` |
| Booleanos | Prefijos `is`, `has`, `can` o `should` | `isPaymentOverdue`, `hasActiveContract` |

La convención se documenta en esta Wiki y se aplicará durante las revisiones de código. Como referencias se adoptan la [guía de estilo de TypeScript](https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html), la [documentación de React](https://react.dev/learn) y las [convenciones de Next.js](https://nextjs.org/docs/app/getting-started/project-structure).

### Análisis estático de código

El proyecto usa **ESLint 9** junto con `eslint-config-next`, `core-web-vitals` y la configuración de TypeScript incluida por Next.js. ESLint analiza el código JavaScript/TypeScript y React para detectar errores, patrones inseguros, problemas de accesibilidad y convenciones que afecten la calidad antes de integrar cambios.

La configuración parte de las reglas recomendadas por la comunidad de Next.js y de las reglas de **Core Web Vitals**, con soporte para TypeScript. Se ignoran únicamente los artefactos generados (`.next`, `out`, `build` y `next-env.d.ts`) para que el análisis se concentre en el código fuente. El equipo ejecutará `npm run lint` antes de abrir un pull request y corregirá los hallazgos antes de aprobarlo.

Esta herramienta se eligió porque está integrada con el ecosistema actual del proyecto (Next.js, React y TypeScript), tiene amplia adopción comunitaria y permite añadir reglas de nomenclatura mediante `@typescript-eslint/naming-convention` si el equipo requiere reforzar automáticamente las convenciones anteriores. Para la corrección automática de aspectos estéticos se podrá ejecutar `eslint --fix`; adicionalmente, se recomienda incorporar **Prettier** para el formateo consistente del código.

Referencias: [ESLint](https://eslint.org/docs/latest/), [configuración de ESLint en Next.js](https://nextjs.org/docs/app/api-reference/config/eslint) y [TypeScript ESLint](https://typescript-eslint.io/rules/naming-convention/).

### Extras

#### Estrategia de ramas

El equipo utilizará **GitHub Flow**: la rama `main` será siempre estable y protegida; cada funcionalidad, corrección o mejora se desarrollará en una rama corta con un nombre descriptivo, por ejemplo `feature/payment-reminders` o `fix/payment-validation`. Los cambios llegarán a `main` únicamente mediante pull request revisado y aprobado. Esta estrategia se ajusta a un equipo que entrega iterativamente una aplicación web y mantiene un flujo simple, visible y fácil de integrar. Referencia: [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow).

#### Integración continua

Se implementará un pipeline de integración continua con **GitHub Actions**, activado en cada pull request y en los cambios hacia `main`. El pipeline instalará dependencias, ejecutará `npm run lint`, validará tipos y generará el build de producción. La regla de protección de `main` requerirá que el pipeline esté en estado *green* y que exista al menos una aprobación de revisión de pares antes de permitir el merge.

#### Análisis de vulnerabilidades

Se usarán **Dependabot** y **GitHub Code Scanning** para identificar dependencias vulnerables y problemas de seguridad en el código. Dependabot creará alertas y actualizaciones para dependencias con vulnerabilidades conocidas; Code Scanning se incorporará al pipeline para detectar patrones de riesgo antes de fusionar cambios. Referencias: [Dependabot alerts](https://docs.github.com/en/code-security/dependabot/dependabot-alerts) y [Code scanning](https://docs.github.com/en/code-security/code-scanning).

---
#### SUSTENTACIÓN DEL SPRINT:
https://youtu.be/B-ggJx2EEUE

