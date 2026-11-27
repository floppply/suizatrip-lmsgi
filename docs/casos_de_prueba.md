# Tabla de Trazabilidad y Casos de Prueba - Formulario SuizaTrip
**Proyecto:** SuizaTrip  
**Módulo:** Lenguajes de Marcas  
**Autora:** Florencia Crespo  

---

## 1. Tabla de Trazabilidad (Requisito → Atributo → Caso de Prueba)

| Requisito de Negocio | Atributo HTML5 Aplicado | Caso de Prueba Asociado | Validación Servidor (Backend) |
| :--- | :--- | :--- | :--- |
| **Identificación:** Nombre completo real de al menos 3 caracteres. | `required minlength="3" maxlength="60"` | **CP-01** (válido) / **CP-02** (mínimo) | `trim()`, verificación `strlen() >= 3` y sanitización contra XSS. |
| **Contacto:** Correo electrónico con estructura estándar. | `type="email" required` | **CP-03** (email inválido) | `filter_var(EMAIL)` o validación con Regex RFC 5322. |
| **Formato Telefónico:** Teléfono español con prefijo `+34`. | `type="tel" pattern="^\+34 [0-9]{3} [0-9]{3} [0-9]{3}$"` | **CP-04** (teléfono inválido) | Comprobación por expresión regular en backend. |
| **Fecha de Salida:** Selección de fecha futura obligatoria. | `type="date" min="2026-11-10" required` | **CP-01** / **CP-02** | Comparación lógica `$fecha_salida >= fecha_actual()`. |
| **Duración del Viaje:** Estancia limitada a un máximo de 5 días. | `type="number" min="1" max="5" required` | **CP-06** (exceso de días) | Control numérico `intval()` y filtro `1 <= $dias <= 5`. |
| **Modo de Viaje:** Selección de una de las 4 categorías. | `required` en `<select>` (opción default `disabled`) | **CP-01** / **CP-02** | Validación contra lista blanca (`postureta`, `mochilero`, etc.). |
| **Presupuesto:** Selección de un nivel económico. | `required` en grupo de `type="radio"` | **CP-01** / **CP-02** | Verificación de parámetro enumerado en la petición POST. |
| **Aceptación Legal:** Consentimiento obligatorio de privacidad. | `required` en `<input type="checkbox">` | **CP-05** (términos no marcados) | Verificación de presencia del parámetro `terminos` en el servidor. |

---

## 2. Ejecución de Casos de Prueba (Validación Frontend)

### CP-01: Envío Completo Válido (Con servicios opcionales)
* **Objetivo:** Comprobar que el formulario procesa el envío cuando se rellenan todos los campos obligatorios y opcionales con valores válidos.
* **Datos de entrada:**
  * Nombre: `Florencia Crespo`
  * Email: `florencia@ejemplo.com`
  * Teléfono: `+34 612 345 678`
  * Fecha: `2026-12-01`
  * Duración: `4` días
  * Modo: `Modo Fotógrafo`
  * Presupuesto: `Estándar`
  * Extras: `Swiss Travel Pass` y `Seguro médico` marcados
  * Términos: `Marcado`
* **Resultado esperado:** El navegador valida correctamente todos los tipos y patrones. Dispara la petición POST y genera un **HTTP ERROR 405 (Method Not Allowed)** en el entorno estático Live Server por falta de backend.
* **Resultado real:**APROBADO.

---

### CP-02: Envío Mínimo Válido (Solo campos obligatorios)
* **Objetivo:** Comprobar que el formulario permite enviarse sin seleccionar servicios opcionales ni comentarios.
* **Datos de entrada:** Campos con asterisco (*) cumplimentados; extras desmarcados y comentarios vacíos.
* **Resultado esperado:** El navegador permite el envío y se dispara el Error 405 en el servidor estático.
* **Resultado real:**APROBADO.

---

### CP-03: Inválido - Correo electrónico sin formato `@`
* **Objetivo:** Verificar que el tipo `type="email"` bloquea direcciones mal construidas.
* **Datos de entrada:** Email = `florencia.com`
* **Resultado esperado:** El navegador detiene el envío, resalta el campo en rojo y muestra la alerta nativa: *"Incluye un signo @ en la dirección de correo"*. No se genera petición al servidor.
* **Resultado real:**APROBADO.

---

### CP-04: Inválido - Teléfono sin formato o prefijo `+34`
* **Objetivo:** Validar que la expresión regular (`pattern`) rechaza números que no sigan el formato español.
* **Datos de entrada:** Teléfono = `612345678`
* **Resultado esperado:** El navegador bloquea el envío y avisa de que el valor debe coincidir con el formato solicitado (`+34 666 777 888`).
* **Resultado real:**APROBADO.

---

### CP-05: Inválido - Política de privacidad no aceptada
* **Objetivo:** Confirmar que el atributo `required` en la casilla de confirmación impide procesar solicitudes sin consentimiento.
* **Datos de entrada:** Todos los datos correctos, pero la casilla de términos se deja desmarcada.
* **Resultado esperado:** El navegador enfoca automáticamente el checkbox de términos y muestra el aviso: *"Completa este campo"*.
* **Resultado real:**APROBADO.

---

### CP-06: Inválido - Exceso de días de viaje (> 5 días)
* **Objetivo:** Verificar la restricción de límite de estancia configurada en el atributo `max="5"`.
* **Datos de entrada:** Duración = `6`
* **Resultado esperado:** El navegador bloquea el envío y muestra la alerta: *"El valor debe ser menor o igual a 5"*.
* **Resultado real:**APROBADO.