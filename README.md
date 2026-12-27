# AireAcondicionado Clima — Landing Page

Landing page responsive de servicios de climatización (instalación, mantención preventiva, carga de gas y reparación de equipos Split y Multisplit), desarrollada con **HTML5 semántico y CSS3 puro** sin dependencias de JavaScript.

## Demo en vivo

- **Sitio web:** `https://ngacitua.github.io/aire-acondicionado-landing/`
- [Vista previa de la landing page](./assets/preview.png)

## Características principales

- **Diseño mobile-first y responsive:** se adapta de forma fluida a móviles, tablets y escritorio mediante CSS Grid, Flexbox y media queries.
- **Menú móvil en CSS puro:** navegación desplegable sin JavaScript usando el patrón de `checkbox` y `<label>`.
- **Accesibilidad básica:** enlace de salto al contenido principal (`skip-link`), etiquetas semánticas, atributos `aria-label` y soporte para `prefers-reduced-motion`.
- **Secciones clave:**
  - *Hero* con tarjeta visual de modo Eco Inverter hecha solo con CSS.
  - Propuesta de valor y detalle de servicios.
  - Tabla comparativa de capacidades recomendada según metros cuadrados (9.000 a 24.000 BTU).
  - Proceso de trabajo en 4 pasos.
  - Banner de cobertura y atención de urgencias.
  - Testimonios y preguntas frecuentes interactivas con `<details>` / `<summary>`.
  - Formulario de cotización con validaciones nativas de HTML5.

## Tecnologías utilizadas

- **HTML5** (semántico, formularios nativos y accesibilidad).
- **CSS3** (variables personalizadas, Grid, Flexbox, animaciones sutiles y diseño adaptable).
- **GitHub Pages** para el despliegue estático.

## Estructura del proyecto

```text
aire-acondicionado-landing/
├── index.html      # Estructura y contenido de la landing page
├── styles.css      # Estilos, variables de color y responsive design
└── README.md       # Documentación del proyecto
