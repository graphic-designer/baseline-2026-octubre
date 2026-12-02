# Autenticación con CSS Baseline 2026

Este repositorio contiene un componente BASE de entrada de datos (Input) para formularios de autenticación desarrollado con las últimas especificaciones de **CSS moderno (Baseline 2026)**. El objetivo principal es demostrar interacciones dinámicas y accesibles sin depender de JavaScript.

---

## Características principales

*   **Arquitectura CSS Limpia:** Organización avanzada mediante capas de cascada (`@layer`) divididas en `motor`, `base` y `componentes`.
*   **Encapsulación Nativa:** Uso de `@scope` para aislar los estilos del componente `.control-formulario` de forma segura.
*   **Modo Claro/Oscuro Nativo:** Implementación de la función `light-dark()` con el espacio de color `oklch()` para un soporte adaptativo del esquema de color del sistema.
*   **Validación de Formulario Nativa:** Control de estados visuales dinámicos (`:focus`, `:user-invalid` y `:user-valid`) usando selectores avanzados como `:has()`.
*   **Accesibilidad (A11y):** Inclusión de una clase `.sr-only` para lectores de pantalla, manteniendo una experiencia totalmente accesible.
*   **Tipografía Fluida y Escalable:** Uso de la función `clamp()` para calcular tamaños de fuente dinámicos y adaptables a cualquier resolución de pantalla (responsive sin *media queries*).


---

## Tecnologías utilizadas

*   HTML5
*   CSS Moderno (Baseline 2026)
    *   Cascading Layers (`@layer`)
    *   Scoped CSS (`@scope`)
    *   Función `light-dark()`
    *   Espacio de color `oklch()`
    *   Selector relacional `:has()`
    *   Pseudoclases `:user-invalid` y `:user-valid`
    *   Función de tipografía dinámica (`clamp()`)
      
## BASE GENERAL — CSS Baseline 2026 + Accesibilidad (WCAG 2.2 / AOM)

Evolución del componente base de autenticación combinando estándares CSS modernos con auditoría estricta del **Árbol de Accesibilidad (AOM)**, manteniendo **cero JavaScript, cero `<div>`, cero `px` y cero `!important`**.

### Decisiones de arquitectura y accesibilidad
* **Cascada y encapsulación:** `@layer` (`motor`, `base`, `componentes`) y `@scope` para aislar estilos sin especificidad forzada.
* **Color y contraste (`WCAG 1.4.11`):** Espacio de color `oklch()` con `light-dark()` calibrado para garantizar contraste mínimo `3:1` en límites de controles de formulario.
* **Soporte de Alto Contraste (`WCAG 2.4.7`):** Uso de `outline: 0.125rem solid transparent` con `:focus-visible` para preservar el indicador de foco en Windows High Contrast Mode (`forced-colors: active`).
* **Semántica y AOM (`WCAG 1.3.1`, `1.3.5`, `3.3.2`):** `<label>` fijo para el *Accessible Name*, instrucción persistente en `<p>` vinculada vía `aria-describedby` para el *Accessible Description*, validación nativa HTML5 (`required` + `pattern`) y `autocomplete="username"`.
