---
title: Versión 2
description: "<strong>Módulo:</strong> Desarrollo de Interfaces <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
{% raw %}

[⌂ Volver al enunciado del proyecto](../enunciado_proyecto.md)

**FECHA DE ENTREGA:** 28/02/2027

# Versión 2 — Aplicación completa

## Objetivo

Convertir la versión 1 en una aplicación completa: diseño de la experiencia de usuario, API REST propia, estado y efectos con *hooks*, formularios validados, varias páginas con React Router, estado global con Context API, interfaz con Material UI, diseño adaptable y accesibilidad.

Partid del código de la versión 1, en el mismo repositorio. Los componentes se reutilizan y se adaptan; no se empieza de cero. Los datos de `src/data/` pasan a la API.

Material de referencia: [UD5. Diseño de interfaces gráficas en React](../../ud5.md).

## Planificación orientativa

| Semana | Trabajo |
|---|---|
| 25/01 - 31/01 | Apartado 1: diseño UX/UI |
| 01/02 - 07/02 | Apartado 2: API propia y validación |
| 08/02 - 14/02 | Apartados 3 y 4: capa de servicios, estado y efectos, y rutas |
| 15/02 - 21/02 | Apartados 5, 6 y 7: estado global, formularios y Material UI |
| 22/02 - 28/02 | Apartados 8, 9 y 10: accesibilidad, usabilidad, pruebas automatizadas, despliegue y revisión final |

## Enunciado

### 1. Diseño UX/UI

Antes de programar, elaborad:

1. Una breve investigación de usuarios: dos *personas* y tres escenarios de uso.
2. El mapa de navegación con todas las rutas de la aplicación.
3. Wireframes de las vistas principales en móvil y en escritorio (Figma, Penpot, Excalidraw o papel escaneado).
4. La guía de estilo: paleta de colores con las ratios de contraste comprobadas, tipografía, espaciados y componentes principales. Partid de las variables CSS de la versión 1; esta guía se trasladará al tema de Material UI en el apartado 7.

Material de referencia: apartado 1 de la [UD5](../../ud5.md).

### 2. API propia

Cread en la carpeta `api/` una API REST con Node.js y Express, generada con ayuda de una herramienta de IA y validada después por vosotros.

- Al menos dos recursos relacionados: los elementos de la versión 1 y el recurso relacionado de vuestra temática (préstamos, reservas, comentarios...). Las categorías pueden ser un tercer recurso o un dato fijo de la API.
- CRUD completo de al menos uno de los recursos.
- Validación de los datos de entrada, con respuestas `400` que indiquen qué campo es incorrecto y por qué.
- Códigos HTTP correctos (`200`, `201`, `204`, `400`, `404`) y errores siempre en JSON.
- Los datos de la versión 1 son los datos iniciales de la API.
- Un archivo `.http` con las pruebas de todas las rutas, incluidas las que tienen que fallar.

Validad la API siguiendo el apartado 9.4 de los apuntes y su lista de comprobación. Guardad los *prompts* que hayáis usado: van en la memoria.

Material de referencia: apartados 9.1 a 9.4 de la [UD5](../../ud5.md).

### 3. Capa de servicios, estado y efectos

- La URL de la API va en variables de entorno de Vite (`.env.development`, `.env.production` y un `.env.example` en el repositorio).
- Toda la comunicación con la API está en una capa de servicios (`src/services/`), con la gestión de errores centralizada. Los componentes no llaman a `fetch` directamente.
- Los datos se cargan con `useEffect` y se guardan con `useState`. Cread al menos un *hook* personalizado para obtener datos.
- Cada vista que carga datos muestra sus cuatro estados: cargando, vacío, error y contenido.
- Los datos derivados de la versión 1 (totales, media, más reciente) se siguen calculando a partir del estado, no se guardan en otro estado.
- La ficha de detalle ya no muestra un elemento fijo: muestra el que elija el usuario (apartado 4).

Material de referencia: apartados 2, 9.5 y 9.6 de la [UD5](../../ud5.md).

### 4. Enrutamiento

