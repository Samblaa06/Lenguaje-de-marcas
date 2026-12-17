# Galería responsive con Bootstrap

## Tema, variante y capturas
- **Tema:** Ciudades del mundo
- **Variante:** A
- **Captura 360 px:** ![Captura 360px](img/img360px.png)
- **Captura 1200 px:** ![Captura 1200px](img/img1200px.png)

## Preguntas

### 1. ¿Cuántas veces has escrito clases de breakpoint en el paso 1 y cuántas en el paso 2?
- **Paso 1 (`col`):** [indica aquí cuántas clases con breakpoint escribiste, por ejemplo: X veces].
- **Paso 2 (`row-cols-*`):** [indica aquí cuántas clases con breakpoint escribiste, por ejemplo: Y veces].

### 2. ¿Qué ventaja tiene `row-cols` si la lista tiene 30 elementos en vez de 6?
La principal ventaja es que defines el número de columnas **una sola vez en la fila (`.row`)** en lugar de repetir clases de ancho en cada uno de los 30 `<div class="col">`. Si necesitas cambiar el número de columnas en algún tramo, editas solo una línea y ahorras tiempo y errores.

### 3. En la versión con `row-cols`, pon `col-12` en una sola columna. ¿Qué ocurre y por qué?
Esa columna en concreto pasa a ocupar el **100 % del ancho de la fila (12 de las 12 columnas de la rejilla de Bootstrap)** y fuerza a que los elementos siguientes bajen a la siguiente fila, mientras que el resto de columnas mantienen el ancho fijado por `row-cols-*`. Ocurre porque las clases `col-*` tienen prioridad para fijar el ancho específico de esa columna frente al reparto automático de `row-cols-*`.

### 4. ¿En qué caso es mejor usar `col-*` en cada columna? Pon un ejemplo.
Es mejor usar `col-*` en cada columna cuando las columnas de una misma fila **no tienen el mismo ancho** o tienen un peso distinto dentro del diseño.
- **Ejemplo:** una portada o sección principal con una columna ancha de contenido (`col-lg-8`) y una barra lateral más estrecha (`col-lg-4`), o un elemento destacado que ocupa el doble que los demás.
