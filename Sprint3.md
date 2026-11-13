# Sprint 3 – Producto Final

## Desarrollo de código

### Cumplimiento funcional

En el Sprint 3 se completaron las historias que pasaron del Sprint 2. Con esto quedan terminadas la Épica 1 (Notificaciones de cobro) y el flujo de verificación de pagos.

| HU | Historia | Qué se implementó | Dónde se ve en la app |
|---|---|---|---|
| HU-15 | Verificar pagos manualmente | Cada pago registrado queda **Pendiente** hasta que el administrador lo aprueba o lo rechaza con una razón. Al rechazarlo se revierten el saldo, la cuota y el score | Verificación de Pagos |
| HU-20 | Alerta de fallo en el control remoto | Si la moto no tiene señal GPS al encenderla o apagarla (manual o por mora), se registra una sola alerta para el administrador, que puede marcarla como resuelta | Alertas GPS |
| HU-10 | Registrar multas de tránsito | Registro de la multa con monto, descripción y fecha. Se suma al saldo del contrato y se descuenta al marcarla pagada | Ficha del cliente |
| HU-11 | Registrar excedentes y cargos adicionales | Registro de cargos por concepto (excedente de kilometraje, daños, etc.) con el mismo manejo del saldo | Ficha del cliente |
| HU-04 | Seleccionar canal de notificación | Canal preferido por cliente (WhatsApp, SMS o correo) y canal por defecto general. El cobro se envía solo por ese canal; si falla, queda en los logs y se avisa al administrador | Ficha del cliente, registro de cliente y Configuración |
| HU-03 | Configurar día y hora de las notificaciones | El administrador elige el día y la hora (hora de Colombia) del envío automático. La programación se actualiza al guardar, sin reiniciar el servidor, y se rechazan horas inválidas | Configuración |
| HU-14 | Verificar pago automáticamente | Webhook para la pasarela de pagos (formato de eventos tipo Wompi) con validación de firma SHA-256. El pago se concilia contra la cuota por su referencia: si se aprueba, la cuota queda pagada, el saldo se actualiza, el cliente queda al día y la moto se enciende. Si se rechaza o no se encuentra, el saldo y la mora se mantienen y se notifica el fallo | Ficha del cliente (Pagos por pasarela) y Verificación de Pagos |

**Integraciones externas:**
- **Mensajería:** WhatsApp/SMS por Twilio y correo por SendGrid.
- **Pagos:** pasarela tipo Wompi.

Se configuran con variables de entorno (`.env`). Mientras no haya credenciales reales, la aplicación funciona en **modo simulación** para poder hacer la demostración.

### Gestión técnica del desarrollo

**Flujo de trabajo en Git:**
1. Cada historia se desarrolló en su propia rama `feature/...`, creada desde `main` actualizado.
2. Antes de subirla, se verificó en local con `npm run quality` (lint, TypeScript, pruebas automáticas y build) y con pruebas contra el servidor real.
3. Después se abrió un pull request y se hizo el merge a `main`.

