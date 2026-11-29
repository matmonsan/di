---
title: Proyecto en parejas - Aplicación React
description: "<strong>Módulo:</strong> Desarrollo de Interfaces <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
{% raw %}

[⌂ Volver al inicio](../index.md)

Durante el segundo trimestre desarrollaréis en parejas una aplicación web con React sobre una temática que elegiréis vosotros. Algunas propuestas:

- **Biblioteca del instituto:** catálogo de libros, préstamos y reservas.
- **Reserva de aulas y recursos:** disponibilidad y reservas por franja horaria.
- **Gestor de incidencias TIC del centro:** alta, asignación y seguimiento.
- **Aula de convivencia:** registro de derivaciones del alumnado, profesorado de guardia, tareas asignadas y seguimiento de cada caso.
- **Torneos del recreo:** equipos, calendario de partidos y clasificación.
- **Actividades extraescolares y complementarias:** calendario de salidas, grupos participantes, autorizaciones y plazas disponibles.
- **Prácticas en empresa:** empresas colaboradoras, plazas ofertadas, asignación del alumnado y seguimiento de las visitas del tutor.

Se admiten propuestas propias relacionadas con el instituto y de complejidad equivalente. La temática se comunicará al profesor antes de empezar.

El proyecto es evolutivo: la versión 2 se construye sobre la versión 1, no desde cero. Al final, la aplicación tendrá:

1. Una interfaz dividida en componentes reutilizables que reciben datos por props, con listas, condicionales, estilos y eventos.
2. Estado y efectos con *hooks*, formularios validados y estado global con Context API.
3. Varias páginas con React Router, incluidas rutas con parámetros, anidadas y privadas.
4. Un diseño adaptable y accesible construido con Material UI.
5. Una API REST propia en Node.js con Express, generada con ayuda de IA y validada, de la que la aplicación lee y guarda los datos.

La mayoría de los contenidos se trabajan en clase en las unidades [UD4](../ud4.md) y [UD5](../ud5.md). Las partes que no se explican en clase aparecen marcadas como Investigación: son obligatorias y en la memoria tendréis que contar qué habéis aprendido, cómo lo habéis aplicado y qué fuentes habéis consultado.

> **Importante:** las funcionalidades se incorporan de forma gradual. En cada versión solo se pide lo que corresponde a ese momento.

---

## Trabajo en parejas y control de versiones

La composición de las parejas se publicará en Moodle. Si el número de alumnos es impar, habrá un grupo de tres.

Cada persona trabajará en su propia rama de Git y el código se integrará mediante *pull requests* revisados por el compañero. Cómo organizar las ramas, proteger la rama principal, revisar el código y resolver conflictos es una Investigación de la [Versión 1](versiones/version_1.md).

Cada versión incluye un apartado Reparto en la pareja con una propuesta orientativa. Podéis cambiarla, pero:

- Los dos tenéis que programar en todas las versiones.
- El historial de *commits* y *pull requests* tiene que reflejar el trabajo de cada uno.
- En cada entrega, cualquiera de los dos tiene que poder explicar cualquier parte del proyecto.

La nota de cada versión se calcula sobre el trabajo de la pareja y se ajusta de forma individual según la participación en el repositorio y las explicaciones en la defensa.

---

## ¿Qué aplicación hay que construir?

El proyecto tiene dos versiones, una por unidad:

1. **Versión 1. Componentes en React (UD4, enero).** La interfaz completa de la aplicación, dividida en componentes, con los datos en archivos JavaScript del propio proyecto. Todavía no hay estado, ni rutas, ni servidor: la página muestra los datos, reacciona a los eventos y se ve bien.
2. **Versión 2. Aplicación completa (UD5, de finales de enero a febrero).** La versión 1 se convierte en una aplicación real: se diseña la experiencia de usuario, los datos pasan a una API propia, se añaden estado, formularios, rutas, Context API y Material UI, y se comprueba la accesibilidad.

### Datos de la aplicación

Cada pareja elige los nombres y las características de sus datos según su temática. Por ejemplo, en una biblioteca el elemento principal es el libro, sus categorías son los géneros y el recurso relacionado son los préstamos. Como mínimo habrá:

- **Categorías**, que agrupan los elementos.
- **Elementos principales**, con identificador, nombre, descripción, imagen, categoría, fecha, una valoración o prioridad, un indicador de disponible o activo, un indicador de destacado y al menos dos atributos propios de la temática.
- **Recurso relacionado** con los elementos (préstamos, reservas, comentarios, partidos...), que aparece en la versión 2.
- **Usuarios**, con al menos dos tipos de acceso (por ejemplo, visitante y usuario registrado), también en la versión 2.

---

## Investigaciones del proyecto

| Versión | Investigación |
|---|---|
| [Versión 1](versiones/version_1.md) | Git con ramas: una rama por persona, *pull requests*, revisión de código, protección de ramas y etiquetas |
| [Versión 2](versiones/version_2.md) | Pruebas automatizadas de componentes con Vitest y React Testing Library |
| [Versión 2](versiones/version_2.md) | Despliegue de la aplicación y de la API |

---

## Cronología de versiones y plan de entregas

Cada versión añade una parte al proyecto. No se trata de hacer dos aplicaciones distintas. Cada página de versión incluye una planificación orientativa por semanas.

