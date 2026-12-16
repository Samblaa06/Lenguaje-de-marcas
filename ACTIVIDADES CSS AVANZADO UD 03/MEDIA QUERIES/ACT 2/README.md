# Club de Senderismo Monte Verde — Versión responsive con media queries

## Ejercicio 1. Diagnóstico en 360 px y 768 px

1. **`.lista-rutas` 360 px y 768 px:** Aparece desbordamiento horizontal / las tarjetas no se adaptan al ancho porque `grid-template-columns: repeat(3, 270px)` fija tres columnas rígidas de 270 px.
2. **`.mosaico-polaroid` y `.polaroid` 360 px y 768 px:** Las tarjetas polaroid tienen dimensiones fijas `280px` × `210px` y posiciones superpuestas en un grid de 12 columnas, generando desbordes o choques en pantallas estrechas.
3. **`.sello` en `header` 360 px:** Al medir `84px` con posición absoluta en la esquina superior derecha, ocupa espacio lateral que puede apretar o tapar el encabezado en pantallas pequeñas.
4. **`nav ul` 360 px:** Los enlaces se disponen en fila con `gap: 44px` en lugar de mostrarse apilados en vertical a todo el ancho como pide el diseño móvil.
5. **`.btn-subir` 360 px:** Está fijado a `20px` de los bordes en lugar de `12px` en móvil, y su altura/ancho efectivo debe asegurar al menos `44px × 44px` de área táctil.

## Ejercicio 4. Capturas de comprobación
- Captura a 360 px: `![Captura 360px](img360px.png)`
- Captura a 1200 px: `![Captura 1200px](ACTIVIDADES CSS AVANZADO UD 03/MEDIA QUERIES/ACT 2/img/img1200px.png)`
