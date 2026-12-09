# SuizaTrip - Viajes Sorpresa
**Autora:** Florencia Crespo  
**Módulo:** Lenguajes de Marcas y Sistemas de Gestión de Información (LMSGI)  
**Web publicada (GitHub Pages):** [https://floppply.github.io/suizatrip-lmsgi/](https://floppply.github.io/suizatrip-lmsgi/)

## 1. Descripción del Proyecto y Estructura de Páginas (Temas 2 a 4)
SuizaTrip es una plataforma web desarrollada en HTML5 semántico puro que genera viajes sorpresa por Suiza de entre 1 y 5 días según las preferencias y presupuesto del viajero.

El sitio consta de las siguientes vistas enlazadas entre sí mediante rutas relativas:
* **`index.html`:** Página principal con la presentación del proyecto y acceso directo al ejemplo de itinerario.
* **`modos.html`:** Catálogo comparativo de los cuatro estilos de experiencia (*Mochilero*, *Aventura*, *Fotógrafo* y *Postureta*) mediante tabla accesible y listado descriptivo.
* **`tabla.html`:** Desglose detallado de presupuestos diarios estimados en Francos Suizos (CHF), incluyendo alojamiento, comida, transporte local, actividades y seguro de viaje con totales calculados en `<tfoot>`.
* **`galeria.html`:** Galería multimedia adaptable con `<picture>` y `<source>` (puntos de ruptura en `768px` y `1200px`) y datos estructurados JSON-LD (`@graph` con `CollectionPage` y `Product`).
* **`viaje-detalle.html`:** Ficha semántica de ejemplo de un itinerario sorpresa de 3 días en Lucerna para el Modo Fotógrafo.
* **`formulario.html`:** Formulario accesible para configurar y solicitar un viaje a medida con validaciones nativas HTML5 (fecha de nacimiento con mayoría de edad, patrón telefónico español, código postal y fechas futuras de salida).
* **`styles.css`:** Hoja de estilos externa única con sistema de tokens de diseño en `:root` (colores editoriales suizos, espaciado modular, tipografía y radios) y componentes reutilizables (`.btn`, `.card`, `.badge`) gestionados mediante atributos `data-state` y foco accesible (`:focus-visible`).
* **`docs/`:** Documentación técnica del proyecto, decisiones de diseño CSS (`css_decisiones.md`), casos de prueba, licencias de recursos y registro crítico de uso de IA (`registre_ia.md`).

## 2. Adaptación Técnica para Despliegue en GitHub Pages
GitHub Pages aloja exclusivamente sitios web estáticos y no dispone de backend para procesar peticiones HTTP `POST`. Para evitar el error `405 Method Not Allowed` al enviar el formulario en producción, en `formulario.html` se ha configurado el envío mediante `method="get"` (sin atributo `action` hacia un script de servidor), permitiendo simular la transmisión de parámetros en la URL de forma funcional.

## 3. Justificación Técnica y Accesibilidad
1. **Tablas accesibles (`modos.html` y `tabla.html`):** Implementadas con `<caption>`, `<thead>`, `<tbody>`, `<tfoot>` y celdas de encabezado `<th>` con `scope="col"` y `scope="row"`, aplicando `border="1"` para mantener la legibilidad sin hojas de estilo CSS.
2. **Entidad central semántica (`viaje-detalle.html`):** Maquetada con `<article>`, secciones `<section>` y jerarquía de encabezados coherente, acompañada de `<figure>` y `<figcaption>`.
3. **Metadatos y SEO:** Todas las páginas incluyen `<meta name="description">`, `<meta name="author">` y etiquetas Open Graph (`og:title`, `og:description`).
4. **Navegación accesible:** Enlaces de salto al contenido principal (`#contenido-principal`), regreso al inicio (`#arriba`) y menú `<nav>` homogéneo en todas las páginas con `aria-current="page"`.

## 4. Registro de uso de Inteligencia Artificial
* **Asistencia en maquetación y auditoría:** Se emplearon herramientas de IA para revisar la semántica HTML5, verificar reglas de accesibilidad WCAG y auditar rutas antes del despliegue.
* **Control manual:** Todo el código fue revisado y validado manualmente en el validador del W3C y Schema.org, manteniendo HTML5 puro sin estilos CSS externos.