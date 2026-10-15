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

daisyUI trae temas de color listos, y se cambian con el atributo `data-theme`
de un elemento (normalmente `<html>`). Cómo elegirlos, cuáles incluir y cómo
cambiarlos mientras la app corre se explica en el
[Módulo C2](04-country-app#módulo-c2-elegir-y-cambiar-el-tema-de-daisyui).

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

---

<!-- study-guide:section:country-c2-temas -->
## Módulo C2: Elegir y cambiar el tema de daisyUI

### El problema que resuelve

Un tema es un conjunto de colores (fondo, texto, botones, bordes) con nombre.
Con daisyUI cambiar de `light` a `dark`, a `sunset` o a `nord` **no obliga a
tocar ninguna clase**: los componentes (`btn`, `card`...) usan los colores del
tema activo, y al cambiar el tema cambian todos a la vez.

Hay tres decisiones separadas, y conviene no mezclarlas:

| Pregunta | Dónde se decide |
| -------- | --------------- |
| ¿Qué temas existen en mi CSS? | `tailwind.css`, en las opciones del plugin |
| ¿Cuál se usa ahora? | El atributo `data-theme` |
| ¿Cómo lo cambia el usuario? | Un poco de código (o un `input` especial) |

### Paso 1: elegir qué temas se generan

Por defecto el plugin incluye sólo dos: `light` (el predeterminado) y `dark`
(el que se usa cuando el sistema del usuario está en modo oscuro). Para
cambiarlo, se pasan opciones al plugin:

```css
@import "tailwindcss";
@plugin "daisyui" {
  themes: light --default, dark --prefersdark, sunset;
}
```

Cada elemento de la lista es un nombre de tema, con banderas opcionales:

| Bandera | Qué significa |
| ------- | ------------- |
| `--default` | Es el tema que se usa cuando nada indica otro |
| `--prefersdark` | Es el que se usa si el sistema está en modo oscuro y la página no fija un tema |
| (ninguna) | El tema está disponible, pero sólo se activa si se pide con `data-theme` |

Otras formas válidas:

```css
/* un tema como predeterminado y otro para el modo oscuro */
@plugin "daisyui" {
  themes: nord --default, abyss --prefersdark;
}

/* todos los temas */
@plugin "daisyui" {
  themes: all;
}
```

**Sólo se generan los temas de la lista.** Si el CSS no lleva un tema, pedirlo
con `data-theme` no hace nada. Esto se comprobó compilando el proyecto con
`themes: nord --default, abyss --prefersdark`: en el CSS resultante aparecían
`nord` y `abyss` y no aparecían `light` ni `dark`.

### Paso 2: elegir el tema activo con `data-theme`

```html
<!-- src/index.html -->
<html lang="en" data-theme="sunset">
```

Con ese atributo, toda la página usa `sunset`. Reglas útiles:

- El atributo **gana** sobre `--default` y `--prefersdark`: si está, el modo
  oscuro del sistema deja de importar.
- Funciona en **cualquier elemento**, no sólo en `<html>`. Una sección con
  `data-theme="dark"` se ve oscura dentro de una página clara.
- Sin atributo, se aplican las banderas: `--default`, o `--prefersdark` si el
  sistema está en modo oscuro.

### Los temas que trae daisyUI

`light`, `dark`, `cupcake`, `bumblebee`, `emerald`, `corporate`, `synthwave`,
`retro`, `cyberpunk`, `valentine`, `halloween`, `garden`, `forest`, `aqua`,
`lofi`, `pastel`, `fantasy`, `wireframe`, `black`, `luxury`, `dracula`,
`cmyk`, `autumn`, `business`, `acid`, `lemonade`, `night`, `coffee`, `winter`,
`dim`, `nord`, `sunset`, `caramellatte`, `abyss` y `silk`. Se ven todos juntos
en la [página de temas de daisyUI](https://daisyui.com/docs/themes/).

### Paso 3: cambiar el tema mientras la app corre

Cambiar de tema es **cambiar el valor de `data-theme`**. En Angular conviene
un servicio pequeño que guarde la elección en una señal y la escriba en
`<html>`:

```ts
import { DOCUMENT } from '@angular/common'
import { effect, inject, Injectable, signal } from '@angular/core'

const THEME_KEY = 'theme'

@Injectable({ providedIn: 'root' })
export class ThemeService {
  private document = inject(DOCUMENT)

  theme = signal<string>(localStorage.getItem(THEME_KEY) ?? 'sunset')

  private applyTheme = effect(() => {
    const theme = this.theme()
    this.document.documentElement.setAttribute('data-theme', theme)
    localStorage.setItem(THEME_KEY, theme)
  })
}
```

Cómo funciona:

1. `theme` es una **señal** con el tema actual. Arranca con el que haya
   guardado en `localStorage`, o con `sunset` si no hay ninguno.
2. El `effect` se ejecuta cada vez que `theme` cambia: escribe el atributo en
   `<html>` y guarda la elección para la próxima visita.
3. `inject(DOCUMENT)` es la forma de Angular de llegar al documento, en lugar
   de usar `document` directamente.

Y en cualquier componente:

```ts
themeService = inject(ThemeService)
```

```html
<button class="btn" (click)="themeService.theme.set('nord')">Nord</button>
<button class="btn" (click)="themeService.theme.set('sunset')">Sunset</button>
```

#### Alternativa sin código: `theme-controller`

daisyUI incluye una clase, `theme-controller`, que hace el cambio solo con
HTML. Un `input` con esa clase y el nombre del tema en `value` activa ese tema
cuando está marcado:

```html
<input type="radio" name="theme" class="btn theme-controller" aria-label="Nord" value="nord">
<input type="radio" name="theme" class="btn theme-controller" aria-label="Sunset" value="sunset">
```

Sirve para un prototipo, pero **no recuerda** la elección al recargar la
página. Con el servicio sí se puede guardar.

### Errores comunes

- **Pedir un tema que no está en la lista `themes`:** el atributo no hace
  nada, porque ese CSS no se generó.
- **Olvidar `--default`:** el plugin no sabe cuál usar cuando no hay
  `data-theme` y la página puede quedar con colores inesperados.
- **Un nombre mal escrito** en `data-theme` o en la lista (`synthwave`, no
  `synth-wave`): no falla, simplemente no aplica.
- **Fijar `data-theme` y esperar que el modo oscuro del sistema lo cambie:**
  el atributo tiene prioridad, así que el sistema deja de influir.
- **Reiniciar la app y perder la elección:** si sólo se guarda en memoria,
  vuelve al predeterminado. Hay que persistirla (`localStorage`).
- **Cambiar `tailwind.css` con el servidor encendido:** hay que reiniciar
  `npm start` para que lo lea.

### Resumen

Elegir un tema son tres cosas: decidir cuáles se **generan** (opciones del
plugin en `tailwind.css`, con `--default` y `--prefersdark`), cuál está
**activo** (atributo `data-theme`, en `<html>` o en cualquier elemento) y
cómo se **cambia** (un servicio con una señal y un `effect` que escribe el
atributo, o `theme-controller` sin código). Un tema que no está en la lista
no se puede activar.

### Preguntas de entrevista

#### 1. ¿Para qué sirven `--default` y `--prefersdark` en las opciones de daisyUI?

**Respuesta:**

`--default` marca el tema que se usa cuando la página no indica otro.
`--prefersdark` marca el que se usa cuando el sistema operativo del usuario
está en modo oscuro y la página no fija un tema con `data-theme`. Juntos
permiten que la app respete la preferencia del sistema sin código.

#### 2. Puse `data-theme="nord"` y no cambia nada. ¿Qué miro?

**Respuesta:**

Primero, que `nord` esté en la lista `themes` del plugin en `tailwind.css`:
daisyUI sólo genera el CSS de los temas listados, y sin él el atributo no
tiene efecto. Después, que el nombre esté bien escrito y que el servidor se
haya reiniciado tras tocar `tailwind.css`.

#### 3. ¿Por qué el servicio usa un `effect` y no escribe el atributo en el método que cambia el tema?

**Respuesta:**

Porque el `effect` reacciona al **valor** de la señal, sin importar quién lo
cambió: un botón, el valor recuperado de `localStorage` al arrancar o cualquier
otro componente. Así hay un solo punto donde se toca el DOM y guardar la
elección no se puede olvidar. Es un efecto secundario, que es justo para lo
que sirve `effect` (a diferencia de `computed`, que sólo calcula valores).

#### 4. ¿Qué diferencia hay entre un tema elegido con `data-theme` y uno elegido con `--prefersdark`?

**Respuesta:**

`--prefersdark` depende del sistema del usuario y sólo se aplica si la página
no fija un tema. `data-theme` es una orden explícita de la página y tiene
**prioridad**: si está presente, el modo oscuro del sistema se ignora. Por eso
una app con selector de tema suele fijar el atributo, y una que sólo quiere
respetar al sistema deja que actúen las banderas.

<!-- /study-guide:section:country-c2-temas -->
