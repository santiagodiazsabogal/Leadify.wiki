# Arquitectura y Diseño

El sistema está partido en dos mitades que no se pisan: **`Demo/backend/`**, el
motor y lo que lo expone, y **`Demo/frontend/`**, el formulario y lo que se le
sirve al navegador. Dentro del backend, **todo lo que decide vive en `Model/`**.

```
Demo/
├── backend/
│   ├── Model/           EL MOTOR. Lo único que decide qué se recomienda.
│   ├── api/             Capa HTTP (FastAPI). No decide nada.
│   ├── scraping/        Construye el catálogo desde las cuatro constructoras.
│   └── dapta/           Catálogo compacto para el prompt del agente de voz.
└── frontend/
    ├── index.html       Cascarón: sirve el formulario a pantalla completa.
    └── public/experiencia/   El formulario: siete preguntas y el plano.
```

## El pipeline de una recomendación

Cuatro etapas, en este orden. Cada una recibe la salida de la anterior:

```
formulario (15 campos)
      │
      ▼
primer_filtro()      filtro duro + expansión geográfica por el grafo de
      │              localidades, hasta reunir 30 candidatos como mínimo
      ▼
modelo()             Nearest Neighbors: contenido + colaborativo, más el
      │              esfuerzo de pago → Top 18
      ▼
Cota_minimaBG()      verifica en cuántos años lo paga esa persona y deja
      │              que una diferencia de precio suficiente reordene
      ▼
post_arreglos()      convierte el score en porcentaje de compatibilidad
      │
      ▼
18 proyectos con su porcentaje
```

### 1. El filtro duro

Coincidencia exacta en tipo de vivienda, al menos las habitaciones pedidas,
misma localidad y al menos una zona común en común.

Si no salen 30 candidatos, se relaja **en dos ejes y en este orden**: primero
geográficamente, expandiendo por el grafo de localidades, y solo si recorrer el
grafo entero no alcanzó, se sueltan las zonas comunes y, de últimas, las
habitaciones. **El tipo de vivienda no se relaja nunca:** VIS y No VIS son
categorías legales distintas, y cambiarla cambia si la persona accede o no al
subsidio.

### 2. El modelo

Un `NearestNeighbors` euclidiano sobre tres variables escaladas con rangos de
dominio fijos —salario (peso 0,50), personas a cargo (0,30) y edad (0,20)— y,
cuando hay historial, un segundo Nearest Neighbors sobre los usuarios
históricos, cuyas interacciones se acumulan ponderadas por cercanía.

```
score = 0.50 · modelo      (0.50 colaborativo + 0.50 contenido)
      + 0.25 · esfuerzo    (años que ESTA persona tardaría en pagarlo)
      + 0.17 · zonas       (cobertura de las amenidades pedidas)
      + 0.08 · localidad   (o cercanía en km, si dio barrio)
```

### 3. La cota de precio

Recorre el Top 18 por pares consecutivos y, cuando el de arriba cuesta más que
el de abajo por encima de **50 millones**, los invierte — aunque el de abajo
esté en una localidad que la persona no pidió. Por encima de cierta diferencia
de plata, el ahorro pesa más que la ubicación.

### 4. El porcentaje

El score crudo (0,68) no se le muestra a nadie. Se convierte en porcentaje
encadenado: el primero muestra su score, elevado a 85 % si se queda corto, y
cada siguiente resta los puntos de score que lo separan **del anterior**, no
del líder. Entre dos que empatan, el número alto se lo queda **el más barato**.

## Las decisiones de diseño que hay que conocer

### El dinero decide, no el parecido demográfico

Hasta la versión anterior el ranking se ordenaba por parecido demográfico y lo
demás desempataba. El problema es que ese parecido es un **proxy grueso del
dinero**: dos proyectos etiquetados en el mismo tramo de salario pueden diferir
en 80 millones, y el modelo los veía idénticos. Hoy la plata explica cerca de
la mitad del score, y el Top 3 sale un 20 % más barato.

### El crédito se simula distinto para VIS y para No VIS

| Supuesto | VIS | No VIS |
|---|---:|---:|
| Cuota inicial | 10 % | 30 % |
| Plazo máximo | 360 meses | 240 meses |
| Tasa E.A. | 12,5 % | 13,5 % |
| Cuota / ingreso | 40 % | 30 % |

El 40 % en VIS no es una licencia: el Decreto 257 de 2021 subió ese límite
justamente para que hogares de bajos ingresos pudieran acceder a financiación.
Usar un supuesto único le exigía a la VIS un ingreso que la banca no le exige.

### Un dato que la fuente no publica no es un incumplimiento

Cinco proyectos no listan habitaciones y tres no listan zonas comunes. Tratar
ese vacío como "no cumple" los volvía **inalcanzables**: nunca aparecían. Hoy
entran, quedan marcados y el score les descuenta una penalización por campo
faltante. La cobertura del catálogo pasó de 93 % a 100 %.

### La dirección le gana a la coordenada

Tres de las cuatro constructoras publican coordenadas, pero en varias fichas el
pin apunta a **la sala de ventas**, no al proyecto. La dirección es lo que la
constructora afirma del proyecto, así que decide ella; la coordenada entra solo
cuando la dirección no alcanza. De 88 proyectos con coordenada, 84 coinciden
con su dirección (95 %).

### El barrio nunca filtra

Quién entra lo decide el grafo de localidades. El grafo de barrios solo cambia
**cuánto pesa la distancia**, midiéndola en kilómetros en vez de en saltos. Un
formulario sin barrio da exactamente el mismo resultado que antes de que
existiera el grafo.

### La capa HTTP no toma decisiones

`api/app.py` valida, traduce y delega. Cualquier regla de negocio nueva va en
`Model/`, o quedaría invisible para la consola, para la evaluación y para los
clientes simulados.

## Los dos grafos de proximidad

| | Localidades | Barrios |
|---|---|---|
| Nodos | 20 | 1.164 sectores catastrales |
| Aristas | 43 (colindancia) | 3.446 (frontera compartida) |
| Peso | 1 — se cuentan saltos | kilómetros entre centroides |
| Algoritmo | BFS por niveles | Dijkstra |
| Para qué | decide **quién entra** | decide **qué tan cerca queda** |

Seis localidades no tienen oferta en el catálogo. Para ese caso existe la
expansión: quien busca en Rafael Uribe Uribe no se queda sin resultados, recibe
los de sus vecinas con la penalización de distancia correspondiente.

---

Cada módulo explica sus decisiones en la cabecera de su propio archivo, y los
calibradores de `Demo/backend/Model/simulacion/` reproducen las mediciones que
fijaron cada parámetro.
