## 1. Producto Software

### 1.1 Desarrollo Sprint 2

#### 1.1.1 Cumplimiento funcional

##### 1.1.1.1 Historias de usuario implementadas

##### 1.1.1.2 Evidencias de funcionamiento

#### 1.1.2 Gestión técnica del desarrollo

##### 1.1.2.1 Uso de Git (ramas y pull requests)

##### 1.1.2.2 Repositorio del MVP

---

## 2. Actualización de los documentos de las entregas pasadas

---

## 3. Backlog

### 3.1 Link al backlog

[Backlog del proyecto](https://github.com/users/OrianaVR/projects/5)

### 3.2 Cierre del Sprint

![Backlog Sprint 2 - parte 1](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Backlog%201.png?raw=true)
![Backlog Sprint 2 - parte 2](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Backlog%202.png?raw=true)
![Backlog Sprint 2 - parte 3](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Backlog%203.png?raw=true)


**Completado en el Sprint 2:** HU-01, HU-02, HU-05, HU-07, HU-08, HU-09, HU-12, HU-13, HU-16, HU-22 y HU-24, y la corrección de BUG-001, 002, 003, 004, 005, 006, 007, 008, 009, 010 y 011.

**Pasa al Sprint 3:** HU-03, HU-04, HU-10, HU-11, HU-14, HU-15, HU-18 y HU-20.

---

## 4. Evidencias de las ceremonias

Durante el Sprint 2 el equipo logró realizar algunas ceremonias de forma sincrónica y otras de forma asincrónica.
La coordinación se hizo principalmente de forma asincrónica por el grupo de WhatsApp y a través del tablero de GitHub Projects. A continuación se presenta la evidencia disponible.

### 4.1 Sprint Planning

La planeación se hizo de forma asincrónica: se revisó el estado real del backlog contra el código, se cerró el Sprint 1 en la herramienta y se definieron como prioridad del Sprint 2 las HU que quedaron incompletas y los bugs reportados. Y también se hizo la división de responsabilidades de forma equitativa para cada uno de los miembros del equipo de trabajo.

![Coordinación del sprint](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/processed-93A69313-4355-4E26-A6B3-632A09D5EDC6.jpeg)
![Tablero del Sprint 2](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/Backlog%20general%20.png)

### 4.2 Dailies

El seguimiento se hizo por WhatsApp y por el tablero de GitHub Projects.
No se trabajaba o se hablaba diariamente del proyecto , pero si alguno iba realizando algún aporte, algún cambio o se le ocurría algo para mejorar, se avisaba por el grupo para que los demás integrantes del equipo pudieran hacer git pull y trabajar encima de la última versión del proyecto.

### 4.3 Sprint Review

Se realizará durante la sustentación del Sprint 2 por medio de un video pero antes de esta sustentación se realizó una reunión por videollamada de whatsapp para evaluar que ya todo el proyecto funcionaba de manera correcta.

![Revisión del sprint](https://github.com/OrianaVR/Proyecto_Integrador_2/blob/main/docs/img/959F78F9-6E57-4120-8C8A-2BA6FC26180C_63BAD3B1-354C-4E1B-A7C7-B676C6F0AF37.JPG)

### 4.4 Sprint Retrospective

| ¿Qué salió bien? | ¿Qué salió mal? | ¿Qué vamos a mejorar en el Sprint 3? |
|---|---|---|
| Se auditó el código contra el backlog y se corrigieron 8 bugs del Sprint 1 con su Pull Request. | La documentación del Sprint 1 reportaba como terminadas HU que estaban incompletas. | Hacer la Sprint Planning el primer día del sprint, dailies asincrónicas fijas por WhatsApp y validar contra el código antes de marcar una HU como terminada. |

---

# Caso de Negocio — Segunda versión (Sprint 2)

> Actualización del Caso de Negocio. En este Sprint se desarrollan las secciones 4 (Finanzas) y 5 (Riesgos). Las secciones 1 a 3 se mantienen como en la entrega del Sprint 1. Todos los valores están en pesos colombianos (COP) y son estimaciones que deben validarse con el Product Owner.

## Sección 5. Finanzas

### 5.1 Presupuesto Pre-Operación

Costo de desarrollar el producto y dejarlo listo para operar (Sprint 0 a Sprint 3, aprox. 4 meses). Los costos de personal valoran el trabajo del equipo a tarifas de mercado junior; no son pagos reales.

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|---|---|---|---|---|
| **PERSONAL** | | | | |
| Desarrolladores (2 personas x 4 meses) | Persona-mes | 3.500.000 | 8 | 28.000.000 |
| QA (dedicación 50%) | Persona-mes | 3.000.000 | 2 | 6.000.000 |
| Diseñador UI (dedicación 50%) | Persona-mes | 3.000.000 | 2 | 6.000.000 |
| Scrum Master (dedicación 50%) | Persona-mes | 3.500.000 | 2 | 7.000.000 |
| *Subtotal Personal* | | | | *47.000.000* |
| **EQUIPOS** | | | | |
| Portátiles de desarrollo | Unidad | 3.000.000 | 6 | 18.000.000 |
| Celular de pruebas (WhatsApp y vista responsive) | Unidad | 800.000 | 1 | 800.000 |
| *Subtotal Equipos* | | | | *18.800.000* |
| **LICENCIAS** | | | | |
| Figma Professional (1 puesto) | Mes | 60.000 | 4 | 240.000 |
| GitHub Team (protección de ramas y CI en repo privado) | Usuario-mes | 16.000 | 24 | 384.000 |
| n8n self-hosted (edición comunitaria) | Licencia | 0 | 1 | 0 |
| *Subtotal Licencias* | | | | *624.000* |
| **ACTIVOS DIGITALES** | | | | |
| Dominio .com.co | Año | 70.000 | 1 | 70.000 |
| Hosting backend + PostgreSQL (desarrollo/staging) | Mes | 100.000 | 4 | 400.000 |
| Servidor para n8n | Mes | 80.000 | 4 | 320.000 |
| WhatsApp Business API (sandbox/pruebas) | Mes | 100.000 | 4 | 400.000 |
| *Subtotal Activos Digitales* | | | | *1.190.000* |
| **TRANSPORTE** | | | | |
| Desplazamientos a reuniones y pruebas de campo con el cliente | Viaje (equipo) | 40.000 | 12 | 480.000 |
| *Subtotal Transporte* | | | | *480.000* |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | |
| Registro del software ante la Dirección Nacional de Derecho de Autor | Trámite | 0 | 1 | 0 |
| Asesoría legal (términos y condiciones, política de tratamiento de datos - Ley 1581 de 2012) | Servicio | 800.000 | 1 | 800.000 |
| *Subtotal Propiedad Intelectual* | | | | *800.000* |
| **PUBLICIDAD** | | | | |
| Material de capacitación para riders (tutoriales y piezas gráficas) | Paquete | 800.000 | 1 | 800.000 |
| *Subtotal Publicidad* | | | | *800.000* |
| **Subtotal general** | | | | **69.694.000** |
| Imprevistos (5%) | % | 5% | 1 | 3.484.700 |
| **TOTAL PRESUPUESTO PRE-OPERACIÓN** | | | | **73.178.700** |

### 5.2 Presupuesto de la Operación

Costos para mantener el sistema funcionando una vez entregado. No incluye la plataforma de GPS, porque la empresa ya la paga y no depende de este proyecto.

#### Costos Fijos (mensuales)

| Rubro | Valor mensual (COP) |
|---|---|
| Hosting backend + base de datos PostgreSQL | 120.000 |
| Servidor n8n (automatización e integración GPS) | 80.000 |
| Dominio y certificado SSL (prorrateado) | 6.000 |
| Backups y almacenamiento | 40.000 |
| Monitoreo y alertas (uptime, logs) | 50.000 |
| Cuota fija del proveedor de WhatsApp Business API | 150.000 |
| Mantenimiento y soporte (aprox. 20 h/mes de un desarrollador) | 875.000 |
| **TOTAL COSTOS FIJOS MENSUALES** | **1.321.000** |

#### Costos Variables (por cliente/rider al mes)

| Rubro | Valor por cliente (COP) |
|---|---|
| Mensajes de WhatsApp (aprox. 8 mensajes: recordatorios y confirmaciones) | 500 |
| Almacenamiento y cómputo adicional | 150 |
| Soporte y atención de incidencias | 350 |
| **TOTAL COSTO VARIABLE POR CLIENTE/MES** | **1.000** |

#### Costo mensual de operación según tamaño de la cartera

| Clientes/motos | Costo fijo | Costo variable | Costo total mensual | Costo por cliente |
|---|---|---|---|---|
| 100 | 1.321.000 | 100.000 | 1.421.000 | 14.210 |
| 500 | 1.321.000 | 500.000 | 1.821.000 | 3.642 |
| 1.000 | 1.321.000 | 1.000.000 | 2.321.000 | 2.321 |

> Supuestos: TRM de referencia de 4.000 COP/USD. Con cerca de 1.000 clientes el hosting podría requerir un plan superior. Estos valores se usarán en el análisis costo-beneficio de la Sección 6 (Sprint 3).

## Sección 6. Riesgos

### 6.1 Inventario de Riesgos

| Código | Riesgo | Descripción | Fase |
|---|---|---|---|
| R1 | Cambio o bloqueo en la plataforma GPS | El proveedor de GPS no tiene API pública. Si cambia su interfaz o bloquea la automatización en n8n, no se puede apagar ni encender las motos automáticamente. | Operación |
| R2 | Apagado erróneo de una moto | Se envía el comando de apagado a un rider que sí pagó, o a una moto en movimiento, con riesgo de accidente y de reclamos al negocio. | Operación |
| R3 | Error en el cálculo de la cuota | Se calcula mal la cuota semanal (cuota fija más multas o excedentes) y se cobra un valor incorrecto al cliente. | Desarrollo / Operación |
| R4 | Caída del sistema el día de cobro | El backend, la base de datos o n8n quedan fuera de servicio entre el martes en la noche y el miércoles. | Operación |
| R5 | Falla en el envío de notificaciones | Meta rechaza una plantilla, suspende la cuenta o supera límites, y los recordatorios de pago no llegan a los riders. | Operación |
| R6 | Comprobantes de pago ambiguos o fraudulentos | Comprobantes duplicados, alterados o ilegibles hacen que se registre un pago que no existió o que no se reconozca uno real. | Operación |
| R7 | Filtración de datos personales o financieros | Acceso no autorizado a datos de clientes, contratos y pagos. Aplica la Ley 1581 de 2012 de protección de datos personales. | Despliegue / Operación |
| R8 | Indisponibilidad del Product Owner | El PO no está disponible para validar requisitos o prototipos, y se avanza sobre supuestos sin confirmar (ya ocurrió en el Sprint 0). | Desarrollo |
| R9 | Retraso o subestimación del alcance del Sprint | Las historias planeadas no se terminan a tiempo por mala estimación o por la carga académica del equipo. | Desarrollo |
| R10 | Ausencia de un integrante en la sustentación | La sustentación es obligatoria y la ausencia de un integrante implica nota 0.0 en el sprint. | Desarrollo |
| R11 | Pérdida de datos | Falla de la base de datos sin respaldo vigente y pérdida del historial de cuotas y pagos. | Operación |
| R12 | Baja adopción o rechazo de los riders | Los riders desconfían del sistema o rechazan el apagado automático, y aumentan las disputas. | Operación |
| R13 | Sobrecosto de servicios cloud o mensajería | Variaciones del dólar o del consumo encarecen hosting y WhatsApp por encima del presupuesto. | Operación |

### 6.2 Matriz de Probabilidad e Impacto

Clasificación de cada riesgo:

| Código | Probabilidad | Impacto | Nivel de riesgo |
|---|---|---|---|
| R1 | Muy Probable | Crítico | Moderado |
| R2 | Raro | Catastrófico | Alto |
| R3 | Poco Probable | Moderado | Bajo |
| R4 | Poco Probable | Crítico | Moderado |
| R5 | Posible | Moderado | Moderado |
| R6 | Muy Probable | Marginal | Bajo |
| R7 | Poco Probable | Catastrófico | Alto |
| R8 | Muy Probable | Moderado | Moderado |
| R9 | Muy Probable | Moderado | Moderado |
| R10 | Poco Probable | Catastrófico | Alto |
| R11 | Raro | Crítico | Moderado |
| R12 | Posible | Moderado | Moderado |
| R13 | Posible | Marginal | Bajo |

Ubicación en la matriz (⚪ Mínimo · 🟢 Bajo · 🟡 Moderado · 🟠 Alto · 🔴 Extremo):

| PROBABILIDAD \ IMPACTO | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | 🟢 Bajo | 🟡 Moderado | 🟠 Alto | 🔴 Extremo | 🔴 Extremo |
| **Muy Probable** | ⚪ Mínimo | 🟢 Bajo<br>**R6** | 🟡 Moderado<br>**R8, R9** | 🟡 Moderado<br>**R1** | 🔴 Extremo |
| **Posible** | ⚪ Mínimo | 🟢 Bajo<br>**R13** | 🟡 Moderado<br>**R5, R12** | 🟡 Moderado | 🟠 Alto |
| **Poco Probable** | ⚪ Mínimo | 🟢 Bajo | 🟢 Bajo<br>**R3** | 🟡 Moderado<br>**R4** | 🟠 Alto<br>**R7, R10** |
| **Raro** | ⚪ Mínimo | ⚪ Mínimo | 🟢 Bajo | 🟡 Moderado<br>**R11** | 🟠 Alto<br>**R2** |

**Lectura:** ningún riesgo es extremo. Los de nivel Alto (R2, R7 y R10) tienen baja probabilidad pero consecuencias muy graves, y se priorizan en la mitigación. R1 es el riesgo técnico más probable del proyecto.

### 6.3 Matriz RACI

R: Responsible (ejecuta) · A: Accountable (responde por el resultado, uno por actividad) · C: Consulted · I: Informed. Cuando una persona es A y R a la vez se escribe A/R.

| Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Dev Backend / DevOps | Dev Frontend | QA | UI Designer |
|---|---|---|---|---|---|---|
| 1. Identificar riesgos | C | A | R | R | R | C |
| 2. Evaluar probabilidad e impacto (matriz) | C | A | R | C | R | I |
| 3. Priorizar riesgos Altos y Extremos | A | R | C | C | C | I |
| 4. Definir estrategias de mitigación y contingencia | C | A | R | R | R | C |
| 5. Implementar mitigaciones técnicas (GPS, backups, seguridad, CI) | I | C | A/R | C | R | I |
| 6. Implementar mitigaciones de proceso (agenda con el PO, sustentación, estimación) | R | A/R | I | I | I | I |
| 7. Monitorear riesgos en cada Sprint (review y retrospectiva) | C | A/R | R | R | R | C |
| 8. Ejecutar el plan de contingencia cuando un riesgo se materializa | A | R | R | C | C | I |
| 9. Comunicar incidentes al cliente y a los stakeholders | A | R | C | I | I | I |
| 10. Actualizar inventario y documentar lecciones aprendidas | I | A/R | C | C | C | C |

### 6.4 Estrategias de Mitigación

| Código | Nivel | Estrategia de mitigación (prevención) | Plan de contingencia (si ocurre) | Responsable |
|---|---|---|---|---|
| R1 | 🟡 Moderado | Aislar la integración GPS en un flujo n8n independiente del backend. Ejecutar pruebas de regresión del flujo cada semana y configurar alertas si falla. Mantener el modo semiautomático de respaldo y consultar al proveedor por acceso oficial. | Activar el modo semiautomático: el sistema entrega al operador la lista de motos a apagar o encender y este ejecuta el comando manualmente en la app del GPS. | Dev Backend / DevOps |
| R2 | 🟠 Alto | Reglas de seguridad antes de apagar: no enviar el comando si la moto está en movimiento, no apagar si hay un pago en verificación, usar una ventana horaria definida y un listado de excepciones. Registrar cada comando en logs. | Encendido manual inmediato por el operador, contacto con el rider, registro del incidente y ajuste de las reglas. | Dev Backend / DevOps y PO (reglas de negocio) |
| R3 | 🟢 Bajo | Pruebas unitarias del cálculo con casos reales tomados del Excel actual. Ejecutar el sistema en paralelo con el Excel durante el piloto y permitir que el operador revise los cobros antes de enviarlos. | Ajuste manual del valor (RF12), corrección en el estado de cuenta y aviso al cliente. | Dev Backend / DevOps y QA |
| R4 | 🟡 Moderado | Proveedor cloud con buena disponibilidad, health checks y alertas. Congelar despliegues entre el martes y el miércoles. | Redesplegar o restaurar rápidamente y operar el cobro con un reporte exportado (CSV o Excel) como respaldo. | Dev Backend / DevOps |
| R5 | 🟡 Moderado | Usar plantillas de mensajes aprobadas por Meta y medir la tasa de entrega. Tener un canal alterno (correo o SMS) configurado. | Enviar los recordatorios por el canal alterno y pedir al operador que contacte manualmente a los clientes afectados. | Dev Backend / DevOps y SM |
| R6 | 🟢 Bajo | Validar monto, fecha y referencia de cada comprobante, detectar duplicados y enviar los casos dudosos a la cola de confirmación manual (RF11). | No reactivar la moto hasta confirmar el pago. Conciliar contra el extracto bancario. | QA y Dev Backend / DevOps |
| R7 | 🟠 Alto | Autenticación con JWT, control de acceso por roles, HTTPS y cifrado en reposo. Secretos fuera del repositorio, mínimo privilegio y análisis de vulnerabilidades en el pipeline de CI. Política de tratamiento de datos y autorización de los titulares. | Revocar credenciales, aislar el componente afectado, notificar al cliente y a la autoridad competente (SIC) según la normativa, y analizar la causa. | Dev Backend / DevOps y QA |
| R8 | 🟡 Moderado | Reunión semanal fija con el PO, un delegado del PO para validaciones rápidas y revisión asíncrona del prototipo en Figma con comentarios. Registrar en la Wiki los supuestos pendientes de validar. | Continuar con los supuestos documentados y validarlos en la siguiente review. | Scrum Master |
| R9 | 🟡 Moderado | Estimación por puntos con 20% de colchón en cada Sprint, priorización de historias con MoSCoW y seguimiento en la daily. | Mover las historias de menor prioridad al siguiente Sprint y comunicarlo en la review. | Scrum Master |
| R10 | 🟠 Alto | Calendario compartido de sustentaciones con recordatorios, y conocimiento repartido (cada módulo documentado en la Wiki y con un suplente que pueda presentarlo). | Avisar de inmediato al profesor, justificar la ausencia con anticipación y que un suplente presente el módulo. | Scrum Master |
| R11 | 🟡 Moderado | Backups automáticos diarios de PostgreSQL con retención definida, exportación semanal y pruebas periódicas de restauración. | Restaurar el último backup y reconstruir lo faltante con los registros del proveedor y el Excel histórico. | Dev Backend / DevOps |
| R12 | 🟡 Moderado | Involucrar a riders en las pruebas de usabilidad del Sprint 3, publicar reglas claras de mora y apagado, enviar aviso previo al apagado y ofrecer tutoriales cortos y un canal de reclamos. | Atención directa del operador al rider, revisión del caso y ajuste de comunicaciones. | PO, con apoyo de UI Designer y SM |
| R13 | 🟢 Bajo | Imprevistos del 5% en el presupuesto, alertas y límites de consumo en la nube, y planes gratuitos durante el desarrollo. | Optimizar el consumo, renegociar el plan o ajustar el presupuesto de operación. | Scrum Master |

---

## 7. Casos de Prueba Sprint 2

La estrategia, matriz de trazabilidad, resultados y guion de la demostración técnica se encuentran en la página **[Pruebas Automáticas Sprint 2](Pruebas-Automaticas-Sprint-2)**.

### 7.1 Tabla de casos de prueba

### 7.2 Evidencias de ejecución

---

## 8. Pruebas Automáticas de Software

Documentación completa: **[Pruebas Automáticas y Calidad de Código — Sprint 2](Pruebas-Automaticas-Sprint-2)**.

### 8.1 Estrategia de pruebas

| Funcionalidad | Tipo de Prueba | Justificación |
|---|---|---|
| | | |

### 8.2 Extras

#### 8.2.1 Corrección de los elementos detectados por el análisis estático de código (Sprint 1)

#### 8.2.2 Ejecución de las pruebas automáticas en cada pull request

#### 8.2.3 Control del coverage del código

---

## 9. Protocolo Pruebas de Usabilidad

### 9.1 Tareas

Cada tarea se presenta al participante como un escenario realista, sin mencionar nombres de botones ni menús, y representa un objetivo real del proceso de cobro y control que hoy se hace de forma manual.

#### Tareas — Administrador

| ID | Escenario (lo que se le lee al participante) | Objetivo real del usuario | Criterio de éxito | Tiempo máx. |
|---|---|---|---|---|
| TA-01 | "Usted acaba de llegar a la oficina. Entre a la plataforma con el usuario y la contraseña que le damos." | Acceder a su herramienta de trabajo. | Llega al Dashboard. | 1 min |
| TA-02 | "Su jefe le pregunta cuántos clientes están en mora hoy. Encuentre ese dato." | Conocer el estado de la cartera. | Dice el número correcto. | 1 min |
| TA-03 | "Llegó un nuevo rider, Andrés Martínez, que va a trabajar con Rappi. Ya firmó el contrato y se lleva una Honda CB190R placa XYZ987. Regístrelo en el sistema con los datos de esta hoja." | Registrar un cliente con su moto y su contrato. | El cliente queda creado y aparece el mensaje de registro exitoso. | 5 min |
| TA-04 | "Busque al cliente con placa ABC123 y dígame cuánto le falta por pagar de su contrato." | Consultar la situación de un cliente puntual. | Dice el saldo pendiente correcto. | 2 min |
| TA-05 | "El rider de la moto ABC123 lleva 8 días sin pagar. Apague su moto." | Bloquear el vehículo por mora. | La moto queda apagada. | 2 min |
| TA-06 | "Ese mismo rider acaba de pagar. Vuelva a encender su moto." | Desbloquear el vehículo tras el pago. | La moto queda activa. | 1 min |
| TA-07 | "Revise si hay motos programadas para apagarse hoy y cuánto tiempo falta para la próxima." | Anticiparse a los cortes del día de cobro. | Dice la moto y el tiempo restante correctos. | 2 min |


#### Tareas — Rider

| ID | Escenario (lo que se le lee al participante) | Objetivo real del usuario | Criterio de éxito | Tiempo máx. |
|---|---|---|---|---|
| TR-01 | "Entre a la plataforma desde su celular con el usuario y la contraseña que le damos." | Acceder a su estado de cuenta. | Llega a "Mi Leasing". | 1 min |
| TR-02 | "Es martes. Quiere saber cuánto tiene que pagar mañana. Encuéntrelo." | Saber cuánto pagar en la semana. | Dice el valor correcto de la cuota. | 1 min |
| TR-03 | "Quiere confirmar que su pago de la semana pasada sí quedó registrado." | Verificar que su pago fue recibido. | Encuentra el último pago con su fecha. | 1 min |
| TR-04 | "Quiere saber cuántas cuotas lleva pagadas y cuánto le falta para que la moto sea suya." | Conocer su avance en el contrato. | Dice las cuotas pagadas y el saldo pendiente. | 2 min |
| TR-05 | "Su moto no prende y no sabe si es porque está atrasado. Revise en la plataforma si su moto está bloqueada." | Saber por qué su moto no enciende. | Identifica el estado del GPS (ON/OFF). | 1 min |

### 9.2 Hipótesis y Preguntas

#### 9.2.1 Hipótesis


| ID | Hipótesis | Basada en | Tareas |
|---|---|---|---|
| H1 | Al menos el 80 % de los administradores registra un cliente nuevo en menos de 4 minutos y sin ayuda. | El wizard divide el registro en 3 pasos cortos (Cliente, Moto, Documentos). | TA-03 |
| H2 | Los administradores identifican el número de clientes en mora en menos de 30 segundos. | El Dashboard muestra las 4 tarjetas de KPI en la parte superior. | TA-02 |
| H3 | Los administradores dudan antes de apagar una moto (pausa de más de 5 segundos o pregunta de confirmación). | El botón "Apagar" es una acción de alto impacto y no es evidente si pide confirmación. | TA-05 |
| H4 | Al menos el 80 % de los riders encuentra el valor de su próxima cuota en menos de 30 segundos desde el celular. | "Cuota semanal" aparece en la vista principal del portal rider. | TR-02 |
| H5 | Los riders no entienden el "Score Crediticio" sin una explicación adicional. | Es un concepto financiero que no hace parte del proceso que conocen hoy. | TR-05 |
| H6 | Menos del 50 % de los riders asocia el indicador "GPS OFF" con que su moto está bloqueada. | La etiqueta usa un término técnico (GPS) en vez del lenguaje del rider ("moto bloqueada"). | TR-06 |
| H7 | El puntaje SUS promedio es mayor o igual a 68 en ambos perfiles. | Diseño simple y consistente con el prototipo de Figma. | Todas |


#### 9.2.2 Preguntas de investigación


| ID | Pregunta | Hipótesis | Tareas |
|---|---|---|---|
| P1 | ¿El wizard de registro es más rápido y claro que el proceso actual en Excel? | H1 | TA-03 |
| P2 | ¿El Dashboard permite entender el estado de la cartera de un vistazo? | H2 | TA-02, TA-07 |
| P3 | ¿El administrador se siente seguro al encender o apagar una moto desde la plataforma? | H3 | TA-05, TA-06 |
| P4 | ¿El rider entiende cuánto debe pagar, por qué y cuándo? | H4 | TR-02 |
| P5 | ¿El rider entiende su progreso en el contrato y su score? | H5 | TR-04, TR-05 |
| P6 | ¿El lenguaje de la interfaz coincide con el vocabulario de los usuarios? | H6 | TA-05, TR-06 |
| P7 | ¿Qué tan satisfechos quedan los usuarios con el sistema en general? | H7 | Todas |

#### 9.2.3 Criterios de evaluación

| Métrica | Cómo se mide | Meta |
|---|---|---|
| Tasa de éxito | % de participantes que completan la tarea sin ayuda (éxito = 1, éxito con ayuda = 0,5, fracaso = 0). | Mayor o igual a 80 % por tarea |
| Tiempo en tarea | Cronómetro desde que se termina de leer el escenario hasta que el participante dice "listo" o se cumple el tiempo máximo. | Dentro del tiempo máximo de cada tarea |
| Errores | Clics en rutas equivocadas, campos mal diligenciados o acciones que hay que deshacer. | Máximo 1 error en promedio por tarea |
| Ayudas del moderador | Veces que el participante pide ayuda y el moderador tiene que darla. | 0 ayudas en las tareas críticas (TA-03, TA-05, TR-02) |
| Facilidad percibida (SEQ) | Al terminar cada tarea: "¿Qué tan fácil o difícil fue esta tarea?" (1 = muy difícil, 7 = muy fácil). | Promedio mayor o igual a 5,5 |
| Satisfacción general (SUS) | Cuestionario System Usability Scale de 10 preguntas al final de la sesión. | Mayor o igual a 68 |


---

## 10. Sustentación

### 10.1 Link de la presentación
