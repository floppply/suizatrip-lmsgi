# Documento de Decisiones Técnicas - Práctica 3.2 (Galería)
**Proyecto:** SuizaTrip
**Autora:** Florencia Crespo

## 1. Multimedia Adaptable (Responsive)
* **Requisito:** Publicar recursos multimedia adaptables a diferentes dispositivos.
* **Decisión:** Utilizar la etiqueta semántica `<picture>` con múltiples `<source>` (breakpoints en 768px y 1200px) en lugar de una única `<img>` redimensionada por CSS.
* **Razón:** Esto permite que el navegador decida de forma nativa descargar solo el archivo estrictamente necesario (`480w`, `768w` o `1920w`). Se mejora drásticamente el rendimiento web (WPO) y se ahorran datos en dispositivos móviles. Además, apliqué el atributo `width="100%"` nativo a las etiquetas `<img>` de respaldo para garantizar un encuadre fluido en pantallas pequeñas sin necesidad de CSS externo.

## 2. Metadatos Estructurados (JSON-LD)
* **Requisito:** Metadatos estructurados acordes al contenido real de la página.
* **Decisión:** Implementar un bloque JSON-LD avanzado utilizando la estructura `@graph` para combinar los esquemas `CollectionPage` y `Product`.
* **Razón:** La plantilla de la práctica sugería cambiar de `Article` a `Product`. Sin embargo, dado que *SuizaTrip* funciona visualmente como una galería pero su objetivo final es ofrecer un servicio de generación de viajes, decidí utilizar `@graph`. De este modo, mantengo `CollectionPage` para describir correctamente la página web que agrupa las fotos, y añado `Product` (conectado mediante `mainEntity`) para definir el servicio comercial de viajes aleatorios. Esta es la representación semántica más fiel al proyecto.

## 3. Accesibilidad y Textos Alternativos
* **Requisito:** Imágenes con alternativas accesibles.
* **Decisión:** Redactar atributos `alt` descriptivos y contextuales para cada imagen, en lugar de usar descripciones genéricas.
* **Razón:** Si falla la carga de la imagen o el usuario utiliza un lector de pantalla, el texto debe aportar valor. Por ejemplo, en lugar de "Berna", el `alt` describe "Vista panorámica de Berna, capital de Suiza, con su arquitectura medieval y el río Aar".

## 4. Reflexión sobre el uso de IA
* **Consulta realizada:** Utilicé herramientas de IA (ChatGPT/Gemini) para resolver problemas de sintaxis en el JSON-LD (errores de comas finales y formato de comillas) y consultar cómo relacionar dos esquemas distintos en una misma página.
* **Sugerencias aceptadas:** Acepté la sugerencia de utilizar la estructura `@graph` para unificar `CollectionPage` y `Product` dentro del mismo bloque `<script>`, ya que lo consideré una solución semánticamente superior. También integré la propiedad obligatoria `license` apuntando a Creative Commons.
* **Sugerencias rechazadas:** Inicialmente se me sugirió utilizar el tipo `Article` para describir la galería. Lo rechacé porque la naturaleza de mi proyecto no es un blog editorial, sino un catálogo de destinos y un servicio comercial, por lo que `CollectionPage` y `Product` eran opciones mucho más acertadas.