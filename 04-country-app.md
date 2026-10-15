# Parte 4: Country App

Esta página es una parte de la [guía de estudio](study-guide); allí están el
mapa general y la ruta recomendada. La Parte 3, con la app de GIFs, está en
[03-gifs-app](03-gifs-app). Proyecto: `04-country-app/`.

Es una aplicación Angular 22 creada con `ng new`, con Tailwind CSS para las
clases de utilidad y daisyUI para los componentes ya diseñados (botones,
tarjetas, barras de navegación). Esta página va creciendo: cada módulo nuevo
se agrega al final.

---

<!-- study-guide:section:country-c1-tailwind-daisyui -->
## Módulo C1: Instalar Tailwind CSS y daisyUI

### El problema que resuelve

Con Tailwind CSS se estiliza escribiendo clases pequeñas en el HTML
(`text-3xl font-bold`). Es muy flexible, pero un botón bonito termina con
diez clases repetidas en cada sitio donde aparece.

**daisyUI** resuelve eso: es un complemento (*plugin*) de Tailwind que agrega
nombres de clase para componentes completos. En vez de diez clases, escribes
una o dos:

```html
<!-- Sólo Tailwind -->
<button class="px-4 py-2 rounded-lg bg-blue-600 text-white font-semibold hover:bg-blue-700">
  Buscar
</button>

<!-- Tailwind con daisyUI -->
<button class="btn btn-primary">Buscar</button>
```

Las dos cosas conviven: puedes usar `btn` de daisyUI y ajustar con clases de
Tailwind encima (`btn btn-primary mt-4`).

### Qué se instala

| Paquete                | Para qué sirve                                              |
| ---------------------- | ----------------------------------------------------------- |
| `tailwindcss`          | El motor de clases de utilidad                              |
| `@tailwindcss/postcss` | La pieza que conecta Tailwind con el compilador de Angular  |
| `postcss`              | La herramienta que procesa el CSS y que usa la anterior     |
| `daisyui`              | Las clases de componentes (`btn`, `card`, `navbar`...)      |

```bash
npm install tailwindcss @tailwindcss/postcss postcss
npm install -D daisyui@latest
```