Convertid las secciones de la versión 1 en páginas con React Router:

- Al menos 6 rutas, entre ellas: inicio, catálogo, ficha de detalle con parámetro (`/elementos/:id`), formulario de alta o edición, una página privada y una página 404.
- Rutas anidadas con un *layout* común (cabecera, menú y pie) y `Outlet`.
- Rutas privadas que redirigen al inicio de sesión y, después de entrar, vuelven a la página que se había pedido.
- La búsqueda, los filtros o la paginación del catálogo se guardan en la URL con `useSearchParams`.
- Cada vista tiene su propio título y, al navegar, el foco pasa al contenido principal.

Material de referencia: apartado 5 de la [UD5](../../ud5.md).

### 5. Estado global con Context API

- Al menos dos contextos, con el patrón *Provider* propio y *hook* personalizado (por ejemplo, autenticación y tema, o autenticación y favoritos).
- Al menos uno de ellos usa `useReducer`.
- La autenticación puede ser simulada en el cliente (usuarios de prueba) o hecha contra la API. Indicad en el `README.md` los usuarios de prueba.
- Lo que tenga sentido conservar al recargar la página (tema, favoritos, sesión) se guarda en `localStorage`.

Material de referencia: apartados 2.3.4 y 4 de la [UD5](../../ud5.md).

### 6. Formularios

- El formulario de la versión 1 pasa a ser un formulario controlado que crea o edita elementos en la API.
- **Validación en el cliente**: los errores aparecen junto a cada campo después de salir de él, con mensajes accesibles.
- **Validación en el servidor**: si la API responde `400`, sus errores se muestran junto a los campos correspondientes.
- Mientras se envía, el botón se deshabilita y se indica que la operación está en curso. Al terminar, se informa del resultado.
- Eliminar un elemento pide confirmación antes de hacerlo.

Material de referencia: apartados 3 y 9.6 de la [UD5](../../ud5.md).

### 7. Material UI y diseño adaptable

- Sustituid los módulos CSS de la versión 1 por Material UI con un tema personalizado basado en vuestra guía de estilo, con modo claro y oscuro.
- Usad al menos 12 componentes distintos, entre ellos `AppBar`, `Drawer` o menú móvil, `Card`, `TextField`, `Dialog`, `Snackbar` o `Alert`, y `Skeleton` o `CircularProgress`.
- Diseño adaptable (*mobile first*), probado en 320, 600, 900 y 1440 px de ancho.

Material de referencia: apartados 6 y 7 de la [UD5](../../ud5.md).

### 8. Accesibilidad y usabilidad

- HTML semántico, *skip link*, foco visible y navegación completa con el teclado.
- Uso justificado de ARIA, documentado en la memoria.
- Lighthouse con 90 o más en accesibilidad en todas las vistas y ningún error en WAVE.
- `eslint-plugin-jsx-a11y` configurado y sin avisos.
- Una prueba con al menos 3 personas ajenas al proyecto, con tareas definidas, y las mejoras que hayáis hecho a partir de ella.

Material de referencia: apartados 8.1 a 8.9 de la [UD5](../../ud5.md).

### 9. Investigación: pruebas automatizadas

> Este apartado no se explica en clase. Tendréis que investigarlo y documentarlo en la memoria.

Configurad Vitest y React Testing Library en el frontend y escribid al menos 6 pruebas:

- Que un componente muestra sus datos a partir de las props.
- Que un condicional funciona (por ejemplo, la etiqueta «No disponible»).
- Que un dato derivado se calcula bien.
- Que el formulario muestra un error cuando falta un campo obligatorio.
- Que un elemento interactivo responde al pulsarlo.
- Una prueba que simule una respuesta de la API, correcta o con error.

Las pruebas se ejecutan con `npm test` y todas tienen que pasar en la entrega.

### 10. Investigación: despliegue

> Este apartado no se explica en clase. Tendréis que investigarlo y documentarlo en la memoria.

Desplegad la aplicación para que se pueda usar desde Internet:

