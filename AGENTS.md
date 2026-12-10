# AGENTS.md — SmartWiki

Este repositorio genera y mantiene una wiki a partir de notas Markdown siguiendo
el patrón [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):
las fuentes son inmutables, el modelo compila conocimiento persistente y el
mantenimiento es barato porque es determinista siempre que se puede.

La herramienta es `Tools/smartwiki` y su configuración
`Tools/smartwiki.yaml`.

## Reglas

- No ejecutes la ingesta completa dentro de una sesión de agente. Usa lotes
  pequeños (`--limit 10` o `--only`) y deja las pasadas largas en segundo plano.
- No uses subagentes para paralelizar la ingesta: el servidor local tiene un
  solo slot y se serializa igual, con más sobrecarga.
- Antes de tocar la configuración, ejecuta `./Tools/smartwiki config` y
  `./Tools/smartwiki doctor`.
- Para cambios estructurales o de enlaces, usa `--no-llm`: es instantáneo y no
  gasta GPU.
- No edites a mano páginas de `Wiki/`: se regeneran. Corrige la nota de
  `Source/`, el YAML o el código.
- Las páginas de `Wiki/Topics/` se actualizan solas cuando cambian sus fuentes
  (`compile`). No las trates como texto fijo: si una síntesis está mal, ajusta
  el prompt o las fuentes.
- `.smartwiki/` es estado local (manifiesto, caché, logs). No lo versiones ni lo
  borres sin motivo: es lo que permite reanudar y no repetir trabajo.
- `AGENTS.md` y `CLAUDE.md` se excluyen siempre de la ingesta.
- Nunca subas a `Wiki/` credenciales, IPs, emails ni datos personales. Ejecuta
  `./Tools/smartwiki redact` antes de compartir y revisa los avisos de `lint`.
- Mantén `index.md` y `log.md` generados por la herramienta: son la interfaz de
  navegación de la wiki, no documentos manuales.

## Flujo habitual

```bash
./Tools/smartwiki doctor
./Tools/smartwiki ingest --limit 10
./Tools/smartwiki compile --limit 5
./Tools/smartwiki build
./Tools/smartwiki lint
./Tools/smartwiki metrics
./Tools/smartwiki quality --write
./Tools/smartwiki query --save "¿qué relación hay entre X e Y?"
```

## Estilo

- Python 3.10+, solo biblioteca estándar + PyYAML.
- Sin dependencias pesadas ni frameworks.
- Errores del modelo nunca deben perder una nota: se cae a resumen determinista
  y se marca `status: fallback`. En temas, igual: página determinista.
- Mantén la CLI y el YAML compatibles hacia atrás.
- La salida debe ser Markdown normal y enlazable en Obsidian: sin HTML,
  frontmatter YAML válido y enlaces `[[...]]`.
