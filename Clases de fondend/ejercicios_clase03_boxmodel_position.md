# Ejercicios Cortos — Box Model, Position y Layout

> **Cómo trabajar:** Cada ejercicio es independiente. Crear un archivo `ejercicioNN.html` por ejercicio. Escribir `!` + Tab para el esqueleto, y escribir el CSS dentro de una etiqueta `<style>` en el `<head>` — sin archivo externo, para ir rápido.
>
> El objetivo de estos ejercicios es **ver el efecto inmediatamente** y entender qué hace cada propiedad. No importa que quede "lindo" — importa que funcione como se describe.

---

## Bloque A — El Box Model

### A01 — Tu primera caja

Crear un `<div>` con la clase `caja`. Darle:

- `width: 200px`
- `height: 200px`
- `background-color: black`

**¿Qué ves?** Un cuadrado negro de 200x200px.

---

### A02 — Agregarle borde

Partir del ejercicio anterior. Agregarle al `<div>`:

- `border: 4px solid gray`

**Pregunta:** ¿Cuánto mide el cuadrado ahora incluyendo el borde? ¿208px o 200px? Inspeccionalo con Dev Tools y verificá.

---

### A03 — El problema del tamaño real

Crear dos `<div>`: `.caja-a` y `.caja-b`. A los dos darles `width: 200px`, `height: 100px`, `border: 10px solid black`.

- A `.caja-a` NO le agregues `box-sizing`.
- A `.caja-b` agregale `box-sizing: border-box`.

Inspeccioná ambas en Dev Tools.

**Pregunta:** ¿Cuál mide exactamente 200px de ancho? ¿Por qué la otra es más grande?

---

### A04 — Padding visible

Crear un `<div>` con texto adentro. Darle `background-color: #ddd` y `border: 2px solid black`. Primero sin padding. Luego ir agregando:

1. `padding: 8px` → observar
2. `padding: 8px 32px` → observar
3. `padding: 40px 8px 8px 8px` → observar

**¿Qué ves?** Cómo el padding empuja el contenido hacia adentro del borde.

---

### A05 — Margin entre cajas

Crear tres `<div>` con clase `bloque`, fondo gris claro y borde negro. Sin margin, están pegados. Luego:

1. Agregar `margin-bottom: 20px` → separación vertical
2. Cambiar a `margin: 20px` → separación en todos lados
3. Agregar `width: 300px` y `margin: 20px auto` → centrado horizontal

**¿Qué ves?** Cómo `margin: auto` centra un elemento de ancho fijo.

---

### A06 — Collapsing margins

Crear dos `<div>`, el primero con `margin-bottom: 40px` y el segundo con `margin-top: 20px`.

**Pregunta:** ¿Cuánto espacio hay entre los dos? ¿60px o 40px? Verificá con Dev Tools.

> El espacio es 40px — los márgenes verticales colapsan al valor mayor, no se suman.

---

### A07 — Border radius

Crear un `<div>` de `100px x 100px` con `background-color: black`. Ir agregando:

1. `border-radius: 8px` → esquinas levemente redondeadas
2. `border-radius: 20px` → más redondeado
3. `border-radius: 50%` → círculo perfecto

---

### A08 — Reset universal

Crear una página con un `<h1>`, un `<p>` y un `<ul>` con tres `<li>`. Inspeccioná el `<body>` y el `<h1>` en Dev Tools — verás que el navegador les aplica margin y padding por defecto.

Luego agregar al CSS:

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```

**¿Qué cambia?** Todo el espacio por defecto desaparece. Eso es el reset. A partir de acá, todo el espaciado lo controlamos nosotros.

---

## Bloque B — position

### B01 — Static (el flujo normal)

Crear tres `<div>` con clase `bloque`, `width: 200px`, `height: 80px`, `background-color` diferente para cada uno (negro, gris oscuro, gris claro) y `margin-bottom: 8px`.

**¿Qué ves?** Los tres se apilan uno debajo del otro. Eso es `position: static` — el flujo normal del documento.

---

### B02 — Relative: moverse desde su lugar

Partir del ejercicio anterior. Al segundo `<div>` (gris oscuro) agregarle:

```css
position: relative;
top: 20px;
left: 30px;
```

**¿Qué ves?** El segundo div se desplaza pero el espacio donde estaba originalmente queda reservado. El tercero no sube.

Probá cambiar los valores y también usar `bottom` y `right` en lugar de `top` y `left`.

---

### B03 — El "cuadrado dentro de un cuadrado"

Crear un `<div class="exterior">` de `300px x 300px` con `background-color: #ddd` y borde negro. Adentro, crear un `<div class="interior">` de `80px x 80px` con `background-color: black`.

Sin position, el interior aparece en la esquina superior izquierda. Ahora:

1. Al `.exterior` agregarle `position: relative`.
2. Al `.interior` agregarle `position: absolute`, `top: 20px`, `right: 20px`.

**¿Qué ves?** El cuadrado negro se ubica en la esquina superior derecha del gris.

---

### B04 — Absolute: esquinas del contenedor

