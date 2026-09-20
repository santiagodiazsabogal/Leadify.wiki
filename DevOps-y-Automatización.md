# DevOps y Automatización

## El modelo de ramas

```
main ─────●──────────────●──────────────●────▶   estable: lo que se entrega
           \            /              /
develop ────●──────●───●──────●───────●─────▶    integración: lo que ya encaja
             \    /            \     /
feature/x     ●──●              ●───●            una rama por funcionalidad
```

| Rama | Qué es | Quién escribe |
|---|---|---|
| `main` | Lo estable, lo que se entrega y lo que se despliega. | Nadie directamente: recibe merges desde `develop`. |
| `develop` | La rama de integración: aquí se ve si las funcionalidades encajan entre sí. | Recibe merges desde las `feature/*`. |
| `feature/<funcionalidad>` | Una por funcionalidad. Sale de `develop` y vuelve a `develop`. | Quien la desarrolla. |

El nombre de la rama **describe la funcionalidad, no la tarea ni la persona**:
`feature/calificacion-de-leads`, no `feature/diego`.

Los merges se hacen **sin fast-forward** (`--no-ff`), para que la rama quede
visible en la historia y se pueda leer qué se hizo junto. Así se ve hoy:

```
*   Entrega a main: verificacion automatica y flujo de contribucion
|\
| *   Integra el flujo de contribucion en develop
| |\
| | * El flujo de ramas deja de vivir solo en una diapositiva
| * |   Integra la verificacion automatica en develop
| |\ \
| | * Verificacion automatica: prueba de humo, catalogo y enlaces
| *   Sincroniza develop con main
```

Ramas vivas hoy: `main`, `develop` y tres de funcionalidad ya integradas —
`feature/verificacion-automatica`, `feature/flujo-de-contribucion` y
`feature/orden-de-la-raiz`. El procedimiento completo, en comandos, está
en [`.github/CONTRIBUTING.md`](https://github.com/SaraCuervo/Leadify/blob/main/.github/CONTRIBUTING.md).

## Los mensajes de commit

Acuerdo del Daily 5, hecho regla:

- **La primera línea dice qué cambia**, en presente y sin punto final.
- **El cuerpo dice por qué.** Es lo único que no se puede deducir leyendo el
  diff: un diff siempre muestra *qué* cambió, nunca qué problema tenía lo
  anterior.
- Si el cambio toca una historia de usuario, se nombra (`HU-3`).

## La verificación automática

`.github/workflows/verificacion.yml` corre en cada push y en cada Pull Request
contra `main` y `develop`. Son **dos trabajos independientes** a propósito: si
la documentación tiene un enlace roto queremos saberlo aunque el motor esté
bien, y al revés.

| Trabajo | Qué comprueba | Cómo |
|---|---|---|
| **El motor responde** | Que el recorrido no se rompió: los vocabularios cargan, `recomendar()` devuelve 18 proyectos, cada uno trae los campos del contrato, ningún porcentaje se repite ni sube con la posición, ningún proyecto sale dos veces, el tipo de vivienda no se relajó y dos corridas del mismo formulario dan el mismo orden. **13 comprobaciones.** | `Demo/backend/pruebas/prueba_humo.py` |
| **El motor responde** | Que el catálogo versionado corresponda al código que lo genera. | `.github/scripts/verificar_catalogo.py` |
| **La documentación** | Que ningún enlace relativo de los `.md` esté roto. | `.github/scripts/verificar_enlaces.py` |

Las mismas tres se corren en local antes de subir:

```bash
cd Demo/backend && python pruebas/prueba_humo.py
cd ../.. && python .github/scripts/verificar_catalogo.py
python .github/scripts/verificar_enlaces.py
```

### Por qué esas tres y no unas pruebas unitarias

Porque son los tres fallos que **no avisan**:

- Un cambio en el pipeline que rompa el contrato de la respuesta no lanza
  ninguna excepción: el front simplemente pinta una tarjeta vacía.
- `proyectos_model.json` se versiona —es lo que hace que `recomendar()`
  funcione recién clonado— pero lo produce `prep.py`. Si alguien cambia los
  supuestos de crédito y no lo regenera, **nada falla**: el motor recomienda
  con las reglas viejas. El script lo regenera en otro archivo y compara,
  ignorando la marca de tiempo de la corrida.
- Un enlace muerto en la documentación no rompe nada al correr, así que nadie
  se entera hasta que alguien lo sigue.

## Despliegue

La API se despliega en **Render**, descrito como infraestructura en código en
[`Demo/render.yaml`](https://github.com/SaraCuervo/Leadify/blob/main/Demo/render.yaml):

| | |
|---|---|
| Servicio | `leadify-api`, web, runtime Python |
| Rama | `main` |
| Directorio raíz | `Demo/backend` — es donde el paquete `Model` es importable |
| Build | `pip install -r requirements.txt` |
| Arranque | `uvicorn api.app:app --host 0.0.0.0 --port $PORT` |
| Latido | `GET /api/health` |

**Render solo lee un `render.yaml` que esté en la raíz del repositorio.** El
del proyecto vive con el código, así que para desplegar hay que copiarlo a la
raíz; las rutas ya están escritas para eso.

El formulario es estático: se sirve con cualquier servidor de archivos, y la
copia publicada trae `SIN_BACKEND: true`, así que funciona sin API detrás.

### Secretos

Dos variables, y **ninguna se escribe en el código**:

| Variable | Para qué |
|---|---|
| `DAPTA_FLOW_WEBHOOK_URL` | El flow del agente de voz. |
| `DAPTA_API_KEY` | La llave de la cuenta dueña del flow. |

En `render.yaml` van con `sync: false`, o sea que se cargan desde el panel y no
viajan en el repositorio. **Sin la variable, el endpoint responde
`mock_enqueued`**: arma el payload que habría enviado y no llama a nadie. Eso
no es un fallo que haya que arreglar poniendo la URL en el código: es lo que
permite probar el recorrido completo, incluido el botón de llamar, sin gastar
una llamada ni exponer la llave.

## Qué falta

- **No hay pruebas unitarias por módulo.** La prueba de humo cubre el
  recorrido completo, no las funciones por separado.
- **No hay despliegue automático.** El push a `main` no dispara el deploy;
  hoy es manual desde el panel de Render.
- **No hay protección de ramas.** Conviene exigir en GitHub que `main` solo
  reciba Pull Requests y que la verificación pase antes de poder mezclar:
  ajustes → Branches → Add rule.
- **El frontend no se verifica automáticamente.** Se prueba a mano en el
  navegador.
