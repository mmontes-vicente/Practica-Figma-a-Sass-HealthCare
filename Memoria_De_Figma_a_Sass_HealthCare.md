# De Figma a Sass — HealthCare+ (Centro Médico)

**Memoria de la práctica · Fase IV: rediseño del Hero promocional**

| | |
|---|---|
| **Módulo** | Diseño de Interfaces Web (2º-DAW) |
| **Profesora** | Olga M. Moreno Martín |
| **Letra DNI · Temática** | R · HealthCare · centro médico |
| **Alumno/a** | Miguel Montes Vicente |
| **Archivo de Figma** | <https://www.figma.com/design/FRCb8c1HCi0UN8sPNcHg4L/Practica-Figma-a-Sass---HealthCare?node-id=0-1> |
| **Repositorio GitHub** (`git remote -v`) | <https://github.com/mmontes-vicente/Practica-Figma-a-Sass-HealthCare> |
| **Fecha** | Diciembre de 2026 |

---

## 01 · Idea y estilo visual

HealthCare+ es un centro médico privado inventado. Como referencia miré webs de salud premiadas en Awwwards, sobre todo MyHealthPrac, y me quedé con lo que tienen en común: textos cortos, mucho espacio en blanco, buen contraste y contenido en bloques.

- Las especialidades van en un grid Bento de 4 columnas con dos tarjetas anchas, una con foto y otra con una cifra.
- Títulos en Plus Jakarta Sans 800 con letter-spacing de −3 % en H1 y H2; el texto, en Inter.
- El texto es negro `#111315` sobre gris y blanco, y hay un solo color de acento, el azul `#0066FF`.
- Las fotos son de Unsplash, guardadas en local, con `object-fit: cover` y radio de 16px.
- En vez de iconos uso cifras: la tarjeta del hero y los tres pilares de "El Centro".

## 02 · Design System en Figma

![Design System](memoria/capturas/figma-design-system.png)

| Token | Hex | Uso |
|---|---|---|
| Primario | `#111315` | Texto y botón principal (18.62:1) |
| Primario hover | `#2B3036` | Hover (13.3:1) |
| Secundario / acento | `#0066FF` | Botón secundario, números, foco (4.83:1) |
| Fondo principal | `#F5F5F7` | Gris claro |
| Fondo alt. / tarjetas | `#FFFFFF` | Tarjetas con borde `1px rgba(17,19,21,.08)` |
| Texto secundario | `#525866` | Subtítulos y metadatos (6.55:1) |

**Componentes:** Button (Primary/Secondary, Label, Flecha), Bento Card (set con variantes Tipo = Estándar/Foto/Métrica × Orientación = Vertical/Horizontal; Número, Título, Descripción, Valor métrica, Texto métrica), Metric Card, Promo Pill, Form Field (Label, Placeholder, Desplegable), Nav Toggle (Cerrado/Abierto) y Logo.

### Bento Card y Form Field

![Component set Bento Card](memoria/capturas/figma-bento-card.png)

Las seis tarjetas de especialidades salen del mismo component set, "Bento Card", hecho con Auto Layout. En "Pantallas" las 12 tarjetas (6 de escritorio y 6 de móvil) son instancias de este componente, así que si cambio el componente cambian todas.

| Variante | Uso | Sass |
|---|---|---|
| Tipo=Estándar, Orientación=Vertical | 02–05 | `.card` |
| Tipo=Foto, Orientación=Horizontal / Vertical | 01 Medicina General | `.card--feature` (`1fr 260px`) |
| Tipo=Métrica, Orientación=Horizontal / Vertical | 06 Análisis Clínicos | `.card--stat` (`1fr 240px`) + `.card__metric` sobre #111315 |

La flecha del select es el mismo SVG en Figma y en Sass: path `M6 9l6 6 6-6`, 18 × 18 px, trazo de 1.5 px con extremos redondeados y color #111315. En la web quito la flecha nativa con `appearance: none`.

![Form Field en Figma](memoria/capturas/figma-form-field.png) ![Select en el navegador](memoria/capturas/web-select.png)

## 03 · Accesibilidad WCAG 2.1 AA

![Panel WCAG](memoria/capturas/figma-wcag.png)

| Par | Ratio | Resultado |
|---|---|---|
| Blanco / `#111315` | 18.62 | AAA |
| Blanco / `#0066FF` | 4.83 | AA |
| `#0066FF` / blanco (01–06) | 4.83 | AA |
| `#0066FF` / `#F5F5F7` | 4.44 | ✗, evitado |
| `#0052CC` / `#F5F5F7` | 5.63 | AA |
| `#525866` / gris claro | 6.55 | AA |
| Borde input `#7C828D` | 3.86 | 1.4.11 |
| Blanco 65 % / `#111315` | 8.21 | AAA |

![Foco de teclado](memoria/capturas/web-foco-teclado.jpg)

## 04 · Menú hamburguesa móvil

| Navegador · cerrado | Navegador · abierto | Figma · abierto |
|---|---|---|
| ![](memoria/capturas/web-390-viewport.jpg) | ![](memoria/capturas/web-390-menu.jpg) | ![](memoria/capturas/figma-mobile-menu.png) |

- Botón de 44×44 con `aria-label="Abrir menú"` y `aria-expanded="false"`, que pasan a "Cerrar menú" y `"true"` al abrirlo.
- El panel se anima con `opacity` y `translateY`; cerrado tiene `visibility: hidden`.
- Se cierra al pulsar un enlace, con Escape y al pasar a escritorio. Al redimensionar, `.is-resizing` quita las transiciones para que no parpadee. Sin JavaScript los enlaces se ven apilados.

