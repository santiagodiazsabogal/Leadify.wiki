# Bienvenido a Leadify

**Leadify convierte visitantes anónimos de una constructora en citas agendadas
con el asesor comercial.** En vez de un formulario de "contáctenos" que no
filtra nada, la persona responde siete preguntas armando su casa ideal; un
motor de recomendación cruza ese perfil con el catálogo real de 96 proyectos de
Bogotá D.C. y devuelve los 18 más compatibles, cada uno con su porcentaje; el
lead queda calificado y una llamada automática confirma los datos y agenda.

Proyecto del curso **Fundamentos de Ingeniería de Software**, Pontificia
Universidad Javeriana.

## Navegación rápida

| Página | Qué responde |
|---|---|
| [[Visión General del Proyecto]] | Qué problema resuelve, para quién, y qué entra y qué no en el alcance. |
| [[Arquitectura y Diseño]] | Cómo está partido el sistema y por qué las decisiones son las que son. |
| [[Componentes y Tecnologías]] | Qué pieza hace qué, con qué se construyó y dónde vive en el repositorio. |
| [[DevOps y Automatización]] | Ramas, convenciones de commit, despliegue y qué está automatizado (y qué no). |
| [[Diagramas del Sistema]] | Los seis diagramas: flujo, componentes, datos, recorrido, despliegue y grafos. |
| [[Gestión de Requerimientos]] | Historias de usuario, estimación en planning poker y trazabilidad a los módulos. |
| [[Métricas de Calidad]] | Qué se mide, cuánto da hoy y contra qué se compara. |
| [[Team presentation]] | El equipo y los roles. |

## Estado actual

Semana 1 cerrada (dailies del 14 al 18 de septiembre de 2026).

| | |
|---|---|
| **Historias estimadas** | 5 de 11 · 14 puntos (HU-1 a HU-5) |
| **Motor de recomendación** | Funcionando sobre el catálogo real de 96 proyectos, con datos sintéticos de entrenamiento |
| **Formulario** | Las siete preguntas completas, con mapa y plano que se arma al responder |
| **Calificación del lead** | Criterio definido ("listo para asesor" / "en maduración") |
| **Llamada con Dapta** | Integrada en código; en modo simulado mientras no haya flow real |
| **Base de datos** | Modelo congelado; los datos del motor son archivos JSON, no un motor SQL |
| **CI** | Todavía no hay. Ver [[DevOps y Automatización]] |

**Sobre los datos.** No hay leads reales: los 1.000 clientes y las 8.700
interacciones con las que se entrena el componente colaborativo son sintéticos,
generados a partir de 10 arquetipos de comprador. El catálogo de proyectos, en
cambio, sí es real: sale de scrapear a Amarilo, Cusezar, Constructora Bolívar y
Colsubsidio.

## Cómo correrlo

El código está en [`Demo/`](https://github.com/SaraCuervo/Leadify/tree/main/Demo).
Lo más rápido, solo el formulario, sin backend:

```bash
git clone https://github.com/SaraCuervo/Leadify.git
cd Leadify/Demo/frontend/public/experiencia
python -m http.server 8000
```

Y abrir <http://localhost:8000>: son siete preguntas y toma unos dos minutos.

Para el motor completo hacen falta dos terminales. La API:

```bash
cd Demo/backend
pip install -r requirements.txt
uvicorn api.app:app --port 8000
```

Y el formulario, que la consulta en vivo:

```bash
cd Demo/frontend
npm install
npm run dev
```

Queda en <http://localhost:5173>. La llamada del agente de voz responde en
modo simulado mientras no se defina `DAPTA_FLOW_WEBHOOK_URL`, así que el
recorrido se puede probar entero sin llamarle a nadie.