Usar la misma estructura del ejercicio anterior. Mover el `.interior` a cada esquina cambiando los valores:

| Esquina            | Propiedades                                               |
| ------------------ | --------------------------------------------------------- |
| Superior izquierda | `top: 0; left: 0`                                         |
| Superior derecha   | `top: 0; right: 0`                                        |
| Inferior izquierda | `bottom: 0; left: 0`                                      |
| Inferior derecha   | `bottom: 0; right: 0`                                     |
| Centro             | `top: 50%; left: 50%` (no es perfecto aún, solo observar) |

---

### B05 — Absolute sin ancestro posicionado

Crear un `<div class="caja">` de `100px x 100px` negro con `position: absolute`, `top: 0`, `right: 0`. **Sin** poner `position: relative` en ningún contenedor padre.

**¿Qué ves?** El cuadrado se pega a la esquina superior derecha de toda la ventana — porque sin ancestro posicionado, `absolute` usa el `<html>` como referencia.

Ahora envolver la caja en un `<div class="contenedor">` con `position: relative` y fondo gris. Observar cómo cambia el comportamiento.

---

### B06 — Absolute se sale del flujo

Crear dos `<div>` normales (estáticos) y entre ellos insertar un tercero con `position: absolute` y algún desplazamiento.

**¿Qué ves?** El div con `absolute` se superpone. Los demás actúan como si no existiera — porque `absolute` saca el elemento del flujo normal del documento.

---

### B07 — Fixed: pegado a la ventana

Crear una página con mucho texto (copiar Lorem ipsum varias veces para tener scroll). Agregar un `<div class="badge">` con texto "↑ Arriba", `position: fixed`, `bottom: 20px`, `right: 20px`, fondo negro, texto blanco y `padding: 10px 16px`.

**¿Qué ves?** El div queda fijo en la pantalla al hacer scroll. No se mueve. Eso es `position: fixed`.

---

### B08 — Fixed: barra de navegación

Crear una página con un `<nav>` con tres links y mucho contenido debajo. Al nav darle:

```css
nav {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background-color: black;
  padding: 16px 24px;
}
```

**Problema que aparece:** el contenido queda tapado por el nav. Solucionarlo agregando `margin-top` al primer elemento del contenido para compensar la altura del nav.

---

### B09 — z-index: quién queda encima

Crear dos `<div>` que se superpongan usando `position: absolute`. Darles `z-index` distinto y observar cuál queda por encima.

```css
.caja-a {
  position: absolute;
  top: 20px;
  left: 20px;
  width: 150px;
  height: 150px;
  background-color: black;
  z-index: 1;
}

.caja-b {
  position: absolute;
  top: 60px;
  left: 60px;
  width: 150px;
  height: 150px;
  background-color: gray;
  z-index: 2;
}
```

Cambiar los valores de `z-index` e intercambiarlos para ver cómo cambia el orden de apilamiento.

---

### B10 — Badge sobre una tarjeta

Construir esto con HTML y CSS:

```
┌──────────────────────┐
│  NUEVO               │
│                      │
│  Producto X          │
│  Descripción breve.  │
└──────────────────────┘
```

Estructura HTML:

```html
<div class="tarjeta">
  <span class="badge">NUEVO</span>
  <h3>Producto X</h3>
  <p>Descripción breve.</p>
</div>
```

- `.tarjeta`: `position: relative`, borde, padding, `width: 280px`.
- `.badge`: `position: absolute`, `top: 12px`, `right: 12px`, fondo negro, texto blanco, `font-size: 0.75rem`, `padding: 4px 10px`, `border-radius: 4px`.

---

## Bloque C — display

### C01 — Block en línea

Crear tres `<div>` con texto y fondo de color. Sin CSS extra se apilan verticalmente. Agregar `display: inline-block` a los tres.

**¿Qué ves?** Quedan en la misma línea. Darles `width: 100px` y `height: 60px` para verlos como columnas.

---

### C02 — Inline que no acepta dimensiones

Crear tres `<span>` con `background-color` y `padding: 20px`. Observar que están en línea normalmente.

Intentar agregarles `width: 200px` y `height: 100px`.

**¿Qué ves?** Las dimensiones no tienen efecto porque `span` es `inline` por defecto y no acepta `width` ni `height`.

Ahora cambiar a `display: inline-block` y ver cómo las dimensiones sí funcionan.

---

### C03 — Convertir lista en menú horizontal

Crear una `<ul>` con cuatro `<li>` con texto. Por defecto se apilan verticalmente con bullets.

Con CSS:

```css
ul {
  list-style: none;
  padding: 0;
  background-color: black;
}

li {
  display: inline-block;
}

li a {
  display: inline-block;
  color: white;
  text-decoration: none;
  padding: 12px 20px;
}

li a:hover {
  background-color: #333;
}
```

**¿Qué ves?** La lista se convierte en una barra de navegación horizontal.

---

### C04 — display: none vs visibility: hidden

Crear tres `<div>` con texto y fondo de color. Al del medio aplicarle primero `display: none` y luego `visibility: hidden`.

