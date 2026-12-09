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

## Conceptos rápidos

- **Mobile-first:** primero los estilos de móvil y luego `@media (min-width: ...)` para pantallas grandes.
- **Flexbox:** ordena en una dirección (fila o columna).
- **Grid:** organiza filas y columnas a la vez.
- **Variables:** se declaran en `:root` y se usan con `var(--nombre)`.
- **HTML semántico:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` y `<footer>` explican qué es cada parte.
- **Accesibilidad:** `<label>` en cada campo, `alt` en imágenes y foco visible con `:focus-visible`.

## Ten en cuenta

- Son ejemplos cortos, no soluciones completas. Revísalos y pruébalos antes de reutilizarlos.
- El modal (`11`) no atrapa el foco ni se cierra con Escape.
- El carrusel automático (`14`) está calculado para 3 diapositivas.
- Las animaciones (`14` a `17`) se desactivan si el sistema pide reducir movimiento.

## Lista de revisión

- [ ] Un solo `<h1>` y encabezados sin saltos
- [ ] Sin scroll horizontal a 320 px
- [ ] Probado a 768 px y 1024 px
- [ ] Navegación con la tecla Tab y foco visible
- [ ] Sin `href="#"`, estilos en línea ni `!important`
- [ ] Sin errores en [validator.w3.org](https://validator.w3.org)