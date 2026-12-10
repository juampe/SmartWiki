# SmartWiki

Generador de wiki personal a partir de notas Markdown (Obsidian), combinando
una parte **determinista** con un **modelo local** para resumir.

- Entrada: `Source/` (notas `.md`).
- Salida: `Wiki/` (una página por nota + índices, etiquetas, grafo y métricas).
- Estado: `.smartwiki/` (manifiesto, caché y logs; no se versiona).

El modelo solo se usa para resumen, puntos clave, etiquetas, entidades y para
responder preguntas. Todo lo demás —escaneo, frontmatter, enlaces, búsqueda
BM25, grafo, lint, métricas, relaciones entre notas y puntuación heurística— es
determinista y no consume tokens.

## Requisitos

- Python 3.10+ (probado con 3.14).
- `PyYAML`.
- Un endpoint OpenAI-compatible (por defecto `http://llama.eraser:8080/v1`).
  No es obligatorio: `--no-llm` funciona sin modelo.

## Inicio rápido

```bash
./Tools/smartwiki doctor          # entorno, rutas y endpoint
./Tools/smartwiki metrics         # estadísticas del vault
./Tools/smartwiki ingest --limit 10
./Tools/smartwiki lint --write
./Tools/smartwiki quality --write
./Tools/smartwiki query "¿qué sé de OpenWrt?"
```

Para copiar un vault Obsidian existente a `Source/`, respeta la estructura de
carpetas y excluye `AGENTS.md`, `.obsidian/`, adjuntos y la propia wiki.

## Comandos

| Comando | Qué hace |
|---|---|
| `ingest` | Resume notas y genera/actualiza páginas. Reanudable. |
| `build` | Regenera índices, etiquetas y grafo sin llamar al modelo. |
| `query` | Búsqueda BM25 + respuesta del modelo con citas. |
| `lint` | Enlaces rotos, páginas obsoletas/ausentes, huérfanas. |
| `quality` | Puntuación heurística (0–100) y juez opcional. |
| `metrics` | Notas, palabras, enlaces, etiquetas, grafo, cobertura. |
| `graph` | Exporta el grafo en `json`, `dot` o `mermaid`. |
| `status` | Estado resumido y última ejecución. |
| `config` | Configuración resuelta (sin secretos). |
| `doctor` | Comprueba rutas, permisos y endpoint. |

Opciones útiles de `ingest`:

```bash
--limit N        # procesa solo las N primeras notas
--only 'patrón'  # filtra por ruta o título (repetible)
--dry-run        # enseña qué haría
--no-llm         # resumen determinista, sin modelo
--force          # ignora caché y manifiesto
--fail-fast      # aborta al primer fallo del modelo
```

`ingest` guarda el manifiesto tras **cada nota**, así que se puede cortar con
Ctrl-C y relanzar: las notas ya procesadas se omiten (`skip_unchanged: true`).

## Configuración

Todo vive en `Tools/smartwiki.yaml`. Las rutas son relativas a `Tools/`.

Variables de entorno:

```bash
SMARTWIKI_CONFIG=/ruta/a/otro.yaml
SMARTWIKI_BASE_URL=http://host:8080/v1
SMARTWIKI_MODEL=mi-modelo
SMARTWIKI_API_KEY=...
```

El endpoint se normaliza solo: acepta `host:puerto`, `.../v1` o
`.../v1/chat/completions`.

### Modelo local

Con llama.cpp y un modelo con *thinking* (Qwen3, Qwen4, etc.) conviene
desactivarlo para que el JSON sea estable y rápido:

```yaml
model:
  extra_body:
    chat_template_kwargs:
      enable_thinking: false
```

Para el `run` local de Qwen4 se midió ~36–50 tok/s de decode y ~9–12 s por nota
de tamaño medio (≈450 tokens de salida). Un vault de ~330 notas tarda alrededor
de una hora en una sola pasada; los reintentos son baratos porque hay caché.

## Estrategia recomendada

1. `ingest --limit 10` para validar calidad y tiempos.
2. Lotes de 20–50 notas, o una pasada completa en segundo plano.
3. `build`, `lint --write`, `metrics` y `quality` al terminar.
4. Para preguntas, `query` usa el índice y el modelo; `--no-llm` solo recupera.

Evita lanzar la ingesta completa desde una sesión de agente con muchos
subagentes: multiplica tokens y horas de GPU. Mejor un proceso único y
secuencial contra el endpoint.

## Salida

```
Wiki/
  <slug>.md          # una página por nota
  _index.md          # índice por categoría
  _tags.md           # índice por etiqueta
  _graph.md          # hubs, huérfanas y diagrama Mermaid
  _lint.md           # informe de lint (--write)
  _quality.md        # informe de calidad (--write)
  _metrics.md        # métricas (--write)
```

Cada página incluye frontmatter (`source`, `source_hash`, `tags`, `model`,
`generated`), resumen, puntos clave, entidades, etiquetas, conexiones,
relacionadas y enlace a la fuente.

Los enlaces apuntan a las notas originales de `Source/`, no a las páginas
generadas: así el grafo y la navegación siempre llevan al texto completo. El
índice agrupa por la primera carpeta significativa (saltándose la carpeta
envolvente común, si existe).

## Diseño

- **Manifiesto** (`.smartwiki/manifest.json`): hash, slug, metadatos y tokens
  por nota. Base de la reanudación y de la detección de páginas obsoletas.
- **Caché** (`.smartwiki/cache/`): respuesta del modelo indexada por hash de
  contenido + prompt + modelo.
- **Bloqueo** (`.smartwiki/.lock`): impide dos ingestas simultáneas.
- **Escritura atómica**: nunca deja páginas a medias.
- **Relacionadas**: similitud determinista por etiquetas y cabeceras, sin
  tokens; alimenta el grafo.

## Licencia

Uso personal. Ajusta a tu gusto.
