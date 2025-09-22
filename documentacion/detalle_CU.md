## [ID] — [Nombre]
**Actor principal:**  
**Precondiciones:**  
**Flujo principal:**  
1.  
2.  
3.  
**Flujos alternos:**  
A1)  
**Postcondiciones:**  
**Reglas/Notas:**

---

## UC-01 — Ver articulos recientes
**Actor principal:** Lector  
**Precondiciones:** Portada cargada correctamente.  
**Flujo principal:**  
1. El sistema muestra el bloque “Lo más reciente”: un artículo destacado y notas pequeñas en la misma pantalla.  
2. El lector identifica el destacado y revisa titular y bajada.  
**Flujos alternos:**  
A1) Si no hay articulos recientes, mostrar mensaje y placeholders (tarjetas vacias).  
**Postcondiciones:** Lista de articulos recientes visible; navegacion al detalle disponible.  
**Reglas/Notas:** En desktop se muestran al menos 3 notas pequeñas; en mobile se apilan.

---

## UC-02 — Navegar por secciones (navbar)
**Actor principal:** Lector  
**Precondiciones:** Navbar visible.  
**Flujo principal:**  
1. El lector hace clic en una seccion del menu (Inicio/Deporte/Negocios).  
2. El sistema carga la seccion y lista sus articulos.  
3. El lector puede abrir cualquiera de los articulos listados.  
**Flujos alternos:**  
A1) Si una seccion no tiene contenido, mostrar aviso y sugerir secciones con articulos.  
**Postcondiciones:** Seccion seleccionada cargada correctamente.  
**Reglas/Notas:** Mantener activo el item de la seccion en la navbar.

---

## UC-03 — Acceder a secciones extra (offcanvas)
**Actor principal:** Lector  
**Precondiciones:** El boton toggler/offcanvas está visible y funcional.  
**Flujo principal:**  
1. El lector pulsa el toggler (hamburguesa) en móvil o abre el panel lateral.  
2. Elige una seccion principal.  
3. El sistema navega a esa seccion.  
**Flujos alternos:**  
A1) Si el offcanvas no carga, ofrecer enlaces equivalentes en el footer(en contruccion si lo pidiesen). 
**Postcondiciones:** Seccion extra abierta.  
**Reglas/Notas:** Usar `aria-label` en el toggler para accesibilidad.

---

## UC-04 — Ver avisos (top bar)
**Actor principal:** Lector  
**Precondiciones:** Top bar de avisos visible.  
**Flujo principal:**  
1. El sistema muestra la banda superior con un mensaje o aviso informativo.  
2. El lector visualiza el aviso.  
3. El lector continua navegando por el sitio.  
**Flujos alternos:**  
A1) Si no hay avisos, ocultar la banda o mostrar un mensaje generico.  
**Postcondiciones:** El aviso es visible (si existe) y no interfiere con la navegacion.  
**Reglas/Notas:** Mantener contraste y legibilidad, el contenido del aviso debe ser breve.