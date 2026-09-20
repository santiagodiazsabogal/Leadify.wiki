# Métricas de Calidad

## Lo primero: contra qué se mide

**No hay leads reales.** Para poder medir algo, se fabrican: 10 arquetipos de
comprador → 1.000 clientes sintéticos → 8.700 interacciones. Después se generan
clientes nuevos **con otra semilla** —que el modelo nunca vio—, se les hace
"comprar" con la misma utilidad que produjo el historial, y se mira si lo que
compraron aparece en lo que el modelo les habría recomendado.

Eso se llama **recall@18**: de cada 100 compras simuladas, en cuántas el
proyecto comprado estaba entre los 18 recomendados.

Conviene saber lo que esa cifra **no** dice. La "verdad" contra la que se
compara trata el precio de forma asimétrica: penaliza que el proyecto exija más
ingreso del que el usuario tiene, pero **le da exactamente igual** recomendar
uno de 182 millones o uno de 262 si la persona puede pagar los dos. El modelo
actual no piensa así: prefiere lo barato entre lo pagable. Así que parte del
recall que se cede no es calidad perdida, es desacuerdo con un simulador que no
comparte el objetivo. Por eso nunca se mira solo el recall.

## Calidad de la recomendación

Medido sobre 300 clientes de prueba no vistos:

| Métrica | Valor | Qué significa |
|---|---:|---|
| **recall@18, solo contenido** | 68,7 % | Sin historial: solo el parecido de perfil. |
| **recall@18, con historial** | **70,3 %** | Con el componente colaborativo activo. |
| **Aporte del historial** | +1,6 puntos | Lo que suma aprender de las interacciones. |
| **Posición media del acierto** | 8,16 | En qué puesto de los 18 aparece lo que compró. |
| **Precio medio del Top 3** | $299.538.061 | Lo primero que ve la persona. |
| **Años de pago del Top 3** | 9,5 | Cuánto tardaría en pagarlo. |
| **Proyectos inalcanzables en el Top 3** | 1,07 de 3 | Los que su ingreso no alcanza a pagar. |

### Lo que cambió al poner el dinero en el centro

| | Antes | Ahora | |
|---|---:|---:|---|
| recall@18 con historial | 72,7 % | 70,3 % | −2,4 puntos |
| Precio medio del Top 3 | $375.943.386 | $299.538.061 | **−20,3 %** |
| Años de pago del Top 3 | — | 9,5 | |
| Posición media | 6,98 | 8,16 | |

**Es un intercambio deliberado**, no una regresión: se ceden 2,4 puntos de
fidelidad a un criterio que ignora el precio, a cambio de que lo primero que
vea el comprador sea un 20 % más barato. Con el reparto de la sección
anterior: buena parte de esos 2,4 puntos es desacuerdo con el simulador, no
error.

### Cuando la persona dice su barrio

El barrio no filtra: solo cambia cuánto pesa la distancia, midiéndola en
kilómetros por el grafo de 1.164 sectores en vez de en saltos de localidad.

| Configuración | recall@18 | Distancia media del Top 3 |
|---|---:|---:|
| Sin barrio | 71,2 % | 9,51 km |
| Con barrio (radio 12 km, peso 0,12) | **73,2 %** | **8,96 km** |

El recall **sube**, no baja: el barrio no quita candidatos, ordena mejor a los
del margen. Y acerca el Top 3 un 6 % sin costar precio.

## Calidad del catálogo

| Métrica | Valor |
|---|---:|
| Proyectos en el catálogo | 96, en 14 de las 20 localidades |
| **Cobertura: proyectos alcanzables por el recomendador** | **100 %** (antes 93 %) |
| Localidad asignada con confianza alta o media | 96 de 96 |
| Coincidencia entre la dirección y la coordenada publicada | 84 de 88 (95 %) |
| Barrio (sector catastral) resuelto | 83 de 96 |
| Proyectos descartados, todos con motivo registrado | 21 |
| Proyectos duplicados detectados y fusionados | 6 |

**La cobertura del 100 % costó trabajo y vale la pena explicarla.** Cinco
proyectos no publican habitaciones y tres no publican zonas comunes. Cuando ese
vacío se trataba como "no cumple", esos proyectos eran **inalcanzables**: no
aparecían jamás, no por su ficha sino por un hueco en la web de la
constructora. Hoy entran marcados y con una penalización en el score.

De los 4 desacuerdos entre dirección y coordenada, 2 son pines que apuntan a la
sala de ventas y 2 son fronteras reales entre localidades, donde ninguna de las
dos respuestas es "la mala".

## Calidad del código y del proceso

| Métrica | Valor | Cómo se mide |
|---|---:|---|
| Comprobaciones automáticas por push | 13 + 2 | `prueba_humo.py`, catálogo y enlaces |
| Enlaces de documentación verificados | 27 en 16 archivos | `verificar_enlaces.py` |
| Cobertura de pruebas unitarias | **0 %** | No hay: solo prueba de humo de extremo a extremo |
| Despliegue automático | No | Manual desde el panel de Render |

Decir "0 % de cobertura unitaria" es más útil que no decir nada: la prueba de
humo cubre que el recorrido completo no se rompa, pero no las funciones por
separado. Está en la lista de [[DevOps y Automatización]].

## Métricas de negocio (lean canvas)

Las tres que el equipo acordó seguir en el Daily 4. **Todavía no tienen datos
reales**, porque no hay tráfico real:

| Métrica | Estado |
|---|---|
| Conversión de visitante a lead calificado | Pendiente de datos reales |
| Porcentaje de leads calificados como "listo para asesor" | Pendiente de datos reales |
| Conversión de lead a cita agendada | Pendiente de datos reales |

Las gráficas de `Graficas/` se construyen sobre los resultados del clustering
con datos sintéticos, y eso hay que decirlo cada vez que se muestren.

## Cómo reproducir estos números

```bash
cd Demo/backend

# recall con y sin historial
python Model/simulacion/evaluar.py --clientes-prueba 300 --top 18

# recall + precio + años de pago + alcanzabilidad, en la misma tabla
python Model/simulacion/calibrar_cota.py --clientes 300

# el efecto del barrio: kilómetros del top, con y sin el dato
python Model/simulacion/calibrar_barrios.py
```

Los tres aceptan otra semilla, así que cualquiera puede repetir la medición con
clientes distintos y ver si los números se sostienen.
