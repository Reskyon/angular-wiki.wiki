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

---

<!-- study-guide:section:country-c3-rutas-por-feature -->
## Módulo C3: Rutas por funcionalidad con `loadChildren`

Este módulo está escrito como **instructivo**: al final hay una lista de pasos
para organizar las rutas de otro proyecto de la misma forma.

### El problema que resuelve

Al principio, todas las rutas viven en un solo archivo, `app.routes.ts`. Con
dos o tres pantallas no pasa nada, pero a medida que la app crece ese archivo
se llena de rutas de países, de usuarios, de pedidos... y cualquiera que lo
abra tiene que leer todo para encontrar lo suyo.

La solución es que **cada funcionalidad (*feature*) tenga su propio archivo de
rutas**, y que el archivo principal sólo diga "todo lo que empiece por
`country` se resuelve allá".

```text
Antes (ejemplo)                Después
app.routes.ts                  app.routes.ts          ← sólo lo general
 ├─ ''                          ├─ ''                  (inicio)
 ├─ country                     ├─ country  ──────┐    "esto lo resuelve
 ├─ country/by-capital          └─ **             │     otro archivo"
 ├─ country/by-region                              ▼
 ├─ country/by-name            country/country.routes.ts
 └─ **                          ├─ ''
                                ├─ by-capital
                                └─ by-region
```

### Las piezas del proyecto

```text
src/app/
├── app.routes.ts                       rutas generales (inicio, comodín)
├── app.html                            <router-outlet />
├── shared/pages/home-page/             pantalla de inicio
└── country/
    ├── country.routes.ts               rutas de la funcionalidad "country"
    └── pages/by-capital/               pantalla "por capital"
```

### Paso 1: las rutas generales

```ts
// app.routes.ts
export const routes: Routes = [
  {
    path: '',
    loadComponent: () => import('./shared/pages/home-page/home-page.component'),
  },
  {
    path: 'country',
    loadChildren: () => import('./country/country.routes'),
  },
  {
    path: '**',
    redirectTo: '',
  },
]
```

| Ruta | Qué hace |
| ---- | -------- |
| `path: ''` + `loadComponent` | La pantalla de inicio. Se carga **sólo cuando se visita** |
| `path: 'country'` + `loadChildren` | Delega: todo lo que empiece por `/country` lo resuelve otro archivo de rutas, que también se carga **cuando hace falta** |
| `path: '**'` + `redirectTo: ''` | Comodín: cualquier dirección que no coincida con nada manda al inicio |

El orden importa: Angular prueba las rutas **de arriba hacia abajo** y se queda
con la primera que coincide. Por eso el comodín `**` va siempre al final.

### Paso 2: las rutas de la funcionalidad

```ts
// country/country.routes.ts
import { Routes } from '@angular/router'
import { ByCapitalComponent } from './pages/by-capital/by-capital.component'

export const countryRoutes: Routes = [
  {
    path: '',
    component: ByCapitalComponent,
  },
]

export default countryRoutes
```

- Aquí `path: ''` significa **"justo `/country`"**, porque este archivo ya está
  colgado de `country`: las rutas de un archivo hijo se suman a la ruta
  del padre.
- En el proyecto, el arreglo todavía no lleva el tipo (`countryRoutes = [...]`);
  con `: Routes` el editor autocompleta y avisa de errores, por eso se muestra
  tipado.
- El archivo termina con `export default`: es lo que permite escribir
  `import('./country/country.routes')` en el padre sin indicar el nombre de
  nada.

### Cómo se arman las direcciones

```text
/               →  app.routes: path ''                    → HomePage
/country        →  app.routes: 'country'
                      └─ country.routes: ''               → ByCapital
/country/otra   →  'country' coincide, pero no hay hija 'otra'
                      └─ cae en '**' de app.routes        → redirige a '/'
/lo-que-sea     →  '**'                                   → redirige a '/'
```

Esto se comprobó abriendo la app en el navegador: `/` muestra el inicio,
`/country` muestra la pantalla de capital, y tanto `/lo-que-sea` como
`/country/otra` terminan en el inicio.

### Paso 3: el lugar donde se dibuja

```html
<!-- app.html -->
<router-outlet />
```

`<router-outlet />` es el hueco donde Angular pone el componente de la ruta
activa. Al cambiar de dirección, cambia lo que hay en ese hueco; el resto de la
plantilla, si lo hubiera, no se toca.

### `export default` y `export class`: cuándo cada uno

| Archivo | Cómo se carga | Exportación |
| ------- | ------------- | ----------- |
| `HomePageComponent` | `loadComponent: () => import(...)` (perezosa) | `export default class` |
| `country.routes.ts` | `loadChildren: () => import(...)` (perezosa) | `export default` del arreglo |
| `ByCapitalComponent` | `import { ByCapitalComponent } from ...` (normal) | `export class` con nombre |

La regla del proyecto: **`export default` sólo para lo que se carga con
`import()` desde una ruta**. Lo que se usa con un `import` normal (como
`ByCapitalComponent`, que ya viaja dentro del archivo de rutas) lleva
`export class` con nombre.

### Lo que se gana: carga perezosa

