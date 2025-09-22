# Propuesta de Rediseño — El Faro
**Objetivo:** Modernizar la estetica, mejorar la organizacion de secciones, destacar articulos recientes, mantener responsividad y añadir accesos adicionales, top bar de avisos y footer mas grande.  
**Framework UI:** Bootstrap 5.3

---

## Requisitos Funcionales (RF)

- **RF-01 — Portada con destacados y recientes:**  
  Mostrar un articulo destacado grande y junto a el, “otros artículos” mas pequeños en la misma pantalla.  
  - **Criterios de aceptacion:** En viewport ≥992px, se ve 1 tarjeta grande y al menos 3 notas pequeñas; en mobile se ven verticalmente.

- **RF-02 — Grid de articulos recientes:**  
  Listar al menos 3 tarjetas de articulos recientes en la portada.  
  - **Criterios de aceptacion:** Tarjetas responsivas (2 por fila en sm, 3 por fila en lg).

- **RF-03 — Navbar con secciones principales:**  
  Menu superior con Inicio, Deporte y Negocios (pueden añadirse otras se pidiera).  
  - **Criterios de aceptacion:** El item activo se resalta; enlaces funcionales.

- **RF-04 — Accesos adicionales en offcanvas:**  
  Panel lateral con **otras secciones** separado del menu principal.  
  - **Criterios de aceptacion:** En pantallas chicas, el menu se abre con el **toggler** y lista secciones adicionales (ej., Cultura, Tecnologia).

- **RF-05 — Top bar de avisos:**  
  Banda superior para avisos e informacion breve.  
  - **Criterios de aceptacion:** Visible en todas las paginas; contraste adecuado.

- **RF-06 — Footer ampliado:**  
  Footer grande con bloques de enlaces e informacion.  
  - **Criterios de aceptacion:** Al menos 3 columnas en desktop; 1 en mobile.

---

## Requisitos No Funcionales (RNF)

- **RNF-01 — Responsividad (mobile-first):**  
  Diseño fluido y legible en moviles, tablets y desktop.  
  - **Criterios de aceptacion:** Sin desbordes horizontales; tipografia legible; areas de clic comodas.

- **RNF-02 — Framework UI (Bootstrap 5.3):**  
  Uso de Bootstrap 5.3 (CSS y JS bundle).  
  - **Criterios de aceptacion:** CDN correctamente cargado en `<head>` (CSS) y al final de `<body>` (JS bundle).

- **RNF-03 — Accesibilidad basica:**  
  Textos alternativos en imagenes, contraste suficiente, y `aria-label` en controles.  
  - **Criterios de aceptacion:** `alt` en imagenes; toggler con `aria-label`.

- **RNF-04 — Rendimiento razonable:**  
  Carga inicial rapida con contenido estatico.  
  - **Criterios de aceptacion:** Evitar imagenes enormes; optimizar assets locales cuando reemplacen placeholders.

---

## Alcance de esta iteración
- Implementación de: **navbar + offcanvas**, **top bar**, **portada** (destacado + notas pequeñas + grid de recientes) y **footer grande**.  
- Paginas incluidas: `index.html`, `deporte.html`, `negocios.html`.  