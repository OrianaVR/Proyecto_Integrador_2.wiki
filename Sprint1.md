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

## Sección 4. Calidad del Software

### Estándares de nombramiento

El repositorio no incluye todavía una guía propia de nomenclatura ni reglas de ESLint que impongan una convención de nombres. En el código actual se observan estos patrones:

| Elemento | Patrón observado | Ejemplos existentes |
|---|---|---|
| Componentes y layouts | `PascalCase` | `AdminLayout.tsx` |
| Archivos de stores, servicios y datos | `camelCase` | `authStore.ts`, `gpsService.ts`, `mockData.ts` |
| Directorios de rutas | Minúsculas; se usa guion en una ruta compuesta | `admin`, `rider`, `mi-estado` |

Estos patrones no constituyen un estándar formal ni están aplicados de forma automática. Antes de declarar una convención obligatoria en la Wiki, el equipo debe acordarla y configurarla en las herramientas del repositorio.

### Análisis estático de código

El frontend incluye **ESLint 9**, `eslint-config-next` y TypeScript como dependencias de desarrollo. El archivo `eslint.config.mjs` carga las configuraciones `eslint-config-next/core-web-vitals` y `eslint-config-next/typescript`. En el `package.json` raíz está definido el comando `npm run lint`, que ejecuta `eslint`.

La configuración actual excluye únicamente `.next/**`, `out/**`, `build/**` y `next-env.d.ts`. No hay en el repositorio una configuración adicional de reglas de nomenclatura, un formateador, una automatización de corrección ni evidencia de que el análisis se ejecute en integración continua. El backend Express tiene scripts de desarrollo, inicio y siembra de datos, pero no dispone actualmente de un script de análisis estático.
