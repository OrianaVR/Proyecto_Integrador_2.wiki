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


## Resultados Pruebas de Usabilidad
### Ejecución de pruebas de usabilidad
#### Protocolo
#### Resultado

## Manual de Usuario
### Guía

## Despliegue de la Aplicación
### Despliegue
### Accesibilidad
### Documentación

## Tercera versión (final) del Caso de Negocio
## Sección 6. Viabilidad del Proyecto
  
### 6.1 Análisis de viabilidad
 
| Dimensión | Análisis | Resultado |
|---|---|---|
| **Viabilidad técnica** | El sistema usa tecnologías maduras y conocidas por el equipo: Next.js, NestJS, PostgreSQL y n8n, desplegados en una nube pública liviana. La carga esperada es baja (3 a 15 usuarios administrativos, 100 a 1.000 motos, tiempo de respuesta menor a 2 s), por lo que no se requiere infraestructura costosa. El punto de mayor riesgo es la integración con el GPS, porque el proveedor no ofrece API pública. Por eso se aisló en un flujo de n8n independiente del backend y se dejó un modo semiautomático de respaldo (riesgo R1 de la Sección 5). El MVP implementó las funcionalidades planeadas en los Sprints 1 a 3: **[completar con lo realmente entregado y el link del despliegue]**. | ✅ Viable, con riesgo controlado en la integración GPS |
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
