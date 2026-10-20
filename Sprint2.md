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

### 4.1 Sprint Planning

### 4.2 Dailies

### 4.3 Sprint Review

### 4.4 Sprint Retrospective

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
| TA-08 | "Necesita saber cuánto se recaudó este mes para presentárselo al dueño. Encuentre esa información." *(solo si HU-24 queda lista en el Sprint 2)* | Reportar los resultados del negocio. | Dice el valor correcto del recaudo. | 3 min |

#### Tareas — Rider

| ID | Escenario (lo que se le lee al participante) | Objetivo real del usuario | Criterio de éxito | Tiempo máx. |
|---|---|---|---|---|
| TR-01 | "Entre a la plataforma desde su celular con el usuario y la contraseña que le damos." | Acceder a su estado de cuenta. | Llega a "Mi Leasing". | 1 min |
| TR-02 | "Es martes. Quiere saber cuánto tiene que pagar mañana. Encuéntrelo." | Saber cuánto pagar en la semana. | Dice el valor correcto de la cuota. | 1 min |
| TR-03 | "Le están cobrando más de lo normal. Averigüe por qué." *(solo si HU-02 queda lista en el Sprint 2)* | Entender los cargos adicionales. | Identifica la multa o el excedente. | 2 min |
| TR-04 | "Quiere confirmar que su pago de la semana pasada sí quedó registrado." | Verificar que su pago fue recibido. | Encuentra el último pago con su fecha. | 1 min |
| TR-05 | "Quiere saber cuántas cuotas lleva pagadas y cuánto le falta para que la moto sea suya." | Conocer su avance en el contrato. | Dice las cuotas pagadas y el saldo pendiente. | 2 min |
| TR-06 | "Su moto no prende y no sabe si es porque está atrasado. Revise en la plataforma si su moto está bloqueada." | Saber por qué su moto no enciende. | Identifica el estado del GPS (ON/OFF). | 1 min |

### 8.2 Hipótesis y Preguntas

#### 8.2.1 Hipótesis

#### 8.2.2 Preguntas de investigación

#### 8.2.3 Criterios de evaluación

---

## 9. Sustentación

### 9.1 Link de la presentación