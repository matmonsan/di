---
title: Versión 1
description: "<strong>Módulo:</strong> Desarrollo de Interfaces <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
{% raw %}

[⌂ Volver al enunciado del proyecto](../enunciado_proyecto.md)

**FECHA DE ENTREGA:** 24/01/2027

# Versión 1 — Componentes en React

## Objetivo

Construir la interfaz completa de la aplicación con componentes de React: diseño de los datos, repositorio con una rama por funcionalidad, proyecto Vite, componentes con props, catálogo de componentes con Storybook, listas, condicionales, estilos con módulos CSS y eventos.

En esta versión no hay estado, ni rutas, ni servidor. Los datos están en archivos JavaScript dentro del proyecto y la aplicación es una sola página con varias secciones. El estado, la navegación entre páginas y la API llegan en la [Versión 2](version_2.md).

Material de referencia: [UD4. Programación de componentes en React](../../ud4.md).

## Planificación orientativa

| Semana | Trabajo |
|---|---|
| 11/01 - 17/01 | Apartados 1 a 4: temática y datos, repositorio y ramas, proyecto base y estructura de la página |
| 18/01 - 24/01 | Apartados 5 a 9: catálogo, ficha de detalle, estilos, eventos, catálogo de componentes con Storybook y revisión final |

## Enunciado

### 1. Temática y datos

Elegid la temática y el nombre de la aplicación. Documentadlos en el `README.md` junto con el nombre del autor.

Cread los datos en `frontend/src/data/`, un archivo por colección, exportados como arrays. Adaptad los nombres a vuestra temática (por ejemplo, `elementos` → `libros`, `categorias` → `generos`):

| Colección | Atributos mínimos |
|---|---|
| `categorias` | `id`, `nombre`, `descripcion` |
| `elementos` | `id`, `nombre`, `descripcion`, `imagen`, `categoriaId`, `fecha`, `valoracion` (de 1 a 5) o `prioridad`, `disponible`, `destacado` y dos atributos propios de la temática |

- Incluid al menos 3 categorías y 12 elementos con imágenes reales.
- Entre los elementos habrá al menos uno no disponible, uno destacado y uno al que le falte algún dato opcional (por ejemplo, sin imagen o sin descripción).
- Cada elemento guarda el `id` de su categoría, no su nombre. El nombre se busca en `categorias` cuando hace falta mostrarlo.

### 2. Investigación: repositorio y trabajo con ramas
{: .investigacion}

> Este apartado no se explica en clase. Tendréis que investigarlo y documentarlo en la memoria.
{: .investigacion}

Seguid este flujo de trabajo:

1. Cread el repositorio e invitad al profesor.
2. Cread la rama `develop` y una rama para cada funcionalidad (por ejemplo, `feature/catalogo`).
3. Cada funcionalidad se integra en `develop` mediante un *pull request* con una descripción de los cambios, que revisáis antes de aceptarlo.
4. Para traer a vuestra rama los cambios de `develop`, usad `merge` o `rebase` y justificad la elección.
5. Al terminar, se integra `develop` en `main` y se crea la etiqueta `v1`.

Investigad y aplicad también:

- La protección de ramas: no se puede subir directamente a `main` ni a `develop`; todo cambio entra mediante *pull request*.
- La resolución de un conflicto provocado a propósito.
- Un `.gitignore` adecuado: `node_modules/` no se sube nunca.
- Una convención para los mensajes de *commit* (por ejemplo, *Conventional Commits*).

### 3. Proyecto base y estructura

Cread el proyecto en la carpeta `frontend/` con Vite y la plantilla de React. Limpiad la plantilla (`App.css`, `assets/`, el contador de ejemplo) y organizad el código así:

```text
frontend/src/
├── data/            # Datos de la aplicación
├── components/      # Un componente por archivo, con su .module.css
├── utils/           # Funciones auxiliares (cálculos, formato de fechas...)
├── App.jsx          # Solo compone la página
├── index.css        # Variables CSS y estilos base
└── main.jsx
```

- Cada componente va en su propio archivo con `export default` y tiene su propio `.module.css` con el mismo nombre.
- `App.jsx` importa los datos y se los pasa a los componentes por props. Los componentes no importan los datos directamente, salvo que esté justificado en la memoria.
- Validad las props de los componentes principales con PropTypes (apartado 4.5 de los apuntes).

