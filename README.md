# Plantillas HTML + CSS

Material de estudio, creado con ayuda de IA, para repasar maquetación **sin JavaScript**.

## Cómo usarlo

1. Entra a una carpeta y abre `index.html` en el navegador.
2. Lee el HTML (estructura) y después `css/styles.css` (estilos).
3. Cambia valores y observa qué pasa.
4. Cierra el código e intenta rehacerlo de memoria.

Cada carpeta funciona por separado:

```
01-menu-movil/
├── index.html
└── css/
    └── styles.css
```

## ¿Qué necesito hacer?

### Secciones de una landing

| Carpeta | Sirve para | Clave |
|---|---|---|
| `01-menu-movil` | Header fijo y menú responsive | `<details>`, `<summary>`, `position: sticky` |
| `02-hero-formulario` | Portada con fondo y correo | `clamp()`, gradientes, `:user-invalid` |
| `03-dos-columnas-tarjetas` | Texto al lado de tarjetas | `display: grid`, `flex` |
| `04-faq-boletin` | Preguntas desplegables y suscripción | `details[open]`, `<label>` |
| `05-carrusel` | Carrusel manual con indicadores | `overflow-x`, `scroll-snap` |
| `06-precios-footer` | Planes y pie de página | `repeat(3, 1fr)`, `.is-featured` |

### Componentes y layouts

| Carpeta | Sirve para | Clave |
|---|---|---|
| `07-tarjeta-producto` | Producto con imagen y precio | `aspect-ratio`, `<del>` |
| `08-receta-tabla` | Contenido con listas y tabla | `<ol>`, `<ul>`, `<caption>`, `scope` |
| `09-bento-grid` | Cuadrícula de bloques desiguales | `grid-column`, `grid-row`, `span` |
| `10-registro-validacion` | Formulario completo | `required`, `minlength`, `<fieldset>` |
| `11-modal-target` | Ventana emergente básica | `:target` |
| `12-pestanas-radio` | Pestañas | `:checked`, selector `+` |
| `13-dashboard-areas` | Panel de control | `grid-template-areas` |

### Animaciones

| Carpeta | Sirve para | Clave |
|---|---|---|
| `14-carrusel-automatico` | Diapositivas que pasan solas | `@keyframes`, `translateX`, `:has()` |
| `15-cinta-infinita` | Desplazamiento continuo | lista duplicada, `linear infinite` |
| `16-entrada-y-loader` | Aparición y carga | `animation-delay`, `rotate` |
| `17-tarjeta-giratoria` | Giro en 3D | `perspective`, `backface-visibility` |

### Menús, estructura y formularios

| Carpeta | Sirve para | Clave |
|---|---|---|
| `18-menu-hamburguesa-checkbox` | Menú móvil que en escritorio es horizontal | `:checked`, selector `~` |
| `19-menu-desplegable` | Submenú en la navegación | `<details>`, `position: absolute` |
| `20-menu-lateral` | Panel que entra por la izquierda | `translateX`, `visibility` |
| `21-barra-inferior` | Navegación abajo en móvil, arriba en escritorio | `position: fixed`, `order` |
| `22-grid-autoajustable` | Tarjetas sin media queries | `auto-fit`, `minmax()` |
| `23-footer-sticky` | Footer abajo con poco contenido | `min-height: 100vh`, `flex: 1` |
| `24-etiqueta-flotante` | Etiqueta que sube al escribir | `:placeholder-shown` |

### Variadas

| Carpeta | Sirve para | Clave |
|---|---|---|
| `25-galeria-overlay` | Galería con texto sobre la imagen | `overflow: hidden`, `transform` |
| `26-linea-de-tiempo` | Pasos en orden | `<ol>`, `::before` |
| `27-tema-claro-oscuro` | Cambiar colores | `:has()`, variables |
| `28-hero-dividido` | Portada en dos columnas | `grid`, `clamp()` |
| `29-estadisticas-progreso` | Barras de progreso | `<progress>`, `accent-color` |
| `30-miga-y-paginacion` | Ruta y páginas | `aria-current` |