| PR | Rama | Historia | Fecha de merge |
|---|---|---|---|
| [#51](https://github.com/OrianaVR/Proyecto_Integrador_2/pull/51) | `feature/hu-15-verificacion-pagos` | HU-15 | 06/11/2026 |
| [#52](https://github.com/OrianaVR/Proyecto_Integrador_2/pull/52) | `feature/hu-20-alertas-fallo-gps` | HU-20 | 06/11/2026 |
| [#53](https://github.com/OrianaVR/Proyecto_Integrador_2/pull/53) | `feature/hu-10-11-multas-cargos` | HU-10, HU-11 | 06/11/2026 |
| [#54](https://github.com/OrianaVR/Proyecto_Integrador_2/pull/54) | `feature/hu-04-canal-notificacion` | HU-04 | 06/11/2026 |
| [#55](https://github.com/OrianaVR/Proyecto_Integrador_2/pull/55) | `feature/hu-03-programacion-notificaciones` | HU-03 | 07/11/2026 |
| [#56](https://github.com/OrianaVR/Proyecto_Integrador_2/pull/56) | `feature/hu-14-verificacion-automatica-pago` | HU-14 | 07/11/2026 |

**Integración continua:** el workflow `.github/workflows/quality.yml` ejecuta `npm run quality` en cada pull request. Durante este sprint GitHub Actions no pudo ejecutarse por un bloqueo de facturación de la cuenta, así que esa misma verificación se hizo en local antes de cada merge.

Repositorio del MVP: https://github.com/OrianaVR/Proyecto_Integrador_2

## Casos de Prueba diseñados y ejecutados para el Sprint 3

| Caso | HU | Descripción | Resultado esperado | Resultado |
|---|---|---|---|---|
| CP-HU03-01 | HU-03 | Guardar un nuevo día y hora de envío | Se guarda y la programación automática se actualiza de inmediato | ✅ Aprobado |
| CP-HU03-02 | HU-03 | Guardar una hora inválida o vacía | Se rechaza con mensaje de error y no cambia la programación | ✅ Aprobado |
| CP-HU04-01 | HU-04 | Enviar el cobro a un cliente con canal preferido | Se envía solo por ese canal | ✅ Aprobado |
| CP-HU04-02 | HU-04 | Enviar por un canal no disponible | Se registra el error en logs y se avisa al administrador | ✅ Aprobado |
| CP-HU14-01 | HU-14 | La pasarela confirma un pago aprobado | La cuota queda pagada, el saldo se descuenta, el cliente queda al día y la moto se enciende | ✅ Aprobado |
| CP-HU14-02 | HU-14 | La pasarela rechaza el pago o no lo encuentra | El saldo y la mora se mantienen y se notifica el fallo al cliente y al administrador | ✅ Aprobado |
| HU-15 | HU-15 | Aprobar y rechazar un pago pendiente | Al aprobar no se descuenta dos veces; al rechazar se revierten el saldo y la cuota | ✅ Aprobado |
| HU-20 | HU-20 | Encender o apagar una moto sin señal GPS | Se genera una sola alerta visible y se puede resolver | ✅ Aprobado |
| HU-10 | HU-10 | Registrar y pagar una multa | Se suma al saldo y se descuenta al pagarla; se rechazan montos inválidos | ✅ Aprobado |
| HU-11 | HU-11 | Registrar y pagar un cargo adicional | Se suma al saldo y no se puede pagar dos veces | ✅ Aprobado |

## Pruebas Automáticas de Software

La suite está en `backend/test/sprint2.test.js` y se amplió en este sprint. Cada ejecución usa una base de datos temporal, así que no altera los datos de demostración.

| Tipo | Sprint 2 | Sprint 3 | Total |
|---|---|---|---|
| Unitarias | 2 | 0 | 2 |
| Integración API | 16 | 16 | 32 |
| Performance (p95 < 500 ms) | 1 | 0 | 1 |
| **Total** | **19** | **16** | **35** |

**Pruebas nuevas por historia:**
- HU-03: 2
- HU-04: 3
- HU-10: 2
- HU-11: 2
- HU-14: 3
- HU-15: 2
- HU-20: 2

**Resultado de `npm run quality` (07/11/2026):**

| Control | Resultado |
|---|---|
| Pruebas automáticas | 35 aprobadas, 0 fallidas |
| ESLint | 0 errores |
| TypeScript estricto | 0 errores |
| Build Next.js 16 | Exitoso |

Para ejecutarlas: `npm run quality` en la raíz, o `npm test` dentro de `backend`.

## Backlog al día

[Backlog del proyecto](https://github.com/users/OrianaVR/projects/5)

![Backlog Sprint 3](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/IMAGEN_BACKLOG.png)

**Completado en el Sprint 3:** HU-03, HU-04, HU-10, HU-11, HU-14, HU-15, HU-18 y HU-20. Con esto quedan terminadas todas las historias del backlog del MVP.


# Resultados de las Pruebas de Usabilidad
 
## Participantes y tareas
 
Se probó con dos perfiles de usuario, tres personas por perfil (6 en total), todas del público objetivo y ajenas al equipo, que nunca habían usado MotoLeasing.
 
| Perfil          | Quién es                                                                        | Participantes | Criterio de selección                                                                              |
|-----------------|---------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| Administrador   | Persona que gestiona clientes, pagos y flota en una empresa de leasing de motos | 3             | Trabaja o ha trabajado en cobranza, leasing, finanzas o administración; nunca ha usado MotoLeasing |
| Cliente (rider) | Conductor que paga cuotas de una moto en leasing                                | 3             | Conduce moto de trabajo o personal; usa celular a diario; nunca ha usado MotoLeasing               |
 
Se aplicaron las 12 tareas del protocolo (sección 9.1) tal como estaban planteadas: siete para el administrador (TA) y cinco para el rider (TR). Cada una se leyó como escenario, sin nombrar botones ni menús. Credenciales de demo: admin@motoleasing.com / admin123 y rider@gmail.com / rider123.
 
| ID    | Escenario (lo que se le lee)                                                                                                                                                              | Objetivo real                                  | Éxito si…                                                        | Máx.  |
|-------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|------------------------------------------------------------------|-------|
| TA-01 | “Usted acaba de llegar a la oficina. Entre a la plataforma con el usuario y la contraseña que le damos.”                                                                                  | Acceder a su herramienta de trabajo            | Llega al Dashboard                                               | 1 min |
| TA-02 | “Su jefe le pregunta cuántos clientes están en mora hoy. Encuentre ese dato.”                                                                                                             | Conocer el estado de la cartera                | Dice el número correcto                                          | 1 min |
| TA-03 | “Llegó un nuevo rider, Andrés Martínez, que va a trabajar con Rappi. Ya firmó el contrato y se lleva una Honda CB190R placa XYZ987. Regístrelo en el sistema con los datos de esta hoja.” | Registrar un cliente con su moto y su contrato | El cliente queda creado y aparece el mensaje de registro exitoso | 5 min |
| TA-04 | “Busque al cliente con placa ABC123 y dígame cuánto le falta por pagar de su contrato.”                                                                                                   | Consultar la situación de un cliente puntual   | Dice el saldo pendiente correcto                                 | 2 min |
| TA-05 | “El rider de la moto ABC123 lleva 8 días sin pagar. Apague su moto.”                                                                                                                      | Bloquear el vehículo por mora                  | La moto queda apagada                                            | 2 min |
| TA-06 | “Ese mismo rider acaba de pagar. Vuelva a encender su moto.”                                                                                                                              | Desbloquear el vehículo tras el pago           | La moto queda activa                                             | 1 min |
| TA-07 | “Revise si hay motos programadas para apagarse hoy y cuánto tiempo falta para la próxima.”                                                                                                | Anticiparse a los cortes del día de cobro      | Dice la moto y el tiempo restante correctos                      | 2 min |
| TR-01 | “Entre a la plataforma desde su celular con el usuario y la contraseña que le damos.”                                                                                                     | Acceder a su estado de cuenta                  | Llega a “Mi Leasing”                                             | 1 min |
| TR-02 | “Es martes. Quiere saber cuánto tiene que pagar mañana. Encuéntrelo.”                                                                                                                       | Saber cuánto pagar en la semana                | Dice el valor correcto de la cuota                               | 1 min |
| TR-03 | “Quiere confirmar que su pago de la semana pasada sí quedó registrado.”                                                                                                                   | Verificar que su pago fue recibido             | Encuentra el último pago con su fecha                            | 1 min |
| TR-04 | “Quiere saber cuántas cuotas lleva pagadas y cuánto le falta para que la moto sea suya.”                                                                                                  | Conocer su avance en el contrato               | Dice las cuotas pagadas y el saldo pendiente                     | 2 min |
| TR-05 | “Su moto no prende y no sabe si es porque está atrasado. Revise en la plataforma si su moto está bloqueada.”                                                                              | Saber por qué su moto no enciende              | Identifica el estado del GPS (ON/OFF)                            | 1 min |
 
Antes de cada sesión se restauraron los datos de demostración (TA-03, TA-05 y TA-06 modifican datos).
 
## Procedimiento y preguntas de seguimiento
 
Cada sesión duró unos 30 minutos y la llevaron dos integrantes: un facilitador que da las tareas y un observador que anota.
 
1.  Explicar el objetivo: se evalúa la aplicación, no a la persona, y puede parar cuando quiera. Pedir consentimiento para anotar (y grabar pantalla, si aplica).
2.  Preguntas previas: cargo o uso de moto, experiencia con apps de pagos o gestión.
3.  Leer cada tarea en voz alta, una por una, sin dar pistas ni señalar dónde hacer clic. Pedir que piense en voz alta.
4.  Cronometrar desde que termina de leerse la tarea hasta que el participante dice que acabó o se rinde. Dejar un límite de 2× el tiempo meta; pasado eso, marcar “no completada”.
5.  Al terminar, aplicar el cuestionario SUS y las preguntas de seguimiento.
Preguntas de seguimiento (entrevista posterior):
 
- ¿Qué fue lo más difícil o confuso? ¿En qué pantalla?
- ¿Qué esperaba encontrar y no encontró?
- ¿Qué fue lo más fácil o lo que más le gustó?
- ¿Los textos, botones y mensajes se entendían? ¿Alguno le pareció ambiguo?
- ¿La usaría en su trabajo o día a día? ¿Qué le cambiaría?
Cuestionario SUS (escala 1 = totalmente en desacuerdo, 5 = totalmente de acuerdo):
 
| \#  | Afirmación                                                         |
|-----|--------------------------------------------------------------------|
| 1   | Creo que me gustaría usar este sistema con frecuencia              |
| 2   | Encontré el sistema innecesariamente complejo                      |
| 3   | Pensé que el sistema era fácil de usar                             |
| 4   | Creo que necesitaría ayuda de una persona técnica para usarlo      |
| 5   | Encontré que las funciones estaban bien integradas                 |
| 6   | Pensé que había demasiada inconsistencia en el sistema             |
| 7   | Imagino que la mayoría de la gente aprendería a usarlo rápidamente |
| 8   | Encontré el sistema muy incómodo de usar                           |
| 9   | Me sentí muy seguro usando el sistema                              |
| 10  | Necesité aprender muchas cosas antes de poder usarlo               |
 
Puntaje SUS por persona: a cada ítem impar se le resta 1, a cada par se le resta de 5; se suman los diez valores y se multiplica por 2,5 (resultado de 0 a 100). Un promedio de 68 o más se considera aceptable.
 
## Registro de datos
 
En cada celda: resultado (✔ completa, ◐ con ayuda, ✖ no completa) / tiempo en segundos / número de errores. Ejemplo: ✔ / 48 s / 1.
 
| Tarea | Máx. (s) | P1  | P2  | P3  | Observaciones                                                                                                                                   |
|-------|----------|-----|-----|-----|-------------------------------------------------------------------------------------------------------------------------------------------------|
| TA-01 | 60       | ✔   | ✔   | ✔   | Todos los participantes logran cumplir la tarea en 30s.                                                                                         |
| TA-02 | 60       | ✔   | ✔   | ✔   | Lograron cumplir el objetivo en el tiempo establecido, comentan que la informacion esta a primera vista.                                        |
| TA-03 | 300      | ◐   | ✔   | ✔   | Se necesitaron explicar minimos items a la hora de llenar el formulario. Se demoraron 20s mas de los establecido.                               |
| TA-04 | 120      | ✔   | ✔   | ✔   | Cumplieron el objetivo sin ayuda.                                                                                                               |
| TA-05 | 120      | ◐   | ◐   | ✔   | Tenian un poco de confusion sobre el apagado pero logran hacer cuando se les dio una breve explicacion, se demoraron 60s mas de lo establecido. |
| TA-06 | 60       | ✔   | ✔   | ✔   | Al ya tener un conocimiento de apagado, lograron completarlo.                                                                                   |
| TA-07 | 120      | ✔   | ✔   | ✔   | Lograron encontrar donde visualizer sin ayuda y exactamente en el tiempo cumplido.                                                              |
 
| Tarea | Máx. (s) | P4  | P5  | P6  | Observaciones                                                    |
|-------|----------|-----|-----|-----|------------------------------------------------------------------|
| TR-01 | 60       | ✔   | ✔   | ✔   | Cumplieron correctamente en el tiempo establecido.               |
| TR-02 | 60       | ✔   | ✔   | ✔   | Cometan que es facil ya que la informacion esta a plena vista.   |
| TR-03 | 60       | ✔   | ✔   | ✔   | Cumplieron bien                                                  |
| TR-04 | 120      | ✔   | ✔   | ✔   | Cumplieron pero se demoraron 30s mas de los establecido          |
| TR-05 | 60       | ✔   | ✔   | ✔   | Cumplieron pero se demoraron en promedio mas de 60s en lograrlo. |
 
Datos de cada participante (una fila por persona):
 
| Participante | Perfil  | Edad | Experiencia previa            | Fecha      | Puntaje SUS | Comentarios de la entrevista                                                                                                                                                                                                                                                                                                                                                                          |
|--------------|---------|------|-------------------------------|------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| P1           | Admin   | 30   | Experiencia en administración | 10/11/2026 | 79         | La idea esta muy clara de lo que realize y la organizacion de esta bien. Al ser muchas funcionalidad una mas compleja que la otra llega hacer un poco confuso el primer recorrido por la pagina para funcionalidades muy especificas, sin embargo, la pagina principal es demasiado util para poder saber como va el negocio y no tener que hacer un recorrido repetitivo para saber esa informacion. |
| P2           | Admin   | 28   | Experiencia en cobranza       | 9/11/2026  | 82           | La informacion en dashboard es muy util para premeditar lo que esta sucediendo con las finanzas del negocio. La seccion especifica de cobra esta muy bien implementada y ordenada.                                                                                                                                                                                                                    |
| P3           | Admin   | 24   | Experiencia en finanzas       | 5/11/2026  | 96           | La seccion de finanzas es muy util tanto por su generalizacion y especificacion de los clients del proyecto, facilita mucho el trabajo de registro y sumatoria de deudas del negocio.                                                                                                                                                                                                                 |
| P4           | Cliente | 19   | Conduce moto                  | 10/11/2026 | 100           | Interfaz intuita, no tiene infomacion compleja de leer.                                                                                                                                                                                                                                                                                                                                               |
| P5           | Cliente | 23   | Domiciliario                  | 15/11/2026 | 100           | La aplicacion es muy sencilla, lo que facilita la lectura de la informacion.                                                                                                                                                                                                                                                                                                                          |
| P6           | Cliente | 22   | Uber moto                     | 10/11/2026 | 98           | Muy util para poder tener un buen historial en cobranzas y los recordatorias de cuando se debe pagar en la funcionalidad mas importante.                                                                                                                                                                                                                                                              |
 
Evidencias de las sesiones:
 
<img width="1000" height="500" alt="WhatsApp Image 2026-11-13 at 1 37 46 AM" src="https://github.com/user-attachments/assets/80489dc3-2181-4dc9-bf6c-58fcfca5b0e8" />
<img width="1000" height="500" alt="WhatsApp Image 2026-11-13 at 1 37 08 AM (3)" src="https://github.com/user-attachments/assets/9ad9c063-d2de-4bfc-b927-daae1605fd95" />
<img width="1000" height="500" alt="WhatsApp Image 2026-11-13 at 1 37 07 AM" src="https://github.com/user-attachments/assets/8ce2802b-4d97-4a38-bc11-0cd30e9539a1" />
<img width="1000" height="500" alt="WhatsApp Image 2026-11-13 at 1 37 08 AM (1)" src="https://github.com/user-attachments/assets/430c9c08-87c4-43c2-ae2b-0cd675a6f387" />
<img width="1000" height="500" alt="WhatsApp Image 2026-11-13 at 1 37 08 AM (2)" src="https://github.com/user-attachments/assets/dbd4ccfa-0225-4b5e-acee-d36fd1277726" />
<img width="1000" height="500" alt="WhatsApp Image 2026-11-13 at 1 37 08 AM" src="https://github.com/user-attachments/assets/b34ef52e-b65b-4aef-a2af-82699e025905" />
<img width="1000" height="500" alt="WhatsApp Image 2026-11-13 at 1 37 08 AM (3)" src="https://github.com/user-attachments/assets/85d24f18-8f32-4c3d-8ea1-18a628aa0f59" />



## Análisis, hallazgos y decisión
 
### Resumen por perfil
 
| Métrica | Administrador (3 personas, 21 intentos) | Cliente (3 personas, 15 intentos) |
|---|---|---|
| Tareas completadas sin ayuda | 18 de 21 (86 %) | 15 de 15 (100 %) |
| Tareas completadas con ayuda | 21 de 21 (100 %) | 15 de 15 (100 %) |
| Tareas dentro del tiempo máximo | 5 de 7 (TA-03 y TA-05 lo superaron) | 3 de 5 (TR-04 y TR-05 lo superaron) |
| Exceso sobre el tiempo máximo | TA-03: +20 s · TA-05: +60 s | TR-04: +30 s · TR-05: más de 60 s en promedio |
| Asistencias del facilitador (proxy de errores) | 3 (TA-03 una, TA-05 dos) | 0 |
| SUS promedio | Por completar | Por completar |
 
Ninguna tarea quedó sin completar. Las dificultades se concentran en tres puntos: apagar una moto (TA-05), llenar el formulario de nuevo cliente (TA-03) y entender por qué la moto no enciende desde el portal del rider (TR-05).
 
### Hallazgos
 
Severidad: 0 = no es problema, 1 = cosmético, 2 = menor, 3 = grave, 4 = crítico.
 
| ID | Hallazgo | Tarea | Participantes afectados | Severidad | Decisión |
|---|---|---|---|---|---|
| H1 | Apagar una moto no es evidente: en el Dashboard el control es solo el texto ON/OFF y no dice qué acción ejecuta ni pide confirmación. Dos de tres administradores necesitaron una explicación y tardaron 60 s más del máximo. | TA-05 | P1, P2 | 3 | Ajuste sencillo: convertirlo en un botón con texto “Apagar moto” / “Encender moto” y una confirmación antes de ejecutar |
| H2 | En el portal del rider el estado ON/OFF del GPS no explica la causa. Los tres tardaron más del máximo en concluir si la moto estaba bloqueada por atraso. | TR-05 | P4, P5, P6 | 2 | Ajuste sencillo: agregar un aviso junto al estado cuando la moto esté apagada y haya cuota vencida (“Tu moto está apagada por mora…”) |
| H3 | Algunos campos del formulario de nuevo cliente requirieron explicación del facilitador y la tarea tardó 20 s más del máximo. | TA-03 | P1 | 2 | Ajuste sencillo: agregar textos de ayuda y ejemplos en los campos señalados (confirmar con el observador cuáles fueron) |
| H4 | Cuotas pagadas y saldo pendiente tardaron 30 s más del máximo en encontrarse. | TR-04 | P4, P5, P6 | 1 | Ajuste sencillo: agregar “Te faltan N cuotas” junto a “Cuotas pagadas” |
| H5 | El menú lateral tiene nueve opciones y “Clientes” redirige al Dashboard, por lo que parece duplicado. P1 comentó que el primer recorrido es confuso para funciones específicas. | General (admin) | P1 | 2 | Ajuste sencillo: retirar o renombrar la opción “Clientes” y ordenar el menú por grupos |
| H6 | Un administrador nuevo no tiene una guía del primer recorrido por las funciones más específicas. | General (admin) | P1 | 2 | Historia de usuario para el Sprint 4 |
 
### Criterio de decisión
 
- Ajuste sencillo, se aplica antes de la entrega: cambia solo textos, etiquetas, orden o elementos en el frontend, sin tocar la API ni la base de datos.
- Ajuste complejo, va al Sprint 4: requiere un flujo nuevo o rediseñar una pantalla (H6).

### Historia de usuario para el Sprint 4
 
**HU – Guía de primer recorrido para administradores (origen: H6).** Como administrador nuevo quiero una guía breve de las secciones principales la primera vez que ingreso, para encontrar las funciones específicas sin recorrer toda la plataforma.
 
Criterios de aceptación:
- La guía se muestra al primer inicio de sesión del administrador y se puede omitir o volver a abrir desde el menú.
- Cubre como mínimo Dashboard, Nuevo Cliente, Motocicletas, Desactivaciones y Reportes.
- No bloquea ninguna acción de la interfaz.
### Conclusión
 
MotoLeasing resultó usable para ambos perfiles: el 100 % de los riders completó todas las tareas sin ayuda y los administradores completaron todas, con ayuda puntual en tres casos. Las entrevistas coinciden en que la información del Dashboard y del portal del rider es clara y útil para seguir el negocio y los pagos. Los problemas principales son apagar la moto (H1), explicar la causa del bloqueo al rider (H2) y la complejidad del primer recorrido del administrador (H5 y H6). Los ajustes H1 a H5 son sencillos y se aplican antes de la entrega final; la guía de primer recorrido (H6) queda como historia para el Sprint 4.
 

## Manual de Usuario
### Guía

# Despliegue de la Aplicación
 
## 1. Aplicación desplegada
 
| | |
|---|---|
| **Link de la aplicación (frontend)** | http://34.16.32.254 |
| **Link de la API (backend)** | http://34.16.32.254/api |
| **Verificación de estado (health)** | http://34.16.32.254/api/health |
| **Nube pública** | Google Cloud Platform, Compute Engine |
| **Tipo de despliegue** | Manual, sobre una máquina virtual con procesos administrados por pm2 |
| **Usuario administrador de prueba** | `admin@motoleasing.com` / `admin123` |
| **Usuario rider de prueba** | `rider@gmail.com` / `rider123` |
 
## 2. Arquitectura del despliegue
 
Una sola máquina virtual ejecuta los dos componentes del repositorio, y un servidor web (Caddy) funciona como único punto de entrada en el puerto 80.
 
| Componente | Tecnología | Puerto interno | Rol |
|---|---|---|---|
| Caddy | Servidor web / proxy inverso | 80 (público) | Recibe todas las peticiones y las reparte |
| Frontend | Next.js 16 + React 19 + Tailwind | 3000 | Panel administrativo y portal del rider |
| Backend | Express 5 (Node) | 3001 | API REST, tareas programadas y almacenamiento |
| pm2 | Administrador de procesos | – | Mantiene frontend y backend en ejecución y los reinicia si fallan |
 
**Enrutamiento de Caddy:**
 
| Ruta | Destino |
|---|---|
| `/api/*` | Backend (puerto 3001) |
| `/uploads/*` | Backend (puerto 3001), comprobantes de pago |
| Cualquier otra | Frontend (puerto 3000) |
 
Como todo se sirve desde el mismo origen, no hay problemas de CORS entre el frontend y la API.
 
**Persistencia.** El MVP guarda los datos en el archivo `backend/data/db.json` y los comprobantes en `backend/uploads/`, ambos en el disco de la máquina virtual. Al ser un disco persistente, los datos sobreviven a reinicios de la aplicación y de la máquina. El esquema de Prisma para PostgreSQL ya existe en `backend/prisma/schema.prisma` y queda como mejora futura; la capa de datos está aislada en `backend/src/db.js`.
 
## 3. Recursos en Google Cloud
 
| Recurso | Configuración |
|---|---|
| Máquina virtual | `motoleasing`, tipo `e2-small` (2 vCPU compartidas, 2 GB de RAM), región `us-central1` |
| Sistema operativo | Ubuntu 24.04 LTS |
| Disco de arranque | 20 GB (disco persistente) |
| IP externa | Estática (`motoleasing-ip`): 34.16.32.254 |
| Firewall | Tráfico HTTP (puerto 80) y HTTPS (443) permitido |
| Memoria adicional | Archivo de intercambio (swap) de 2 GB, necesario para compilar Next.js |
 
## 4. Variables de entorno
 
Se guardan en archivos `.env` dentro de la máquina y no se suben al repositorio (el `.gitignore` los ignora).
 
### Backend (`backend/.env`)
 
| Variable | Valor | Para qué sirve |
|---|---|---|
| `JWT_SECRET` | Texto aleatorio de 64 caracteres, generado con `openssl` | Firma de los tokens de sesión |
| `WEBHOOK_SECRET` | Texto aleatorio de 32 caracteres | Protege el webhook de automatización |
| `PASARELA_EVENTS_SECRET` | Texto aleatorio de 32 caracteres | Protege los eventos de la pasarela de pagos |
| `FRONTEND_URL` | `http://34.16.32.254` | Origen permitido en CORS |
 
Por defecto, las notificaciones y la pasarela de pagos funcionan en modo **simulado** (`MESSAGING_SIMULATION` y `PASARELA_SIMULACION` en `true`). Para conectar un proveedor real (WhatsApp, n8n, pasarela) se agregan sus credenciales como variables adicionales.
 
### Frontend (`.env.production`)
 
| Variable | Valor | Para qué sirve |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | `http://34.16.32.254/api` | Dirección de la API. Se incorpora durante el build, por lo que si cambia hay que volver a compilar |
 
## 5. Proceso de despliegue

El despliegue es manual y se hizo sobre una máquina virtual de Google Cloud. El proceso tiene siete pasos:

| # | Etapa | Qué se hizo |
|---|---|---|
| 1 | Crear la máquina virtual | Se creó una instancia `e2-small` con Ubuntu 24.04 LTS en Compute Engine (`us-central1`), con el tráfico HTTP y HTTPS permitido y una IP externa estática. |
| 2 | Preparar el sistema | Se instaló Node 24 y Git, y se activó memoria de intercambio (swap) de 2 GB para poder compilar Next.js. |
| 3 | Descargar el código | Se clonó el repositorio `Proyecto_Integrador_2` desde GitHub. |
| 4 | Configurar el backend | Se instalaron sus dependencias y se creó el archivo `.env` con los secretos (`JWT_SECRET`, `WEBHOOK_SECRET`, `PASARELA_EVENTS_SECRET`) y la dirección del frontend. |
| 5 | Compilar el frontend | Se definió `NEXT_PUBLIC_API_URL` y se ejecutó `npm run build` para generar la versión de producción. |
| 6 | Mantener los procesos activos | Se usó pm2 para ejecutar el backend y el frontend, con reinicio automático si fallan o si se reinicia la máquina. |
| 7 | Publicar con un solo punto de entrada | Se instaló Caddy en el puerto 80: envía `/api` y `/uploads` al backend y el resto al frontend. |

Al final se verificó el despliegue con `GET /api/health` (responde `status: ok`) y entrando a la aplicación con los usuarios de prueba.

Para actualizar la aplicación se ejecuta `git pull`, se reinstalan las dependencias, se recompila el frontend y se reinician los procesos con `pm2 restart all`.

## 6. Verificación posterior al despliegue
 
| Prueba | Resultado esperado | ¿Pasó? |
|---|---|---|
| Abrir http://34.16.32.254 desde internet | Carga el login | [x] |
| Abrir http://34.16.32.254/api/health | Responde `status: ok` | [x] |
| Iniciar sesión como administrador | Entra al dashboard | [x] |
| Iniciar sesión como rider | Ve solo su estado de cuenta | [ ] |
| Registrar un cliente con su moto | Queda guardado y aparece en el listado | [ ] |
| Ejecutar `pm2 restart all` y recargar | Los datos siguen ahí | [ ] |
 
## 7. Actualizar la aplicación
 
Cuando haya cambios en `main`:
```bash
cd ~/Proyecto_Integrador_2
git pull
cd backend && npm ci && cd ..
npm ci && npm run build
pm2 restart all
```
 
Antes de actualizar o de una sustentación, conviene copiar los datos:
```bash
cp ~/Proyecto_Integrador_2/backend/data/db.json ~/db-respaldo.json
```
 
## 8. Seguridad y resiliencia
 
| Aspecto | Medida |
|---|---|
| Secretos | Solo en archivos `.env` de la máquina, ignorados por Git. `JWT_SECRET` propio, no el valor por defecto del código |
| Autenticación | JWT con roles (administrador y rider) |
| CORS | El backend solo acepta peticiones del origen configurado en `FRONTEND_URL` |
| Reinicio automático | pm2 reinicia los procesos si fallan y los vuelve a lanzar si la máquina se reinicia |
| Escritura de datos | El JSON se escribe de forma atómica (archivo temporal y renombrado), lo que evita archivos corruptos |
| Respaldo | Copia manual de `db.json` (sección 7) |
| IP estable | IP externa estática reservada |
| Limitación conocida | Sin dominio propio la aplicación se sirve por HTTP, de modo que el tráfico no va cifrado. Con un dominio, basta cambiar `:80` por el dominio en el `Caddyfile` y Caddy activa HTTPS automáticamente |
| Datos de demostración | Las credenciales de prueba son públicas; no se deben cargar datos reales de clientes |
 
## 9. Despliegue mantenible y escalable
 
- El proceso es repetible: son comandos documentados que se ejecutan en el mismo orden en una máquina nueva.
- Frontend y backend son procesos independientes, así que se pueden reiniciar o actualizar por separado.
- Para más carga, basta subir el tipo de máquina en Compute Engine sin rediseñar la aplicación. Para crecer más, la capa de datos puede pasar a PostgreSQL (el esquema de Prisma ya está en el repositorio).
- Mejora futura: automatizar el despliegue con GitHub Actions al hacer merge a `main`, reutilizando el workflow de calidad que ya existe en el repositorio.
## 10. Costo del despliegue
 
| Concepto | Valor mensual |
|---|---|
| Máquina `e2-small` con su disco (estimación de la consola de Google Cloud) | USD 13,23 (aprox. 52.900 COP a 4.000 COP/USD) |
| IP estática en uso | Incluida mientras esté asociada a la máquina en ejecución |
| Dominio propio (opcional) | Ver Sección 4 del Caso de Negocio |
 
El costo corre solo mientras la máquina esté encendida. Esto es menor que el costo fijo de infraestructura presupuestado en la Sección 4.2 del Caso de Negocio.

## Tercera versión (final) del Caso de Negocio
## Sección 6. Viabilidad del Proyecto
  
### 6.1 Análisis de viabilidad
 
| Dimensión | Análisis | Resultado |
|---|---|---|
| **Viabilidad técnica** | El sistema usa tecnologías maduras y conocidas por el equipo: Next.js, NestJS, PostgreSQL y n8n, desplegados en una nube pública liviana. La carga esperada es baja (3 a 15 usuarios administrativos, 100 a 1.000 motos, tiempo de respuesta menor a 2 s), por lo que no se requiere infraestructura costosa. El punto de mayor riesgo es la integración con el GPS, porque el proveedor no ofrece API pública. Por eso se aisló en un flujo de n8n independiente del backend y se dejó un modo semiautomático de respaldo (riesgo R1 de la Sección 5). El MVP implementó las funcionalidades planeadas en los Sprints 1 a 3: **[http://34.16.32.254/]**. | ✅ Viable, con riesgo controlado en la integración GPS |
| **Viabilidad operativa** | El producto reemplaza un proceso que era manual (Excel, cobro, verificación, apagado y encendido y registro) por un flujo automático que respeta el ciclo de cobro de los miércoles. El personal de cobranza conserva el control sobre los casos excepcionales (confirmación manual de pagos ambiguos, acuerdos de pago, ajustes de cuota). La interfaz es simple, responsive y se acompaña de un manual de usuario. Los riders mantienen su proceso de pago y ganan visibilidad de su estado de cuenta. Las pruebas de usabilidad permitieron ajustar la interfaz. | ✅ Viable, con acompañamiento a operadores y riders en la adopción |
| **Viabilidad económica** | Se analiza en las secciones 6.2 y 6.3. Con una cartera suficiente, el sistema se paga solo y genera ahorro neto mensual. | ✅ Viable a partir de cierto tamaño de cartera |
 
### 6.2 Análisis costo-beneficio
 
**Costos (tomados de la Sección 4)**
 
| Concepto | Valor (COP) |
|---|---|
| Inversión pre-operación (incluye 5% de imprevistos) | 73.178.700 |
| Costo fijo de operación al mes | 1.321.000 |
| Costo variable por cliente al mes | 1.000 |
 
> La inversión de pre-operación incluye el costo imputado del trabajo del equipo (personal) y de los equipos. No es todo desembolso en efectivo, por lo que el desembolso real para la empresa podría ser menor.
 
**Beneficios estimados por cliente al mes**
 
| Beneficio | Supuesto | Valor por cliente al mes (COP) |
|---|---|---|
| Ahorro de tiempo operativo | Un operador dedicaba aprox. 1 hora por cliente al mes (cálculo en Excel, notificación, verificación, apagado y encendido, registro). El sistema automatiza el 80%. Costo de la hora: 18.000. | 14.400 |
| Reducción de mora y pérdidas de recaudo | Cuota semanal de referencia de 180.000 (720.000 al mes). Los recordatorios automáticos y el bloqueo oportuno reducen en 1,5% el recaudo perdido o tardío. | 10.800 |
| **Beneficio total estimado** | | **25.200** |
| Costo variable | | -1.000 |
| **Beneficio neto por cliente (escenario base)** | | **24.200** |
 
También se evalúa un **escenario conservador** que cuenta solo el ahorro de tiempo (14.400 menos 1.000 de costo variable, es decir, 13.400 por cliente al mes).
 
### 6.3 Indicadores y escenarios
 
**Escenario base (ahorro de tiempo y reducción de mora)**
 
| Clientes | Beneficio mensual | Costo de operación mensual | Ahorro neto mensual | Recuperación de la inversión | ROI a 36 meses |
|---|---|---|---|---|---|
| 100 | 2.520.000 | 1.421.000 | 1.099.000 | 66,6 meses | -45,9% |
| 300 | 7.560.000 | 1.621.000 | 5.939.000 | 12,3 meses | +192,2% |
| 500 | 12.600.000 | 1.821.000 | 10.779.000 | 6,8 meses | +430,3% |
| 1.000 | 25.200.000 | 2.321.000 | 22.879.000 | 3,2 meses | +1.025,5% |
 
**Escenario conservador (solo ahorro de tiempo)**
 
| Clientes | Beneficio mensual | Costo de operación mensual | Ahorro neto mensual | Recuperación de la inversión | ROI a 36 meses |
|---|---|---|---|---|---|
| 100 | 1.440.000 | 1.421.000 | 19.000 | No se recupera | -99,1% |
| 300 | 4.320.000 | 1.621.000 | 2.699.000 | 27,1 meses | +32,8% |
| 500 | 7.200.000 | 1.821.000 | 5.379.000 | 13,6 meses | +164,6% |
| 1.000 | 14.400.000 | 2.321.000 | 12.079.000 | 6,1 meses | +494,2% |
 
**Punto de equilibrio y recuperación de la inversión**
 
| Indicador | Escenario base | Escenario conservador |
|---|---|---|
| Clientes mínimos para cubrir los costos mensuales de operación | 55 | 99 |
| Clientes necesarios para recuperar la inversión en 12 meses | 307 | 554 |
| Clientes necesarios para recuperar la inversión en 24 meses | 181 | 327 |
| Clientes necesarios para recuperar la inversión en 36 meses | 139 | 251 |
 
**Otros impactos en la operación del negocio**
 
| Indicador | Situación antes del sistema | Con el sistema |
|---|---|---|
| Tiempo de cobro, verificación y control por cliente | Manual, depende de un operador | Automatizado, solo se revisan excepciones |
| Errores de cálculo de cuota | Posibles por el manejo manual en Excel | Reducidos con el cálculo automático y su revisión |
| Reactivación de la moto tras el pago | Depende de que un operador esté disponible | Casi inmediata tras confirmar el pago |
| Transparencia para el rider | Sin consulta directa | Historial de pagos y cuotas pendientes en línea |
| Trazabilidad | Registro manual | Logs de cada acción financiera y cambio de estado de la moto |
| Capacidad de crecimiento | Limitada por el personal | La cartera crece sin crecer proporcionalmente el equipo |
 
### 6.4 Conclusión
 
El proyecto **es viable**, con una condición: el tamaño de la cartera.
 
- **Técnicamente**, la solución usa tecnologías conocidas y una arquitectura liviana. El riesgo principal, la integración con un GPS sin API pública, está controlado con un flujo aislado y un modo semiautomático de respaldo.
- **Operativamente**, el sistema automatiza el cuello de botella del negocio (cálculo, cobro, verificación y control del vehículo) sin quitar al operador el control de los casos excepcionales.
- **Económicamente**, la operación cubre sus costos con solo 55 clientes en el escenario base y 99 en el conservador. La inversión inicial se recupera en menos de 24 meses con una cartera de unos 180 clientes (escenario base) o 330 (escenario conservador). Con 100 clientes el ahorro mensual es positivo, pero la recuperación de la inversión tomaría más de cinco años en el escenario base y no ocurriría en el conservador.
Dado que rentamotosbc proyecta entre 100 y 1.000 motos, el proyecto es rentable si la cartera crece por encima de unos 200 a 300 clientes. A partir de ahí el beneficio crece más rápido que el costo, porque el costo fijo se reparte entre más clientes (de 14.210 por cliente con 100 clientes a 2.321 con 1.000). Con una cartera menor, la justificación sería la reducción de errores, la trazabilidad y la capacidad de crecer sin ampliar el equipo, más que el ahorro económico directo.


## Evidencias de las ceremonias

## Actualización de los documentos de las entregas pasadas

## Sustentación
### Para el cliente
### Para el profesor


