# Métricas de Calidad

Qué se mide en Leadify y cuánto da hoy. El responsable de calidad es Santiago
Díaz Sabogal (Quality Assurance Lead).

**Sobre los datos.** No hay leads reales: los 1.000 clientes y las 8.700
interacciones con las que se entrena y se evalúa el motor son sintéticos. Las
cifras de esta página dicen qué tan bien reproduce el motor el comportamiento
que se simuló, no cuánto convertiría con compradores reales.

Mediciones corridas el 21 de septiembre de 2026 sobre `main`, con Python 3.14
en Windows.

## 1. Calidad del código y de los datos

Cuatro comprobaciones automáticas (ver [[DevOps y Automatización]]):

| Comprobación | Resultado |
|---|---|
| Sintaxis de los `.py` | 26 archivos revisados, todos compilan |
| Enlaces relativos de los `.md` | 12 archivos, 4 enlaces, todos resuelven |
| Catálogo versionado vs. código que lo genera | Corresponde: 96 proyectos |
| Prueba de humo del motor | Todo en orden (datos cargan, `recomendar()` responde, contrato del formulario cumplido, resultado determinista) |

## 2. Calidad de la recomendación

Se evalúa con `Model/simulacion/evaluar.py`: 300 clientes de prueba que el
modelo no vio, y se pregunta si el proyecto que ese cliente habría elegido
aparece entre los 18 recomendados (recall@18).

| Métrica | Valor |
|---|---|
| recall@18 solo con el perfil (contenido) | 68,7 % |
| recall@18 con historial de usuarios parecidos | 70,3 % |
| Mejora que aporta el historial | +1,7 puntos |
| Posición media del acierto | 7,10 de 18 |

Cómo leerlo: en 7 de cada 10 casos el proyecto "correcto" está en el Top 18.
El historial simulado aporta poco: casi todo el resultado viene del perfil.

**Límite de esta métrica.** El recall no mide el reenfoque económico del
motor. La "verdad" simulada solo penaliza el precio cuando el proyecto no
alcanza al ingreso, así que le da igual mostrar uno de 182 millones o uno de
262. Para eso existe `calibrar_cota.py`, que reporta además precio, años de
pago y si el top es alcanzable. La documentación del motor indica que el Top 3
sale un 20 % más barato con la capa económica; esa cifra viene de esa
calibración y no se volvió a medir para esta página.

## 3. Métricas de negocio del lean canvas

El canvas define seis métricas clave. Ninguna se puede medir todavía, porque
requieren tráfico y llamadas reales:

| Métrica | Estado |
|---|---|
| Conversión visitante a lead calificado, por canal | Sin datos: no hay tráfico real |
| % de leads calificados con llamada de Dapta | Sin datos: Dapta corre en modo simulado |
| Conversión de la llamada a cita agendada | Sin datos |
| Asistencia (show-up) a la cita | Sin datos |
| Costo por lead calificado, por canal | Sin datos |
| NPS del comprador sobre el proceso | Sin datos |

El formulario ya califica al lead ("listo para asesor" o "en maduración"),
que es la base para medir la primera.

## 4. Qué falta

- Correr `calibrar_cota.py` y `calibrar_barrios.py` y registrar aquí sus
  resultados.
- Automatizar estas mediciones para que cada cambio del motor deje su cifra.
- Definir criterios de aceptación medibles por historia de usuario, para que
  la verificación funcional tenga contra qué compararse.