### Refuerzo para el simulacro

| Carpeta | Sirve para | Clave |
|---|---|---|
| `31-botones-estados` | Estados de botones | `:hover`, `:active`, `:focus-visible` |
| `32-opiniones-figure` | Opiniones semánticas | `<article>`, `<figure>`, `<blockquote>` |
| `33-scroll-suave-header` | Enlaces internos con header fijo | `scroll-behavior`, `scroll-margin-top` |
| `34-acordeon-exclusivo` | Solo una pregunta abierta | `<details name>` |

### Más animaciones

| Carpeta | Sirve para | Clave |
|---|---|---|
| `35-aparecer-con-scroll` | Bloques que aparecen al bajar | `animation-timeline: view()` |
| `36-maquina-de-escribir` | Texto que se escribe solo | `steps()`, `ch` |
| `37-boton-pulso` | Llamar la atención a un botón | `box-shadow` |
| `38-skeleton-carga` | Marcador mientras carga | `background-position` |
| `39-hamburguesa-a-x` | Icono de menú que se transforma | `:checked`, `rotate()` |

### Carrusel de opiniones

| Carpeta | Sirve para | Clave |
|---|---|---|
| `40-carrusel-opiniones-infinito` | Opiniones que avanzan solas y se desvanecen en los bordes | lista duplicada, `mask-image` |

## Vista previa

Así se ve cada plantilla en escritorio (1280 × 800).

