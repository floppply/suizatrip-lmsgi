# Memoria del Proyecto: SuizaTrip
**Módulo:** Lenguajes de Marcas y Sistemas de Gestión de Información
**Autora:** Florencia Crespo
**Curso:** 2026-2027

## 1. Descripción y Objetivos del Proyecto
**SuizaTrip** es una plataforma web de temática turística cuyo objetivo principal es ofrecer un generador de viajes personalizados a Suiza. En lugar de ser una agencia de viajes tradicional, el proyecto funciona mediante un sistema de propuestas (aleatorias o filtradas) que adaptan el destino al modo de viaje del usuario y a su presupuesto.

Los objetivos principales de la plataforma son:
* Facilitar el descubrimiento de destinos suizos menos conocidos.
* Clasificar las experiencias turísticas en cuatro categorías claras: Modo Postureta, Modo Mochilero, Modo Aventura y Modo Fotógrafo.
* Ofrecer una interfaz intuitiva, accesible y totalmente responsiva.

## 2. Público Objetivo
El proyecto está dirigido a un espectro amplio de viajeros:
* Jóvenes y estudiantes con presupuesto ajustado (Mochileros).
* Amantes del deporte extremo y la naturaleza (Aventureros).
* Viajeros que buscan lujo, exclusividad y popularidad (Posturetas).
* Creadores de contenido y amantes de la estética paisajística (Fotógrafos).

## 3. Estructura de Navegación
Actualmente, el sitio web cuenta con la siguiente estructura de páginas interconectadas:
1. **Inicio (`index.html`):** Presentación del servicio y acceso al generador.
2. **Modos de Viaje (`modos.html`):** Explicación detallada de las cuatro categorías de viaje.
3. **Presupuestos (`tabla.html`):** Tabla de datos complejos (Práctica 3.1) que relaciona destinos, meses y presupuestos estimados.
4. **Galería (`galeria.html`):** Colección multimedia (Práctica 3.2) que permite visualizar los destinos disponibles.

## 4. Características Técnicas Implementadas
Hasta la fase actual de desarrollo (Práctica 3.2), el proyecto cumple con los siguientes estándares técnicos:

* **HTML5 Semántico:** Uso riguroso de etiquetas estructurales (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`) para dar significado al contenido.
* **Accesibilidad (a11y):** Implementación de enlaces de salto al contenido principal, etiquetas `aria-current="page"` para la navegación, y atributos `alt` detallados en todos los recursos gráficos.
* **Diseño Responsivo Nativo (Imágenes adaptables):** Uso del elemento `<picture>` con diferentes etiquetas `<source>` que detectan el ancho de la pantalla (`min-width`) y cargan imágenes optimizadas (480px, 768px y 1920px) para ahorrar ancho de banda.
* **Metadatos y SEO (JSON-LD):** Integración de marcado de datos estructurados basado en Schema.org. Se ha implementado un sistema avanzado con `@graph` para definir simultáneamente la página como una colección (`CollectionPage`) y el servicio turístico como un producto (`Product`).

## 5. Estructura de Archivos
La organización del directorio de trabajo sigue buenas prácticas de separación de recursos:

```text
/suizatrip/
├── index.html
├── modos.html
├── tabla.html
├── galeria.html
├── /img/                  # Imágenes optimizadas en tres resoluciones (-480w, -768w, -1920w)
├── /docs/                 # Documentación técnica
│   ├── proyecto.md        # Memoria del proyecto
│   ├── galeria_decisiones.md
│   └── licencias_recursos.md
└── /evidencias/           # Capturas de las validaciones y pruebas técnicas