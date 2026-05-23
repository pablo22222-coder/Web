# Versión móvil — Pablo Verdú Mira

Adaptación profesional a móvil del sitio "Automatizo tu empresa con IA",
manteniendo tipografía, colores e identidad del diseño desktop/tablet.

## Archivo entregable

- [`mobile-version.html`](./mobile-version.html) — HTML + CSS + JS listo
  para pegar en Elementor sobre WordPress (header y footer los gestiona Astra,
  por lo que no se han diseñado aquí).

## Secciones incluidas (en orden)

1. **Hero** — sin la escena 3D (eliminada por petición). Sustituida por
   un badge con pulse, halo de color y patrón de puntos sutil. Animación
   fade-up escalonada en headline, párrafo y botones.
2. **Marquee de herramientas** — carrusel infinito de derecha a izquierda
   con: Google Sheets, Airtable, OpenAI, Notion, Make, n8n, Anthropic, Zapier.
   Se pausa fuera de pantalla y respeta `prefers-reduced-motion`.
3. **El Problema** — stats con contadores animados (73%, €3.800, 1 de 5),
   miedos en pills ámbar y bloque tranquilizador.
4. **CTA "Llevas meses perdiendo dinero"** — card con shimmer en el botón,
   prueba social, fricción cero y testimonios apilados.
5. **La Solución** — 3 pasos (Análisis · Sistema · Soporte), pills de
   garantía y CTA final con glass effect.
6. **Pricing** — Card principal (Desde 500€) + add-on mantenimiento (97€/mes).

## Cómo integrarlo en Elementor

Para cada sección de tu web actual:

1. Duplica la sección de escritorio y márcala como **ocultar en móvil**
   (pestaña Avanzado → Responsive).
2. Añade una sección nueva en blanco con un widget **HTML**.
3. Pega el bloque correspondiente del archivo (cada sección va delimitada
   por comentarios "INICIO" / "FIN" claros).
4. Marca esa sección nueva como **ocultar en escritorio** y **ocultar en tablet**.

El bloque de variables CSS y el `<script>` global están incluidos al
principio y al final del archivo. Si prefieres, mete el `<script>` final
una sola vez en *Configuración del sitio → Custom Code → Body End*.

## Notas técnicas

- Todas las clases llevan el prefijo `mv-` para no chocar con tu CSS actual.
- Animaciones gestionadas con `IntersectionObserver` (no se ejecutan en
  bucle ni dejan elementos "a medias" al hacer scroll rápido).
- Imágenes/iconos servidos desde los CDN oficiales de cada herramienta.
- Sin dependencias externas más allá de Google Fonts (Inter + Playfair).
