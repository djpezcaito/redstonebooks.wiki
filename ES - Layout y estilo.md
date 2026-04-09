# 🎨 Layout y estilo

Esta página explica cómo posicionar y dar estilo al texto.

---

## Modos de layout

Modos soportados:

```text
book
paper
note
```

Ejemplo:

```json
"layout": {
  "mode": "book"
}
```

---

## Posicionamiento

```json
"layout": {
  "textStartX": 0.55,
  "textStartY": 0.14,
  "textWidth": 0.30,
  "textHeight": 0.60
}
```

Estos valores definen dónde empieza el texto y cuánto espacio puede usar.

---

## Estilo del texto

```json
"style": {
  "textScale": 1.0,
  "align": "LEFT",
  "lineSpacing": 1,
  "textColor": "#1E1A16",
  "textShadow": false
}
```

- `textScale`: tamaño
- `align`: `LEFT`, `CENTER`, `RIGHT`
- `lineSpacing`: espacio entre líneas
- `textColor`: color
- `textShadow`: sombra

---

## Consejos

- Usa un área de texto suficiente para párrafos largos
- Prueba distintas escalas
- Evita texto muy pequeño sobre fondos oscuros
