# Decisiones técnicas: Tabla de Presupuestos (Práctica 3.1)

**Decisión técnica significativa sobre el uso de encabezados:**
- **Pregunta:** ¿Debo usar `<th scope="row">` en todas las celdas de una fila o solo en la primera?
- **Respuesta:** Decidí usar `<th scope="row">` EXCLUSIVAMENTE en la primera celda de cada fila (la que indica la "Categoría de gasto": Alojamiento, Comida, etc.). Los valores numéricos son etiquetas `<td>` normales. Para los modos de viaje de la cabecera utilicé `<th scope="col">`.
- **Razón / Justificación:** Si marcara todos los números como `<th>`, crearía confusión semántica. Solo el nombre del gasto identifica la fila. Esta combinación exacta de `scope="col"` y `scope="row"` permite que un lector de pantalla anuncie el contexto completo (ej. "Alojamiento, Aventura, 70") sin necesidad de complicar el código añadiendo atributos `id` o `headers` celda por celda.


# Registro crítico de uso de IA (Gemini/Copilot)

Para esta práctica, utilicé Inteligencia Artificial como consultoría técnica. Le pedí: "Estructura HTML semántica para tabla de presupuestos con encabezados de fila y columna".

- **Sugerencias aceptadas:** Usar `<caption>`, `<thead>`, `<tbody>`, `<tfoot>` y los atributos `scope="col"` y `scope="row"` para la accesibilidad bidireccional.
- **Correcciones y decisiones propias (Rechazadas):**
  1. La IA me sugirió código que incluía estilos CSS (bloque `<style>` e inserción de clases) en un momento donde no se lo había solicitado, ya que la práctica requería centrarnos en la estructura de HTML puro. Tuve que reescribir el código, corregirlo y limpiarlo para mantener la etiqueta con su atributo `border="1"` nativo.
  2. La IA intentó modificar la estructura general de mi encabezado y pie de página al integrar la tabla. Lo rechacé y mantuve mi código original para garantizar la coherencia con mi proyecto SuizaTrip.
- **Verificación final:** Tras realizar las correcciones necesarias por mi cuenta, pasé el código resultante por el W3C HTML Validator comprobando que cumplía al 100% el estándar HTML5 con 0 errores y 0 avisos.