Material de referencia: apartados 2 y 4 de la [UD4](../../ud4.md).

### 4. Estructura de la página

La aplicación es una sola página con estas secciones, cada una en su componente:

- **Cabecera** con el nombre y el logotipo de la aplicación, y un menú con enlaces a las secciones de la página (`<a href="#catalogo">`...). El menú se genera a partir de un array, no escribiendo los enlaces a mano.
- **Portada** con una presentación breve y los elementos destacados.
- **Catálogo** (apartado 5).
- **Ficha de detalle** (apartado 6).
- **Formulario** (apartado 8).
- **Pie de página** con el nombre del autor y el año.

Cread un componente `Seccion` (o similar) que reciba un título y el contenido mediante `children`, y usadlo para que todas las secciones tengan la misma estructura.

Material de referencia: apartados 4.3 y 4.4 de la [UD4](../../ud4.md).

### 5. Catálogo

Mostrad los elementos agrupados por categoría: un bloque por categoría con su nombre, su descripción y sus elementos.

- Las listas se generan con `map` y cada elemento lleva su `key`. No se escribe ningún elemento a mano.
- Cada elemento se muestra en un componente `Tarjeta` que recibe sus datos por props: imagen, nombre, categoría, fecha con formato legible y la valoración en estrellas (apartado 5.3 de los apuntes).
- **Condicionales:**
  - Los elementos no disponibles se ven atenuados y con una etiqueta «No disponible».
  - Los destacados llevan una marca visible.
  - Si falta un dato opcional, no se deja un hueco vacío: se muestra un valor por defecto (por ejemplo, una imagen genérica) o no se muestra esa parte.
  - Si una categoría no tiene elementos, se muestra un mensaje como «Todavía no hay elementos en esta categoría».
- **Datos derivados**, calculados a partir de los datos y nunca escritos a mano:
  - El número de elementos de cada categoría, en su título: «Novela (4)».
  - Un resumen del catálogo: número total de elementos, cuántos están disponibles, valoración media con un decimal y el elemento más reciente.

Material de referencia: apartados 3.9, 3.10 y 5 de la [UD4](../../ud4.md).

### 6. Ficha de detalle

Mostrad la ficha completa de un elemento: el destacado más reciente, calculado a partir de los datos. Como todavía no hay estado, no se puede elegir desde la página: eso llegará en la versión 2.

- La ficha muestra todos los datos del elemento, incluidos los dos atributos propios y el nombre de su categoría.
- Debajo, una lista de elementos relacionados: los de la misma categoría, sin incluir el propio elemento.
- Reutilizad componentes del catálogo siempre que podáis (por ejemplo, las estrellas o las etiquetas).

### 7. Estilos

- Cada componente tiene su módulo CSS. No hay estilos en línea, salvo que estén justificados.
- En `index.css`, definid variables CSS para el tema de la aplicación: colores (fondo, texto, color principal, color secundario, borde), tipografía y espaciado. Los módulos usan esas variables.
- Las clases que cambian según los datos (no disponible, destacado...) se aplican de forma condicional desde el componente.
- Usad Flexbox o Grid para la maquetación. El catálogo se reparte en varias columnas en pantallas anchas.

Material de referencia: apartado 6 de la [UD4](../../ud4.md).

### 8. Eventos

- **Botón en cada tarjeta** («Ver más», «Reservar»...): al pulsarlo se muestra un `alert` con un resumen del elemento creado con sus datos. Si el elemento no está disponible, el botón aparece deshabilitado.
- **Formulario** de contacto, de sugerencias o de alta de un elemento, según vuestra temática, con al menos cuatro campos de distintos tipos (texto, `select` con las categorías generadas a partir de los datos, número o fecha, y casilla de verificación).
  - Al enviarlo se evita que la página se recargue, se leen los valores con `FormData` y se muestran en un `alert` o en la consola.
  - Si falta un campo obligatorio, se avisa con un `alert` y no se acepta el envío.
