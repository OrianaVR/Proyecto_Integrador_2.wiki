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

| **Casos de prueba** |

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
