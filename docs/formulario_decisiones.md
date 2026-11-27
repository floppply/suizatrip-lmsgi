# Documento de Decisiones Técnicas - Práctica 4.1 (Formulario y Validación)
**Proyecto:** SuizaTrip
**Autora:** Florencia Crespo

## 1. Estructura Semántica y Accesibilidad (WCAG 2.1)
* **Agrupación lógica:** Se dividió el formulario en 4 secciones mediante etiquetas `<fieldset>` con sus correspondientes `<legend>` para facilitar la navegación conceptual a usuarios con lectores de pantalla.
* **Vinculación explícita:** Todos los controles cuentan con etiquetas `<label for="...">` asociadas unívocamente con el `id` del campo.
* **Textos de ayuda (Aria):** Se enlazó cada campo a su texto descriptivo/ayuda mediante el atributo `aria-describedby="[id-help]"` para que los lectores de pantalla anuncien el formato esperado antes de la interacción.

## 2. Tipos de Control y Expresiones Regulares
* **Formatos específicos:** Se utilizó `type="tel"` en combinación con el atributo `pattern="^\+34 [0-9]{3} [0-9]{3} [0-9]{3}$"` para forzar el formato telefónico estándar en España con prefijo explícito.
* **Fechas dinámicas:** Se empleó `type="date"` con el atributo `min` para restringir selecciones incoherentes en tiempo de cliente.

## 3. Estrategia de Validación: Cliente vs. Servidor
* **Validación Cliente (UX):** Proporciona retroalimentación instantánea al usuario mediante la API de validación nativa de HTML5, reduciendo peticiones fallidas al servidor.
* **Validación Servidor (Seguridad):** Se documentó la necesidad de revalidar todos los tipos de datos en el backend, aplicando sanitización contra ataques XSS (Cross-Site Scripting) e inyecciones en la base de datos.

## 4. Reflexión sobre el Entorno de Pruebas (Error HTTP 405)
Durante el desarrollo y ejecución de los casos de prueba válidos en un entorno local estático (Live Server), el envío del formulario mediante `method="post"` hacia la ruta de acción (`/procesar-reserva`) genera de forma controlada un **HTTP ERROR 405 (Method Not Allowed)**. 

Esta respuesta del servidor es el comportamiento esperado. Demuestra que la validación en el cliente (frontend) ha sido superada exitosamente y que la petición de envío seguro de datos se ha disparado. Al carecer de un backend real programado (PHP, Node.js, etc.) que intercepte la petición POST en el entorno de desarrollo, el servidor estático rechaza el método. Esta situación subraya la justificación teórica de la práctica: el HTML5 protege la interfaz (cliente), pero es imprescindible una arquitectura de servidor para recibir, revalidar y procesar la información de forma definitiva.

## 5. Uso Crítico de Inteligencia Artificial
- **Apoyo en redacción y estructuración:** Se utilizó IA como herramienta de soporte para redactar los textos informativos de los servicios extra (con tarifas reales orientativas) y para diseñar la estructura base de la tabla de trazabilidad de los casos de prueba.
- **Rechazo de sugerencias y decisiones de negocio:** Se evaluaron y rechazaron sugerencias genéricas de validación que no encajaban con el proyecto. La restricción de un máximo de 5 días de viaje (`max="5"`) y las adaptaciones de precios diarios se aplicaron de forma autónoma e intencionada para que el código HTML5 reflejara exactamente las reglas de negocio reales de SuizaTrip.