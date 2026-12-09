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