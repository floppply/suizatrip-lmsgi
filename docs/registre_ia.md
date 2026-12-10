# Registro de Uso Crítico de Inteligencia Artificial (Prácticas 5.1 y 5.2)

**Proyecto:** SuizaTrip  
**Autora:** Florencia Crespo  
**Herramienta utilizada:** GitHub Copilot (VS Code)

---

## Interacción 1: Integración de `styles.css` y atributos `data-state`

* **Prompt utilizado:**
  > `@workspace Necesito integrar la hoja de estilos externa styles.css (que ya está creada en la raíz del proyecto) en mis 6 páginas HTML (index.html, modos.html, tabla.html, galeria.html, viaje-detalle.html y formulario.html) cumpliendo los requisitos de las prácticas 5.1 y 5.2 sin romper la validación W3C ni la accesibilidad actual...` (vinculación `<link>`, recuperación de `class="sr-only"`, eliminación de `border="1"` en tablas y aplicación de `.card`, `.badge` y `.btn` con `data-state`).
* **Propuesta de la IA:** Copilot modificó las 6 vistas HTML en bloque y lanzó dos scripts de verificación en PowerShell para comprobar el recuento de tarjetas, insignias y botones en cada archivo.
* **Supervisión y verificación manual:**
  * Revisé las diferencias (`diff`) en cada archivo antes de pulsar **Keep** para confirmar que no alteraba los textos, metadatos JSON-LD, textos alternativos (`alt`) ni los totales corregidos en `tabla.html` (`85`, `205`, `290`, `555`).
  * Comprobé manualmente en el navegador la navegación con teclado (`Tab` y contorno `:focus-visible`) y el cambio de estados `data-state` en DevTools.

---

## Interacción 2: Inserción del logotipo vectorial SVG de la cruz suiza

* **Prompt utilizado:**
  > `@workspace Actualiza el bloque de marca en el <header> de mis 6 archivos HTML para incluir el isotipo SVG de la cruz suiza (cuadrado redondeado rojo #D9271C con cruz blanca #FFFFFF) justo a la izquierda de SuizaTrip, manteniendo intacto todo el resto del código y la validez W3C HTML5.`
* **Propuesta de la IA:** Sustituyó el bloque `<p><strong>SuizaTrip</strong></p>` en las 6 páginas por `<p class="brand">` con el gráfico `<svg>` inline y `aria-hidden="true"`.
* **Supervisión y verificación manual:**
  * Verifiqué que el SVG inline evita dependencias externas en `img/`, mantiene el texto accesible de marca (`SuizaTrip`) sin duplicarlo para lectores de pantalla y valida con 0 errores en el W3C Markup Validator.

---

## Criterio Propio y Ajustes Manuales sobre la Propuesta Inicial

* **Rediseño manual de la paleta cromática:** La primera propuesta de estilos generada por IA utilizaba un fondo gris azulado genérico (`#f1f5f9`) con predominio de azul (`#0f4c81`) y sombras flotantes muy marcadas. La descarté y redefiní manualmente los tokens en `:root` inspirándome en la identidad editorial de mi presentación sobre Suiza: lienzo blanco limpio (`#ffffff`), superficies neutras suaves (`#f3f5f8`), protagonismo del rojo suizo (`#c82318`) y azul marino alpino (`#1b4974`), verificando todos los contrastes en WebAIM (`>= 4.5:1`).

## Interacción 3: Maquetación fluida en porcentaje y rejillas editoriales en todas las vistas

* **Prompt utilizado:**
  > `@workspace Aplica las nuevas clases de maquetación editorial ya definidas en styles.css (.page-header, .gallery-grid, .cards-grid, .kpi-value, .card-footer y .form-actions) en galeria.html, viaje-detalle.html, tabla.html y formulario.html, manteniendo intactos todos los textos, atributos alt, metadatos JSON-LD, valores numéricos y atributos data-state existentes.`
* **Supervisión y criterio propio:**
  * Detecté manualmente que los `max-width` iniciales en píxeles (`1080px` y `480px`) limitaban la fluidez en móvil y los reescribí en porcentajes (`max-width: 92%` y `100%`).
  * Rediseñé manualmente `index.html` y `modos.html` para eliminar viñetas sueltas (`<ul>`) y botones descolocados dentro de párrafos, delegando en Copilot únicamente la extensión homogénea de esas clases estructurales al resto de vistas y verificando el resultado en vista móvil (`Ctrl + Shift + M`) y W3C.