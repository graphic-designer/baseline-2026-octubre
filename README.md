# Autenticación con CSS Baseline 2026

Este repositorio contiene un componente BASE de entrada de datos (Input) para formularios de autenticación desarrollado con las últimas especificaciones de **CSS moderno (Baseline 2026)**. El objetivo principal es demostrar interacciones dinámicas y accesibles sin depender de JavaScript.

# Autenticación con CSS Baseline 2026 — BASE GENERAL

Componente de entrada de datos (`<input>`) para formularios de autenticación desarrollado con las últimas especificaciones de CSS moderno (**Baseline 2026**) y auditado bajo criterios **WCAG 2.2 AA/AAA** y el **Árbol de Accesibilidad (AOM)**.

Premisa de arquitectura: **cero JavaScript, cero `<div>`, cero `px` y cero `!important`.**

## Características principales

* **Arquitectura CSS Limpia (`@layer`):** Organización mediante capas de cascada (`motor`, `base`, `componentes`) sin conflictos de especificidad.
* **Encapsulación Nativa (`@scope`):** Aislamiento de estilos en `.control-formulario` sin dependencias ni metodologías pesadas.
* **Color y Contraste (`oklch()` + `light-dark()` — WCAG 1.4.11):** Soporte nativo claro/oscuro calibrado para garantizar contraste mínimo `3:1` en los límites del campo de formulario.
* **Soporte de Alto Contraste (`forced-colors` — WCAG 2.4.7):** Uso de `outline: 0.125rem solid transparent` con `:focus-visible` para preservar el anillo de foco en *Windows High Contrast Mode*.
* **Semántica y AOM (`WCAG 1.3.1`, `1.3.5`, `3.3.2`):** `<label>` fijo para el *Accessible Name*, instrucción persistente en `<p>` vinculada mediante `aria-describedby` para el *Accessible Description*, validación nativa HTML5 (`required` + `pattern` + `:user-invalid` / `:user-valid`) y `autocomplete="username"`.
* **Tipografía y Espaciado Fluidos (`clamp()` + `rem` / `dvw` / `dvh`):** Escalado continuo adaptado al usuario sin `px` ni saturación de *media queries*.

## Tecnologías utilizadas

* HTML5 semántico nativo
* CSS Moderno (`@layer`, `@scope`, `light-dark()`, `oklch()`, `:has()`, `:user-invalid`, `:user-valid`, `clamp()`)
* WAI-ARIA / WCAG 2.2
