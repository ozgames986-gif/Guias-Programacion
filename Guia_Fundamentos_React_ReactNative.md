# Fundamentos de React y React Native

## 1. ¿Qué es React?

React es una biblioteca de JavaScript de código abierto desarrollada por
Meta para construir interfaces de usuario basadas en componentes
reutilizables. Se utiliza principalmente para crear aplicaciones web
interactivas mediante el manejo eficiente del estado y el renderizado
del DOM virtual.

## 2. ¿Qué es React Native?

React Native es un framework basado en React que permite desarrollar
aplicaciones móviles nativas para Android e iOS utilizando JavaScript y
React. En lugar de renderizar HTML, utiliza componentes nativos del
sistema operativo.

## 3. ¿Qué es JSX o TSX?

JSX (JavaScript XML) es una extensión de sintaxis que permite escribir
estructuras similares a HTML dentro de JavaScript. TSX es la versión
equivalente cuando se utiliza TypeScript, añadiendo tipado estático.

## 4. ¿Qué es un componente en React?

Un componente en React es una pieza reutilizable e independiente de la
interfaz que encapsula lógica, estructura y estilo. Puede ser funcional
o de clase.

## 5. ¿Qué es un componente en React Native?

Es una unidad reutilizable que representa elementos visuales nativos
como vistas, textos o imágenes, usando componentes como View, Text o
Image.

## 6. ¿Cuál es el propósito de un componente?

-   Reutilización de código.
-   Separación de responsabilidades.
-   Mantenimiento sencillo.
-   Escalabilidad.
-   Encapsulamiento de lógica y presentación.

## 7. ¿Cuáles son las etiquetas base de React y su comparación con React Native?

  React (Web)   React Native
  ------------- --------------------
  div           View
  p / span      Text
  img           Image
  button        Button / Pressable
  input         TextInput

## 8. ¿Cuál es la estructura base de un componente en React Native?

-   Importación de dependencias.
-   Definición del componente funcional.
-   Retorno de JSX.
-   Exportación del componente.

## 9. ¿Qué es un Hook?

Los Hooks son funciones especiales introducidas en React 16.8 que
permiten usar estado y otras características de React dentro de
componentes funcionales.

## 10. ¿Qué es useState(), cómo funciona, su estructura y qué principios de JavaScript utiliza?

useState es un Hook que permite añadir estado local a componentes
funcionales.

Estructura básica: const \[estado, setEstado\] = useState(valorInicial);

Funcionamiento: - Devuelve un arreglo con el valor actual y una función
para actualizarlo. - Cada actualización provoca un re-renderizado del
componente.

Principios de JavaScript utilizados: - Desestructuración de arreglos. -
Closures. - Funciones flecha. - Inmutabilidad.
