# Gestión de Requerimientos

## Cómo se gestionan

| | |
|---|---|
| **Quién las define** | Sara Cuervo (Product Owner): enunciados, criterios de aceptación, priorización y reparto entre iteraciones. |
| **Quién las verifica** | Santiago Díaz (QA Lead): comprueba que lo entregado cumpla los criterios de aceptación. |
| **Cómo se estiman** | Planning poker en equipo, con la serie de Fibonacci. Voto simultáneo, y cuando hay dispersión se discute el alcance y se vuelve a votar. |
| **Unidad** | Puntos de historia, no horas. |
| **Dónde queda la evidencia** | [`estimación/`](https://github.com/SaraCuervo/Leadify/tree/main/estimaci%C3%B3n) — una captura del tablero por historia. |
| **Seguimiento** | Daily de 15 minutos, con acta en [`Docs/Dailys/`](https://github.com/SaraCuervo/Leadify/tree/main/Docs/Dailys). |

## Estado del backlog

**11 historias en el tablero · 14 puntos estimados · 5 de 11 con estimación.**

| Historia | Puntos | Votos (Santiago · Sara · Carlos · Diego) | Acuerdo |
|---|---:|---|---|
| HU-1 | 1 | 1 · 1 · 0 · 2 | Alto |
| HU-2 | 2 | — | — |
| HU-3 | 3 | — | — |
| HU-4 | 3 | — | — |
| HU-5 | **5** | 3 · 3 · 5 · **8** | **Bajo** — promedio 4,8 |
| HU-6 a HU-11 | sin estimar | — | — |

**HU-5 fue la de mayor dispersión** y merece atención: los votos fueron de 3 a
8, casi tres niveles de la serie. En el Daily 1 se aclaró su alcance y se
cerró en 5 puntos. Una dispersión así casi nunca es desacuerdo sobre la
dificultad: es que cada quien está estimando una historia distinta porque el
enunciado admite lecturas distintas. Conviene revisar que el criterio de
aceptación de HU-5 haya quedado escrito después de esa discusión.

**Pendiente desde el Daily 1, y todavía abierto al cierre del Daily 5:**
estimar HU-6 a HU-11.

## Los enunciados

> **Los enunciados de las historias no están en el repositorio.** El tablero
> de planning poker solo guarda las etiquetas (`HU-1`… `HU-11`) y los votos, y
> las capturas de `estimación/` muestran las cartas, no el texto.
>
> Esto es un hueco de trazabilidad: sin el enunciado y sus criterios de
> aceptación, la estimación no se puede auditar, QA no tiene contra qué
> verificar, y dentro de dos semanas nadie va a recordar qué era HU-4.
>
> **Sugerido:** un archivo `Docs/Historias-de-Usuario.md` con una entrada por
> historia —enunciado, criterios de aceptación, puntos y módulo que la
> implementa— y enlazarlo desde aquí. Sara tiene los enunciados en el tablero.

Formato sugerido para cada una:

```markdown
### HU-3 — <título corto>

**Como** <rol>, **quiero** <acción>, **para** <beneficio>.

**Criterios de aceptación**
- [ ] ...
- [ ] ...

**Puntos:** 3 · **Módulo:** Demo/backend/Model/modelo.py · **Estado:** hecho
```

## Trazabilidad: de la funcionalidad al código

Mientras los enunciados se escriben, esta es la correspondencia entre las
capacidades del sistema y el código que las implementa. Es lo que permite
responder, ante cualquier historia, "¿dónde está esto?".

| Capacidad | Dónde vive | Estado |
|---|---|---|
| Cuestionario visual de 7 preguntas | `Demo/frontend/public/experiencia/` | Hecho |
| Captura del lead y consentimiento (Habeas Data) | `experiencia/js/templates.js` · pantalla del carné | Hecho |
| Búsqueda de barrio o lugar cercano con mapa | `experiencia/js/mapa.js` · `js/main.js` | Hecho |
| Filtro duro y expansión geográfica | `Demo/backend/Model/modelo.py` | Hecho |
| Recomendación por clustering (contenido + colaborativo) | `Demo/backend/Model/modelo.py` | Hecho |
| Simulación de crédito VIS / No VIS | `Demo/backend/Model/prep.py` | Hecho |
| Años de pago y alcanzabilidad | `Demo/backend/Model/cota_minima.py` | Hecho |
| Porcentaje de compatibilidad | `Demo/backend/Model/modelo.py` (`post_arreglos`) | Hecho |
| Catálogo real de proyectos (scraping) | `Demo/backend/scraping/` | Hecho |
| API HTTP | `Demo/backend/api/app.py` | Hecho |
| Calificación del lead ("listo para asesor") | `experiencia/js/qualification.js` · umbral en 60 | Hecho, **en el front** |
| Llamada automática y agendamiento | `Demo/backend/api/app.py` (`/api/llamar`) + Dapta | Integrado, en modo simulado |
| Gráficas de métricas del canvas | `Graficas/` | En curso |
| Base de datos relacional | Modelo acordado (Daily 2); hoy los datos son JSON | Pendiente |

**Una advertencia sobre la calificación del lead:** hoy se calcula en el
navegador (`computeLeadQualification`, con el umbral en 60 puntos sobre
afiliación, capacidad financiera y compatibilidad del mejor match). Eso está
bien para el demo, pero cualquiera puede cambiar el resultado desde la consola
del navegador. Cuando haya leads reales, ese cálculo tiene que mudarse al
backend: es una decisión de negocio, y las decisiones de negocio no se toman
en el cliente.

## Decisiones de alcance que ya se tomaron

De las actas de los dailies, porque una decisión que no queda escrita se vuelve
a discutir:

- **Datos sintéticos, dicho de frente** (Daily 3). Sin leads reales, se generan
  1.000 clientes y 8.700 interacciones a partir de 10 arquetipos, y la
  documentación lo dice en vez de presentarlos como reales.
- **Clustering en vez de reglas fijas** (Daily 3), para agrupar leads por
  perfil y cruzarlos con el catálogo.
- **El modelo de datos se congela** salvo cambio justificado (Daily 2). Se
  rehízo dos veces porque al inicio mezclaba lead y perfil en una sola tabla.
- **Las gráficas responden a las métricas del lean canvas** (Daily 4):
  conversión de visitante a lead calificado, porcentaje de leads calificados y
  conversión a cita agendada.
- **La integración real con Dapta no se puede probar todavía** (Daily 4), así
  que queda descrita y el endpoint responde en modo simulado.