**Observar:**

- Con `display: none`: el div desaparece y los demás ocupan su lugar.
- Con `visibility: hidden`: el div es invisible pero el espacio que ocupaba sigue ahí.

---

### C05 — Centrar un bloque con margin auto

Crear un `<div class="contenido">` con `width: 500px`, `background-color: #eee`, `padding: 24px` y `border: 1px solid black`.

Agregarle `margin: 0 auto` y ver cómo queda centrado horizontalmente en la página.

**Importante:** `margin: auto` solo funciona en elementos de tipo `block` con un `width` definido.

---

### C06 — inline-block con vertical-align

Crear dos `<div>` con `display: inline-block`. El primero con `height: 100px` y el segundo con `height: 200px`. Observar que el primero se alinea por la base.

Agregarle `vertical-align: top` a los dos y ver cómo se alinean por arriba.

---

## Bloque D — Composición

> Estos ejercicios combinan varias propiedades. Son el puente hacia los proyectos.

### D01 — Tres columnas simples

Crear tres `<div class="col">` dentro de un `<div class="fila">`. Lograr que las tres columnas queden en la misma línea y que cada una ocupe un tercio del ancho disponible.

Pistas:

- `display: inline-block`
- `width: 33%` (o cerca — recordar que `inline-block` tiene espacio entre elementos por el whitespace del HTML)
- `vertical-align: top`

> **Tip del whitespace:** Los elementos `inline-block` tienen un pequeño espacio entre sí porque el salto de línea en el HTML cuenta como espacio. Una solución es poner los `</div><div>` pegados sin espacio en el HTML, o usar `font-size: 0` en el contenedor y restaurarlo en los hijos.

---

### D02 — Tarjeta centrada

Construir una tarjeta centrada en la página:

- El `body` con `background-color: #f0f0f0` y `padding: 48px`.
- Una `.tarjeta` con `width: 360px`, `background-color: white`, `border: 1px solid #ccc`, `border-radius: 8px`, `padding: 32px`, centrada con `margin: 0 auto`.
- Dentro: un `<h2>`, dos `<p>` y un `<a class="btn">` con `display: block`, fondo negro, texto blanco, centrado con `text-align: center`, `padding: 12px`, `border-radius: 4px`, sin subrayado.

---

### D03 — Elemento pegado a la esquina

Crear un `<div class="pagina">` de `600px x 400px` con borde y fondo gris claro. Adentro, ubicar cuatro `<div class="punto">` de `20px x 20px`, fondo negro y `border-radius: 50%` (círculos) exactamente en cada esquina.

Pistas:

- `.pagina`: `position: relative`
- `.punto`: `position: absolute`
- Usar `top`/`bottom` + `left`/`right` para cada esquina

---

### D04 — Overlay sobre imagen (simulado)

Crear un `<div class="card">` de `300px x 200px` con fondo negro (simulando imagen). Adentro, crear un `<div class="overlay">` que cubra toda la tarjeta con fondo `rgba(0,0,0,0.6)` y texto blanco centrado.

```css
.card {
  position: relative;
  width: 300px;
  height: 200px;
  background-color: #555;
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.6);
  color: white;
  display: flex; /* Solo para centrar el texto — lo veremos en detalle pronto */
  align-items: center;
  justify-content: center;
}
```

---

### D05 — Layout de dos columnas

Crear una estructura de página con:

- Un `<header>` de ancho completo, fondo negro, texto blanco, `padding: 20px`.
- Un `<div class="contenedor">` con dos hijos: `<aside class="sidebar">` y `<main class="contenido">`.
  - `.sidebar`: `display: inline-block`, `width: 25%`, `vertical-align: top`, fondo `#f0f0f0`, `padding: 20px`, `min-height: 300px`.
  - `.contenido`: `display: inline-block`, `width: 74%`, `vertical-align: top`, `padding: 20px`.
- Un `<footer>` de ancho completo, fondo `#222`, texto blanco, `padding: 20px`, `text-align: center`.

---

## Referencia rápida de la clase

```css
/* Box Model */
.caja {
  width: 300px;
  height: 200px;
  padding: 16px 24px; /* top/bottom  left/right */
  border: 2px solid black;
  border-radius: 8px;
  margin: 20px auto; /* vertical  horizontal */
  box-sizing: border-box; /* width incluye padding y border */
}

/* Reset universal */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

/* Position */
.contenedor {
  position: relative;
}

.hijo-absolute {
  position: absolute;
  top: 10px;
  right: 10px;
}

.fijo {
  position: fixed;
  bottom: 20px;
  right: 20px;
  z-index: 100;
}

/* Display */
.en-linea {
  display: inline-block;
}
.centrado {
  display: block;
  width: 500px;
  margin: 0 auto;
}
.oculto {
  display: none;
}
.invisible {
  visibility: hidden;
}
```

---

> 📌 **Consejo:** Hacé los ejercicios en orden — cada uno construye sobre el anterior. Si algo no funciona como esperás, abrí Dev Tools, inspeccioná el elemento y mirá qué valores tiene realmente aplicados.
