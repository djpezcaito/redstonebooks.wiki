# 🛠️ Solución de problemas

Esta página recoge errores comunes.

---

## Texturas rosa / negro

Causa:
- Ruta incorrecta
- Archivo faltante
- Ruta antigua `textures/gui/...`

Solución:
- Usa:

```text
assets/redstonebooks/textures/books/<id>/
```

---

## No hay animación

Causa:
- Carpeta incorrecta
- Frames faltantes
- `frameCount` erróneo

Solución:
- Revisa:

```text
assets/redstonebooks/textures/books/<id>/anim/
```

---

## No hay sonido

Causa:
- Ruta de sonido errónea
- `sounds.json` incorrecto
- `.ogg` faltante

Solución:
- Revisa:

```text
assets/redstonebooks/sounds/books/<id>/
```

---

## El libro no se abre

Causa:
- JSON faltante
- `id` incorrecto

Solución:
- Verifica que exista:

```text
config/redstonebooks/books/<id>.json
```
