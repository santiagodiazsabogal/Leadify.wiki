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
| [[DevOps y Automatización]] | Ramas, despliegue y automatización. *Pendiente de escribir.* |
| [[Diagramas del Sistema]] | Los seis diagramas: flujo, componentes, datos, recorrido, despliegue y grafos. |
| [[Gestión de Requerimientos]] | Historias de usuario y estimación. *Pendiente de escribir.* |
| [[Métricas de Calidad]] | Qué se mide y cuánto da hoy. *Pendiente de escribir.* |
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
| **CI** | Todavía no hay: la verificación se corre a mano |

**Sobre los datos.** No hay leads reales: los 1.000 clientes y las 8.700
interacciones con las que se entrena el componente colaborativo son sintéticos,
generados a partir de 10 arquetipos de comprador. El catálogo de proyectos, en
cambio, sí es real: sale de scrapear a Amarilo, Cusezar, Constructora Bolívar y
Colsubsidio.

