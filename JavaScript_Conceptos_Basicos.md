# 📘 JavaScript – Conceptos Básicos

## 🟨 ¿Qué es JavaScript?

JavaScript permite que una página web reaccione a las acciones del usuario y cambie su contenido sin necesidad de recargarse.

Se utiliza junto con **HTML** y **CSS** para crear páginas web **dinámicas e interactivas**.

---

## 🟨 Interacción con HTML (DOM)

JavaScript puede manipular elementos HTML a través del **DOM (Document Object Model)**.

### Ejemplo básico

#### HTML
```html
<p id="saludo">Saludar Usuario</p>
<button onclick="saludar()">Click</button>
```

#### JavaScript
```javascript
function saludar() {
    document.getElementById("saludo").textContent = "Hola Erick";
}
```

### Explicación
- `getElementById()` → selecciona un elemento por su **id**
- `textContent` → cambia el texto del elemento

---

## 🟨 Variables en JavaScript

### `let`
```javascript
let numero = 24;
```

### `const`
```javascript
const pi = 3.1416;
```

### `var` (forma antigua)
```javascript
var nombre = "Luis";
```

⚠️ **No se recomienda usar `var` en código moderno**.

---

## 🟨 Funciones

### Función básica
```javascript
function saludar() {
    alert("Hola");
}
```

### Función con parámetros
```javascript
function sumar(a, b) {
    return a + b;
}
```

### Uso
```javascript
let resultado = sumar(5, 3);
```

---

## 🟨 Funciones Flecha (Arrow Functions)

```javascript
const sumar = (a, b) => a + b;
```

### Uso
```javascript
const resultado = sumar(4, 6);
```

---

## 🟩 Resumen

- JavaScript hace las páginas **interactivas**
- Manipula HTML usando el **DOM**
- Se recomienda usar **`let` y `const`**
- Las funciones pueden ser **normales** o **flecha**
