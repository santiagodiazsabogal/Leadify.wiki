# Componentes y Tecnologías

## Stack

**Backend — el motor de recomendación**

| Tecnología | Para qué |
|---|---|
| Python 3.11 | Lenguaje del motor, la API y el scraper |
| scikit-learn · NumPy | `NearestNeighbors` sobre el perfil del comprador |
| FastAPI · Uvicorn | Capa HTTP: valida con Pydantic y delega en el motor |
| Requests · BeautifulSoup · lxml | Scraper del catálogo de las cuatro constructoras |
| Dapta | Agente de voz que llama, califica y agenda |

**Frontend — el formulario**

| Tecnología | Para qué |
|---|---|
| JavaScript sin framework | El cuestionario: ~7.400 líneas de JS y ~5.000 de CSS propios |
| Vite | Servidor de desarrollo y empaquetado |
| Leaflet | El mapa real de la pregunta de ubicación |
| Photon (OpenStreetMap) | Búsqueda de lugares en vivo |

Sobre Photon y no Nominatim: la política de uso de Nominatim **prohíbe**
expresamente el uso tipo autocompletar. Y si no hay red, las dos capas locales
de sugerencias (1.258 barrios y los lugares ya resueltos) siguen en pantalla,
así que la pregunta nunca se queda muerta.

## Los módulos del backend

| Módulo | Responsabilidad |
|---|---|
| `Model/rutas.py` | Dónde vive cada archivo. **Única fuente de verdad** de las rutas. |
| `Model/catalogos.py` | Vocabularios canónicos (20 localidades, 25 zonas comunes) y el grafo de localidades. **Única fuente de verdad de los ids.** |
| `Model/grafo_barrios.py` | El grafo de 1.164 barrios: lo compila, resuelve barrios por nombre y coordenada, y mide kilómetros con Dijkstra. |
| `Model/prep.py` | Convierte el catálogo crudo en catálogo etiquetado: deriva el comprador objetivo y simula el crédito por segmento. |
| `Model/modelo.py` | Filtro duro, Nearest Neighbors y normalización comercial del porcentaje. |
| `Model/cota_minima.py` | Años de pago, alcanzabilidad y la cota de precio que reordena el top. |
| `Model/pipeline.py` | Encadena las etapas y expone `recomendar()`, el punto de entrada. |
| `Model/simulacion/` | Los 10 arquetipos, la generación de clientes e historial, la evaluación y los calibradores. |
| `api/app.py` | Los cinco endpoints y el disparo de la llamada. |
| `scraping/scraper_projects.py` | Construye el catálogo, asigna localidad y barrio, y baja las imágenes. |

## La API

| Endpoint | Qué hace |
|---|---|
| `GET /api/health` | Latido. El front sabe si el motor está encendido antes de que la persona llene nada. |
| `GET /api/catalogos` | Las 20 localidades y las 25 zonas comunes con sus ids. Es la vía para que el front no invente identificadores. |
| `GET /api/barrios?localidad=N` | Los sectores catastrales de una localidad, para el desplegable dependiente. |
| `POST /api/recomendar` | Recibe el formulario, devuelve los 18 proyectos con su porcentaje. |
| `POST /api/llamar` | Dispara la llamada del agente de voz. |

Dos detalles de diseño de la API que vale la pena conocer:

- **Los errores del formulario salen todos juntos**, no el primero que se
  encuentra, para que el front pueda marcarlos todos de una vez.
- **El teléfono se normaliza y se valida antes de gastar una llamada**: se
  exige móvil colombiano en formato E.164. Lo que no encaja —fijo, extranjero,
  incompleto— se rechaza con un 400, no después de marcar.

## El frontend

El formulario son siete preguntas. Mientras se responden, **el plano de un
apartamento se va armando pieza a pieza**: cada respuesta destapa una parte.
Los cortes de cada plano no son una rejilla, están calculados sobre los muros
reales de 553 planos de catálogo.

Es multi-tenant: el mismo código se viste de cualquier constructora según el
parámetro `?marca=<slug>`. Están precargadas las cuatro constructoras y
`leadify`, que es la marca neutra y la que puntúa sobre el catálogo completo.

La copia publicada corre con `SIN_BACKEND: true`, así que calcula su Top 6 con
un motor de reglas local en vez de llamar al modelo. Es lo que permite mostrar
el recorrido completo sin levantar nada, y la propia tarjeta de resultado lo
dice en vez de aparentar que es el modelo.

## Los datos

No hay un motor de base de datos: los datos del sistema son archivos JSON que
viajan dentro del código, en `Demo/backend/Model/data_projects/`.

| Archivo | Qué es |
|---|---|
| `proyectos_bogota.json` | El catálogo crudo: 96 proyectos, más los descartados y fusionados con su motivo. |
| `proyectos_model.json` | El catálogo etiquetado. **Es el que lee el motor.** |
| `clientes_simulados.json` | 1.000 clientes sintéticos, 100 de cada uno de los 10 arquetipos. |
| `historial_simulado.json` | 8.700 interacciones simuladas. Entrena el componente colaborativo. |
| `localidades_bogota.json` | Límites oficiales de las 20 localidades (Datos Abiertos Bogotá). |
| `barrios_bogota.json` | El grafo de 1.164 barrios, ya compilado. |

El índice completo, con pesos y procedencia, está en
[`Database/README.md`](https://github.com/SaraCuervo/Leadify/blob/main/Database/README.md).

## El catálogo, hoy

| | |
|---|---|
| Proyectos | 96, en 14 de las 20 localidades |
| Por constructora | Amarilo 37 · Colsubsidio 23 · Bolívar 22 · Cusezar 14 |
| Por tipo | VIS 58 · No VIS 38 |
| Con barrio resuelto | 83 de 96 |
| Descartados | 21, todos con su motivo: 16 fuera de Bogotá, 5 por no ser vivienda |
| Fusionados | 6 proyectos que dos constructoras publican por separado |

Las cuatro webs cargan sus proyectos por JavaScript, así que ninguna se puede
leer del HTML plano. En vez de montar un navegador headless, el scraper usa la
misma fuente de datos que consume el front de cada sitio, que además llega ya
estructurada.
