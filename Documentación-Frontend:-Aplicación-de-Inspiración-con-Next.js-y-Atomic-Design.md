# Documentación Frontend: Aplicación de Inspiración con Next.js y Atomic Design

Este documento detalla la arquitectura frontend de la aplicación de inspiración, construida con Next.js y siguiendo los principios de Atomic Design. Se explican los principios SOLID y los patrones de diseño aplicados, junto con la estructura de componentes y archivos, enfocándose en las pantallas de selección de tipo de inspiración y búsqueda inicial.

## 1. Visión General del Proyecto

La aplicación de inspiración permite a los usuarios buscar y gestionar contenido creativo (videos, imágenes, frases). El flujo principal se divide en varias etapas:

- **Selección de Tipo**: El usuario elige el tipo de inspiración deseado (videos, imágenes, frases).
- **Búsqueda Inteligente**: Basada en la selección, aparece una barra de búsqueda que se llena con bloques de texto. La búsqueda utiliza Inteligencia Artificial para filtrar el internet y mostrar resultados al usuario.
- **Visualización y Selección de Resultados**: Los resultados de la búsqueda se muestran, y el usuario puede seleccionar los elementos que le interesan.
- **Tablero Personalizado**: Los elementos seleccionados se integran en un tablero editable, permitiendo al usuario manipular y organizar su inspiración.

Para la primera fase de entrega, nos centraremos en las pantallas de **Selección de Tipo** y **Búsqueda**.

## 2. Principios SOLID en el Diseño Frontend

Los principios SOLID son fundamentales para construir software mantenible, escalable y flexible. En nuestro contexto de React y Next.js, se aplican de la siguiente manera:

### 2.1 Principio de Responsabilidad Única (SRP)

Una clase o módulo debe tener una y solo una razón para cambiar.

En el Atomic Design, este principio se aplica naturalmente:

- **Átomos**: Un átomo como `Button.tsx` tiene la única responsabilidad de renderizar un botón y manejar sus propiedades visuales y de interacción básicas. Si necesitamos cambiar cómo se ve un botón, solo modificamos este archivo.
- **Moléculas**: `KeywordList.tsx` tiene la única responsabilidad de mostrar una lista de palabras clave utilizando los átomos de botón. Si la lógica de cómo se agrupan o presentan las palabras clave cambia, la modificación se centra aquí.
- **Módulos de Lógica**: `inspirationStrategies.ts` tiene la única responsabilidad de definir y gestionar las distintas estrategias de inspiración, sin preocuparse por la UI.

### 2.2 Principio Abierto/Cerrado (OCP)

Las entidades de software (clases, módulos, funciones, etc.) deben estar abiertas para la extensión, pero cerradas para la modificación.

Este principio fomenta la adición de nuevas funcionalidades sin alterar el código existente que ya funciona:

- **Props de Componentes**: Nuestros átomos y moléculas están diseñados para ser extendidos a través de props. Por ejemplo, el `Button` puede recibir props para cambiar su tamaño, color o comportamiento (`onClick`) sin necesidad de modificar su código base.
- **Estrategias de Inspiración**: Si añadimos un nuevo tipo de inspiración (por ejemplo, "Audios"), creamos una nueva estrategia concreta en `inspirationStrategies.ts` sin modificar el código del `InspirationFactory` o de las estrategias existentes. El sistema está abierto a añadir nuevas estrategias, pero el código que las invoca no necesita ser modificado.

### 2.3 Principio de Sustitución de Liskov (LSP)

Si por cada objeto `o_1` de tipo `S` hay un objeto `o_2` de tipo `T` tal que, para todos los programas `P` definidos en términos de `T`, el comportamiento de `P` no cambia cuando `o_1` es sustituido por `o_2`, entonces `S` es un subtipo de `T`.

Este principio se observa en el módulo de estrategias:

Todas las estrategias de inspiración (para imágenes, videos, frases) implementan una interfaz común (implícita o explícita). Esto significa que cualquier función que opere con un "tipo de inspiración" puede recibir cualquiera de nuestras estrategias concretas y funcionará correctamente, ya que todas garantizan el mismo conjunto de métodos o propiedades.

### 2.4 Principio de Segregación de Interfaces (ISP)

Ningún cliente debe ser forzado a depender de métodos que no usa.

En el desarrollo frontend, esto se traduce en:

- **Props Específicas**: En lugar de pasar un objeto gigante de props a un componente, pasamos solo las propiedades que ese componente necesita para su función. Por ejemplo, un `Button` solo necesita `onClick`, `label`, `variant`, no todo el estado de la página. Esto hace los componentes más fáciles de entender y reutilizar.