Al compilar, Angular genera un archivo separado por cada `import()` de una ruta:

```text
Lazy chunk files    | Names
chunk-….js          | country-routes
chunk-….js          | home-page-component
```

El código de `country` **no se descarga** hasta que el usuario entra en
`/country`. En una app grande, eso hace que la primera carga sea mucho más
liviana.

### Instructivo: organizar otra app así

1. Crea una carpeta por funcionalidad (`country/`, `users/`...), con sus
   páginas dentro (`pages/`).
2. En cada una, un archivo `<feature>.routes.ts` con un arreglo tipado como
   `Routes`, y `export default` de ese arreglo.
3. En `app.routes.ts`, una entrada por funcionalidad:
   `{ path: 'country', loadChildren: () => import('./country/country.routes') }`.
4. Las pantallas sueltas que no pertenecen a una funcionalidad (inicio) van en
   `shared/pages/` con `loadComponent`.
5. El comodín `**` con `redirectTo` va **al final** de `app.routes.ts`.
6. En la plantilla raíz, un `<router-outlet />`.
7. Para añadir una pantalla nueva a la funcionalidad, se agrega una entrada en
   su `*.routes.ts` (por ejemplo `{ path: 'by-region', component: ... }`) y no se
   toca `app.routes.ts`.

### Errores comunes

- **Poner el comodín `**` antes que otras rutas:** como Angular se queda con la
  primera que coincide, todo lo que esté debajo deja de alcanzarse.
- **Escribir `path: '/country'` con barra inicial:** Angular rechaza la
  configuración al arrancar. Los `path` van sin barra al principio.
- **Repetir el prefijo en la ruta hija:** si el padre ya es `country`, la hija
  es `path: 'by-capital'`, no `path: 'country/by-capital'`.
- **Olvidar el `export default` en el archivo de rutas:** `import('./...')` no
  encuentra qué usar y la ruta falla al cargarse.
- **No tipar el arreglo como `Routes`:** funciona, pero se pierde el autocompletado
  y el aviso de errores en las propiedades (`pth` en vez de `path` pasaría
  desapercibido).
- **Olvidar `<router-outlet />`:** la ruta cambia en la barra de direcciones,
  pero no se dibuja nada.
- **Usar `export default` en componentes que no se cargan con `import()`:** al
  importarlos con llaves en otra plantilla, Angular dice que el elemento no se
  conoce.

### Resumen

Cada funcionalidad tiene su propio archivo de rutas, y `app.routes.ts` sólo
la enlaza con `loadChildren`, de modo que el archivo principal se mantiene
corto y el código de cada funcionalidad se descarga cuando se usa. Las rutas
hijas se suman a la del padre (`''` dentro de `country` es `/country`), el
comodín va al final, y `export default` se usa sólo para lo que se carga con
`import()` desde una ruta.

### Preguntas de entrevista

#### 1. ¿Qué diferencia hay entre `loadComponent` y `loadChildren`?

**Respuesta:**

`loadComponent` carga **un componente** de forma perezosa, para una sola
pantalla. `loadChildren` carga **un conjunto de rutas** (con sus propias
pantallas y subrutas) cuando se visita el prefijo indicado. En ambos casos el
código no se descarga hasta que hace falta; la diferencia es el tamaño de lo
que se delega.

#### 2. ¿Qué significa `path: ''` dentro de `country.routes.ts`?

**Respuesta:**

Que la ruta coincide **justo con el prefijo del padre**: como el archivo está
colgado de `country`, `path: ''` equivale a `/country`. Las rutas de un archivo
hijo se suman a la del padre, así que no hay que repetir `country` en ellas.

#### 3. ¿Por qué el comodín `**` va al final?

**Respuesta:**

Porque el enrutador recorre las rutas en orden y se queda con la **primera**
que coincide. `**` coincide con cualquier dirección: si estuviera antes, taparía
a todas las que están debajo y nunca se alcanzarían.

#### 4. ¿Qué pasa con `/country/otra` si `country.routes.ts` sólo define `''`?

**Respuesta:**

El prefijo `country` coincide, pero no hay ninguna hija para `otra`. El
enrutador sigue buscando en el resto de las rutas de `app.routes.ts` y termina
en el comodín `**`, que redirige al inicio. Se comprobó en el navegador: la
dirección acaba mostrando la pantalla de inicio.

#### 5. ¿Para qué sirve el `export default` en un archivo de rutas?

**Respuesta:**

Para poder escribir `loadChildren: () => import('./country/country.routes')`
sin nombrar la exportación: Angular toma la exportación por defecto del módulo
cargado. Sin ella habría que indicar el nombre con un `.then(m => m.countryRoutes)`.

#### 6. ¿Qué se gana al dividir las rutas por funcionalidad?

**Respuesta:**

Dos cosas: **orden** (cada funcionalidad tiene sus rutas en un solo sitio y
`app.routes.ts` no crece) y **rendimiento** (con `loadChildren`, Angular genera
un archivo aparte por funcionalidad y sólo lo descarga cuando el usuario entra,
por lo que la carga inicial es menor).

<!-- /study-guide:section:country-c3-rutas-por-feature -->
