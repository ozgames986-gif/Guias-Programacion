# Introducción a React

## ¿Qué es React?
React es una **librería de JavaScript** desarrollada por Meta (Facebook) para construir **interfaces de usuario (UI)** de forma eficiente y declarativa.

Se considera una *librería* y no un *framework* porque:
- Solo se enfoca en la **capa de vista** de la aplicación.
- No impone una estructura completa del proyecto.
- No incluye por defecto:
  - Enrutamiento (routing)
  - Manejo de estado global
  - Comunicación HTTP

Estas funcionalidades suelen integrarse mediante librerías externas como **React Router**, **Redux**, **Zustand**, **Axios**, entre otras.

---

## El Virtual DOM
El **Virtual DOM** es una representación ligera del DOM real que React mantiene en memoria.

### ¿Cómo funciona?
1. El estado o las props de un componente cambian.
2. React genera un nuevo Virtual DOM.
3. React compara el Virtual DOM anterior con el nuevo (proceso llamado *diffing*).
4. Solo se actualizan en el DOM real los **nodos que realmente cambiaron**.

### Ventajas
- Reduce manipulaciones costosas del DOM real.
- Mejora el rendimiento de la aplicación.
- Permite interfaces más fluidas y eficientes.

---

## JSX y TSX
**JSX** (JavaScript XML) y **TSX** (TypeScript XML) son extensiones de sintaxis que permiten escribir código similar a HTML dentro de JavaScript o TypeScript.

### Características
- No son HTML real, sino azúcar sintáctica.
- Se transforman en llamadas a `React.createElement()`.
- No son obligatorias, pero son altamente recomendadas.

### Beneficios
- Código más legible.
- Facilita el mantenimiento.
- Hace más intuitiva la construcción de interfaces.

---

## Componentes en React
Un **componente** es una unidad reutilizable de la interfaz de usuario.

### Tipos de componentes
- **Componentes funcionales** (los más usados actualmente).
- **Componentes de clase** (menos comunes, legado).

### Características de los componentes
- Son reutilizables.
- Pueden recibir datos mediante **props**.
- Pueden manejar su propio **estado**.
- Devuelven una parte de la interfaz (JSX/TSX).

Ejemplo conceptual:
- Botones
- Formularios
- Tarjetas
- Barras de navegación

---

## Ventajas de React
- Arquitectura basada en componentes.
- Alto rendimiento gracias al Virtual DOM.
- Gran ecosistema y comunidad.
- Fácil integración con otras librerías.
- Muy demandado en el mercado laboral.

---

## Conclusión
React permite crear interfaces modernas, escalables y eficientes mediante componentes reutilizables, un modelo declarativo y una gestión optimizada del DOM, convirtiéndolo en una de las herramientas más populares para el desarrollo frontend.

---

## Instalación de Next:

En la terminal ejecutar:

```bash
  npx create-next-app@latest
```