- [**Versión 1 (Componentes en React)**](versiones/version_1.md): diseño de los datos, repositorio con una rama por persona, proyecto Vite, componentes y props, listas y condicionales, estilos con módulos CSS y eventos. Investigación. → FECHA DE ENTREGA: 24/01/2027
- [**Versión 2 (Aplicación completa)**](versiones/version_2.md): diseño UX/UI, API propia, *hooks*, formularios, React Router, Context API, Material UI, diseño adaptable, accesibilidad y usabilidad. Investigaciones. → FECHA DE ENTREGA: 28/02/2027
- [**Defensa final del proyecto**](#defensa-final-del-proyecto): presentación de la aplicación por la pareja y preguntas individuales, después de la versión 2. → FECHA: semana del 1 al 5 de marzo, antes de empezar la formación en empresa. El día de cada pareja se publicará en Moodle

---

## Estructura del repositorio

Cada pareja tendrá un único repositorio. En la versión 1 solo existe la carpeta `frontend/`; en la versión 2 se añade `api/`.

```text
nombre-del-proyecto/
├── frontend/                # Proyecto Vite con React
├── api/                     # API REST con Express (versión 2)
├── docs/
│   └── memorias/            # Memorias en PDF de cada versión
├── .gitignore
└── README.md                # Temática, integrantes e instrucciones para arrancar el proyecto
```

---

## Contenido de cada entrega

Cada versión se entrega en Moodle. Basta con una entrega por pareja, indicando los nombres de los dos:

1. La URL del repositorio y el nombre de la etiqueta de la versión (`v1` o `v2`) creada en la rama `main`.
2. La memoria en PDF, que también estará en `docs/memorias/`, con:
   - Portada con el nombre de la aplicación y de los dos integrantes.
   - Los cambios realizados, capturas de las pruebas y las evidencias que pida el apartado Entrega de la versión.
   - Para cada investigación, un apartado propio: qué habéis elegido y por qué, cómo funciona, cómo lo habéis aplicado, qué problemas habéis encontrado y qué fuentes habéis consultado.
   - Una tabla con el reparto del trabajo: qué ha hecho cada persona, con enlaces a sus *pull requests*.
   - La declaración del uso de herramientas de IA: qué herramienta, para qué y qué habéis revisado o cambiado del resultado.
3. En la versión 2, el vídeo demostrativo descrito en su apartado Entrega.

Después de cada entrega, el profesor podrá hacer, si lo considera necesario, una defensa con la pareja o con cada persona, en la que puede pedir que se explique o modifique cualquier parte del código.

---

## Defensa final del proyecto

Después de la versión 2, en la semana del 1 al 5 de marzo, antes de empezar la formación en empresa. El día de cada pareja se publicará en Moodle. Es obligatoria para los dos integrantes:

1. La pareja presenta la aplicación en unos 15 minutos y hablan los dos: temática, decisiones de diseño, arquitectura y un recorrido completo, en escritorio y en móvil.
2. Cada persona explica al menos una de las investigaciones.
3. El profesor pregunta a cada persona por separado sobre cualquier parte del frontend o de la API, y puede pedir una pequeña modificación en directo.

La aplicación se mostrará funcionando desde la etiqueta `v2`.

---

## Normativa de evaluación de las entregas

### Contenidos evaluados en cada versión

| Versión | Contenidos que se evalúan |
|---|---|
| Versión 1 | Proyecto con Vite, JSX, componentes y props, `children` y composición, validación de props, listas con `key`, renderizado condicional, datos derivados, módulos CSS y variables CSS, y eventos. Investigación: Git con ramas. |
| Versión 2 | Diseño UX/UI, `useState`, `useEffect` y *hooks* personalizados, formularios controlados y validación, Context API y `useReducer`, React Router, Material UI, diseño adaptable, accesibilidad y usabilidad, y API REST validada y consumida desde React. Investigaciones: pruebas automatizadas y despliegue. |

### Normas

1. **Control de versiones con Git.** Es obligatorio y la entrega se hará mediante un repositorio remoto (GitHub, GitLab...) al que el profesor tenga acceso. Cada persona trabajará en su propia rama. Se valorará el desarrollo incremental a través del historial de *commits*, *pull requests* y etiquetas. No se aceptarán proyectos con uno o muy pocos *commits* subidos al final.
2. **Trabajo individual dentro de la pareja.** Si el repositorio muestra que una persona no ha participado en una versión, o no sabe explicar el código cuando se le pregunta, su nota en esa versión podrá ser distinta a la de su compañero, hasta un 0,0.
3. **Documentación en PDF.** Cada versión incluye su memoria. Una investigación que no esté documentada se considerará no realizada.
4. **Defensas.** La defensa final es obligatoria para los dos integrantes. Las defensas de cada entrega quedan a criterio del profesor.

   > Si el código entregado no coincide con lo que se muestra en una defensa, esa versión se calificará automáticamente con un 0,0.

5. **Nada de secretos en el repositorio.** No se suben claves ni contraseñas. Si hacen falta variables de entorno, se incluye un archivo de ejemplo (`.env.example`) y se explica la configuración en el `README.md`.
6. **El proyecto tiene que arrancar.** Siguiendo el `README.md`, el profesor tiene que poder arrancar el proyecto en su equipo. Si no arranca, la versión se calificará solo con lo que se pueda comprobar en la memoria y, en su caso, en la defensa.
7. **Plazos.** No se admiten entregas fuera de plazo.

{% endraw %}
