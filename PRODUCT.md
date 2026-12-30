# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Recruiters técnicos, tech leads y hiring managers que llegan desde LinkedIn, GitHub o un link compartido, en notebook o en mobile, comparando decenas de portfolios con menos de dos minutos para cada uno. Su trabajo es decidir si Santiago merece una entrevista.

## Product Purpose

Portfolio profesional de Santiago Martínez, desarrollador full-stack y de interfaces, radicado en Mallorca. Existe para conseguir entrevistas: mostrar trabajo real con links vivos, fechas, rol y stack, y dejar el CV y el contacto a un clic. El éxito es un mensaje de un recruiter pidiendo una llamada.

## Positioning

Un desarrollador que también diseña. Los proyectos que muestra son productos reales de clientes (el sitio de un centro de entrenamiento en Marratxí, una herramienta documental para Atalis Funding), no ejercicios de curso. Lo que un portfolio vecino no puede copiar es la combinación de oficio de interfaz y entrega full-stack en producción.

## Operating Context

El visitante llega desde LinkedIn, GitHub o un link enviado por un recruiter. Evalúa en desktop y en mobile, muchas veces con varias pestañas abiertas. Busca nivel real, stack, trabajo verificable, ubicación e idioma, y una vía de contacto sin fricción. El sitio es de una sola página, en español, con CV descargable en PDF.

## Capabilities and Constraints

Contenido confirmado y existente: 8 proyectos (Reglas de balonmano, Ressò, Docmark, TMDB, scraper TV3/SX3, clon de Spotify, PokeDuel, Palmimax), 4 experiencias (Pixind, Freelance, Atalis Funding, Wozzo), CV en PDF, LinkedIn y GitHub. Sitio estático prerenderizado con Preact + Vite + Tailwind. El contenido está en español. El nombre profesional es "Santiago Martínez"; "Santi" no se usa en el título. Estado confirmado: disponible para entrevistas y proyectos.

## Brand Commitments

Nombre: Santiago Martínez / SmartinezDev. Voz actual: directa, breve, con un toque de humor ("Keep it simple"). El retrato en blanco y negro es un activo existente. Fechas, roles, stacks y links de proyectos son factuales y no se inventan.

## Evidence on Hand

Capturas de los 8 proyectos en `src/assets/img/projects/` (la de Docmark es un placeholder que no representa el producto). Logos de empresas en `src/assets/img/companies/` (Pixind a 32×32). Retrato en `src/assets/img/linkedinPic.webp`. CV en `public/documents/cv_santiago_martinez.pdf`. Tarjeta social en `public/img/og-card.png`, generada desde `design/og-card.html`. Perfiles: `github.com/santimb96` y `linkedin.com/in/santi-martinez-bota`. Proyectos con sitio vivo: Reglas de balonmano, Ressò, TMDB, clon de Spotify y Palmimax. No hay testimonios, métricas de negocio ni casos de estudio escritos, y no deben fabricarse.

## Product Principles

1. La obra va primero: el trabajo se ve antes que la cronología.
2. Evidencia sobre adjetivos: links vivos, fechas, rol y stack; nada que no sea verificable.
3. Un recruiter decide en segundos: quién, qué nivel, dónde y cómo contactar sin hacer scroll.
4. El sitio es la prueba de oficio: si afirma diseño de interfaces, el diseño del sitio lo demuestra.
5. Sin fricción: CV y contacto a un clic, también en mobile.

## Accessibility & Inclusion

Estándar objetivo WCAG 2.2 AA: contraste mínimo 4.5:1 en texto, foco visible, navegación completa por teclado, targets de al menos 24×24 CSS px y respeto a `prefers-reduced-motion`.