## 05 · Pantallas

| Figma · Desktop 1440 | Navegador · 1440 |
|---|---|
| ![](memoria/capturas/figma-desktop-1440.png) | ![](memoria/capturas/web-1440-full.jpg) |

En móvil comparo la barra superior y el hero completos, porque la página entera a 390px es muy larga y no se leería.

| Figma · Mobile 390 | Navegador · 390 |
|---|---|
| ![](memoria/capturas/figma-mobile-header.png)<br>![](memoria/capturas/figma-mobile-hero.png) | ![](memoria/capturas/web-390-hero.png) |

## 06 · Arquitectura HTML y Sass

Los parciales se cargan con `@use` desde `main.scss`. La función `rem($px)` pasa los píxeles de Figma a rem, y estos son los mixins:

- `respond-to($bp)`: media queries mobile-first.
- `flex-layout(...)`: flexbox, lo más parecido al Auto Layout.
- `button-variant(...)`: colores de cada botón y su hover.
- `type($name)`: aplica un estilo de texto de Figma entero, con el letter-spacing.

El Bento usa `grid-template-columns: repeat(4, 1fr)` y las tarjetas 01 y 06 ocupan `span 2`.

Para las animaciones al hacer scroll, `js/main.js` usa `IntersectionObserver` y añade `.is-visible` a los elementos con `[data-reveal]` cuando entran en pantalla. En `base/_animations.scss` eso lanza un *fade-up* de 24px con `cubic-bezier(0.16, 1, 0.3, 1)`, y las tarjetas y las cifras entran una detrás de otra (90ms). Con `prefers-reduced-motion: reduce`, sin JS o al imprimir se ve todo directamente.

## 07 · Tabla comparativa Figma ↔ Sass

| # | Elemento | Figma | Sass | ✓ |
|---|---|---|---|---|
| 1 | Botón primario | `color/primary` #111315 | `$color-primary` | ✓ |
| 2 | Hover primario | #2B3036 | `$color-primary-hover` | ✓ |
| 3 | Secundario / números | #0066FF | `$color-secondary` | ✓ |
| 4 | Fondo / tarjetas | #F5F5F7 / #FFFFFF | `$color-bg` / `$color-bg-alt` | ✓ |
| 5 | Texto secundario | #525866 | `$color-text-muted` | ✓ |
| 6 | H1 | Jakarta 800 · 56 · 108 % · −3 % | `type('h1')` | ✓ |
| 7 | H2 / móvil | 40 · 36 · 28 | 2.5 · 2.25 · 1.75rem | ✓ |
| 8 | Cuerpo | Inter 16 · 160 % | `type('body')` | ✓ |
| 9 | Botón | 16/24 · radio 8 · 48 | `rem()` · `$radius-control` | ✓ |
| 10 | Tarjeta Bento | 24 · 16 · borde 8 % | `$space-md` · `$radius-card` · `$border-hairline` | ✓ |
| 11 | Retícula Bento | 4 col · gap 16 | `repeat(4, 1fr)` · `$space-sm` | ✓ |
| 12 | Hero | 625 / 511 | `1.1fr 0.9fr` | ✓ |
| 13 | Input | 48 · #7C828D | `$input-height` · `$color-border-input` | ✓ |
| 14 | Hamburguesa | 44×44 | `$touch-target` | ✓ |
| 15 | Formulario | 600 | `$form-max` | ✓ |
| 16 | Shadow/Raised | Y 24 · blur 48 · 12 % | `$shadow-raised` | ✓ |

## 08 · Tres correcciones visuales

1. **La dirección del footer salía en cursiva:** el navegador pone `font-style: italic` a `<address>` por defecto. Lo arreglé con `address { font-style: normal; }`.
2. **Azul sobre el fondo gris (4.44:1):** no llega a 4.5:1, así que el texto azul pequeño va siempre sobre las tarjetas blancas (4.83:1) y, si hace falta sobre el gris, uso `#0052CC` (5.63:1).
3. **Fuente de los inputs:** los controles de formulario no heredan la fuente del `body`. Lo arreglé con `font: inherit`, `type('body')` y `appearance: none` con un chevron SVG en el select.

## 09 · Fase IV: antes y después

![Antes](memoria/capturas/figma-hero-original.png)
![Después](memoria/capturas/web-1440-hero.jpg)

| Antes | Después |
|---|---|
| Fondo plano, 50/50 | Dos columnas desiguales (1.1fr / 0.9fr) |
| "Tu salud en manos de especialistas" | "Diagnóstico médico de precisión, sin esperas" |
| Un botón | Dos CTA: #111315 y #0066FF |
| Sin promoción | Píldora "Campaña Salud Preventiva · 20% dto. en chequeo integral" |
| Sin datos | Métrica "99,2% satisfacción · Resultados en < 24h" |

## 10 · Compilación y reflexión

```bash
npx sass scss/main.scss css/main.css
```

El diseño lo cambié tres veces durante la práctica, y lo que más me ha servido es tener colores, tipografías y espaciados como variables: cada cambio de estilo se hacía casi entero en las variables de Figma y en `_variables.scss`, y los mixins lo llevaban al resto de componentes sin tocar el HTML.

También he visto que estas webs se ven bien por lo que quitan: una tipografía para títulos, un solo color de acento, bordes finos en vez de sombras fuertes y fotos reales. Y he aprendido a calcular el contraste en vez de fiarme de lo que veo, porque el azul parecía correcto sobre el gris y no lo era.