- Al menos otros dos eventos distintos de `click` y `submit` (por ejemplo, `onMouseEnter` para resaltar una tarjeta o `onKeyDown` para un atajo de teclado).

Material de referencia: apartado 7 de la [UD4](../../ud4.md).

### 9. Investigación: catálogo de componentes con Storybook
{: .investigacion}

> Este apartado no se explica en clase. Tendréis que investigarlo y documentarlo en la memoria.
{: .investigacion}

Storybook permite ver, probar y documentar cada componente por separado, fuera de la aplicación, con distintos valores en sus props. Investigad y aplicad:

1. **Instalación y arranque.** Añadid Storybook al proyecto de `frontend/` y el script `npm run storybook`. Explicad qué archivos crea y para qué sirve cada uno.
2. ***Stories* de los componentes principales.** Al menos `Tarjeta`, `Seccion`, las estrellas de la valoración y otros dos componentes a vuestra elección, cada uno con su archivo `NombreComponente.stories.jsx` junto al componente.
3. **Variantes.** Cada componente tendrá una *story* por cada caso que pueda darse con los datos. En `Tarjeta`, como mínimo: normal, no disponible, destacado y con un dato opcional que falta. En las estrellas, las valoraciones de 1 a 5.
4. ***Args* y *controls*.** Las props se definen con `args`, de forma que desde el panel de Storybook se puedan cambiar los valores y ver el resultado al momento. Las acciones de los botones (`onClick`...) se registran en el panel *Actions*.
5. **Documentación automática.** Activad la página *Docs* de cada componente, que se genera a partir de las props validadas con PropTypes, y añadid una breve descripción de qué hace el componente y cuándo se usa.
6. **Accesibilidad.** Instalad el complemento de accesibilidad (`@storybook/addon-a11y`), revisad los avisos que muestra en cada componente y corregid al menos dos.
7. **Tema de la aplicación.** Las *stories* deben verse con las mismas variables CSS de `index.css` que la aplicación: investigad cómo cargar los estilos globales en Storybook.

En la memoria explicad qué ventajas tiene desarrollar los componentes de forma aislada, qué es una *story* y qué diferencia hay entre `args`, *controls* y *actions*.

## Requisitos

- Repositorio con la estructura del enunciado, ramas protegidas, una rama por funcionalidad, *pull requests* y un conflicto resuelto.
- Proyecto Vite organizado, con un componente por archivo y un módulo CSS por componente.
- Todos los datos se muestran desde los arrays de `src/data/`: no hay ningún contenido de los datos escrito en el JSX.
- Listas con `key`, condicionales y datos derivados calculados.
- Props validadas con PropTypes en los componentes principales.
- Variables CSS usadas en los módulos.
- Ningún error ni aviso en la consola del navegador.
- Storybook con *stories* de los componentes principales y de todas sus variantes, *controls*, página *Docs* y complemento de accesibilidad.
- Etiqueta `v1` en `main`.

## Criterios de finalización

- El proyecto arranca siguiendo el `README.md` con `npm install` y `npm run dev`.
- Si se añade un elemento o una categoría a los datos, aparece en la página sin tocar ningún componente, y todos los totales y la media se actualizan solos.
- Si se cambia un elemento a no disponible o destacado en los datos, la página lo refleja.
- El historial de Git muestra un desarrollo progresivo, con una rama y un *pull request* por funcionalidad.
- Storybook arranca con `npm run storybook` y muestra todas las variantes de los componentes sin errores.

## Entrega

Además de lo indicado en el [contenido de cada entrega](../enunciado_proyecto.md#contenido-de-cada-entrega), la memoria incluirá:

- La temática y la estructura de los datos.
- El árbol de componentes: qué componente contiene a cuál y qué props recibe cada uno.
- Capturas de la página completa y de los casos especiales: elemento no disponible, destacado, dato opcional que falta y categoría sin elementos.
- La investigación de Git: flujo de ramas, reglas de protección, un *pull request* y el conflicto resuelto.
- La investigación de Storybook: instalación, una *story* explicada línea a línea, capturas de las variantes de `Tarjeta`, del panel de *controls* y de la página *Docs*, y los avisos de accesibilidad corregidos (antes y después).

---

[Versión 2 →](version_2.md)

{% endraw %}
