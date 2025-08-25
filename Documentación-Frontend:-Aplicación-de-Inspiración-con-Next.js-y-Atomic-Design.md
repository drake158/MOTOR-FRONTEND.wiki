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


### 3.3 Patrones Estructurales

#### 3.3.1 Composite

Permite componer objetos en estructuras de árbol para representar jerarquías de parte-todo. Composite permite a los clientes tratar objetos individuales y composiciones de objetos de manera uniforme.

Implícitamente, este patrón se manifiesta en la forma en que los componentes de React se anidan:

Una Página es un compuesto de Organismos, que a su vez son compuestos de Moléculas, que son compuestos de Átomos. React maneja esta composición de manera nativa, permitiendo tratar el árbol de componentes de la UI de forma uniforme.

### 3.4 Patrones de Comportamiento

#### 3.4.1 Strategy

Define una familia de algoritmos, encapsula cada uno y los hace intercambiables. Strategy permite que el algoritmo varíe independientemente de los clientes que lo utilizan.

Aplicado directamente en `src/lib/inspirationStrategies.ts`:

Hemos definido diferentes estrategias para manejar los detalles específicos de cada tipo de inspiración (imágenes, videos, frases).

La página de búsqueda (SearchPage) no necesita saber cómo se generan las palabras clave sugeridas o cuál es el texto de placeholder específico para cada tipo; simplemente invoca el método `getSuggestedKeywords()` o `getSearchPlaceholder()` de la estrategia activa. Esto permite cambiar o añadir nuevas lógicas de inspiración sin afectar el código de la UI.

### 3.5 Patrones Específicos de React/Next.js

#### 3.5.1 Custom Hooks

Aunque no es un patrón GoF, los Custom Hooks son un patrón fundamental en React para la reutilización de lógica con estado.

Se pueden usar para encapsular lógica de búsqueda, gestión de inputs o cualquier efecto secundario, lo que mantiene los componentes limpios y enfocados en la UI. Por ejemplo, un `useSearch` hook podría manejar la lógica de la barra de búsqueda y el filtrado.

## 4. Implementación con Atomic Design en Next.js

Para construir las pantallas siguiendo el Diseño Atómico, los componentes se definen en niveles jerárquicos de menor a mayor complejidad.

### 4.1 Jerarquía de Componentes

#### 4.1.1 Átomos

Elementos básicos e independientes de la UI. Son componentes reutilizables que por sí solos cumplen una función específica.

- **Button.tsx**: Un botón genérico y estilizado.
  - **Responsabilidad**: Renderizar un elemento de botón HTML con estilos de Tailwind CSS y manejar eventos de clic.
  - **Props**: `onClick`, `children` (contenido del botón), `variant` (para estilos como primario, secundario, etc.), `className`.
  - **Uso**: Se utilizará tanto para los botones de categoría (SelectPage) como para los "chips" de palabras clave (KeywordList).

- **Input.tsx**: Un campo de texto para la entrada de usuario.
  - **Responsabilidad**: Renderizar un elemento de input HTML con estilos de Tailwind CSS y manejar cambios de valor.
  - **Props**: `value`, `onChange`, `placeholder`, `type`, `className`.
  - **Uso**: Componente principal para la barra de búsqueda.

#### 4.1.2 Moléculas

Combinaciones de átomos que forman componentes más complejos, pero de funcionalidad definida.

- **KeywordList.tsx**: Una lista de botones de palabras clave (chips).
  - **Responsabilidad**: Agrupar y renderizar una colección de botones, permitiendo la selección o visualización de palabras clave.
  - **Props**: `keywords` (array de strings), `onKeywordSelect` (función callback para manejar la selección de una palabra clave), `className`.
  - **Uso**: Mostrar las sugerencias de búsqueda en la SearchPage.

#### 4.1.3 Organismos / Páginas

Estructuras mayores que ensamblan múltiples moléculas y átomos para formar secciones completas o páginas enteras. En Next.js, estas suelen ser las `page.tsx`.

- **`src/app/select/page.tsx` (SelectPage)**:
  - **Responsabilidad**: Orquestar los átomos `Button` para mostrar las opciones de tipo de inspiración (imágenes, frases, videos) de forma centrada.
  - **Composición**: Utiliza múltiples instancias del átomo `Button`.
  - **Interacción**: Cada `Button` de categoría navega a la `SearchPage`, pasando el tipo seleccionado como parámetro de URL.

- **`src/app/search/page.tsx` (SearchPage)**:
  - **Responsabilidad**: Mostrar la barra de búsqueda y las sugerencias de palabras clave, adaptando su contenido según el tipo de inspiración seleccionado. También iniciará la lógica de búsqueda.
  - **Composición**: Compone el átomo `Input` para la barra de búsqueda y la molécula `KeywordList` para las sugerencias.
  - **Lógica**: Consume la estrategia de inspiración adecuada (obtenida del `InspirationFactory`) basada en el parámetro de URL `type`.

### 4.2 Estructura de Archivos y Rutas del Proyecto

