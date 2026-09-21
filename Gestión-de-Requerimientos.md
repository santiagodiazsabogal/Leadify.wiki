# Gestión de Requerimientos

Los requisitos de Leadify están en tres capas:

| Capa | Dónde vive | Qué describe |
|---|---|---|
| **Historias de usuario** | [Issues del repositorio](https://github.com/santiagodiazsabogal/Leadify/issues) | Qué tiene que hacer el sistema, desde la necesidad de quien lo usa |
| **Casos de uso** | Esta página | Cómo se recorre cada funcionalidad, paso a paso |
| **Requisitos no funcionales** | Esta página | Cómo se tiene que comportar mientras lo hace |

## Historias de usuario

Once historias (`HU-001` a `HU-011`), cada una como un issue con su enunciado
("Yo como… quiero… para…"), criterios de aceptación, escenarios
Given/When/Then y Definition of Done.

| # | Historia | Sprint | Responsable |
|---|---|---|---|
| [#13](https://github.com/santiagodiazsabogal/Leadify/issues/13) | HU-001 — Definición de preguntas | — | — |
| [#4](https://github.com/santiagodiazsabogal/Leadify/issues/4) | HU-002 — Diseño del cuestionario visual | Sprint 1 | Carlos |
| [#5](https://github.com/santiagodiazsabogal/Leadify/issues/5) | HU-003 — Diseño de la landing gamificada | Sprint 1 | Diego |
| [#14](https://github.com/santiagodiazsabogal/Leadify/issues/14) | HU-004 — Integración de la landing gamificada | — | — |
| [#6](https://github.com/santiagodiazsabogal/Leadify/issues/6) | HU-005 — Construcción del perfil de vivienda ideal | Sprint 1 | Sara |
| [#7](https://github.com/santiagodiazsabogal/Leadify/issues/7) | HU-006 — Implementación del clustering de viviendas | Sprint 2 | Carlos |
| [#8](https://github.com/santiagodiazsabogal/Leadify/issues/8) | HU-007 — Cálculo del porcentaje de match | Sprint 2 | Santiago |
| [#9](https://github.com/santiagodiazsabogal/Leadify/issues/9) | HU-008 — Implementación de llamada automática | Sprint 3 | Santiago |
| [#10](https://github.com/santiagodiazsabogal/Leadify/issues/10) | HU-009 — Clasificación de intención de compra | Sprint 3 | Carlos |
| [#11](https://github.com/santiagodiazsabogal/Leadify/issues/11) | HU-010 — Pruebas de integración del flujo completo | Sprint 3 | Sara |
| [#12](https://github.com/santiagodiazsabogal/Leadify/issues/12) | HU-011 — Despliegue y documentación | Sprint 3 | Diego |

---

# Casos de uso

## Los actores

| Actor | Quién es | Qué hace en el sistema |
|---|---|---|
| **Comprador** | La persona que busca vivienda | Responde el cuestionario, recibe recomendaciones, contesta la llamada |
| **Asesor comercial** | Quien atiende al lead en la constructora | Recibe el lead ya calificado, con su cita |
| **Agente de voz (Dapta)** | Sistema externo | Llama, confirma datos y devuelve el resultado |
| **Constructora** | Quien configura el catálogo y la marca | Define qué proyectos entran y cómo se ve el formulario |

## Diagrama de casos de uso

```mermaid
flowchart LR
    C(("👤<br/>Comprador"))
    A(("👔<br/>Asesor"))
    D(("🤖<br/>Dapta"))
    E(("🏢<br/>Constructora"))

    subgraph SIS["Leadify"]
        CU1["CU-01<br/>Completar el cuestionario"]
        CU2["CU-02<br/>Construir el perfil<br/>de vivienda ideal"]
        CU3["CU-03<br/>Obtener recomendaciones"]
        CU4["CU-04<br/>Calificar el lead"]
        CU5["CU-05<br/>Recibir llamada<br/>y agendar cita"]
        CU6["CU-06<br/>Consultar el lead<br/>calificado"]
        CU7["CU-07<br/>Configurar catálogo<br/>y marca"]
    end

    C --> CU1
    CU1 --> CU2
    CU2 --> CU3
    CU3 --> CU4
    C --> CU5
    D --> CU5
    A --> CU6
    E --> CU7
```

---

## CU-01 · Completar el cuestionario

| | |
|---|---|
| **Actor principal** | Comprador |
| **Historias** | HU-001, HU-002, HU-003, HU-004 |
| **Precondición** | El formulario está disponible en el navegador |
| **Postcondición** | Las respuestas quedan registradas y listas para construir el perfil |

**Flujo principal**

1. El comprador abre el formulario.
2. El sistema pide sus datos de contacto y el consentimiento de tratamiento de datos (Habeas Data).
3. El sistema presenta siete preguntas, una a una.
4. Con cada respuesta, el sistema destapa una pieza del plano del apartamento.
5. En la pregunta de ubicación, el comprador busca su barrio o un lugar cercano; el sistema sugiere opciones y valida que estén dentro de Bogotá.
6. Al responder la séptima, el sistema da el cuestionario por completo.

**Flujos alternos**

- *3a. El comprador retrocede:* el sistema conserva las respuestas anteriores y permite modificarlas.
- *5a. No hay conexión:* el sistema sigue sugiriendo barrios desde el catálogo local, sin mostrar error.
- *5b. El lugar buscado está fuera de Bogotá:* el sistema no lo ofrece como opción.
- *2a. El comprador no acepta el consentimiento:* el sistema no permite continuar.

---

## CU-02 · Construir el perfil de vivienda ideal

| | |
|---|---|
| **Actor principal** | Sistema (disparado por CU-01) |
| **Historias** | HU-005 |
| **Precondición** | El cuestionario está completo |
| **Postcondición** | Existe un perfil con tipo de vivienda, tramo de ingreso, personas a cargo, edad, localidad, habitaciones y zonas comunes deseadas |

**Flujo principal**

1. El sistema toma las siete respuestas.
2. Las traduce a los campos del contrato del modelo, usando los identificadores canónicos de localidades y zonas comunes.
3. Entrega el perfil al motor de recomendación.

**Flujos alternos**

- *2a. Falta un campo obligatorio:* el sistema devuelve **todos** los errores juntos, no el primero, para que el formulario los marque de una vez.
- *2b. El comprador no indicó barrio:* el perfil viaja sin él y la cercanía se mide por localidad.

---

## CU-03 · Obtener recomendaciones

| | |
|---|---|
| **Actor principal** | Comprador |
| **Historias** | HU-006, HU-007 |
| **Precondición** | Existe el perfil de vivienda ideal |
| **Postcondición** | El comprador ve 18 proyectos ordenados, cada uno con su porcentaje de compatibilidad |

**Flujo principal**

1. El sistema filtra el catálogo exigiendo tipo de vivienda, habitaciones, localidad y al menos una zona común en común.
2. Si no reúne 30 candidatos, expande la búsqueda a localidades vecinas.
3. Agrupa los candidatos por parecido con el perfil (clustering) y los puntúa.
4. Verifica, para cada uno, en cuántos años lo pagaría esa persona.
5. Reordena cuando la diferencia de precio entre dos proyectos supera el umbral definido.
6. Convierte la puntuación en porcentaje de compatibilidad.
7. Presenta los proyectos con foto, precio, área, habitaciones y zonas comunes coincidentes.

**Flujos alternos**

- *1a. La localidad pedida no tiene oferta:* el sistema expande por el grafo de localidades y marca la distancia de cada resultado.
- *3a. El servicio del modelo no responde:* el formulario calcula un top aproximado con su motor de reglas local y **lo indica en la tarjeta**, en vez de aparentar que es el modelo.
- *4a. Ningún proyecto es pagable con ese ingreso:* el sistema los muestra igual, marcados como no alcanzables, en vez de devolver una lista vacía.

---

## CU-04 · Calificar el lead

| | |
|---|---|
| **Actor principal** | Sistema |
| **Historias** | HU-009 |
| **Precondición** | El comprador completó el cuestionario y eligió un proyecto |
| **Postcondición** | El lead queda marcado como *listo para asesor* o *en maduración* |

**Flujo principal**

1. El sistema evalúa afiliación a caja de compensación, capacidad financiera declarada y compatibilidad del mejor match.
2. Suma el puntaje resultante.
3. Si el puntaje alcanza el umbral establecido, marca **listo para asesor**; si no, **en maduración**.
4. Registra las razones de la clasificación, no solo el resultado.

**Flujos alternos**

- *1a. Falta el dato de ahorro:* el sistema no penaliza — no saberlo no es lo mismo que no tenerlo.
- *3a. El lead queda en maduración:* **no se descarta ni se le oculta el catálogo recomendado**; entra a seguimiento.

---

## CU-05 · Recibir la llamada y agendar la cita

| | |
|---|---|
| **Actor principal** | Comprador · **Actor secundario:** agente de voz (Dapta) |
| **Historias** | HU-008 |
| **Precondición** | El lead tiene teléfono válido y eligió un proyecto |
| **Postcondición** | La cita queda agendada, o el intento queda registrado |

**Flujo principal**

1. El sistema normaliza el teléfono a formato internacional de móvil colombiano.
2. Arma el payload con los datos del comprador y del proyecto elegido.
3. Dispara la llamada hacia el flujo del agente de voz.
4. El agente confirma datos, resuelve dudas y propone agenda.
5. Al terminar, el agente devuelve el resultado al sistema por webhook.
6. El sistema registra el resultado y lo deja disponible para consulta.

**Flujos alternos**

- *1a. El teléfono no es un móvil colombiano válido:* el sistema **rechaza antes de gastar la llamada**, no después.
- *3a. No hay credenciales configuradas:* el sistema responde en modo simulado, registra el payload que habría enviado y **no llama a nadie**.
- *5a. El webhook llega con un formato inesperado:* el sistema guarda el cuerpo completo para depuración en vez de descartarlo.

---

## CU-06 · Consultar el lead calificado

| | |
|---|---|
| **Actor principal** | Asesor comercial |
| **Historias** | HU-009, HU-010 |
| **Precondición** | Existe al menos un lead procesado |
| **Postcondición** | El asesor conoce el estado del lead y su cita |

**Flujo principal**

1. El asesor consulta el resultado asociado al teléfono del lead.
2. El sistema devuelve su clasificación, los proyectos recomendados y el resultado de la llamada.

**Flujo alterno**

- *2a. La llamada aún no ha terminado:* el sistema responde que todavía no hay resultado, en vez de un error.

---

## CU-07 · Configurar catálogo y marca

| | |
|---|---|
| **Actor principal** | Constructora |
| **Historias** | HU-011 |
| **Precondición** | El sistema está desplegado |
| **Postcondición** | El formulario se muestra con la identidad de la constructora y su catálogo |

**Flujo principal**

1. Se indica la marca mediante el parámetro correspondiente en la URL.
2. El sistema carga la identidad visual y el catálogo asociados.
3. El formulario se presenta con esa identidad.

**Flujo alterno**

- *1a. No se indica marca:* el sistema carga la configuración por defecto.

---

# Requisitos no funcionales

Las historias describen **qué** hace el sistema. Esto describe **cómo** se tiene
que comportar mientras lo hace. Cada uno está verificado contra el código, no
es una lista genérica.

## RNF-01 · Rendimiento

| | |
|---|---|
| **Requisito** | El motor devuelve las recomendaciones en menos de 3 segundos sobre el catálogo actual |
| **Cómo se cumple** | El filtro reduce el catálogo a un mínimo de 30 candidatos antes de puntuar; nunca compara contra el catálogo completo sin filtrar |
| **Cómo se verifica** | La prueba de humo recorre el pipeline entero sin exceder el tiempo. Medirlo en milisegundos sigue pendiente |
| **Riesgo si falla** | El plano se arma pregunta a pregunta; una espera larga rompe esa sensación de inmediatez |

## RNF-02 · Disponibilidad

| | |
|---|---|
| **Requisito** | El formulario debe saber si el motor está disponible antes de que la persona llene nada |
| **Cómo se cumple** | Existe un endpoint de estado que el front puede consultar |
| **Limitación conocida** | El plan gratuito de despliegue **apaga el servicio tras un período de inactividad**: la primera petición después puede tardar entre 30 y 60 segundos. No es un error, es una condición del plan — conviene decirlo antes de una demostración en vivo |
| **Mitigación** | La versión publicada del formulario funciona sin backend, con un motor de reglas local. El recorrido nunca depende de que el servicio esté despierto |

## RNF-03 · Seguridad

| | |
|---|---|
| **Requisito** | Ninguna credencial puede quedar escrita en el código fuente |
| **Cómo se cumple** | Las credenciales del agente de voz se leen de variables de entorno y están marcadas para no viajar en el archivo de despliegue |
| **Sin la variable** | El sistema responde en modo simulado en vez de fallar o de intentar llamar sin credencial |
| **Riesgo abierto** | El control de origen (CORS) está abierto a cualquier dominio. Es deliberado para la demostración y está anotado en el código, pero **debe restringirse antes de manejar leads reales** |
| **Dato personal** | El cuestionario pide consentimiento explícito de tratamiento de datos antes de capturar contacto |

## RNF-04 · Usabilidad

| | |
|---|---|
| **Requisito** | Una persona sin instrucciones previas completa el cuestionario en menos de 3 minutos |
| **Cómo se cumple** | Siete preguntas, con el plano armándose como retroalimentación visual de cada respuesta |
| **Pendiente** | No hay medición con usuarios reales. Convertirlo en un requisito medible es trabajo futuro |

## RNF-05 · Escalabilidad

| | |
|---|---|
| **Requisito declarado** | El sistema sigue respondiendo si el catálogo crece |
| **Estado real** | El catálogo es un único archivo JSON que se carga completo en memoria al arrancar. Funciona bien a esta escala; no está diseñado para miles de proyectos ni para escrituras concurrentes |
| **Cuándo se vuelve problema** | El día que el catálogo pase de una ciudad a varias. Ahí necesita una base de datos real — que ya está en el plan del equipo |

## RNF-06 · Portabilidad

| | |
|---|---|
| **Requisito** | El backend corre igual en Windows, Linux y macOS sin ajustes manuales |
| **Cómo se cumple** | Todo el manejo de rutas usa las utilidades del lenguaje en vez de separadores escritos a mano — verificado en el motor y en los scripts de verificación |
| **Límite conocido** | La salida en consola con tildes puede verse con caracteres extraños en la terminal por defecto de Windows. Es cómo Windows *muestra* el texto, no un fallo del código |

## RNF-07 · Mantenibilidad

| | |
|---|---|
| **Requisito** | Un cambio en el código no puede dejar los datos versionados desactualizados en silencio |
| **Cómo se cumple** | Hay tres comprobaciones que se corren a mano: sintaxis de todos los archivos, correspondencia entre el catálogo versionado y el código que lo genera, y validez de los enlaces de la documentación |
| **Dónde** | `Script/` en el repositorio, más la prueba de humo del motor |
| **Pendiente** | No corren automáticamente; dependen de que quien sube el cambio las ejecute |

---

**Nota.** Las historias de usuario son la fuente; los casos de uso y los
requisitos no funcionales las complementan. Un sistema puede cumplir las once
historias al pie de la letra y aun así ser lento, inseguro o imposible de usar
sin instrucciones: para eso existe esta segunda mitad.