<table>
<tr>
<td width="50%" align="center"><a href="01-menu-movil/index.html"><img src="capturas/01-menu-movil.png" alt="Captura de la plantilla 01-menu-movil" width="100%"></a><br><code>01-menu-movil</code></td>
<td width="50%" align="center"><a href="02-hero-formulario/index.html"><img src="capturas/02-hero-formulario.png" alt="Captura de la plantilla 02-hero-formulario" width="100%"></a><br><code>02-hero-formulario</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="03-dos-columnas-tarjetas/index.html"><img src="capturas/03-dos-columnas-tarjetas.png" alt="Captura de la plantilla 03-dos-columnas-tarjetas" width="100%"></a><br><code>03-dos-columnas-tarjetas</code></td>
<td width="50%" align="center"><a href="04-faq-boletin/index.html"><img src="capturas/04-faq-boletin.png" alt="Captura de la plantilla 04-faq-boletin" width="100%"></a><br><code>04-faq-boletin</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="05-carrusel/index.html"><img src="capturas/05-carrusel.png" alt="Captura de la plantilla 05-carrusel" width="100%"></a><br><code>05-carrusel</code></td>
<td width="50%" align="center"><a href="06-precios-footer/index.html"><img src="capturas/06-precios-footer.png" alt="Captura de la plantilla 06-precios-footer" width="100%"></a><br><code>06-precios-footer</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="07-tarjeta-producto/index.html"><img src="capturas/07-tarjeta-producto.png" alt="Captura de la plantilla 07-tarjeta-producto" width="100%"></a><br><code>07-tarjeta-producto</code></td>
<td width="50%" align="center"><a href="08-receta-tabla/index.html"><img src="capturas/08-receta-tabla.png" alt="Captura de la plantilla 08-receta-tabla" width="100%"></a><br><code>08-receta-tabla</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="09-bento-grid/index.html"><img src="capturas/09-bento-grid.png" alt="Captura de la plantilla 09-bento-grid" width="100%"></a><br><code>09-bento-grid</code></td>
<td width="50%" align="center"><a href="10-registro-validacion/index.html"><img src="capturas/10-registro-validacion.png" alt="Captura de la plantilla 10-registro-validacion" width="100%"></a><br><code>10-registro-validacion</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="11-modal-target/index.html"><img src="capturas/11-modal-target.png" alt="Captura de la plantilla 11-modal-target" width="100%"></a><br><code>11-modal-target</code></td>
<td width="50%" align="center"><a href="12-pestanas-radio/index.html"><img src="capturas/12-pestanas-radio.png" alt="Captura de la plantilla 12-pestanas-radio" width="100%"></a><br><code>12-pestanas-radio</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="13-dashboard-areas/index.html"><img src="capturas/13-dashboard-areas.png" alt="Captura de la plantilla 13-dashboard-areas" width="100%"></a><br><code>13-dashboard-areas</code></td>
<td width="50%" align="center"><a href="14-carrusel-automatico/index.html"><img src="capturas/14-carrusel-automatico.png" alt="Captura de la plantilla 14-carrusel-automatico" width="100%"></a><br><code>14-carrusel-automatico</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="15-cinta-infinita/index.html"><img src="capturas/15-cinta-infinita.png" alt="Captura de la plantilla 15-cinta-infinita" width="100%"></a><br><code>15-cinta-infinita</code></td>
<td width="50%" align="center"><a href="16-entrada-y-loader/index.html"><img src="capturas/16-entrada-y-loader.png" alt="Captura de la plantilla 16-entrada-y-loader" width="100%"></a><br><code>16-entrada-y-loader</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="17-tarjeta-giratoria/index.html"><img src="capturas/17-tarjeta-giratoria.png" alt="Captura de la plantilla 17-tarjeta-giratoria" width="100%"></a><br><code>17-tarjeta-giratoria</code></td>
<td width="50%" align="center"><a href="18-menu-hamburguesa-checkbox/index.html"><img src="capturas/18-menu-hamburguesa-checkbox.png" alt="Captura de la plantilla 18-menu-hamburguesa-checkbox" width="100%"></a><br><code>18-menu-hamburguesa-checkbox</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="19-menu-desplegable/index.html"><img src="capturas/19-menu-desplegable.png" alt="Captura de la plantilla 19-menu-desplegable" width="100%"></a><br><code>19-menu-desplegable</code></td>
<td width="50%" align="center"><a href="20-menu-lateral/index.html"><img src="capturas/20-menu-lateral.png" alt="Captura de la plantilla 20-menu-lateral" width="100%"></a><br><code>20-menu-lateral</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="21-barra-inferior/index.html"><img src="capturas/21-barra-inferior.png" alt="Captura de la plantilla 21-barra-inferior" width="100%"></a><br><code>21-barra-inferior</code></td>
<td width="50%" align="center"><a href="22-grid-autoajustable/index.html"><img src="capturas/22-grid-autoajustable.png" alt="Captura de la plantilla 22-grid-autoajustable" width="100%"></a><br><code>22-grid-autoajustable</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="23-footer-sticky/index.html"><img src="capturas/23-footer-sticky.png" alt="Captura de la plantilla 23-footer-sticky" width="100%"></a><br><code>23-footer-sticky</code></td>
<td width="50%" align="center"><a href="24-etiqueta-flotante/index.html"><img src="capturas/24-etiqueta-flotante.png" alt="Captura de la plantilla 24-etiqueta-flotante" width="100%"></a><br><code>24-etiqueta-flotante</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="25-galeria-overlay/index.html"><img src="capturas/25-galeria-overlay.png" alt="Captura de la plantilla 25-galeria-overlay" width="100%"></a><br><code>25-galeria-overlay</code></td>
<td width="50%" align="center"><a href="26-linea-de-tiempo/index.html"><img src="capturas/26-linea-de-tiempo.png" alt="Captura de la plantilla 26-linea-de-tiempo" width="100%"></a><br><code>26-linea-de-tiempo</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="27-tema-claro-oscuro/index.html"><img src="capturas/27-tema-claro-oscuro.png" alt="Captura de la plantilla 27-tema-claro-oscuro" width="100%"></a><br><code>27-tema-claro-oscuro</code></td>
<td width="50%" align="center"><a href="28-hero-dividido/index.html"><img src="capturas/28-hero-dividido.png" alt="Captura de la plantilla 28-hero-dividido" width="100%"></a><br><code>28-hero-dividido</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="29-estadisticas-progreso/index.html"><img src="capturas/29-estadisticas-progreso.png" alt="Captura de la plantilla 29-estadisticas-progreso" width="100%"></a><br><code>29-estadisticas-progreso</code></td>
<td width="50%" align="center"><a href="30-miga-y-paginacion/index.html"><img src="capturas/30-miga-y-paginacion.png" alt="Captura de la plantilla 30-miga-y-paginacion" width="100%"></a><br><code>30-miga-y-paginacion</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="31-botones-estados/index.html"><img src="capturas/31-botones-estados.png" alt="Captura de la plantilla 31-botones-estados" width="100%"></a><br><code>31-botones-estados</code></td>
<td width="50%" align="center"><a href="32-opiniones-figure/index.html"><img src="capturas/32-opiniones-figure.png" alt="Captura de la plantilla 32-opiniones-figure" width="100%"></a><br><code>32-opiniones-figure</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="33-scroll-suave-header/index.html"><img src="capturas/33-scroll-suave-header.png" alt="Captura de la plantilla 33-scroll-suave-header" width="100%"></a><br><code>33-scroll-suave-header</code></td>
<td width="50%" align="center"><a href="34-acordeon-exclusivo/index.html"><img src="capturas/34-acordeon-exclusivo.png" alt="Captura de la plantilla 34-acordeon-exclusivo" width="100%"></a><br><code>34-acordeon-exclusivo</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="35-aparecer-con-scroll/index.html"><img src="capturas/35-aparecer-con-scroll.png" alt="Captura de la plantilla 35-aparecer-con-scroll" width="100%"></a><br><code>35-aparecer-con-scroll</code></td>
<td width="50%" align="center"><a href="36-maquina-de-escribir/index.html"><img src="capturas/36-maquina-de-escribir.png" alt="Captura de la plantilla 36-maquina-de-escribir" width="100%"></a><br><code>36-maquina-de-escribir</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="37-boton-pulso/index.html"><img src="capturas/37-boton-pulso.png" alt="Captura de la plantilla 37-boton-pulso" width="100%"></a><br><code>37-boton-pulso</code></td>
<td width="50%" align="center"><a href="38-skeleton-carga/index.html"><img src="capturas/38-skeleton-carga.png" alt="Captura de la plantilla 38-skeleton-carga" width="100%"></a><br><code>38-skeleton-carga</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="39-hamburguesa-a-x/index.html"><img src="capturas/39-hamburguesa-a-x.png" alt="Captura de la plantilla 39-hamburguesa-a-x" width="100%"></a><br><code>39-hamburguesa-a-x</code></td>
<td width="50%" align="center"><a href="40-carrusel-opiniones-infinito/index.html"><img src="capturas/40-carrusel-opiniones-infinito.png" alt="Captura de la plantilla 40-carrusel-opiniones-infinito" width="100%"></a><br><code>40-carrusel-opiniones-infinito</code></td>
</tr>
</table>