Bajo la estructura de Next.js con el directorio `app/`, los componentes se organizan en carpetas siguiendo el Atomic Design, y se definen las rutas requeridas.
src/
├── components/
│ ├── atoms/
│ │ ├── Button.tsx # Componente botón genérico.
│ │ └── Input.tsx # Componente input de texto.
│ └── molecules/
│ └── KeywordList.tsx # Componente lista de palabras clave.
├── lib/
│ └── inspirationStrategies.ts # Lógica para las estrategias de inspiración y fábrica.
└── app/
├── select/
│ └── page.tsx # Ruta: /select (Página de inicio/selección).
└── search/
└── page.tsx # Ruta: /search (Página de búsqueda).

text

- Cada página (`page.tsx`) está definida como un componente funcional de React/Next.js.
- La navegación entre pantallas se maneja mediante enlaces `<Link>` de Next.js.
- El estado necesario (ej. `type` de inspiración) se pasa a través de query parameters en la URL (por ejemplo, `/search?type=images`). Esto permite que la página de búsqueda conozca el tipo de inspiración seleccionado sin necesidad de un estado global complejo, cumpliendo con la idea de pasar estado mediante props (a través de los parámetros de ruta de la URL).
- Las rutas `/select` y `/search` están claramente definidas en el sistema de archivos, siguiendo la convención de Next.js App Router.

## 5. Flujo de Navegación y Gestión de Estado

La navegación entre las pantallas de selección y búsqueda se realiza utilizando los componentes `<Link>` de Next.js. Cuando el usuario selecciona un tipo de inspiración en `/select`, se construye un enlace que incluye un query parameter en la URL.

**Ejemplo de Navegación en `src/app/select/page.tsx`**:

```typescript
// ... imports
import Link from 'next/link';

export default function SelectPage() {
  return (
    <div className="flex flex-col items-center justify-center min-h-screen p-4 bg-gray-100 rounded-lg">
      <h1 className="text-4xl font-bold mb-8 text-gray-800 rounded-lg">Elige tu inspiración</h1>
      <div className="grid grid-cols-1 md:grid-cols-3 gap-6 rounded-lg">
        <Link href="/search?type=images">
          <Button variant="primary" className="p-6 text-xl rounded-xl shadow-lg hover:shadow-xl transition-shadow duration-300">
            Imágenes 
          </Button>
        </Link>
        <Link href="/search?type=videos">
          <Button variant="primary" className="p-6 text-xl rounded-xl shadow-lg hover:shadow-xl transition-shadow duration-300">
            Videos 
          </Button>
        </Link>
        <Link href="/search?type=phrases">
          <Button variant="primary" className="p-6 text-xl rounded-xl shadow-lg hover:shadow-xl transition-shadow duration-300">
            Frases 
          </Button>
        </Link>
      </div>
    </div>
  );
}


Ejemplo de Acceso al Estado en src/app/search/page.tsx:

```
```typescript
// ... imports
import { useSearchParams } from 'next/navigation'; // Para acceder a los query params
import { InspirationFactory } from '../../lib/inspirationStrategies'; // Importar la fábrica

export default function SearchPage() {
  const searchParams = useSearchParams();
  const inspirationType = searchParams.get('type') || 'default'; // 'default' o un valor por defecto
  const strategy = InspirationFactory.getStrategy(inspirationType);

  // Utilizar la estrategia para obtener placeholders y palabras clave sugeridas
  const placeholder = strategy.getSearchPlaceholder();
  const suggestedKeywords = strategy.getSuggestedKeywords();

  return (
    <div className="flex flex-col items-center justify-center min-h-screen p-4 bg-gray-100 rounded-lg">
      <h1 className="text-3xl font-bold mb-6 text-gray-800 rounded-lg">Búsqueda de {inspirationType.toUpperCase()}</h1>
      <Input
        placeholder={placeholder}
        className="w-full max-w-xl p-3 mb-6 border rounded-lg shadow-sm focus:ring-blue-500 focus:border-blue-500 rounded-xl"
      />
      <h2 className="text-xl font-semibold mb-3 text-gray-700 rounded-lg">Sugerencias:</h2>
      <KeywordList
        keywords={suggestedKeywords}
        onKeywordSelect={(keyword) => console.log(`Buscando por: ${keyword}`)}
        className="flex flex-wrap justify-center gap-3 rounded-lg"
      />
    </div>
  );
}
```

Este enfoque de pasar estado vía URL (query parameters) es simple y efectivo para las necesidades actuales, eliminando la necesidad de una solución de gestión de estado global más compleja para este primer corte.

Diagrama uml:

6. Próximos Pasos y Consideraciones
Integración de la IA: Implementar la lógica de llamada a la IA para el filtrado de resultados de búsqueda.
<img width="1000" height="500" alt="uml frontend" src="https://github.com/user-attachments/assets/9c5d6573-39b7-4840-91f7-a76a3ea0e15c" />
Pantalla de Resultados: Desarrollar la visualización de los resultados de búsqueda y la selección por parte del usuario.

Tablero Interactivo: Crear el tablero editable donde el usuario puede manipular los elementos seleccionados. Esto requerirá considerar patrones de estado más complejos o librerías de estado global (como Zustand o React Context) a medida que la aplicación crezca.

Persistencia de Datos: Considerar cómo se guardarán los tableros y preferencias del usuario (ej. con Firestore).