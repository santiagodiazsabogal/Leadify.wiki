# DevOps y Automatización

Cómo se versiona, se verifica y se despliega Leadify. El responsable de esta
parte es Juan Diego Ortiz Guerrero (DevOps Engineer y Configuration Manager).

## Ramas

| Rama | Para qué sirve |
|---|---|
| `main` | Lo entregable. Lo que se ve aquí es lo que se evalúa. |
| `develop` | Integración del trabajo del equipo antes de entregarlo a `main`. |

Hoy las dos apuntan al mismo contenido: se reconectaron el 21 de septiembre de
2026 tras una entrega de la guía de usuario.

**Convención de commits.** Es un acuerdo del Daily 5: mensajes descriptivos,
que digan qué cambió y por qué (por ejemplo, "Agregar Daily 3: clustering y
criterio de calificación"), no solo "update" o el nombre de un archivo.

## Verificación automática

El repositorio corre cuatro comprobaciones. Las tres primeras viven en
`Script/`; la cuarta, con el motor.

| Comprobación | Qué detecta | Necesita dependencias |
|---|---|---|
| `Script/verificar_sintaxis.py` | Un `.py` que no compila. | No |
| `Script/verificar_enlaces.py` | Un enlace relativo de un `.md` que apunta a algo que no existe. | No |
| `Script/verificar_catalogo.py` | Que `proyectos_model.json` no corresponda al código que lo genera. | Sí |
| `Demo/backend/pruebas/prueba_humo.py` | Que el motor cargue, recomiende y cumpla el contrato del formulario. | Sí |

Cada una devuelve 0 si todo está bien y 1 si algo falla, así que se pueden
encadenar. El detalle está en el
[README de Script](https://github.com/SaraCuervo/Leadify/blob/main/Script/README.md).

### Integración continua

El archivo `.github/workflows/verificacion.yml` corre esas cuatro
comprobaciones en GitHub Actions con Python 3.11, en cada `push` y en cada
pull request hacia `main` o `develop`. Las que no necesitan dependencias van
primero por ser las más baratas; después se instala `requirements.txt` y se
corren las otras dos. El resultado aparece en la pestaña **Actions** del
repositorio y como marca en cada commit.

## Ejecución local

| Qué | Comando | Dónde |
|---|---|---|
| Formulario | `npm install` y `npm run dev` | `Demo/frontend/`, puerto 5173 |
| Motor por consola | `python main.py --usuario Model/data_projects/usuario_ejemplo.json` | `Demo/backend/` |
| API | `uvicorn api.app:app --port 8000` | `Demo/backend/` |

Los pasos completos están en la sección "Instalación y ejecución" del
[README](https://github.com/SaraCuervo/Leadify#instalación-y-ejecución).

## Despliegue

`Demo/render.yaml` describe el despliegue de la API en Render:

- Servicio web de Python en el plan gratuito, desde la rama `main`.
- `rootDir: Demo/backend`: ahí es donde el paquete `Model` es importable.
- Build: `pip install -r requirements.txt`. Arranque:
  `uvicorn api.app:app --host 0.0.0.0 --port $PORT`.
- Chequeo de salud en `/api/health`.
- Python 3.11.9.

Render solo lee un `render.yaml` que esté en la **raíz** del repositorio; este
vive dentro de `Demo/`, así que para desplegar hay que copiarlo o moverlo a la
raíz (las rutas ya están escritas para eso).

### Variables de entorno

| Variable | Qué hace | Si falta |
|---|---|---|
| `DAPTA_FLOW_WEBHOOK_URL` | URL del flow de Dapta que dispara la llamada. | `POST /api/llamar` responde en modo simulado (`mock_enqueued`) y no llama a nadie. |
| `DAPTA_API_KEY` | Clave de la API de Dapta. | Ídem, no hay llamadas reales. |

Ninguna se escribe en el código ni se sube al repositorio: se configuran en el
panel de Render (`sync: false`). El `.gitignore` de la raíz también excluye
los archivos `.env`.

## Qué falta

- **Probar la llamada real con Dapta.** Sigue pendiente de definir cómo se
  prueba la integración (acuerdo del Daily 5); mientras no haya un flow real,
  todo corre en modo simulado.
- **Despliegue real de la API.** El formulario recomienda por defecto con el
  motor de reglas del navegador (`SIN_BACKEND: true`) y no depende de la API.
