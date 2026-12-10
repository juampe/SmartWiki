# AGENTS.md — SmartWiki

Este repositorio genera una wiki desde notas Markdown. La herramienta es
`Tools/smartwiki` y su configuración `Tools/smartwiki.yaml`.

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
  `Source/` o la configuración.
- `.smartwiki/` es estado local (manifiesto, caché, logs). No lo versiones ni lo
  borres sin motivo: es lo que permite reanudar y no repetir trabajo.
- `AGENTS.md` y `CLAUDE.md` se excluyen siempre de la ingesta.

## Flujo habitual

```bash
./Tools/smartwiki doctor
./Tools/smartwiki ingest --limit 10
./Tools/smartwiki lint
./Tools/smartwiki metrics
./Tools/smartwiki quality --write
```

## Estilo

- Python 3.10+, solo biblioteca estándar + PyYAML.
- Sin dependencias pesadas ni frameworks.
- Errores del modelo nunca deben perder una nota: se cae a resumen determinista
  y se marca `status: fallback`.
- Mantén la CLI y el YAML compatibles hacia atrás.
