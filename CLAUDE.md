# Vampire City RPG

RPG 2D en Godot 4.2+ (GDScript, renderer GL Compatibility) para PC y Mac. Móvil descartado por ahora. Tareas en `tasks/todo.md`.

## Comandos

```bash
godot --path .                                    # jugar (empieza en scenes/title.tscn)
godot --headless --path . -s tests/test_run.gd    # un test; hay uno por sistema en tests/
```

## Decisiones

- Viewport de 320x180 en ventana de 1280x720 (x4); F11, pantalla completa.
- Stretch `canvas_items`: texto y arte a la resolución de la ventana; los tiles llevan filtro nearest explícito.
- Entrada por acciones (`interact`, `inventory`, `hub`, `pause`, `fullscreen`) definidas en `scripts/controls.gd`: teclado, ratón y mando.
- Fuente: Jersey 10 (OFL).
- Los mapas, escaleras e interfaz se generan con `tools/make_*.py`.

## Reglas del proyecto

- No versionar `.godot/`.