- El frontend en un servicio de alojamiento estático (Netlify, Vercel, GitHub Pages...).
- La API en un servicio que ejecute Node.js (Render, Railway...).
- La URL de la API desplegada se configura con variables de entorno, no escrita en el código.
- Recargar la página en cualquier ruta de la aplicación desplegada tiene que funcionar (apartado 5.10.3 de los apuntes).
- Si la API no admite peticiones desde el dominio del frontend, configurad CORS.

Incluid las URL de la aplicación y de la API en el `README.md`.

## Requisitos

- Diseño UX/UI completo antes de la implementación.
- API con dos recursos relacionados, CRUD completo de uno, validación y pruebas en un archivo `.http`.
- Capa de servicios, variables de entorno y los cuatro estados de interfaz en todas las vistas con datos.
- Al menos 6 rutas, con parámetros, anidadas, privadas, 404 y `useSearchParams`.
- Al menos dos contextos, uno con `useReducer`.
- Formularios controlados con validación en el cliente y en el servidor.
- Material UI con tema personalizado, modo claro y oscuro, al menos 12 componentes y diseño adaptable.
- Lighthouse de 90 o más en accesibilidad, ningún error en WAVE y `eslint-plugin-jsx-a11y` sin avisos.
- Al menos 6 pruebas automatizadas que pasan.
- Aplicación y API desplegadas.
- Ningún secreto en el repositorio.
- Etiqueta `v2` en `main`.

## Reparto en la pareja

| Persona A | Persona B |
|---|---|
| Personas, escenarios y mapa de navegación | Wireframes y guía de estilo |
| API: recursos, validación y archivo `.http` | Capa de servicios, *hook* de datos y estados de interfaz |
| Rutas, *layout*, rutas privadas y 404 | Contextos, `useReducer` y `localStorage` |
| Formularios y validación | Tema de Material UI y diseño adaptable |
| Accesibilidad: teclado, ARIA, Lighthouse y WAVE | Prueba con usuarios y mejoras |
| Pruebas automatizadas | Despliegue |

## Criterios de finalización

- El frontend y la API arrancan siguiendo el `README.md`, y la versión desplegada funciona.
- Recorrido completo que se debe poder demostrar: entrar en la aplicación → buscar y filtrar en el catálogo → abrir la ficha de un elemento → iniciar sesión al acceder a una página privada → crear un elemento con un error de validación y corregirlo → editarlo → eliminarlo con confirmación → cambiar a modo oscuro → recargar la página y comprobar que se conserva lo que debe.
- Toda la aplicación se puede usar solo con el teclado y se ve bien en móvil y en escritorio.
- Si la API está parada, la aplicación muestra un mensaje de error comprensible y no se queda en blanco.
- El historial de Git muestra el trabajo de las dos personas.

## Entrega

Además de lo indicado en el [contenido de cada entrega](../enunciado_proyecto.md#contenido-de-cada-entrega), la memoria incluirá:

- **Diseño:** personas, escenarios, mapa de navegación, wireframes y guía de estilo.
- **Arquitectura:** árbol de componentes, contextos y rutas.
- **API:** *prompts* utilizados, tabla de validación (prueba, resultado esperado, resultado obtenido, error encontrado y corrección) y lista de comprobación.
- **Accesibilidad:** capturas de Lighthouse y WAVE de cada vista, justificación de los atributos ARIA y resultado de la prueba con el teclado.
- **Usabilidad:** tareas de la prueba con usuarios, resultados y cambios realizados.
- **Investigaciones:** pruebas automatizadas (configuración, qué comprueba cada prueba y captura de la ejecución) y despliegue (servicios elegidos, pasos seguidos, configuración de variables de entorno y URL).

**Vídeo demostrativo** de entre 4 y 6 minutos en el que aparezcan los dos integrantes. Tiene que mostrar la aplicación en escritorio y en móvil, una navegación solo con el teclado y una breve explicación de la arquitectura. Se entrega mediante un enlace (Drive, YouTube oculto o similar).

Antes de entregar, clonad el repositorio en una carpeta nueva, seguid las instrucciones del `README.md` y comprobad que todo funciona.

---

[← Versión 1](version_1.md)

{% endraw %}
