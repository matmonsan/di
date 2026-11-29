---
title: Simulacro de examen UD4. Programación de componentes en React
description: "<strong>Módulo:</strong> Desarrollo de Interfaces <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
{% raw %}

[⌂ Volver al inicio](index.md)

## Instrucciones

- Duración aproximada: 1 hora y 45 minutos.
- Crea un proyecto de Vite llamado `examen-ud4` y entrégalo sin la carpeta `node_modules`.

---

## Ejercicio. El tiempo en tu ciudad

Crea con componentes de React un panel del tiempo que se vea como en la imagen:

![Panel del tiempo: cabecera verde oliva con el nombre de la ciudad y un botón Actualizar; bloque Ahora con la temperatura grande y sus datos; previsión de 7 días en fila, con los días de lluvia en verde claro y el sábado marcado como máxima de la semana; media de las máximas; lista de dos avisos con un borde de color; y pie de página](./assets/img/examen-ud4.png)

Copia estos datos en `src/data/tiempo.js`:

```js
export const actual = { temperatura: 18, sensacion: 16, estado: "Parcialmente nublado", humedad: 55, viento: 12 };

export const prevision = [
  { dia: "Lunes", max: 21, min: 9, lluvia: 10 },
  { dia: "Martes", max: 19, min: 10, lluvia: 60 },
  { dia: "Miércoles", max: 16, min: 8, lluvia: 80 },
  { dia: "Jueves", max: 18, min: 7, lluvia: 30 },
  { dia: "Viernes", max: 23, min: 11, lluvia: 0 },
  { dia: "Sábado", max: 25, min: 12, lluvia: 0 },
  { dia: "Domingo", max: 22, min: 11, lluvia: 20 },
];

export const avisos = [
  { id: 1, nivel: "amarillo", texto: "Lluvias de hasta 15 mm el miércoles" },
  { id: 2, nivel: "naranja", texto: "Rachas de viento de hasta 70 km/h el martes" },
];
```

### Requisitos

1. Crea los componentes necesarios, cada uno en su archivo dentro de `src/components/` y con su propio `.module.css`. La cabecera recibe el nombre de la ciudad por props.
2. Define en `index.css` variables para los colores y el espaciado (fondo, texto, color principal, borde y espacio) y úsalas en los módulos.
3. En la cabecera, el título y el botón están en los extremos (`display: flex` con `justify-content: space-between`). Al pulsar «Actualizar» se muestra un `alert` con el texto «Datos actualizados».
4. El bloque «Ahora» muestra la temperatura en grande a la izquierda y el resto de datos en una lista a la derecha.
5. La previsión muestra los 7 días en una fila, todos del mismo ancho (`display: flex` y `flex: 1` en cada día). Cada día muestra:
   - Las tres primeras letras de su nombre («Lun», «Mar»...), obtenidas del dato con `slice`.
   - La máxima, la mínima en gris y la probabilidad de lluvia.
   - Fondo verde claro si la probabilidad de lluvia es del 50 % o más, con una clase del módulo.
   - El texto «Máx. semana» solo en el día con la máxima más alta. Ese día se calcula a partir de los datos.
6. Al pulsar un día se muestra un `alert` con su nombre completo y sus datos: «Martes: máxima 19 °C, mínima 10 °C, 60 % de lluvia».
7. Debajo de los días se muestra la media de las máximas con un decimal.
8. El título de los avisos muestra cuántos hay: «Avisos (2)». Cada aviso tiene un borde izquierdo de color según su nivel, con una clase del módulo para cada nivel. Si no hay avisos, se muestra «No hay avisos».

Se valorará que la página se vea como en la imagen, la división en componentes, el uso de props, listas y condicionales, y que los estilos estén en módulos.

{% endraw %}

{% comment %} GUIA DE CORRECCION OCULTA. Para publicarla, borra esta linea, la siguiente y la ultima linea del archivo. {% endcomment %}
{% comment %}
{% raw %}

---

## Guía de corrección

Esta es la solución que seguiremos en clase. No es la única válida: los nombres de los componentes, de las clases y los valores exactos de los estilos pueden cambiar. Lo que se comprueba es lo que pide cada requisito y lo que recoge la rúbrica.

### Reparto de la corrección

