# Visión General del Proyecto

## El problema

Las constructoras generan tráfico, pero el formulario de "contáctenos" no
filtra nada. De ahí salen dos costos que corren en paralelo:

- **Para la constructora.** El asesor comercial recibe una lista de nombres y
  teléfonos sin saber cuál tiene capacidad real de compra. Llama a todos, y la
  mayor parte del tiempo se va en leads fríos.
- **Para el comprador.** Tiene que comparar por su cuenta decenas de proyectos
  y tipologías —precio, área, subsidio, ubicación, habitaciones— y termina en
  un portal genérico, donde la constructora compite contra toda la oferta de la
  ciudad y pierde marca.

El formulario tradicional pide datos de contacto. No pregunta nada que sirva
para saber **si esa persona puede comprar** ni **qué le encaja**.

## La solución

Cuatro piezas encadenadas:

1. **Un cuestionario visual, white-label.** Siete preguntas en las que la
   persona arma su casa ideal. El plano del apartamento se va montando pieza a
   pieza mientras responde, así que el formulario deja de sentirse como un
   formulario. Se viste de la constructora que lo use.
2. **Un motor de recomendación.** Cruza el perfil del lead con el catálogo de
   la constructora y devuelve los proyectos más compatibles, cada uno con su
   porcentaje de compatibilidad.
3. **Calificación automática del lead.** "Listo para asesor" o "en maduración",
   según la capacidad de pago que se desprende de sus respuestas.
4. **Una llamada automática.** Un agente de voz (Dapta) confirma los datos,
   resuelve dudas y agenda la cita.

El asesor no recibe un dato de contacto: recibe un lead con la cita puesta, con
lo que la persona dijo que busca y con los proyectos que le encajan.

## Qué hace el motor, en concreto

Recibe un formulario de 15 campos —tipo de vivienda, tramo de ingreso, personas
a cargo, edad, localidad, barrio, habitaciones, zonas comunes— y devuelve los
**18 proyectos más compatibles**, ordenados, cada uno con:

- el porcentaje de compatibilidad, listo para mostrar en pantalla;
- el precio, el área, las habitaciones y las zonas comunes que coinciden;
- la cuota mensual estimada y el ingreso que exige;
- **en cuántos años lo pagaría esa persona concreta**, y si no lo alcanza a
  pagar, dicho de frente.

Ese último punto es la diferencia de fondo: el ranking no se ordena por
parecido demográfico sino por lo que decide de verdad una compra de vivienda,
que es cuánto cuesta y en cuánto tiempo se paga.

## Alcance

**Entra:**

- Bogotá D.C., 20 localidades, catálogo real de 96 proyectos de cuatro
  constructoras (Amarilo, Cusezar, Constructora Bolívar, Colsubsidio).
- Vivienda VIS y No VIS, con simulación de crédito distinta para cada una.
- El recorrido completo: cuestionario → recomendación → calificación → llamada.

**No entra, por ahora:**

- **Leads reales.** Todo el entrenamiento y la evaluación usan datos
  sintéticos. Ver [[Métricas de Calidad]].
- **Otras ciudades.** Los dos grafos de proximidad (20 localidades, 1.164
  barrios) son de Bogotá.
- **Arriendo, usado y proyectos comerciales.** Solo vivienda nueva sobre planos.
- **Un motor de base de datos.** Los datos del motor son archivos JSON que
  viajan con el código.

## El equipo

| Integrante | Rol |
|---|---|
| Juan Diego Ortiz Guerrero | DevOps Engineer y Configuration Manager |
| Carlos Andrés Figueroa Vega | Scrum Master |
| Santiago Díaz Sabogal | Quality Assurance Lead |
| Sara Cuervo Avendaño | Product Owner y Sprint Planner |

Perfiles completos en [[Team presentation]].

## De dónde viene el motor

El motor de recomendación es una adaptación de **Machea**, un recomendador de
vivienda en Bogotá D.C. Eso explica dos cosas que se ven en el repositorio: que
el catálogo y los grafos estén tan afinados para esta ciudad, y que la guía
técnica sea tan extensa. Lo que Leadify agrega alrededor es la calificación del
lead y el cierre con la llamada.
