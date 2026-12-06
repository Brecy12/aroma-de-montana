# Aroma de Montaña – Evaluación final

Sitio web adaptable hecho con **HTML, CSS y Bootstrap 5**.

## Archivos

- `index.html`, `nosotros.html`, `contacto.html`, `mapa-del-sitio.html` → páginas
- `css/estilos.css` → mis estilos
- `imagenes/` → logo y fotos

## Qué se usó de Bootstrap

- `navbar`: menú que se vuelve botón (hamburguesa) en el celular
- `container`, `row`, `col-md-6`: columnas que se acomodan al tamaño de la pantalla
- `card`: tarjetas de productos
- `form-control`, `form-select`: formulario

## Las 5 animaciones (en `css/estilos.css`)

1. **aparecer**: el título de cada página aparece desde abajo.
2. **flotar**: el logo de la portada sube y baja.
3. **latido**: el botón "Ver productos" crece y se achica.
4. **girar**: el logo del menú da una vuelta al pasar el mouse.
5. **balanceo**: el precio se mueve al pasar el mouse por la tarjeta.

**Cambios suaves (`transition`):** colores del menú y del pie de página, el botón cambia de color y sube, las tarjetas se elevan.

**Fuentes personalizadas:** *Playfair Display* (títulos) y *Nunito* (texto), de Google Fonts.

## Accesibilidad y usabilidad

- `lang="es"` y `alt` en todas las imágenes
- `label` en cada campo del formulario
- Enlace "Saltar al contenido" (aparece al presionar Tab)
- La página actual se marca en el menú (`aria-current="page"`)
- El mismo menú en todas las páginas y un mapa del sitio

## Cómo publicarlo (GitHub Pages)

1. Crea un repositorio público en <https://github.com>.
2. **Add file → Upload files** y sube todos los archivos de esta carpeta.
3. **Settings → Pages**, elige la rama `main` y guarda.
4. En 1–2 minutos aparece el enlace del sitio publicado.
