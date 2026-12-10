# Decisiones Técnicas de Diseño CSS (Prácticas 5.1 y 5.2)

## 1. Sistema de Tokens de Diseño (`:root`) — Práctica 5.1
Se ha implementado una hoja de estilos externa única (`styles.css`) vinculada en las seis vistas del sitio, aplicando `* { box-sizing: border-box; }` para un control predecible del modelo de cajas.

Las variables globales en `:root` se organizan en **4 categorías** (superando el mínimo de 3 exigido), reutilizando cada token al menos 3 veces en la hoja de estilos:
* **Colores:** Paleta editorial inspirada en la identidad visual suiza (`--color-primary: #c82318`, `--color-navy: #1b4974`, `--color-bg: #ffffff`, `--color-surface: #f3f5f8`, `--color-text: #1e293b`), verificada en WebAIM Contrast Checker para cumplir WCAG AA/AAA (`>= 4.5:1`).
* **Espaciado:** Escala modular en múltiplos de `4px` (`0.25rem`, `0.5rem`, `1rem`, `1.5rem`, `2rem`) para márgenes, rellenos y separaciones (`gap`).
* **Tipografía:** Familia tipográfica nativa de sistema (`--font-family-base`), escala relativa en `rem` (`0.875rem` a `1.75rem`) e interlineado accesible (`1.6`).
* **Bordes, sombras y transiciones:** Radios consistentes (`6px`, `10px`, `999px`), sombra sutil (`--shadow-sm`) y transición uniforme (`180ms ease`).

## 2. Matriz de Componentes y Estados (`data-state`) — Práctica 5.2
Se ha optado por gestionar los estados visuales mediante el atributo semántico `data-state` combinado con pseudoclases nativas (`:hover`, `:active`, `:disabled`, `:focus-visible`) para separar la estructura de clases del estado dinámico del componente:

| Componente | Selector base | Estados soportados (`data-state`) | Estilo aplicado |
| :--- | :--- | :--- | :--- |
| **Botón** | `.btn` / `.btn-secondary` | `default`, `hover`, `active`, `disabled` | Fondo rojo suizo (`--color-primary`), oscurecimiento en `hover`/`active`, y superficie neutra (`--color-surface`) con `cursor: not-allowed` en `disabled`. |
| **Tarjeta** | `.card` | `default`, `hover`, `active`, `disabled` | Superficie gris suave (`--color-surface`), realce de borde azul marino (`--color-navy`) en `hover`/`active` y borde discontinuo en `disabled`. |
| **Insignia** | `.badge` | `default`, `hover`, `active`, `disabled` | Píldora redondeada (`999px`) con borde azul marino en `default`, fondo rojo suizo en `active` y texto atenuado en `disabled`. |

## 3. Accesibilidad y Navegación por Teclado
* **Foco visible (`:focus-visible`):** Contorno de `3px solid #133556` con desplazamiento (`outline-offset: 2px`) en todos los enlaces, botones y campos de formulario.
* **Enlace de salto (`.sr-only`):** Oculto visualmente sin afectar al flujo de lectura y visible en la esquina superior izquierda al recibir foco con `Tab`.

## 4. Diseño Fluido Adaptable (`max-width` en porcentaje) y Rejillas Editoriales
* **Contenedores fluidos sin píxeles rígidos:** Tras revisar el comportamiento en pantallas estrechas, se sustituyeron los anchos fijos en píxeles por `width: 100%; max-width: 92%;` en `<main>` y `max-width: 100%;` en los controles de formulario y tablas (acompañado de `overflow-x: auto` en `@media (max-width: 48rem)`), evitando desplazamientos horizontales en móvil.
* **Rejillas adaptables:** Se crearon `.cards-grid` y `.gallery-grid` con `grid-template-columns: repeat(auto-fit, minmax(..., 1fr))` y alineación inferior automática mediante `.card-footer` (`margin-top: auto`) para mantener todos los botones nivelados.