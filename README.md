# HealthCare+

Práctica "De Figma a Sass" de Diseño de Interfaces Web (DAW).

- **Temática (letra R):** HealthCare · centro médico

HealthCare+ es la landing page de un centro médico privado inventado. Primero hice el diseño en Figma (Design System y pantallas de escritorio y móvil) y después lo pasé a HTML y Sass. La página tiene cabecera con menú hamburguesa en móvil, un hero con la campaña de salud preventiva, las especialidades en un grid tipo Bento, una sección sobre el centro, un formulario para pedir cita y el footer. Las fotos son de Unsplash y están guardadas en `assets/img/`.

## Figma

https://www.figma.com/design/FRCb8c1HCi0UN8sPNcHg4L/Practica-Figma-a-Sass---HealthCare

## Estructura

```
index.html
assets/img/        logo, favicon y fotos
css/main.css       CSS compilado (no se edita a mano)
js/main.js         menú móvil y animaciones al hacer scroll
scss/
  main.scss        solo hace @use de los parciales
  abstracts/       _variables.scss, _mixins.scss
  base/            _reset.scss, _animations.scss
  components/      _buttons.scss, _cards.scss, _forms.scss
  layout/          _header.scss, _hero.scss, _sections.scss, _footer.scss
  memoria/         memoria.scss (estilos de la memoria)
memoria/           memoria.css y capturas
Memoria_De_Figma_a_Sass_HealthCare.pdf / .html / .md
```

## Compilar Sass

```bash
npx sass scss/main.scss css/main.css
```

Para ir compilando mientras se trabaja:

```bash
npx sass --watch scss/main.scss:css/main.css
```

Los estilos de la memoria se compilan aparte:

```bash
npx sass scss/memoria/memoria.scss memoria/memoria.css --no-source-map
```