### 2.5 Principio de Inversión de Dependencias (DIP)

Los módulos de alto nivel no deben depender de módulos de bajo nivel. Ambos deben depender de abstracciones. Las abstracciones no deben depender de los detalles. Los detalles deben depender de las abstracciones.

Este principio es clave para la flexibilidad y la facilidad de prueba:

- **Páginas y Componentes**: Nuestra Página `Search` (módulo de alto nivel) no depende directamente de la implementación concreta del `Input` o `KeywordList` (módulos de bajo nivel). En cambio, depende de sus interfaces (es decir, de cómo los componentes están diseñados para recibir props). La página simplemente "renderiza" estos componentes, pasándoles datos y funciones a través de props, sin conocer sus detalles internos.
- **Inyección de Dependencias (implícita)**: Al pasar estrategias o funciones de callback como props a los componentes, estamos invirtiendo el control. Los componentes no crean sus dependencias, sino que las reciben.

## 3. Patrones de Diseño Aplicados

La aplicación incorpora varios patrones de diseño para gestionar la complejidad y mejorar la estructura del código.

### 3.1 Patrones Arquitectónicos

#### 3.1.1 Diseño Atómico (Atomic Design)

Este es el patrón arquitectónico central de nuestro frontend, estructurando la UI en una jerarquía clara:

- **Átomos**: Los bloques de construcción más pequeños e indivisibles (botones, inputs, iconos). Son el fundamento visual de la aplicación.
- **Moléculas**: Grupos de átomos que funcionan juntos como una unidad funcional simple (una barra de búsqueda, una lista de palabras clave).
- **Organismos**: Colecciones de moléculas y átomos que forman secciones distintas e independientes de una interfaz (una cabecera, una sección de resultados de búsqueda).
- **Plantillas**: Agrupan organismos en disposiciones de página, enfocándose en la estructura del contenido.
- **Páginas**: Instancias específicas de plantillas, donde se sustituye el contenido de marcador de posición con datos reales, mostrando la interfaz final al usuario.

Este enfoque promueve la reutilización, la consistencia y facilita el mantenimiento y la escalabilidad del sistema de diseño.

#### 3.1.2 Contenedor/Presentacional (Container/Presentational Components)

Aunque el Atomic Design ya fomenta la separación de responsabilidades, este patrón complementa la estructura:

- **Componentes Presentacionales (Dumb Components)**: Equivalentes a Átomos y Moléculas. Se enfocan en cómo se ven las cosas. No tienen estado propio (o muy poco estado UI) y reciben todos los datos y funciones a través de props. Ejemplos: `Button`, `Input`, `KeywordList`.
- **Componentes Contenedor (Smart Components)**: Equivalentes a Organismos y Páginas. Se enfocan en cómo funcionan las cosas. Manejan la lógica de negocio, la gestión de estado, la recuperación de datos y pasan props a los componentes presentacionales. Ejemplos: `SelectPage`, `SearchPage`.

### 3.2 Patrones Creacionales

#### 3.2.1 Factory Method

Define una interfaz para crear un objeto, pero permite a las subclases decidir qué clase instanciar. El Factory Method permite a una clase delegar la instanciación a las subclases.

Aplicado en `src/lib/inspirationStrategies.ts`:

Tenemos una fábrica que, dado un tipo de inspiración (ej. "images", "videos"), devuelve una instancia de la estrategia adecuada (ej. `ImageInspirationStrategy`).

Esto desacopla el código cliente de la creación de objetos concretos, permitiendo añadir nuevos tipos de inspiración sin modificar la lógica que los utiliza.

```typescript
// Ejemplo conceptual en src/lib/inspirationStrategies.ts
interface IInspirationStrategy {
  getSearchPlaceholder(): string;
  getSuggestedKeywords(): string[];
  // Otros métodos relacionados con la búsqueda o procesamiento del tipo
}

class ImageInspirationStrategy implements IInspirationStrategy {
  getSearchPlaceholder() { return "Busca imágenes de..."; }
  getSuggestedKeywords() { return ["abstracto", "naturaleza", "urbano"]; }
}

class VideoInspirationStrategy implements IInspirationStrategy {
  getSearchPlaceholder() { return "Encuentra videos sobre..."; }
  getSuggestedKeywords() { return ["tutoriales", "documentales", "animación"]; }
}

// ... otras estrategias

class InspirationFactory {
  static getStrategy(type: string): IInspirationStrategy {
    switch (type) {
      case 'images': return new ImageInspirationStrategy();
      case 'videos': return new VideoInspirationStrategy();
      // ... añadir nuevos casos aquí
      default: throw new Error('Tipo de inspiración no soportado');
    }
  }
}