daisyUI 5 necesita Tailwind 4: las versiones de este proyecto son compatibles.
La guía oficial paso a paso está en
[daisyUI: install for Angular](https://daisyui.com/docs/install/angular/).

### La configuración, en tres archivos

**1. `.postcssrc.json`** le dice a Angular que procese el CSS con Tailwind:

```json
{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}
```

**2. `src/tailwind.css`** importa Tailwind y activa daisyUI:

```css
@import "tailwindcss";
@plugin "daisyui";
```

**3. `angular.json`** carga ese archivo antes de los estilos globales:

```json
"styles": [
  "src/tailwind.css",
  "src/styles.scss"
]
```

Tailwind va en su propio archivo `.css` y no dentro de `styles.scss`, por la
misma razón que se explica en el
[Módulo G1](03-gifs-app#módulo-g1-instalar-tailwind-css-en-un-proyecto-con-scss):
Sass interpreta el `@import` por su cuenta y lo avisa como obsoleto.

### Comprobar que funciona

1. Arranca el servidor con `npm start` (o compila con `npm run build`). En la
   salida de la compilación aparece una línea con el nombre y la versión de
   daisyUI, señal de que el plugin se cargó.
2. Escribe un componente de daisyUI en una plantilla:

   ```html
   <button class="btn btn-primary">Hola</button>
   ```

3. Mira la página: debe verse un botón con estilo. Si sale un botón sin
   estilo, la clase no llegó al CSS (ver *Errores comunes*).

Tailwind y daisyUI sólo incluyen en el CSS final **las clases que realmente
aparecen en tus archivos**. Por eso un proyecto recién creado, sin ningún
`btn` en las plantillas, genera un CSS muy pequeño.

### Temas

daisyUI trae temas de color listos. Se cambian con el atributo `data-theme`
de un elemento (normalmente `<html>`):

```html
<html data-theme="light"> ... </html>
```

Por defecto usa el tema claro, y toda la página (o sólo la parte que tenga el
atributo) cambia de colores sin tocar ninguna clase.

### El aviso del editor en `@plugin`

VS Code puede subrayar `@plugin "daisyui"` con un aviso de que es una regla
CSS desconocida. Viene del validador de CSS del editor, que no conoce las
directivas propias de Tailwind 4 (`@plugin`, `@theme`, `@source`). **No afecta
al build.** La extensión *Tailwind CSS IntelliSense* lo quita y además
autocompleta las clases de daisyUI.

### Errores comunes

- **Meter `@import "tailwindcss"` dentro de `styles.scss`:** Sass lo interpreta
  y avisa. Va en un `.css` aparte.
- **Poner `tailwind.css` después de `styles.scss`** en `angular.json`: lo que
  se carga al final gana en un empate, y tus estilos globales propios
  quedarían por debajo de los de Tailwind.
- **Olvidar el `.postcssrc.json`:** Angular no sabe que debe procesar el CSS
  con Tailwind y las clases no tienen efecto.
- **Usar una versión de daisyUI que no corresponde a la de Tailwind:** daisyUI 5
  funciona con Tailwind 4; con Tailwind 3 se configura de otra forma.
- **Cambiar `.postcssrc.json` o `angular.json` con el servidor encendido:**
  hay que reiniciar `npm start` para que los lea.
- **Construir nombres de clase a trozos en el código**
  (`'btn-' + color`): Tailwind busca el texto completo y no encuentra la
  clase. Se escriben enteras.

### Resumen

Tailwind CSS da las clases pequeñas y daisyUI agrega, encima, las clases de
componentes. Se instalan cuatro paquetes y se configuran tres archivos:
`.postcssrc.json` (procesar con Tailwind), `tailwind.css` (`@import` y
`@plugin`) y `angular.json` (cargarlo antes que los estilos propios). Sólo se
incluyen en el CSS las clases que de verdad se usan.

### Preguntas de entrevista

#### 1. ¿Qué agrega daisyUI sobre Tailwind CSS?

**Respuesta:**

Tailwind ofrece clases de utilidad pequeñas (`px-4`, `bg-blue-600`).
daisyUI es un plugin que agrega, encima, clases de **componentes** completos
(`btn`, `card`, `navbar`) y temas de color. No reemplaza a Tailwind: se pueden
combinar, y las clases de utilidad sirven para ajustar los componentes.

#### 2. ¿Por qué `@plugin "daisyui"` sale subrayado en VS Code si el proyecto compila?

**Respuesta:**

Porque el validador de CSS del editor no conoce las directivas de Tailwind 4,
y las marca como reglas desconocidas. Es un aviso del editor, no del
compilador: el build funciona y el plugin se carga. La extensión *Tailwind CSS
IntelliSense* lo resuelve.

#### 3. ¿Por qué un proyecto sin ningún `btn` en las plantillas casi no genera CSS de daisyUI?

**Respuesta:**

Porque Tailwind busca en los archivos del proyecto los nombres de clase que se
usan y sólo genera el CSS de esas. Si ninguna plantilla tiene `btn`, esas
reglas no se incluyen. Por eso tampoco sirve armar nombres de clase por partes
en el código (`'btn-' + color`): el texto completo debe aparecer escrito.

#### 4. ¿Qué hace `.postcssrc.json` en un proyecto Angular con Tailwind?

**Respuesta:**

Registra el plugin `@tailwindcss/postcss` en el proceso de CSS de Angular. Sin
ese archivo, Angular compila el CSS tal cual y las directivas de Tailwind
(`@import "tailwindcss"`, `@plugin`) no se convierten en estilos reales.

<!-- /study-guide:section:country-c1-tailwind-daisyui -->
