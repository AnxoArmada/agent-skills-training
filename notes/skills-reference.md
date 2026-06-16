# Agent Skills — Referencia rápida

## ¿Qué es un skill?

Un skill es una instrucción predefinida que Claude Code puede ejecutar con `/nombre-del-skill`.
Se invocan como slash commands y pueden recibir argumentos.

## Cuándo usar cada uno

### Investigación
- `/deep-research <pregunta>` — para preguntas que requieren múltiples fuentes y verificación cruzada

### Código
- `/code-review` — revisar el diff actual (añadir `--fix` para aplicar cambios automáticamente)
- `/security-review` — auditoría de seguridad de los cambios en la rama actual
- `/simplify` — limpiar código cambiado sin buscar bugs
- `/verify` — confirmar que un cambio funciona ejecutando la app

### Proyecto
- `/init` — genera un CLAUDE.md con documentación del proyecto
- `/run` — lanza la app y observa el comportamiento
- `/pr-description` — genera la descripción del PR con los cambios actuales

### Configuración
- `/update-config` — modificar settings.json, permisos, hooks, variables de entorno
- `/keybindings-help` — personalizar ~/.claude/keybindings.json
- `/loop <intervalo> <comando>` — repetir un comando cada N minutos

## Agentes especializados (Agent tool)

| Tipo | Para qué |
|---|---|
| `Explore` | Búsqueda rápida de código/archivos (solo lectura) |
| `Plan` | Diseñar estrategia de implementación |
| `claude-code-guide` | Preguntas sobre Claude Code / Claude API |
| `code-reviewer` | Revisión independiente de código |
