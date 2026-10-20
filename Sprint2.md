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

### 3.2 Cierre del Sprint

---

## 4. Evidencias de las ceremonias

Durante el Sprint 2 el equipo logró realizar algunas ceremonias de forma sincrónica y otras de forma asincrónica.
La coordinación se hizo principalmente de forma asincrónica por el grupo de WhatsApp y a través del tablero de GitHub Projects. A continuación se presenta la evidencia disponible.

### 4.1 Sprint Planning

La planeación se hizo de forma asincrónica: se revisó el estado real del backlog contra el código, se cerró el Sprint 1 en la herramienta y se definieron como prioridad del Sprint 2 las HU que quedaron incompletas y los bugs reportados. Y también se hizo la división de responsabilidades de forma equitativa para cada uno de los miembros del equipo de trabajo.

![Coordinación del sprint](LINK_CAPTURA_WHATSAPP)
![Tablero del Sprint 2](LINK_CAPTURA_TABLERO)

### 4.2 Dailies

El seguimiento se hizo por WhatsApp y por el tablero de GitHub Projects.
No se trabajaba o se hablaba diariamente del proyecto , pero si alguno iba realizando algún aporte, algún cambio o se le ocurría algo para mejorar, se avisaba por el grupo para que los demás integrantes del equipo pudieran hacer git pull y trabajar encima de la última versión del proyecto.

![Seguimiento](LINK_CAPTURA_WHATSAPP)

### 4.3 Sprint Review

Se realizará durante la sustentación del Sprint 2 junto con el profesor pero antes de esta reunión de sustentación se realizó una reunión por videollamada de whatsapp para evaluar que ya todo el proyecto funcionaba de manera correcta.

### 4.4 Sprint Retrospective

| ¿Qué salió bien? | ¿Qué salió mal? | ¿Qué vamos a mejorar en el Sprint 3? |
|---|---|---|
| Se auditó el código contra el backlog y se corrigieron 8 bugs del Sprint 1 con su Pull Request. | No se hicieron ceremonias sincrónicas, y la documentación del Sprint 1 reportaba como terminadas HU que estaban incompletas. | Hacer la Sprint Planning el primer día del sprint, dailies asincrónicas fijas por WhatsApp y validar contra el código antes de marcar una HU como terminada. |

---

## 5. Segunda versión del Caso de Negocio

### 5.1 Sección 4. Finanzas

#### 5.1.1 Presupuesto Pre-Operación

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|---|---|---|---|---|
| PERSONAL | | | | |
| EQUIPOS | | | | |
| LICENCIAS | | | | |
| ACTIVOS DIGITALES | | | | |
| TRANSPORTE | | | | |
| REGISTRO DE PROPIEDAD INTELECTUAL | | | | |
| PUBLICIDAD | | | | |
| **TOTAL** | | | | |

#### 5.1.2 Presupuesto de la Operación

##### 5.1.2.1 Costos Fijos

| Rubro | Valor mensual |
|---|---|
| | |

##### 5.1.2.2 Costos Variables

| Rubro | Valor por unidad o cliente |
|---|---|
| | |

### 5.2 Sección 5. Riesgos

#### 5.2.1 Inventario de Riesgos

| Código | Riesgo | Descripción |
|---|---|---|
| R1 | | |

#### 5.2.2 Matriz de Probabilidad e Impacto

| PROBABILIDAD \ IMPACTO | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | | | | | |
| **Muy Probable** | | | | | |
| **Posible** | | | | | |
| **Poco Probable** | | | | | |
| **Raro** | | | | | |

#### 5.2.3 Matriz RACI

| Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder | (…) |
|---|---|---|---|---|---|
| 1. Identificar riesgos | | | | | |

#### 5.2.4 Estrategias de Mitigación

---

## 6. Casos de Prueba Sprint 2

### 6.1 Tabla de casos de prueba

### 6.2 Evidencias de ejecución

---

## 7. Pruebas Automáticas de Software

### 7.1 Estrategia de pruebas

| Funcionalidad | Tipo de Prueba | Justificación |
|---|---|---|
| | | |

### 7.2 Extras