La corrección es anónima: cada proyecto tiene un número y nadie corrige el suyo. Tu profesor te dirá en privado tu número; no se lo digas a nadie.

1. Busca tu número en la primera columna.
2. Abre el **proyecto que corriges**, descárgalo y arráncalo con `npm install` y `npm run dev`.
3. Rellena la **rúbrica que rellenas**: elige un nivel en cada criterio y explica el motivo en «Observaciones». Sigue esta guía para decidir el nivel.
4. Cuando todos hayan terminado, abre **tu nota** para ver cómo te han corregido. No la modifiques.

| Tu nº | Corriges el nº | Proyecto que corriges | Rúbrica que rellenas | Tu nota |
|:---:|:---:|---|---|---|
| 1 | 6 | [Proyecto 06](https://drive.google.com/file/d/1VfokCR9w_816M35VwTAWOgkV-_SfJ1oI/view) | [Rúbrica 06](https://docs.google.com/spreadsheets/d/1xvPMXING96W8AilRACnMLuJyPf3zlQhPavjnK6ogh7A/edit) | [Nota](https://docs.google.com/spreadsheets/d/1naHy5un2Fji8NW8M8nzyQbsF9dMHBl39Zgl9JMKmjD8/edit) |
| 2 | 9 | [Proyecto 09](https://drive.google.com/file/d/1Adb4BY3dH8-duF1-5w75fRH__VaPr2uP/view) | [Rúbrica 09](https://docs.google.com/spreadsheets/d/1nzpmr_cavuJOwEhtauvZ_lBEOjTjCCbjKiFcieTq5LM/edit) | [Nota](https://docs.google.com/spreadsheets/d/1Inx4slRWUWAL03WRPRSUzWA7Ytk6jTck4QnPYWl6iEI/edit) |
| 3 | 1 | [Proyecto 01](https://drive.google.com/file/d/102T3xLi3bXUjMUfMFbT4_qPuD6dx-7mg/view) | [Rúbrica 01](https://docs.google.com/spreadsheets/d/1naHy5un2Fji8NW8M8nzyQbsF9dMHBl39Zgl9JMKmjD8/edit) | [Nota](https://docs.google.com/spreadsheets/d/1i1vr9xJe5pYw1rfqIgzEbFHA4OPHiVe8dZQ1bl14m08/edit) |
| 4 | 7 | [Proyecto 07](https://drive.google.com/file/d/1N3MvMGF7sehhEsW2rGVlFUAp5Pjk1XH3/view) | [Rúbrica 07](https://docs.google.com/spreadsheets/d/1TaQ65pJle26_IOU5uo05_pfjU4blTdyFVxCGSjr5PQM/edit) | [Nota](https://docs.google.com/spreadsheets/d/1AMGcFv_6UJqSejwoXcjwMuH6Cppw53Qo9mlr18ANtXM/edit) |
| 5 | 3 | [Proyecto 03](https://drive.google.com/file/d/1cIoC3xGaLCAJnUi9Va6l_zmL3igaqOXp/view) | [Rúbrica 03](https://docs.google.com/spreadsheets/d/1i1vr9xJe5pYw1rfqIgzEbFHA4OPHiVe8dZQ1bl14m08/edit) | [Nota](https://docs.google.com/spreadsheets/d/1y-MXSCsHw-KPMiqaWt3qGyh6oSqDx5ZWnzni2ZuarUw/edit) |
| 6 | 8 | [Proyecto 08](https://drive.google.com/file/d/1vqfucBkDRxWpVxkIKosnbsflikHsfTQ6/view) | [Rúbrica 08](https://docs.google.com/spreadsheets/d/16BEBbeUGvWFQYY-jil4GgHmTof6IvoaTgQuJr5j8fBo/edit) | [Nota](https://docs.google.com/spreadsheets/d/1xvPMXING96W8AilRACnMLuJyPf3zlQhPavjnK6ogh7A/edit) |
| 7 | 5 | [Proyecto 05](https://drive.google.com/file/d/118-Dbux2D93jUnvTK_Kk6thMDQYs9gyn/view) | [Rúbrica 05](https://docs.google.com/spreadsheets/d/1y-MXSCsHw-KPMiqaWt3qGyh6oSqDx5ZWnzni2ZuarUw/edit) | [Nota](https://docs.google.com/spreadsheets/d/1TaQ65pJle26_IOU5uo05_pfjU4blTdyFVxCGSjr5PQM/edit) |
| 8 | 11 | [Proyecto 11](https://drive.google.com/file/d/1LSOqIfTPqtgoz_QkBB0vIrejQdYtXUY-/view) | [Rúbrica 11](https://docs.google.com/spreadsheets/d/1yOZFbttcIl0c5bRwIrsveVDDbV2JRsp043vHC00GrYg/edit) | [Nota](https://docs.google.com/spreadsheets/d/16BEBbeUGvWFQYY-jil4GgHmTof6IvoaTgQuJr5j8fBo/edit) |
| 9 | 10 | [Proyecto 10](https://drive.google.com/file/d/1TWy2YpBy2vVGICQvlhFZT4Ab0rfvJvKG/view) | [Rúbrica 10](https://docs.google.com/spreadsheets/d/1_ygQ_zgLeTBSCq6ZfxaxWs8nNVPkEWoiayvQYxkaRl0/edit) | [Nota](https://docs.google.com/spreadsheets/d/1nzpmr_cavuJOwEhtauvZ_lBEOjTjCCbjKiFcieTq5LM/edit) |
| 10 | 4 | [Proyecto 04](https://drive.google.com/file/d/1POSXelpR37hhjPd_CJ4tpbfmfv3iVpoS/view) | [Rúbrica 04](https://docs.google.com/spreadsheets/d/1AMGcFv_6UJqSejwoXcjwMuH6Cppw53Qo9mlr18ANtXM/edit) | [Nota](https://docs.google.com/spreadsheets/d/1_ygQ_zgLeTBSCq6ZfxaxWs8nNVPkEWoiayvQYxkaRl0/edit) |
| 11 | 2 | [Proyecto 02](https://drive.google.com/file/d/1T9oBQc_2UdNjb6au1iPdlA-_HX50pGQ_/view) | [Rúbrica 02](https://docs.google.com/spreadsheets/d/1Inx4slRWUWAL03WRPRSUzWA7Ytk6jTck4QnPYWl6iEI/edit) | [Nota](https://docs.google.com/spreadsheets/d/1yOZFbttcIl0c5bRwIrsveVDDbV2JRsp043vHC00GrYg/edit) |

### 1. Crear el proyecto

```bash
npm create vite@latest examen-ud4 -- --template react
cd examen-ud4
npm install
npm run dev
```

Después, limpia la plantilla:

- Borra `src/App.css` y la carpeta `src/assets/`.
- Deja `src/main.jsx` como está: ya importa `index.css` y monta `<App />`.
- Vacía `src/index.css`, que reescribiremos en el apartado 3.

### 2. Estructura de archivos

```text
examen-ud4/
├── index.html
├── package.json
└── src/
    ├── main.jsx
    ├── index.css
    ├── App.jsx
    ├── App.module.css
    ├── data/
    │   └── tiempo.js
    └── components/
        ├── Cabecera.jsx
        ├── Cabecera.module.css
        ├── Tarjeta.jsx
        ├── Tarjeta.module.css
        ├── Ahora.jsx
        ├── Ahora.module.css
        ├── Prevision.jsx
        ├── Prevision.module.css
        ├── Dia.jsx
        ├── Dia.module.css
        ├── Media.jsx
        ├── Media.module.css
        ├── Avisos.jsx
        ├── Avisos.module.css
        ├── Pie.jsx
        └── Pie.module.css
```

Las tres secciones blancas («Ahora», «Próximos 7 días» y «Avisos») tienen el mismo aspecto: fondo blanco, borde, relleno y un título verde. En lugar de repetir ese CSS en tres módulos, creamos un componente `Tarjeta` que pinta el marco y el título, y recibe el contenido con `children`.

`src/data/tiempo.js` es el del enunciado, copiado tal cual.

### 3. Variables CSS (`src/index.css`)

Requisito 2. Las variables se definen en `:root` para que estén disponibles en todos los módulos.

```css
:root {
  --color-fondo: #f2f2f2;
  --color-texto: #222;
  --color-principal: #5a6b2e;
  --color-borde: #ccc;
  --espacio: 20px;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background-color: var(--color-fondo);
  color: var(--color-texto);
}
```

### 4. `App.jsx`

`App` solo importa los datos y compone la página. La ciudad llega a la cabecera por props (requisito 1).

```jsx
import Cabecera from "./components/Cabecera";
import Ahora from "./components/Ahora";
import Prevision from "./components/Prevision";
import Avisos from "./components/Avisos";
import Pie from "./components/Pie";
import { actual, prevision, avisos } from "./data/tiempo";
import styles from "./App.module.css";

const App = () => (
  <>
    <Cabecera ciudad="Jaén" />
    <main className={styles.contenido}>
      <Ahora datos={actual} />
      <Prevision dias={prevision} />
      <Avisos avisos={avisos} />
    </main>
    <Pie />
  </>
);

export default App;
```

```css
/* App.module.css */
.contenido {
  max-width: 860px;
  margin: 0 auto;
  padding: var(--espacio);
}
```

### 5. Cabecera

Requisito 3. `display: flex` con `justify-content: space-between` lleva el título a la izquierda y el botón a la derecha.

```jsx
// Cabecera.jsx
import styles from "./Cabecera.module.css";

const Cabecera = ({ ciudad }) => {
  const actualizar = () => alert("Datos actualizados");

  return (
    <header className={styles.cabecera}>
      <h1 className={styles.titulo}>El tiempo en {ciudad}</h1>
      <button className={styles.boton} onClick={actualizar}>
        Actualizar
      </button>
    </header>
  );
};

export default Cabecera;
```

```css
/* Cabecera.module.css */
.cabecera {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--espacio);
  background-color: var(--color-principal);
  color: white;
}

.titulo {
  margin: 0;
  font-size: 32px;
}

.boton {
  padding: 8px 18px;
  border: 1px solid var(--color-borde);
  background-color: white;
  color: var(--color-principal);
  font-size: 16px;
  cursor: pointer;
}
```

> **Error frecuente:** escribir `onClick={alert("Datos actualizados")}`. Así el `alert` se ejecuta al pintar el componente, no al pulsar. A `onClick` se le pasa una función: `onClick={actualizar}` o `onClick={() => alert("...")}`.

### 6. Tarjeta

```jsx
// Tarjeta.jsx
import styles from "./Tarjeta.module.css";

const Tarjeta = ({ titulo, children }) => (
  <section className={styles.tarjeta}>
    <h2 className={styles.titulo}>{titulo}</h2>
    {children}
  </section>
);

export default Tarjeta;
```

```css
/* Tarjeta.module.css */
.tarjeta {
  margin-bottom: var(--espacio);
  padding: var(--espacio);
  border: 1px solid var(--color-borde);
  background-color: white;
}

.titulo {
  margin: 0 0 var(--espacio);
  color: var(--color-principal);
  font-size: 24px;
}
```

### 7. Bloque «Ahora»

Requisito 4. La temperatura y la lista van en un contenedor flex: la temperatura a la izquierda y la lista a la derecha.

```jsx
// Ahora.jsx
import Tarjeta from "./Tarjeta";
import styles from "./Ahora.module.css";

const Ahora = ({ datos }) => (
  <Tarjeta titulo="Ahora">
    <div className={styles.ahora}>
      <p className={styles.temperatura}>{datos.temperatura} °C</p>
      <ul className={styles.datos}>
        <li>{datos.estado}</li>
        <li>Sensación térmica: {datos.sensacion} °C</li>
        <li>Humedad: {datos.humedad} %</li>
        <li>Viento: {datos.viento} km/h</li>
      </ul>
    </div>
  </Tarjeta>
);

export default Ahora;
```

```css
/* Ahora.module.css */
.ahora {
  display: flex;
  align-items: center;
  gap: calc(var(--espacio) * 2);
}

.temperatura {
  margin: 0;
  font-size: 80px;
  font-weight: bold;
}

.datos {
  margin: 0;
  font-size: 20px;
  line-height: 1.6;
}
```

### 8. Previsión

Requisito 5. Aquí se calcula la máxima de la semana **a partir de los datos**: `map` saca un array con las máximas y `Math.max(...)` se queda con la mayor. Después, cada día recibe `esMaxima` como prop.

```jsx
// Prevision.jsx
import Tarjeta from "./Tarjeta";
import Dia from "./Dia";
import Media from "./Media";
import styles from "./Prevision.module.css";

const Prevision = ({ dias }) => {
  const maxSemana = Math.max(...dias.map((d) => d.max));

  return (
    <Tarjeta titulo="Próximos 7 días">
      <div className={styles.dias}>
        {dias.map((d) => (
          <Dia
            key={d.dia}
            dia={d.dia}
            max={d.max}
            min={d.min}
            lluvia={d.lluvia}
            esMaxima={d.max === maxSemana}
          />
        ))}
      </div>
      <Media dias={dias} />
    </Tarjeta>
  );
};

export default Prevision;
```

```css
/* Prevision.module.css */
.dias {
  display: flex;
  gap: 10px;
}
```

> Los datos no tienen `id`, pero el nombre del día no se repite, así que sirve como `key`. Usar el índice del `map` también se acepta aquí, porque la lista no cambia.

### 9. Día

Requisitos 5 y 6. Cada día ocupa el mismo ancho con `flex: 1`. La clase `lluvioso` se añade solo si la lluvia es del 50 % o más, y «Máx. semana» se pinta con `&&` solo si `esMaxima` es `true`.

```jsx
// Dia.jsx
import styles from "./Dia.module.css";

const Dia = ({ dia, max, min, lluvia, esMaxima }) => {
  const mostrarDatos = () =>
    alert(`${dia}: máxima ${max} °C, mínima ${min} °C, ${lluvia} % de lluvia`);

  const clases = lluvia >= 50 ? `${styles.dia} ${styles.lluvioso}` : styles.dia;

  return (
    <div className={clases} onClick={mostrarDatos}>
      <p className={styles.nombre}>{dia.slice(0, 3)}</p>
      <p className={styles.max}>{max}°</p>
      <p className={styles.min}>{min}°</p>
      <p className={styles.lluvia}>{lluvia} %</p>
      {esMaxima && <p className={styles.etiqueta}>Máx. semana</p>}
    </div>
  );
};

export default Dia;
```

```css
/* Dia.module.css */
.dia {
  flex: 1;
  padding: 10px;
  border: 1px solid var(--color-borde);
  text-align: center;
  cursor: pointer;
}

.dia p {
  margin: 0;
}

.lluvioso {
  background-color: #e6ecd3;
}

.nombre {
  font-size: 18px;
  font-weight: bold;
}

.max {
  font-size: 22px;
}

.min {
  color: gray;
  font-size: 18px;
}

.lluvia {
  margin-top: 4px;
  font-size: 14px;
}

.etiqueta {
  color: red;
  font-size: 12px;
  font-weight: bold;
}
```

> **Comprobaciones rápidas:** `"Miércoles".slice(0, 3)` devuelve `"Mié"` y `"Sábado".slice(0, 3)` devuelve `"Sáb"`. Solo el martes (60 %) y el miércoles (80 %) llegan al 50 %, así que son los únicos días verdes.

### 10. Media de las máximas

Requisito 7. `reduce` suma las máximas, se divide entre el número de días y `toFixed(1)` deja un decimal: 144 / 7 = 20,571… → `20.6`.

```jsx
// Media.jsx
import styles from "./Media.module.css";

const Media = ({ dias }) => {
  const suma = dias.reduce((total, d) => total + d.max, 0);
  const media = (suma / dias.length).toFixed(1);

  return <p className={styles.media}>Media de las máximas: {media} °C</p>;
};

export default Media;
```

```css
/* Media.module.css */
.media {
  margin: var(--espacio) 0 0;
  font-size: 18px;
}
```

### 11. Avisos

Requisito 8. El título usa `avisos.length`. Cada aviso tiene la clase común `aviso` y la de su nivel: `styles[aviso.nivel]` busca en el módulo la clase `amarillo` o `naranja` según el dato. Si el array está vacío, se muestra «No hay avisos».

```jsx
// Avisos.jsx
import Tarjeta from "./Tarjeta";
import styles from "./Avisos.module.css";

const Avisos = ({ avisos }) => (
  <Tarjeta titulo={`Avisos (${avisos.length})`}>
    {avisos.length === 0 ? (
      <p>No hay avisos</p>
    ) : (
      <ul className={styles.lista}>
        {avisos.map((aviso) => (
          <li key={aviso.id} className={`${styles.aviso} ${styles[aviso.nivel]}`}>
            <strong>Aviso {aviso.nivel}:</strong> {aviso.texto}
          </li>
        ))}
      </ul>
    )}
  </Tarjeta>
);

export default Avisos;
```

```css
/* Avisos.module.css */
.lista {
  margin: 0;
  padding: 0;
  list-style: none;
}

.aviso {
  margin-bottom: 10px;
  padding: 8px 14px;
  border-left: 6px solid var(--color-borde);
  background-color: #f9f9f9;
  font-size: 18px;
}

.amarillo {
  border-left-color: #f5c400;
}

.naranja {
  border-left-color: #ff8000;
}
```

> Para comprobar el mensaje «No hay avisos», cambia temporalmente en `App.jsx` `avisos={avisos}` por `avisos={[]}`. El título debe pasar a «Avisos (0)».

### 12. Pie

```jsx
// Pie.jsx
import styles from "./Pie.module.css";

const Pie = () => <footer className={styles.pie}>Datos de ejemplo · 2026</footer>;

export default Pie;
```

```css
/* Pie.module.css */
.pie {
  margin-top: var(--espacio);
  padding: var(--espacio);
  border-top: 1px solid var(--color-borde);
  text-align: center;
}
```

### 13. Entrega

Borra la carpeta `node_modules` y comprime la carpeta `examen-ud4`. Quien corrija la recupera con `npm install`.

### Cómo corregir con la rúbrica

Abre el proyecto con `npm install` y `npm run dev` y revisa cada criterio así:

| # | Criterio | Qué mirar | Errores habituales |
|---|---|---|---|
| 1 | Componentes y CSS Modules | Carpeta `src/components/`: un `.jsx` y un `.module.css` por componente. `App.jsx` solo compone. La ciudad llega como prop. | Todo en `App.jsx`. Un único CSS global. Escribir «Jaén» dentro de la cabecera en vez de pasarlo por props. |
| 2 | Variables CSS | `:root` en `index.css` con las cinco variables y `var(...)` en los módulos. | Definirlas y no usarlas. Repetir `#5a6b2e` en varios módulos. |
| 3 | Cabecera | Título y botón en los extremos. Pulsar «Actualizar». | `onClick={alert(...)}` (sale al cargar). Alinear con `float` o márgenes. |
| 4 | Bloque «Ahora» | Temperatura grande a la izquierda y lista `ul` a la derecha con datos de `actual`. | Escribir los números en el JSX en vez de leerlos de `actual`. Olvidar las unidades. |
| 5 | Previsión en fila | `map` con `key`, `display: flex` en el contenedor y `flex: 1` en cada día. | Escribir los 7 días a mano. Falta la `key` (aviso en la consola). Anchos distintos. |
| 6 | Contenido del día | `slice(0, 3)`, máxima, mínima en gris y % de lluvia. | Escribir «Lun», «Mar»… a mano. Mínima sin gris. |
| 7 | Días de lluvia | Clase del módulo puesta con condición `>= 50`. | Usar `> 50`. Usar `style={{ ... }}` en vez de una clase. |
| 8 | «Máx. semana» | `Math.max` o `reduce` sobre los datos y `&&` o ternario en el día. | `dia === "Sábado"`: funciona con estos datos, pero no se calcula. Cuenta como Parcial. |
| 9 | Clic en un día | Pulsar el martes: «Martes: máxima 19 °C, mínima 10 °C, 60 % de lluvia». | Mostrar la abreviatura en vez del nombre completo. Formato distinto. |
| 10 | Media | Debe salir `20.6`. | Sin `toFixed(1)` sale `20.571428571428573`. Escribir `20.6` a mano. |
| 11 | Avisos | Título con el número, borde de color por nivel y probar con `[]`. | Escribir «Avisos (2)» a mano. Un único color de borde. Olvidar el caso vacío. |
| 12 | Aspecto y entrega | Comparar con la imagen. Nombre `examen-ud4` y sin `node_modules`. | Entregar con `node_modules`. Proyecto con otro nombre o que no arranca. |

{% endraw %}
{% endcomment %}
