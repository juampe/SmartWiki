# SmartWiki

Wiki personal que se construye y se mantiene a partir de notas Markdown
(Obsidian), combinando una parte **determinista** con un **modelo local**.

La idea es la de [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):
en vez de recuperar trozos de documentos en cada pregunta (RAG), el modelo
**compila el conocimiento una vez** en una wiki persistente, interconectada y
acumulativa. Cada fuente nueva actualiza los resúmenes y las páginas de
conceptos y entidades; cada pregunta útil se puede archivar como página. El
conocimiento no se redescubre: se mantiene.

SmartWiki lleva esa idea a un proceso reproducible y barato:

- Lo mecánico (escanear, enlazar, indexar, buscar, medir) es determinista.
- El modelo local solo sintetiza: resúmenes, ideas clave, entidades, temas,
  relaciones y respuestas.
- Todo queda en disco: manifiesto, caché y páginas Markdown normales.

## Capas

```
Source/                    notas originales (inmutables)
Wiki/
  <slug>.md                resumen por fuente
  Topics/                  conceptos y entidades (varias fuentes)
  Analyses/                preguntas respondidas y archivadas
  index.md                 catálogo del conocimiento
  log.md                   registro cronológico
  _sources.md              catálogo de resúmenes por fuente
  _tags.md                 índice por etiqueta
  _graph.md                grafo (hubs, huérfanas, Mermaid)
  _lint.md / _quality.md   informes
.smartwiki/                manifiesto, caché y bloqueo (no versionar)
```

`Source/` es la verdad; `Wiki/` es la capa que escribe el modelo. No mezcles la
wiki generada con una wiki manual: usa una carpeta propia (`Wiki/SmartWiki/` en
un vault real).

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
./Tools/smartwiki compile --limit 5
./Tools/smartwiki build
./Tools/smartwiki lint --write
./Tools/smartwiki quality --write
./Tools/smartwiki query "¿qué sé de OpenWrt?"
```

Para copiar un vault Obsidian existente a `Source/`, respeta la estructura de
carpetas y excluye `AGENTS.md`, `.obsidian/`, adjuntos y la propia wiki.

## Comandos

| Comando | Qué hace |
|---|---|
| `ingest` | Resume cada fuente y genera/actualiza su página. Reanudable. |
| `compile` | Sintetiza temas y entidades a partir de los resúmenes. |
| `build` | Regenera índices, etiquetas, grafo y catálogo sin llamar al modelo. |
| `query` | Búsqueda BM25 sobre temas y fuentes + respuesta con citas. |
| `redact` | Detecta (o aplica) redacción de secretos en páginas generadas. |
| `lint` | Enlaces rotos, páginas obsoletas/ausentes, huérfanas, secretos. |
| `quality` | Puntuación heurística (0–100) y juez opcional. |
| `metrics` | Notas, palabras, enlaces, etiquetas, grafo, cobertura. |
| `graph` | Exporta el grafo en `json`, `dot` o `mermaid`. |
| `status` | Estado resumido y última ejecución. |
| `config` | Configuración resuelta (sin secretos). |
| `doctor` | Comprueba rutas, permisos y endpoint. |

Opciones útiles de `ingest` y `compile`:

```bash
--limit N        # procesa solo las N primeras
--only 'patrón'  # filtra por ruta, título o tema (repetible)
--dry-run        # enseña qué haría
--no-llm         # resultado determinista, sin modelo
--force          # ignora caché y manifiesto
--fail-fast      # aborta al primer fallo del modelo
```

`ingest` guarda el manifiesto tras **cada nota**, así que se puede cortar con
Ctrl-C y relanzar: las notas ya procesadas se omiten (`skip_unchanged: true`).
`compile` hace lo mismo con los temas: solo regenera los que cambiaron de
fuentes, y pasa la página actual al modelo para que la actualice en vez de
duplicarla.

## Flujo de trabajo

1. **Ingesta por fuentes.** `ingest` escribe un resumen por nota, actualiza el
   catálogo y añade una entrada al log. Un fallo del modelo no pierde la nota:
   se guarda un resumen determinista marcado `fallback`.
2. **Compilación de conocimiento.** `compile` detecta temas y entidades
   recurrentes (etiquetas + entidades de los resúmenes), selecciona las fuentes
   más relevantes y pide al modelo una página de síntesis. Las páginas incluyen
   ideas clave, relaciones, contradicciones, preguntas abiertas y fuentes.
3. **Consulta.** `query` busca en las dos capas, prioriza las páginas de tema y
   cita las fuentes. Con `--save` archiva la respuesta en `Analyses/` y la añade
   al índice y al log.
4. **Mantenimiento.** `build`, `lint`, `quality` y `redact` no gastan GPU.

Evita lanzar la ingesta completa desde una sesión de agente con muchos
subagentes: multiplica tokens y horas de GPU. Mejor un proceso único y
secuencial contra el endpoint (o la API directa, como hace SmartWiki).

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

Bloque `compile`:

```yaml
compile:
  min_df: 3                 # un tema debe aparecer en >= N fuentes
  max_topics: 60
  sources_per_topic: 8
  max_chars: 12000          # contexto total por tema
  exclude_sources:          # prefijos que no alimentan la wiki
    - "Vacaciones"
    - "Perfil Laboral"
