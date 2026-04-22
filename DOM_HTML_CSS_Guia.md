# DOM, HTML y CSS – Guía Rápida

## DOM (Document Object Model)

El DOM (Document Object Model) es una representación estructurada del documento HTML que el navegador crea automáticamente para poder leerlo, modificarlo y reaccionar a eventos mediante JavaScript.

El DOM funciona como el puente entre HTML y JavaScript, permitiendo que las páginas web sean dinámicas e interactivas.

Funciones principales del DOM:
- Leer el contenido del HTML
- Modificar elementos existentes
- Manejar eventos con JavaScript

---

## Identificadores en HTML

### ID (id)

El atributo id se utiliza para identificar un solo elemento dentro de la página.
- Debe ser único
- No se puede repetir
- Se usa para acceder a elementos específicos

Ejemplo:
```html
<h1 id="titulo-principal">Bienvenidos</h1>
```

### Clase (class)

El atributo class se utiliza para identificar varios elementos.
- Sí se puede repetir
- Ideal para aplicar estilos o comportamientos comunes

Ejemplo:
```html
<p class="texto-destacado">Párrafo 1</p>
<p class="texto-destacado">Párrafo 2</p>
```

---

## CSS (Cascading Style Sheets)

CSS es un lenguaje de estilos que controla la apariencia y el diseño de una página web.

CSS permite modificar:
- Colores y fondos
- Tamaños y dimensiones
- Tipografías y fuentes
- Posición y distribución de los elementos

---

## La Cascada en CSS

La cascada es el conjunto de reglas que utiliza el navegador para decidir qué estilo aplicar cuando varias reglas afectan al mismo elemento.

Jerarquía de especificidad (de menor a mayor prioridad):
```
Etiqueta < Clase < ID < Estilo en línea < !important
```

Ejemplo de uso de !important:
```css
p {
  color: blue !important;
}

p {
  color: red;
}
```

Ejemplo de conflicto entre selectores:
```css
p { color: red; }         /* Especificidad: 1 */
.texto { color: green; } /* Especificidad: 10 */
#titulo { color: blue; } /* Especificidad: 100 */
```

Ejemplo de orden de aparición:
```css
p { color: red; }
p { color: blue; } /* Prevalece por aparecer al final */
```

---

## Selectores CSS Comunes

| Tipo     | Ejemplo HTML  | Selector CSS | Descripción |
|----------|---------------|--------------|-------------|
| Etiqueta | <p>           | p            | Selecciona todos los elementos de esa etiqueta |
| ID       | id="titulo"   | #titulo      | Selecciona un elemento único |
| Clase    | class="texto" | .texto       | Selecciona todos los elementos con esa clase |

---

## Buenas Prácticas

- Usa IDs solo para elementos únicos
- Utiliza clases para estilos reutilizables
- Evita el uso excesivo de !important
- Mantén la especificidad baja
- Organiza tu CSS siguiendo el orden de la cascada