## Conceptos rápidos

- **Mobile-first:** primero los estilos de móvil y luego `@media (min-width: ...)` para pantallas grandes.
- **Flexbox:** ordena en una dirección (fila o columna).
- **Grid:** organiza filas y columnas a la vez.
- **Variables:** se declaran en `:root` y se usan con `var(--nombre)`.
- **HTML semántico:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` y `<footer>` explican qué es cada parte.
- **Accesibilidad:** `<label>` en cada campo, `alt` en imágenes y foco visible con `:focus-visible`.

## Ten en cuenta

- Son ejemplos cortos, no soluciones completas. Revísalos y pruébalos antes de reutilizarlos.
- Los menús `18` a `20` no se cierran solos al elegir un enlace.
- El modal (`11`) no atrapa el foco ni se cierra con Escape.
- El carrusel automático (`14`) está calculado para 3 diapositivas.
- Las animaciones (`14` a `17`) se desactivan si el sistema pide reducir movimiento.

## Lista de revisión

- [X] Un solo `<h1>` y encabezados sin saltos
- [X] Sin scroll horizontal a 320 px
- [X] Probado a 768 px y 1024 px
- [X] Navegación con la tecla Tab y foco visible
- [X] Sin `href="#"`, estilos en línea ni `!important`
- [X] Sin errores en [validator.w3.org](https://validator.w3.org)