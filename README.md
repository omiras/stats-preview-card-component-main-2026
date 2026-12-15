# Tarjeta de estadísticas — práctica UF1843

Construye con HTML y CSS la tarjeta de `design/mobile-design.jpg` y `design/desktop-design.jpg`. Es un ejercicio individual para practicar maquetación adaptable después del *single price component*. No necesitas JavaScript.

## Material

`index.html` contiene el texto y las fuentes cargadas. `main.css` incluye `box-sizing: border-box`. Consulta `images/` para las fotografías y la guía de estilos que aparece más abajo. Abre `index.html` en el navegador.

## Tarea

1. Organiza el contenido con HTML semántico: título, descripción, tres estadísticas e imagen.
2. Reproduce primero el diseño móvil y después el de escritorio con CSS.
3. Comprueba también un ancho intermedio y otro de unos 320 px. Evita el desplazamiento horizontal.
4. Decide si la imagen aporta información o es decorativa y escribe el atributo `alt` apropiado.

Prioriza la legibilidad y la adaptación a distintos tamaños; no hace falta clavar cada píxel.

## Pistas

- **Estructura:** observa qué elementos forman la tarjeta. Agrupa el texto y la imagen. Los tres datos comparten un patrón: intenta marcarlo de forma coherente. Una opción semántica es una [lista de descripciones `<dl>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dl): cada etiqueta o concepto va en `<dt>` y su valor en `<dd>`. `<df>` no es un elemento HTML.
- **Distribución:** en móvil, imagen y texto se apilan; en escritorio forman dos columnas. Usa Flexbox y una `@media` query cuando deje de caber cómodamente.
- **Imagen:** hay archivos distintos para móvil y escritorio. `<picture>` permite elegir el adecuado. Para el tinte morado, consulta [`mix-blend-mode: multiply` en W3Schools](https://www.w3schools.com/cssref/pr_mix-blend-mode.php) o prueba una capa semitransparente. `overflow: hidden` puede ayudar con las esquinas redondeadas.
- **Tipografía:** las fuentes ya se descargan, pero debes aplicar `font-family` en CSS. Compara los pesos y colores con la guía de estilos de este README.
- **Espaciado:** usa `padding` dentro de la tarjeta y `gap` entre grupos de elementos. Revisa el aspecto también entre los dos tamaños de las maquetas.

## Antes de entregar

Comprueba que el contenido no se corta al ampliar el texto y que las rutas de imágenes son relativas (`./images/...`), para que funcionen en una subcarpeta. Prepárate para explicar qué regla cambia la distribución entre móvil y escritorio.

[Reto original en Frontend Mentor](https://www.frontendmentor.io/challenges/stats-preview-card-component-8JqbgoU62).



## Guía de estilos

Los diseños de referencia tienen 375 px (móvil) y 1440 px (escritorio). Comprueba también los anchos intermedios.

| Uso | Color |
| --- | --- |
| Fondo de la página | `hsl(233, 47%, 7%)` |
| Fondo de la tarjeta | `hsl(244, 37%, 16%)` |
| Acento morado | `hsl(277, 64%, 61%)` |
| Título y valores de estadísticas | `hsl(0, 0%, 100%)` |
| Párrafo | `hsla(0, 0%, 100%, 0.75)` |
| Etiquetas de estadísticas | `hsla(0, 0%, 100%, 0.6)` |

- Texto base: **15 px**.
- [Inter](https://fonts.google.com/specimen/Inter): pesos **400** y **700**.
- [Lexend Deca](https://fonts.google.com/specimen/Lexend+Deca): peso **400**.

Las dos fuentes ya están cargadas desde Google Fonts en `index.html`; debes asignarlas a los elementos adecuados mediante CSS.
