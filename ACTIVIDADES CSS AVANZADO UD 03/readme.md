# Práctica: de `col` a `row-cols`

## 1. Clases de breakpoint en el paso 1 y en el paso 2
- **Paso 1:** 12 veces en total 6 veces `col-md-6` y 6 veces `col-lg-4`, una en cada una de las 6 columnas.
- **Paso 2:** 2 veces en total `row-cols-md-2` y `row-cols-lg-3`, puestas una sola vez en la fila `.row`.

## 2. Ventaja de `row-cols` con 30 elementos
Solo tienes que poner las clases en la fila una vez y dejar `col` en los 30 elementos. Si luego cambias el diseño, editas un solo sitio en vez de 30 líneas.

## 3. Qué pasa al poner `col-12` en una columna dentro de `row-cols`?
Esa columna ocupa todo el ancho de la fila de 12 columnas, rompe el reparto automático en esa parte y empuja al resto de elementos a las filas siguientes. Ocurre porque la clase de ancho de la columna `col-12` tiene prioridad sobre lo que indica `row-cols-*` en la fila.

## 4. Cuándo es mejor usar `col-*` en cada columna?
Cuando necesitas columnas de distinto tamaño dentro de la misma fila o un control independiente en cada una. Por ejemplo, un contenido principal `col-lg-8` junto a una barra lateral `col-lg-4`.
