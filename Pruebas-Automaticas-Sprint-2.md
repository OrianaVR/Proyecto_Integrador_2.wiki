# Pruebas Automáticas y Calidad de Código — Sprint 2

## 1. Objetivo y alcance

La estrategia cubre las funcionalidades implementadas en las historias HU-01, HU-06, HU-07, HU-09, HU-12, HU-13, HU-17 y HU-19. Su objetivo es detectar regresiones antes de una entrega y aportar evidencia reproducible para la sustentación.

La suite no modifica `backend/data/db.json`. Cada ejecución crea una base JSON y una carpeta de archivos temporales, inicia Express en un puerto libre y elimina estos recursos al terminar.

## 2. Estrategia de pruebas

| Nivel | Propósito | Implementación | Frecuencia |
|---|---|---|---|
| Unitarias | Validar reglas y cálculos aislados | Cálculo de score con y sin pagos | En cada cambio |
| Integración API | Validar rutas, autenticación, reglas y persistencia | 16 escenarios: Happy Path y alternativo para cada HU | En cada cambio |
| E2E | Validar recorridos completos desde la interfaz | Ejecución manual guiada; Playwright queda propuesto para el siguiente incremento | Antes de cada release |
| Performance | Detectar degradaciones evidentes | 20 solicitudes a `/api/health`, con p95 menor a 500 ms en local | En CI y antes del release |
| Análisis estático | Detectar problemas de React, TypeScript y Next.js | ESLint Core Web Vitals, TypeScript estricto y build | En cada cambio |

## 3. Matriz de trazabilidad

| HU | Criterio de aceptación | Happy Path automático | Flujo alternativo automático |
|---|---|---|---|
| HU-01 | Avisar una cuota próxima sin duplicar cobros | Crea una notificación para una cuota que vence hoy | Conserva una sola notificación si ya existe |
| HU-06 | Autenticar de forma segura | Credenciales válidas entregan JWT y rol | Contraseña incorrecta devuelve 401 |
| HU-07 | Crear cliente, moto, contrato y score | Persiste las cuatro entidades y calcula el total | Correo duplicado devuelve 409 |
| HU-09 | Registrar una cuota semanal válida | Crea una cuota pendiente | Monto cero devuelve 400 |
| HU-12 | Calcular el total del contrato | `180000 x 18 = 3240000` | Cantidad decimal devuelve 400 |
| HU-13 | Registrar un pago y actualizar estados | Actualiza cuota, saldo y score | Pago negativo devuelve 400 |
| HU-17 | Apagar por mora desde siete días | Apaga la moto y registra el comando | Una moto sin señal no recibe el comando |
| HU-19 | Permitir control manual auditado | El administrador apaga la moto y queda el registro | Encender una moto sin señal devuelve 409 |

## 4. Casos automatizados

La suite se encuentra en `backend/test/sprint2.test.js` y contiene:

- 2 pruebas unitarias del cálculo de score.
- 16 pruebas de integración: dos por cada historia de usuario.
- 1 prueba básica de performance.
- Total: **19 pruebas automáticas**.

## 5. Resultados de ejecución

Verificación realizada el 21 de octubre de 2026:

| Control | Resultado |
|---|---|
| Pruebas automáticas | 19 aprobadas, 0 fallidas |
| ESLint | 0 errores, 0 advertencias |
| TypeScript estricto | 0 errores |
| Build Next.js 16 | Exitoso |
| Cobertura global del backend | 69.47 % de líneas |
| Cobertura de `server.js` | 74.15 % de líneas |
| Rutas de frontend verificadas | 9 rutas con respuesta correcta |
| Endpoints principales verificados | 10 endpoints con respuesta exitosa |

Las pruebas usan datos ficticios, desactivan llamadas al webhook de n8n y no alteran la base de demostración.

## 6. Correcciones de calidad realizadas

- Se eliminó la configuración obsoleta de ESLint en `next.config.ts` para Next.js 16.
- Se activó el fallo del build cuando TypeScript encuentra errores.
- Se reemplazaron tipos `any` por contratos TypeScript explícitos.
- Se corrigieron efectos React inestables y componentes creados durante el render.
- Se separó correctamente el análisis del frontend TypeScript y el backend CommonJS.
- Se hizo que Express pueda iniciarse de forma aislada durante las pruebas.
- Se agregó un pipeline de GitHub Actions para ejecutar la calidad en pushes y pull requests.

## 7. Ejecución

Desde la raíz del proyecto:

```bash
npm test
npm run test:coverage
npm run lint
npm run typecheck
npm run build
npm run quality
```

`npm run quality` ejecuta ESLint, TypeScript, las pruebas automáticas y el build de producción.

## 8. Criterios de aprobación

Una entrega se considera aprobada cuando:

- todas las pruebas terminan correctamente;
- ESLint y TypeScript terminan sin errores;
- el build de producción se genera correctamente;
- cada historia mantiene como mínimo un Happy Path y un flujo alternativo;
- la base local de demostración no es modificada por las pruebas.

## 9. Guion de demo técnica

1. Mostrar la matriz de trazabilidad de esta página.
2. Ejecutar `npm test` y señalar los dos escenarios de cada HU.
3. Ejecutar `npm run test:coverage` y mostrar el resumen por archivo.
4. Ejecutar `npm run lint` y `npm run typecheck`.
5. Mostrar el último resultado de `npm run quality`.
6. Explicar que los datos son temporales y la base de demostración permanece intacta.

## 10. Riesgos y próximos pasos

- Automatizar con Playwright los flujos de login, registro de cliente y control GPS desde Chromium.
- Separar las rutas de Express en módulos para elevar la cobertura por archivo.
- Ejecutar pruebas de carga con k6 o Artillery en un ambiente de staging.
- Configurar `JWT_SECRET` como secreto en producción.
- Revisar periódicamente las dependencias con `npm audit`, evitando actualizaciones forzadas sin ejecutar toda la suite.

---

Volver a [Sprint 2](Sprint2).