#### 7.2.1 Corrección de los elementos detectados por el análisis estático de código (Sprint 1)

#### 7.2.2 Ejecución de las pruebas automáticas en cada pull request

#### 7.2.3 Control del coverage del código

---

## 8. Protocolo Pruebas de Usabilidad

### 8.1 Tareas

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

### 8.2 Hipótesis y Preguntas

#### 8.2.1 Hipótesis


| ID | Hipótesis | Basada en | Tareas |
|---|---|---|---|
| H1 | Al menos el 80 % de los administradores registra un cliente nuevo en menos de 4 minutos y sin ayuda. | El wizard divide el registro en 3 pasos cortos (Cliente, Moto, Documentos). | TA-03 |
| H2 | Los administradores identifican el número de clientes en mora en menos de 30 segundos. | El Dashboard muestra las 4 tarjetas de KPI en la parte superior. | TA-02 |
| H3 | Los administradores dudan antes de apagar una moto (pausa de más de 5 segundos o pregunta de confirmación). | El botón "Apagar" es una acción de alto impacto y no es evidente si pide confirmación. | TA-05 |
| H4 | Al menos el 80 % de los riders encuentra el valor de su próxima cuota en menos de 30 segundos desde el celular. | "Cuota semanal" aparece en la vista principal del portal rider. | TR-02 |
| H5 | Los riders no entienden el "Score Crediticio" sin una explicación adicional. | Es un concepto financiero que no hace parte del proceso que conocen hoy. | TR-05 |
| H6 | Menos del 50 % de los riders asocia el indicador "GPS OFF" con que su moto está bloqueada. | La etiqueta usa un término técnico (GPS) en vez del lenguaje del rider ("moto bloqueada"). | TR-06 |
| H7 | El puntaje SUS promedio es mayor o igual a 68 en ambos perfiles. | Diseño simple y consistente con el prototipo de Figma. | Todas |


#### 8.2.2 Preguntas de investigación


| ID | Pregunta | Hipótesis | Tareas |
|---|---|---|---|
| P1 | ¿El wizard de registro es más rápido y claro que el proceso actual en Excel? | H1 | TA-03 |
| P2 | ¿El Dashboard permite entender el estado de la cartera de un vistazo? | H2 | TA-02, TA-07 |
| P3 | ¿El administrador se siente seguro al encender o apagar una moto desde la plataforma? | H3 | TA-05, TA-06 |
| P4 | ¿El rider entiende cuánto debe pagar, por qué y cuándo? | H4 | TR-02 |
| P5 | ¿El rider entiende su progreso en el contrato y su score? | H5 | TR-04, TR-05 |
| P6 | ¿El lenguaje de la interfaz coincide con el vocabulario de los usuarios? | H6 | TA-05, TR-06 |
| P7 | ¿Qué tan satisfechos quedan los usuarios con el sistema en general? | H7 | Todas |

#### 8.2.3 Criterios de evaluación

| Métrica | Cómo se mide | Meta |
|---|---|---|
| Tasa de éxito | % de participantes que completan la tarea sin ayuda (éxito = 1, éxito con ayuda = 0,5, fracaso = 0). | Mayor o igual a 80 % por tarea |
| Tiempo en tarea | Cronómetro desde que se termina de leer el escenario hasta que el participante dice "listo" o se cumple el tiempo máximo. | Dentro del tiempo máximo de cada tarea |
| Errores | Clics en rutas equivocadas, campos mal diligenciados o acciones que hay que deshacer. | Máximo 1 error en promedio por tarea |
| Ayudas del moderador | Veces que el participante pide ayuda y el moderador tiene que darla. | 0 ayudas en las tareas críticas (TA-03, TA-05, TR-02) |
| Facilidad percibida (SEQ) | Al terminar cada tarea: "¿Qué tan fácil o difícil fue esta tarea?" (1 = muy difícil, 7 = muy fácil). | Promedio mayor o igual a 5,5 |
| Satisfacción general (SUS) | Cuestionario System Usability Scale de 10 preguntas al final de la sesión. | Mayor o igual a 68 |


---

## 9. Sustentación

### 9.1 Link de la presentación