```

Si `Wiki` se llama `Sources`, los temas se crean al mismo nivel
(`Wiki/Topics`). En cualquier otro caso, dentro de la propia carpeta wiki.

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

## Salida y convenciones

Cada página de fuente incluye frontmatter (`source`, `source_hash`, `tags`,
`model`, `generated`), resumen, puntos clave, entidades, etiquetas, conexiones,
relacionadas y enlace a la fuente.

Cada página de tema o entidad incluye `kind` (`concept` o `entity`), `sources`,
`source_count`, `summary`, ideas clave, relaciones, contradicciones, preguntas
abiertas y la lista de fuentes. Las páginas de análisis añaden `question`.

`index.md` es el catálogo de conocimiento: enlaces, resumen de una línea y
agrupación por conceptos, entidades y análisis. `log.md` es cronológico y usa
prefijos estables (`## [fecha] acción | título`), de modo que se puede filtrar
con `grep`. Ambas cosas siguen la convención de LLM Wiki.

El **esquema** para agentes vive en `Wiki/SmartWiki/AGENTS.md`: capas,
convenciones de frontmatter, comandos y reglas editoriales. Es el equivalente al
`CLAUDE.md`/`AGENTS.md` que propone el patrón.

Los enlaces a fuentes apuntan a las notas originales de `Source/`, no a las
páginas generadas: así el grafo y la navegación siempre llevan al texto
completo. El catálogo de fuentes agrupa por la primera carpeta significativa
(saltándose la carpeta envolvente común, si existe).

## Privacidad

Antes de escribir, SmartWiki redacta patrones evidentes: claves privadas,
`password=`/`token=`, emails, IPs, MACs, URLs con credenciales y hashes largos.
`redact` revisa las páginas ya generadas y `--apply` las corrige. `lint` marca
cualquier resto como error. Aun así, es una heurística: revisa la salida antes
de publicarla.

## Diseño

- **Manifiesto** (`.smartwiki/manifest.json`): hash, slug, metadatos, temas,
  análisis y tokens. Base de la reanudación y de la detección de obsoletas.
- **Caché** (`.smartwiki/cache/`): respuesta del modelo indexada por hash de
  contenido + ruta + título + prompt + modelo. Incluir ruta y título evita que
  dos notas con el mismo texto (por ejemplo, vacías) compartan resultado.
  `compile` cachea por firma de fuentes.
- **Bloqueo** (`.smartwiki/.lock`): impide dos procesos simultáneos sobre el
  mismo vault.
- **Escritura atómica**: nunca deja páginas a medias.
- **Relacionadas**: similitud determinista por etiquetas, cabeceras e IDF, sin
  tokens; alimenta el grafo.
- **Temas deterministas**: frecuencia documental (df) de etiquetas y entidades,
  con fusión de variantes (`elite dangerous` / `elitedangerous`), filtro de
  términos genéricos y nombres canónicos tomados del texto.

## Licencia

Uso personal. Ajusta a tu gusto.
