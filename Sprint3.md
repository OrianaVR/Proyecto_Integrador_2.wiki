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

![Backlog Sprint 3](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Backlog%20Sprint%203.png?raw=true)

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
### Sección 6. Viabilidad del Proyecto
#### Análisis
#### Conclusión

## Backlog al día

## Evidencias de las ceremonias

## Actualización de los documentos de las entregas pasadas

## Sustentación
### Para el cliente
### Para el profesor
