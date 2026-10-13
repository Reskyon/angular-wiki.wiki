# Parte 3: GIFs App

Esta página es una parte de la [guía de estudio](study-guide); allí están el
mapa general y la ruta recomendada. La Parte 2, sobre las bases de Angular, está
en [02-bases](02-bases). Proyecto: `03-gifs-app/`.

Es una aplicación Angular 22 creada con `ng new`, con SCSS para los estilos de
cada componente y Tailwind CSS para las clases de utilidad. Tiene un dashboard
con menú lateral y dos pantallas: *Trending*, que muestra una lista de imágenes
de prueba, y *Search*, que todavía es una página vacía.

---

<!-- study-guide:section:gifs-g1-tailwind -->
## Módulo G1: Instalar Tailwind CSS en un proyecto con SCSS

### El problema que resuelve

Quieres escribir `class="text-3xl font-bold"` en el HTML y que funcione, sin
crear un archivo de estilos para cada detalle. Eso es Tailwind CSS: una colección
de clases pequeñas (*utility classes*), cada una con un solo trabajo. El proyecto
ya usa SCSS, y la pregunta es si pueden convivir. Sí pueden, con un cuidado.

### Cómo se instala

Tailwind v4 se instala como un plugin de PostCSS (la herramienta que procesa el
CSS después de escribirlo). Angular ya sabe leer su configuración.

1. Instala los paquetes dentro de `03-gifs-app/`:

   ```bash
   npm install tailwindcss @tailwindcss/postcss postcss
   ```

2. Crea `.postcssrc.json` en la raíz del proyecto, para decirle a Angular que
   use el plugin:

   ```json
   {
     "plugins": {
       "@tailwindcss/postcss": {}
     }
   }
   ```

3. Crea `src/tailwind.css` con una sola línea:

   ```css
   @import "tailwindcss";
   ```

4. Cárgalo en `angular.json`, antes de tu SCSS:

   ```json
   "styles": [
     "src/tailwind.css",
     "src/styles.scss"
   ]
   ```

5. Reinicia `ng serve` y prueba una clase en `app.html`:

   ```html
   <h1 class="text-3xl text-blue-500 font-bold">Welcome to the GIFs App</h1>
   ```

### Por qué un archivo `.css` aparte

La primera idea es escribir `@import "tailwindcss";` dentro de `styles.scss`.
Funciona, pero Sass cree que ese `@import` es suyo y avisa que esa forma está
obsoleta (*deprecated*) y desaparecerá en una versión futura. Para evitar el
aviso, el import de Tailwind va en un archivo `.css`, que Sass no toca, y
`styles.scss` queda para tus estilos propios.

```text
angular.json
   │
   ├── src/tailwind.css ──► PostCSS + Tailwind ──┐
   │                                             ├──► styles.css final
   └── src/styles.scss ───► Sass ────────────────┘
```

### SCSS y Tailwind juntos

- Las clases de Tailwind se usan **directo en el HTML**. No hace falta tocar el
  `.scss` del componente.
- Dentro del `.scss` de un componente, `@apply` y `@theme` no funcionan solos,
  porque ese archivo no sabe qué es Tailwind. Si los necesitas, empieza el
  archivo con `@reference "tailwindcss";`.
- Después de cambiar `.postcssrc.json` o `angular.json`, reinicia `ng serve`:
  Angular los lee sólo al arrancar.

### Errores comunes

- Poner `@import "tailwindcss"` en `styles.scss`: da el aviso de Sass.
- Olvidar agregar `src/tailwind.css` a `styles` en `angular.json`: las clases no
  hacen nada y no hay error.
- No reiniciar `ng serve` tras crear `.postcssrc.json`.

### Resumen

Tailwind v4 = tres paquetes + `.postcssrc.json` + un `.css` con su import,
cargado desde `angular.json`. SCSS sigue igual para lo propio de cada componente.

### Preguntas de entrevista

#### 1. ¿Por qué `@import "tailwindcss"` va en un `.css` y no en el `.scss`?

**Respuesta:**

Porque Sass interpreta el `@import` antes de que Tailwind lo vea, y esa sintaxis
está obsoleta en Sass (se eliminará en Dart Sass 3). En un `.css`, el import
llega intacto a PostCSS, que es quien lo entiende. Por eso los dos archivos se
listan por separado en `styles` de `angular.json`.

#### 2. ¿Para qué sirve `.postcssrc.json`?

**Respuesta:**

Es donde Angular busca los plugins de PostCSS que debe aplicar al CSS. Ahí se
registra `@tailwindcss/postcss`, que convierte `@import "tailwindcss"` en las
clases de utilidad. Sin ese archivo, Tailwind no se ejecuta y las clases quedan
sin efecto.

#### 3. ¿Puedo usar `@apply` en el `.scss` de un componente?

**Respuesta:**

No directamente. Cada `.scss` de componente se compila por separado y no conoce
Tailwind. Hay que declarar `@reference "tailwindcss";` al inicio del archivo
para que sepa qué clases existen, y aun así lo más simple es poner las clases en
el HTML.

#### 4. ¿Qué ventaja y qué costo tiene Tailwind frente a escribir SCSS?

**Respuesta:**

La ventaja es la velocidad y la consistencia: los valores (espacios, colores,
tamaños) salen de una escala común y no inventas nombres de clases. El costo es
que el HTML se llena de clases largas, y repetirlas en varios lugares obliga a
extraer un componente. SCSS sigue siendo mejor para estilos muy específicos de un
componente.

<!-- /study-guide:section:gifs-g1-tailwind -->

---

<!-- study-guide:section:gifs-g2-rutas -->
## Módulo G2: Rutas con carga perezosa

### El problema que resuelve

La app tiene tres pantallas: el dashboard, *Trending* y *Search*. Si el
navegador descargara el código de las tres al abrir la página, el arranque sería
más pesado de lo necesario, sobre todo cuando la app crezca. La **carga perezosa**
(*lazy loading*) hace que cada pantalla se descargue sólo cuando el usuario
entra a ella.

### Cómo se ve en el proyecto

```ts
// app.routes.ts
export const routes: Routes = [
  {
    path: 'dashboard',
    loadComponent: () => import('./gifs/pages/dashboard/dashboard-page.component'),
    children: [
      {
        path: 'trending',
        loadComponent: () => import('./gifs/pages/trending/trending-page.component'),
      },
      {
        path: 'search',
        loadComponent: () => import('./gifs/pages/search/search-page.component'),
      },
      { path: '**', redirectTo: 'trending' },
    ],
  },
  { path: '**', redirectTo: 'dashboard' },
]
```

- `loadComponent` recibe una función que hace un `import()`: le dice a Angular
  "descarga este archivo sólo cuando se visite esta ruta".
- `children` son las rutas que se dibujan **dentro** de la página padre. El
  dashboard tiene un `<router-outlet />` en su plantilla, y ahí aparece *Trending*
  o *Search*. Por eso las URLs son `/dashboard/trending` y `/dashboard/search`.
- `**` significa "cualquier otra URL". Aquí no muestra una página: redirige.

Al compilar con `ng build`, Angular genera un archivo aparte por cada página
(`dashboard-page-component`, `trending-page-component`, `search-page-component`)
además del archivo principal.

### Por qué `export default`

`import()` devuelve el archivo completo como un objeto. Con una exportación
nombrada, hay que decirle a Angular cuál de sus partes es el componente:

```ts
// export class DashboardPageComponent {}
loadComponent: () =>
  import('./dashboard-page.component').then((m) => m.DashboardPageComponent)
```

Con `export default`, Angular ya sabe cuál tomar y basta con el `import()`:

```ts
// export default class DashboardPageComponent {}
loadComponent: () => import('./dashboard-page.component')
```

### Cuándo usar `default` y cuándo no

| Componente                                                | Exportación            |
| --------------------------------------------------------- | ---------------------- |
| Página que se carga por una ruta (`loadComponent`)        | `export default class` |
| Componente que se usa en la plantilla de otro (`imports`) | `export class`         |

Las páginas del proyecto (`DashboardPageComponent`, `TrendingPageComponent`,
`SearchPageComponent`) llevan `default`. Los componentes de pieza
(`SideMenuComponent`, `GifListComponent`, etc.) llevan nombre.

### El orden importa: `**` va al final

Angular recorre las rutas de arriba hacia abajo y se queda con la primera que
coincide. `**` coincide con todo, así que si va primero, tapa a las demás. Este
proyecto tiene dos:

- Dentro de `dashboard`: cualquier URL desconocida va a `trending`.
- En la raíz: cualquier URL desconocida va a `dashboard`.

Así, `/cualquier-cosa` termina en `/dashboard/trending`.

### Errores comunes

- Poner `**` antes que otras rutas: las demás nunca se alcanzan.
- Usar `export default` en un componente que luego se mete en `imports` de otro:
  en este proyecto no lo reconoció, y se arregló volviendo a `export class`.
- Olvidar el `<router-outlet />` en la página padre: las rutas hijas cambian la
  URL, pero no se ve nada.

### Resumen

`loadComponent` + `import()` = la pantalla se descarga al visitarla. `children`
anida rutas dentro de un `<router-outlet />`. `export default` evita el
`.then(...)`, pero sólo para páginas de ruta.

### Preguntas de entrevista

#### 1. ¿Qué es la carga perezosa y qué gana una app con ella?

**Respuesta:**

Es descargar el código de una pantalla sólo cuando el usuario la visita, en vez
de meter todo en el archivo inicial. Gana un arranque más rápido, porque el
navegador baja menos código al principio. En rutas con componentes standalone se
logra con `loadComponent` y un `import()` dinámico.

#### 2. ¿Por qué con `export default` no hace falta `.then(m => m.Componente)`?

**Respuesta:**

Porque `loadComponent` sabe tomar la exportación `default` del archivo que
devuelve `import()`. Con una exportación nombrada, el archivo trae varias cosas
posibles y hay que indicar cuál es el componente.

#### 3. ¿Todos los componentes deberían llevar `export default`?

**Respuesta:**

No. Sólo las páginas que se cargan por ruta. Los componentes que se usan en la
plantilla de otro se importan por nombre en su `imports`, y ahí `export class`
con nombre es lo esperado y lo que funciona en este proyecto.

#### 4. ¿Qué diferencia hay entre una ruta con `children` y una ruta plana?

**Respuesta:**

Una ruta con `children` dibuja las hijas dentro de la plantilla del padre, en su
`<router-outlet />`, así que el padre (aquí el dashboard con su menú) se queda
en pantalla y sólo cambia la parte interior. Con rutas planas, cada ruta
reemplaza la página completa.

#### 5. ¿Por qué la ruta `**` debe ir al final?

**Respuesta:**

Porque Angular usa la primera ruta que coincide, y `**` coincide con cualquier
URL. Al final actúa como "si nada más coincidió": en este proyecto, redirige a
una página válida.

<!-- /study-guide:section:gifs-g2-rutas -->

---

<!-- study-guide:section:gifs-g3-dashboard -->
## Módulo G3: Dashboard modular con componentes anidados

### El problema que resuelve

El diseño del dashboard salió de una plantilla ya hecha en la web: un solo HTML
largo con el encabezado, el menú y las opciones mezclados. Difícil de leer y de
cambiar. La solución es partirlo en componentes pequeños, cada uno responsable de
una sola parte de la pantalla.

### Cómo queda armado

```text
dashboard-page
 ├── gifs-side-menu
 │    ├── gifs-side-menu-header     logo, eslogan y perfil
 │    └── gifs-side-menu-options    enlaces del menú
 └── router-outlet                  aquí entra Trending o Search
```

La plantilla del dashboard queda corta:

```html
<gifs-side-menu />

<div class="ml-55 px-4 flex-col flex-1 h-full text-slate-800">
  <router-outlet />
</div>
```

### Cada componente declara lo que usa

Un componente standalone es su propio "módulo": para usar la etiqueta de otro
componente en su plantilla, tiene que traer su clase en `imports`.

```ts
// dashboard-page.component.ts
imports: [RouterOutlet, SideMenuComponent]

// side-menu.component.ts
imports: [SideMenuHeaderComponent, SideMenuOptionsComponent]
```

Si la clase no está en `imports`, Angular no sabe qué es `<gifs-side-menu />` y
se queja de que no conoce esa etiqueta.

### Detalles del diseño

- **Prefijo `gifs-`** en los selectores (`gifs-side-menu`, `gifs-side-menu-header`):
  evita choques con etiquetas de HTML u otras librerías, y deja claro de dónde
  viene el componente.
- **Menú fijo y contenido con margen**: el menú es `fixed` con ancho `w-55` y el
  contenido lleva `ml-55`, el mismo valor. Si cambias uno, cambia el otro.
- **Un componente, una responsabilidad**: el menú no sabe qué página se muestra,
  y las páginas no saben cómo se dibuja el menú.

### Errores comunes

- Usar una etiqueta sin agregar el componente a `imports`.
- Cambiar el ancho del menú y olvidar el margen del contenido: el menú tapa el
  contenido.

### Resumen

Partir una plantilla grande en componentes = HTML más corto, cada pieza con un
solo trabajo y dependencias visibles en `imports`.

### Preguntas de entrevista

#### 1. ¿Por qué dividir una página en componentes más pequeños?

**Respuesta:**

Porque cada pieza queda pequeña y con una sola responsabilidad: es más fácil de
leer, de probar y de reutilizar, y un cambio en el menú no obliga a tocar la
página. Se paga con más archivos, pero cada uno es corto.

#### 2. ¿Qué pasa si usas `<gifs-side-menu />` y no importas el componente?

**Respuesta:**

Angular no reconoce la etiqueta y falla al compilar. En componentes standalone,
cada plantilla sólo conoce lo que aparece en su propio `imports`: nada se hereda
del componente padre.

#### 3. ¿Para qué sirve el prefijo en el selector de un componente?

**Respuesta:**

Para evitar choques de nombre con etiquetas HTML nativas y con componentes de
librerías, y para ubicar de dónde viene la etiqueta al leer una plantilla.

<!-- /study-guide:section:gifs-g3-dashboard -->

---

<!-- study-guide:section:gifs-g4-menu -->
## Módulo G4: Menú dinámico con `@for` y `RouterLink`

### El problema que resuelve

El menú tenía un `<a>` escrito a mano por cada opción, todos casi iguales. Agregar
una opción significaba copiar y pegar HTML. La idea es guardar las opciones en un
arreglo y dejar que la plantilla dibuje un enlace por cada una.

### Los datos

```ts
interface MenuOption {
  icon: string
  label: string
  route: string
  subLabel: string
}

menuOptions: MenuOption[] = [
  { icon: 'fa-solid fa-chart-line', label: 'Trending', route: 'trending', subLabel: 'Popular gifs' },
  { icon: 'fa-solid fa-magnifying-glass', label: 'Search', route: 'search', subLabel: 'Find gifs' },
]
```

La `interface` define la forma de cada opción: TypeScript avisa si falta un campo
o si se escribe mal.

### La plantilla

```html
@for (option of menuOptions; track option.route) {
  <a [routerLink]="option.route"
     routerLinkActive="bg-blue-800"
     [routerLinkActiveOptions]="{ exact: true }">
    <i [class]="option.icon"></i>
    <span>{{ option.label }}</span>
    <span>{{ option.subLabel }}</span>
  </a>
}
```

- `@for` repite el bloque por cada opción. `track option.route` le da a Angular
  una identificación única de cada elemento, para no redibujar todo cuando algo
  cambia.
- `[routerLink]` convierte el `<a>` en un enlace de Angular: navega sin recargar
  la página.
- `routerLinkActive="bg-blue-800"` agrega esa clase al enlace de la página
  actual, y así el menú muestra dónde estás.
- `exact: true` pide que el enlace esté activo sólo si la URL coincide
  completa. Aquí no cambia el resultado, pero evita que un enlace "padre" quede
  marcado en todas sus páginas hijas.

### Qué se importa

```ts
imports: [RouterLink, RouterLinkActive]
```

Se importan las dos directivas que se usan, no `RouterModule` completo.

### Con y sin barra inicial

```ts
route: 'trending'    // relativa: queda en /dashboard/trending
route: '/trending'   // desde la raíz: apunta a /trending, que no existe
```

El menú vive dentro del dashboard, así que `'trending'` se cuenta desde
`/dashboard`. Con barra al inicio, la ruta se cuenta desde la raíz de la app.

### Array simple o signal

El arreglo es fijo: no cambia mientras la app corre, así que una propiedad
normal alcanza. Si las opciones cambiaran (por ejemplo, según el usuario), el
arreglo iría dentro de un `signal` para que la plantilla se actualice sola.

### Errores comunes

- Poner la barra inicial en `route`.
- Importar `RouterModule` en vez de `RouterLink` y `RouterLinkActive`.
- Olvidar `routerLinkActive`: el menú no marca la página actual.

### Resumen

Datos en un arreglo + `@for` + `[routerLink]` = un menú que crece agregando una
línea, no copiando HTML. Más sobre `@for` y navegación en el
[Módulo A4](02-bases#módulo-a4-temas-puntuales).

### Preguntas de entrevista

#### 1. ¿Para qué sirve `track` en un `@for`?

**Respuesta:**

Le dice a Angular cómo identificar cada elemento de la lista. Así, cuando la
lista cambia, reutiliza los elementos que siguen igual y sólo crea o quita los
que cambiaron, en vez de dibujar todo de nuevo. Debe ser un valor único y
estable, como un id.

#### 2. ¿Qué hace `routerLinkActive` y para qué sirve `exact: true`?

**Respuesta:**

`routerLinkActive` agrega una clase CSS al enlace cuando su ruta es la actual,
lo que permite resaltar la opción activa. Con `exact: true`, el enlace sólo se
considera activo si la URL coincide por completo, no si apenas empieza igual.

#### 3. ¿Qué diferencia hay entre `routerLink="trending"` y `routerLink="/trending"`?

**Respuesta:**

Sin barra, la ruta es relativa a donde está el enlace (aquí, dentro de
`/dashboard`). Con barra, es absoluta y se cuenta desde la raíz. Es un error
típico y la app deja de ir a la página que esperabas.

#### 4. ¿Por qué `routerLink` y no un `href` normal?

**Respuesta:**

Un `href` pide la página nueva al servidor y recarga toda la app. `routerLink`
deja que el enrutador de Angular cambie la vista sin recargar, conservando el
estado y siendo mucho más rápido.

<!-- /study-guide:section:gifs-g4-menu -->

---

<!-- study-guide:section:gifs-g5-environments -->
## Módulo G5: Environments y path alias

### El problema que resuelve

Hay valores que cambian según dónde corre la app: el nombre de la empresa, el
eslogan, y más adelante las URLs de una API o sus claves. No conviene
escribirlos sueltos por todo el código. Los *environments* son archivos que
guardan esos valores en un solo lugar, uno por cada modo (desarrollo y
producción).

### Crear los archivos

El comando de Angular CLI los crea y deja la configuración lista:

```bash
ng generate environment
```

Obtienes:

- `src/environments/environment.ts`: valores de producción.
- `src/environments/environment.development.ts`: valores de desarrollo.
- En `angular.json`, dentro de la configuración `development`, un reemplazo de
  archivos (`fileReplacements`).

```json
"fileReplacements": [
  {
    "replace": "src/environments/environment.ts",
    "with": "src/environments/environment.development.ts"
  }
]
```

### Cómo se usa

```ts
import { environment } from '@environments/environment'

export class SideMenuHeaderComponent {
  envs = environment
}
```

```html
<h1>{{ envs.companyName }}<span>{{ envs.companyNameShort }}</span>.</h1>
<p>{{ envs.companySlogan }}</p>
```

Siempre se importa `environment.ts`. En un build de desarrollo, Angular cambia
ese archivo por `environment.development.ts` por ti. Por eso nunca se importa el
de desarrollo directamente: el código quedaría atado a ese modo.

### Path alias: rutas cortas

Sin alias, el import sube carpetas a mano:

```ts
import { environment } from '../../../../environments/environment'
```

Con alias, la ruta sale desde un nombre fijo:

```ts
import { environment } from '@environments/environment'
```

Se configura en `tsconfig.json`:

```json
"compilerOptions": {
  "paths": {
    "@environments/*": ["./src/environments/*"]
  }
}
```

### Sin `baseUrl`

Antes, `paths` iba acompañado de `"baseUrl": "."`. TypeScript 6 marca `baseUrl`
como obsoleto. Ya no hace falta: `paths` funciona solo, siempre que cada destino
empiece con `./` (la ruta se cuenta desde el `tsconfig.json`). El precio es que
ya no puedes importar "desde la raíz" con rutas tipo `src/app/...`; con alias no
se nota.

### Claves y secretos: qué va y qué no

Todo lo que está en el código de Angular termina en el navegador, así que
cualquiera puede leerlo. Por eso, antes de guardar una clave, hay que preguntarse
si puede ser pública:

| Tipo de dato                              | Ejemplo                       | Dónde va                          |
| ----------------------------------------- | ----------------------------- | --------------------------------- |
| Configuración normal                      | URL de la API, nombre de app  | `environment.ts`, en git          |
| Clave pública de cliente, con límites     | Giphy, Google Maps            | En el front, pero fuera de git    |
| Clave secreta o que cuesta dinero         | OpenAI, claves de base de datos | Nunca en el front: un servidor  |

La clave de Giphy es del segundo tipo: está pensada para usarse desde el
navegador y tiene límite de uso. Aun así no conviene subirla al repositorio.

### Mantener las claves fuera de git

La idea: un archivo `.env` local (ignorado por git) y un pequeño script que lo
convierte en un archivo TypeScript, también ignorado.

```text
.env  ──►  scripts/set-env.mjs  ──►  src/environments/secrets.ts  ──►  environment.ts
(ignorado)                            (ignorado, generado)              (en git)
```

1. **`.env`** (local, una variable por línea):

   ```text
   NG_APP_GIPHY_API_KEY=<GIPHY_API_KEY>
   ```

2. **`scripts/set-env.mjs`** lee cada línea y genera `secrets.ts`, pasando el
   nombre: quita el prefijo `NG_APP_` y lo pasa a *camelCase*
   (`NG_APP_GIPHY_API_KEY` se vuelve `giphyApiKey`). Sirve para
   cualquier variable que agregues, sin tocar el script.

   ```ts
   // src/environments/secrets.ts (generado, no se edita ni se sube)
   export const secrets = {
     giphyApiKey: "<GIPHY_API_KEY>",
   }
   ```

3. **`environment.ts`** y **`environment.development.ts`** la importan y la
   exponen junto al resto de valores:

   ```ts
   import { secrets } from './secrets'

   export const environment = {
     production: true,
     giphyApiKey: secrets.giphyApiKey,
   }
   ```

4. **`package.json`** ejecuta el script solo antes de arrancar, compilar o
   probar. npm ejecuta automáticamente un script llamado `pre<nombre>` antes de
   `<nombre>`:

   ```json
   "prestart": "node scripts/set-env.mjs",
   "prebuild": "node scripts/set-env.mjs",
   "pretest": "node scripts/set-env.mjs"
   ```

5. **`.gitignore`** debe incluir `.env` y `src/environments/secrets.ts`. Sin
   esta línea, el archivo generado se sube por accidente.

Un `.env.template` (con valores de ejemplo, sí en git) sirve sólo de
documentación: dice qué variables espera el proyecto.

### En el despliegue (Coolify)

En el servidor no existe tu `.env`. Las variables se cargan a mano en Coolify,
y el script las lee directamente del entorno del build:

- En Coolify, cada variable se crea con el prefijo `NG_APP_` y con
  *Available at Buildtime* marcado. Por ejemplo, `NG_APP_GIPHY_API_KEY`.
- Coolify declara solo los `ARG` de sus variables, así que el `Dockerfile` no
  tiene que nombrarlas. Agregar una variable nueva es crearla en Coolify con el
  prefijo.
- El script quita el prefijo y pasa el nombre a *camelCase*:
  `NG_APP_GIPHY_API_KEY` queda como `secrets.giphyApiKey`.
- El prefijo es un filtro a propósito: sin él, el script exportaría también
  variables del sistema (`PATH`, `HOME`...) al código del navegador. Una
  variable sin el prefijo se ignora en el servidor.
- En local, el `.env` usa los mismos nombres con prefijo que Coolify: es la
  misma variable en los dos sitios. (El script también acepta nombres sin
  prefijo en el `.env`, pero conviene no mezclar.)
- `.dockerignore` debe incluir `.env` y `secrets.ts`, para que tus archivos
  locales no se cuelen en la imagen.

Intentamos primero una única variable `APP_ENV` con todo el `.env` en varias
líneas, pero Coolify no la entregó al build. Pasar variables sueltas es lo que
funciona, y es lo que conviene usar.

### Por qué el prefijo `NG_APP_`

Durante el build, el contenedor tiene muchas más variables que las tuyas: las del
sistema (`PATH`, `HOME`...) y las que agrega Coolify. El script no puede adivinar
cuáles quieres mostrar en el navegador, y exportarlas todas publicaría datos que
no son tuyos. El prefijo es la marca que dice "esta sí va al front".

Es una convención muy común en otras herramientas, con el mismo nombre en el
`.env` y en la herramienta de despliegue:

| Herramienta                  | Prefijo        |
| ---------------------------- | -------------- |
| Vite                         | `VITE_`        |
| Next.js                      | `NEXT_PUBLIC_` |
| Create React App             | `REACT_APP_`   |
| SvelteKit y Astro            | `PUBLIC_`      |
| Nuxt                         | `NUXT_PUBLIC_` |
| Angular (`@ngx-env/builder`) | `NG_APP_`      |

Angular no trae esto de serie, por eso aquí lo resuelve el script del proyecto
con la misma idea.

Sin prefijo también se podría, pero habría que decirle al script los nombres
exactos (una lista dentro del script o en un archivo). Funciona, pero cada
variable nueva obliga a editar esa lista, y un nombre olvidado no avisa. Con el
prefijo, si te olvidas de ponerlo, el build falla en vez de publicar algo que no
querías.

Aunque la clave no esté en git, **sigue viajando dentro del JavaScript que
descarga el navegador**. Esto sólo evita que quede en el historial del
repositorio.

### Errores comunes

- Dejar `baseUrl` en el `tsconfig.json`: TypeScript avisa que está obsoleto.
- Escribir el destino del alias sin `./`: sin `baseUrl`, el alias no resuelve.
- Importar `environment.development.ts` directo: el modo producción quedaría
  usando valores de desarrollo.
- Guardar claves secretas en estos archivos: terminan dentro del código que baja
  el navegador.
- Olvidar `secrets.ts` en el `.gitignore`: la clave se sube con el siguiente
  commit y queda en el historial. Si ya pasó, hay que revocarla y crear otra;
  borrarla del archivo no basta.
- Crear la variable en Coolify sin el prefijo `NG_APP_`: el script la ignora y
  el build falla diciendo que no encontró variables.
- Agregar una variable al `.env` pero no a Coolify: funciona en tu máquina y en
  producción llega vacía o el build falla.
- Compilar sin haber generado `secrets.ts` (por ejemplo, ejecutar `ng build`
  directo sin pasar por `npm run build`): el import no encuentra el archivo.

### Resumen

Los environments agrupan los valores que cambian por modo, y Angular elige el
archivo correcto al compilar. El alias `@environments/*` acorta el import y se
configura sólo con `paths`. Las claves públicas se mantienen fuera de git con
un `.env` y un script que genera `secrets.ts`; las secretas no van en el front.

### Preguntas de entrevista

#### 1. ¿Cómo sabe Angular qué archivo de environment usar?

**Respuesta:**

Con `fileReplacements` en `angular.json`. Tú siempre importas `environment.ts`;
en el build de desarrollo, Angular reemplaza ese archivo por
`environment.development.ts` antes de compilar. El código no cambia, sólo el
archivo que entra al paquete final.

#### 2. ¿Es seguro poner una clave secreta en un environment?

**Respuesta:**

No. Los archivos de environment se compilan dentro del código que se descarga
en el navegador, y cualquiera puede leerlos. Sólo van valores públicos (URLs,
nombres, banderas) o claves pensadas para el cliente, con límites de uso (como
la de Giphy). Lo secreto, como una clave de OpenAI, debe vivir en un servidor
que haga la llamada por el front.

#### 3. Si la clave termina en el navegador de todas formas, ¿para qué sacarla de git?

**Respuesta:**

Porque son dos problemas distintos. Sacarla de git evita que quede en el
historial y en copias del repositorio (forks, clones, copias de seguridad), de
donde no se puede borrar fácilmente. No evita que alguien la vea en el
navegador, por eso la clave pública debe tener límites (por dominio o por
cuota) y poder revocarse.

#### 4. ¿Cómo llegan las variables al build en Coolify si no existe el `.env`?

**Respuesta:**

Se crean a mano en Coolify como variables de build, con un prefijo común
(`NG_APP_`). Coolify las pasa al build como `ARG`, y el script que corre antes
de compilar lee las que tengan ese prefijo y genera `secrets.ts`. El prefijo
evita exportar variables del sistema al navegador, y agregar una variable nueva
no obliga a editar el `Dockerfile`.

#### 5. ¿Qué es un path alias y qué ventaja tiene?

**Respuesta:**

Es un nombre corto para una carpeta, definido en `paths` de `tsconfig.json`
(`@environments/*` apunta a `./src/environments/*`). Evita cadenas de `../../..`,
que son difíciles de leer y se rompen si mueves el archivo de carpeta.

#### 6. ¿Qué hago si TypeScript avisa que `baseUrl` está obsoleto?

**Respuesta:**

Quitarlo y dejar sólo `paths`, con cada destino relativo al `tsconfig.json`
(empezando por `./`). Los alias siguen funcionando igual.

<!-- /study-guide:section:gifs-g5-environments -->

---

<!-- study-guide:section:gifs-g6-lista-gifs -->
## Módulo G6: Lista de GIFs con `input.required` y `signal`

### El problema que resuelve

La página *Trending* tiene que mostrar una cuadrícula de imágenes. Si el HTML de
la cuadrícula y de cada imagen vive dentro de la página, no se puede reutilizar
(la página *Search* va a necesitar la misma lista). La solución es separar quién
**tiene los datos** de quién **los dibuja**.

### Las tres piezas

```text
trending-page          tiene los datos: gifs = signal([...])
 └── gif-list          recibe la lista y repite un elemento por imagen
      └── gif-list-item     recibe una URL y dibuja una imagen
```

Los datos bajan, de padre a hijo, por entradas (`input`):

```ts
// trending-page.component.ts
gifs = signal(imageUrls)
```

```html
<!-- trending-page.component.html -->
<gif-list [gifs]="gifs()" />
```

```ts
// gif-list.component.ts
public readonly gifs = input.required<string[]>()
```

```html
<!-- gif-list.component.html -->
<div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
  @for (gif of gifs(); let idx = $index; track idx) {
    <gif-list-item [imageUrl]="gif" />
  }
</div>
```

```ts
// gif-list-item.component.ts
public readonly imageUrl = input.required<string>()
```

```html
<!-- gif-list-item.component.html -->
<div>
  <img class="h-auto max-w-full rounded-base" [src]="imageUrl()" alt="">
</div>
```

En este punto la lista usa doce imágenes de prueba escritas en el propio
archivo. En el
[Módulo G9](03-gifs-app#módulo-g9-del-servicio-a-la-pantalla-con-signals) se
sustituyen por los GIFs de una API, y la página deja de guardar los datos: los
lee de un servicio.

### `input.required`

`input<T>()` crea una entrada opcional. `input.required<T>()` crea una que el
padre **tiene que** entregar: si usas `<gif-list />` sin `[gifs]`, el proyecto no
compila. Como `imageUrl` y `gifs` no tienen sentido vacíos, `required` es lo
correcto.

Una entrada es un signal de sólo lectura: se lee con paréntesis
(`imageUrl()`, `gifs()`) y no se asigna desde el hijo.

### Cuadrícula responsive con Tailwind

```html
grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4
```

Tailwind parte del móvil: `grid-cols-1` vale para todas las pantallas, y cada
prefijo (`sm:`, `md:`) lo cambia **desde** ese ancho hacia arriba. Resultado:
una columna en pantallas pequeñas, dos desde `sm` y tres desde `md`.

### `track` por posición

`track idx` identifica cada imagen por su posición en la lista. Con una lista
fija es suficiente. Cuando los datos vengan de una API, es mejor usar un valor
propio de cada elemento (por ejemplo, el id del GIF): si la lista se reordena,
Angular puede mover los elementos en vez de reconstruirlos.

### Errores comunes

- Leer una entrada sin paréntesis (`imageUrl` en vez de `imageUrl()`): se obtiene
  la función, no el valor.
- Olvidar la entrada obligatoria al usar el componente.
- Poner la cuadrícula dentro de la página: no se puede reutilizar.

### Resumen

La página guarda los datos en un `signal`; `gif-list` y `gif-list-item` sólo
reciben y dibujan, cada uno con una entrada obligatoria. Más sobre `input()` y
señales en el [Módulo A4](02-bases#módulo-a4-temas-puntuales).

### Preguntas de entrevista

#### 1. ¿Qué diferencia hay entre `input()` e `input.required()`?

**Respuesta:**

`input()` es una entrada opcional (puede quedar sin valor o con uno por
defecto). `input.required()` obliga al padre a pasarla: si falta, el compilador
lo avisa. Sirve para datos sin los que el componente no tiene sentido.

#### 2. ¿Por qué la página guarda los datos y no `gif-list`?

**Respuesta:**

Porque así `gif-list` es un componente de presentación: recibe una lista y la
dibuja, sin saber de dónde viene. Se puede reutilizar con otra fuente de datos
(la página de búsqueda) sin cambiarlo. Quien conoce el origen de los datos es la
página.

#### 3. ¿Qué riesgo tiene `track $index` con datos reales?

**Respuesta:**

Que Angular asocia cada elemento con su posición. Si la lista se reordena o se
quita un elemento del medio, los elementos que siguen cambian de posición y
Angular los trata como "otros" y los vuelve a dibujar, o mezcla estado
(por ejemplo, un campo de texto). Con un id propio, Angular sigue a cada
elemento aunque cambie de lugar.

#### 4. ¿Por qué Tailwind se escribe "desde móvil hacia arriba"?

**Respuesta:**

Porque las clases sin prefijo valen para todos los anchos, y los prefijos
(`sm:`, `md:`) sólo aplican a partir de cierto ancho. Así defines primero el
caso más simple (móvil) y vas agregando cambios para pantallas más grandes, sin
escribir reglas para cada tamaño.

<!-- /study-guide:section:gifs-g6-lista-gifs -->

---

<!-- study-guide:section:gifs-g7-http -->
## Módulo G7: Pedir datos a una API: `fetch`, Axios y `HttpClient`

### El problema que resuelve

La lista de GIFs usa doce imágenes escritas a mano. Para mostrar GIFs de verdad
hay que **pedirlos a una API** por internet. En JavaScript hay tres formas muy
conocidas de hacer esa petición, y es normal preguntarse cuál elegir:

- `fetch`: viene incluida en el navegador, no instalas nada.
- Axios: una librería externa (`npm install axios`).
- `HttpClient`: la herramienta que trae Angular.

Las tres hacen lo mismo en el fondo: mandan una petición HTTP y te devuelven la
respuesta. Lo que cambia es **cómo** te la devuelven y **qué ayuda** te dan por
el camino.

### La misma petición, tres formas

```ts
// 1. fetch (nativa del navegador)
const resp = await fetch('https://api.example.com/gifs?limit=10')
if (!resp.ok) throw new Error('Algo salió mal')
const data = (await resp.json()) as GifsResponse
```

```ts
// 2. Axios (librería externa)
import axios from 'axios'

const { data } = await axios.get<GifsResponse>('https://api.example.com/gifs', {
  params: { limit: 10 },
})
```

```ts
// 3. HttpClient (Angular)
import { HttpClient } from '@angular/common/http'

private http = inject(HttpClient)

this.http
  .get<GifsResponse>('https://api.example.com/gifs', { params: { limit: 10 } })
  .subscribe((data) => console.log(data))
```

Fíjate en dos diferencias:

- `fetch` y Axios devuelven una **promesa** (`Promise`): "te aviso una vez y ya".
- `HttpClient` devuelve un **`Observable`**: "te aviso cuando haya datos, y
  puedes cancelarme". Es el mismo tipo que usa el resto de Angular (formularios,
  router, etc.).

### Comparativa

| Característica                          | `fetch`                       | Axios                    | `HttpClient`                      |
| --------------------------------------- | ----------------------------- | ------------------------ | --------------------------------- |
| ¿Hay que instalarlo?                    | No                            | Sí (`npm install axios`) | No, viene con Angular             |
| Qué devuelve                            | `Promise`                     | `Promise`                | `Observable`                      |
| Convertir la respuesta a JSON           | A mano (`resp.json()`)        | Automático               | Automático                        |
| Un 404 o un 500                         | **No** da error; revisas `ok` | Da error                 | Da error                          |
| Parámetros de la URL                    | A mano                        | `params`                 | `params`                          |
| Interceptores (tocar todas las peticiones) | No tiene                   | Sí                       | Sí                                |
| Cancelar una petición                   | `AbortController`             | `AbortController`        | Dejar de escuchar (`unsubscribe`) |
| Tipado de la respuesta                  | Con `as` (sin comprobar)      | Con genéricos `get<T>()` | Con genéricos `get<T>()`          |
| Encaja con la inyección de Angular      | No                            | No                       | Sí                                |
| Pruebas con dobles (*mocks*)            | Se parchea `fetch` a mano     | Se parchea Axios         | `provideHttpClientTesting()`      |

### Por qué Angular prefiere `HttpClient`

`fetch` y Axios funcionan en una aplicación Angular: nadie te lo impide. Pero
`HttpClient` está pensado **para encajar con el resto del framework**:

1. **Interceptores.** Son funciones que pasan por *todas* las peticiones. Con
   uno solo puedes agregar el token de sesión a cada llamada, o mostrar un
   mensaje cuando el servidor responde con error. Sin eso, repites el mismo
   código en cada sitio.
2. **Inyección de dependencias.** Pides `inject(HttpClient)` como cualquier otro
   servicio. Eso te permite cambiarlo por uno falso en las pruebas sin tocar el
   código.
3. **Observables.** Se combinan con `switchMap`, `debounceTime`, `retry`, etc.
   Por ejemplo, en un buscador de GIFs, si el usuario escribe otra letra, la
   petición anterior se cancela sola con `switchMap`.
   Y cuando el componente usa señales, el `Observable` se convierte con
   `toSignal()` (viene en `@angular/core/rxjs-interop`):

   ```ts
   private http = inject(HttpClient)

   gifs = toSignal(this.http.get<Gif[]>(url), { initialValue: [] })
   ```

   En la plantilla se lee como cualquier señal: `gifs()`. Dos cosas a tener en
   cuenta: `toSignal` se suscribe por ti (no hace falta `subscribe`), y hasta que
   llega la respuesta la señal vale el `initialValue` (o `undefined` si no lo
   pones).
4. **Errores más claros.** Un 404 o un 500 llega como error, no como "respuesta
   buena". Con `fetch` es fácil olvidar revisar `ok` y tratar un error como si
   fueran datos.
5. **Tipado.** `get<GifsResponse>()` dice qué forma tiene la respuesta y el
   editor te ayuda con el autocompletado. Es sólo una promesa del tipo (no se
   comprueba en tiempo de ejecución), igual que con Axios.
6. **Extras que ya trae.** Progreso de subida y descarga, protección contra
   ataques CSRF (*XSRF*) y funcionamiento con renderizado en el servidor
   (*SSR*), sin instalar nada más.

Una forma fácil de recordarlo: `fetch` es la herramienta básica, Axios es esa
herramienta con comodidades, y `HttpClient` es la misma idea ya **conectada al
resto de Angular**.

### Cómo se activa en el proyecto

`HttpClient` no está disponible hasta que lo registras en la configuración de la
aplicación:

```ts
// app.config.ts
import { provideHttpClient } from '@angular/common/http'

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes),
    provideHttpClient(),
  ],
}
```

Y se usa desde un servicio, no desde la página:

```ts
// gifs.service.ts
@Injectable({ providedIn: 'root' })
export class GifsService {
  private http = inject(HttpClient)

  loadTrending() {
    return this.http.get<GifsResponse>(`${environment.apiUrl}/gifs/trending`)
  }
}
```

Así la página sigue sin saber de dónde vienen los datos, igual que en el
[Módulo G6](03-gifs-app#módulo-g6-lista-de-gifs-con-inputrequired-y-signal), y
la URL base sale de los *environments* del
[Módulo G5](03-gifs-app#módulo-g5-environments-y-path-alias).

### Cuándo sí tendría sentido otra opción

- **`fetch`** en un script suelto o en código que no es de Angular: no
  necesitas ninguna dependencia.
- **Axios** en un proyecto que ya lo usa y no es Angular (React, Node, etc.).

Dentro de una aplicación Angular, lo normal es no mezclar: un solo cliente HTTP
hace que los interceptores, las pruebas y el manejo de errores funcionen igual en
todas partes.

### ¿Hace falta `withFetch()`?

En muchos cursos y tutoriales verás `provideHttpClient(withFetch())`. Era la
forma de pedirle a `HttpClient` que usara la API `fetch` del navegador en vez de
la antigua `XMLHttpRequest`, y se recomendaba sobre todo con renderizado en el
servidor (*SSR*).

En Angular 22 ya no hace falta: `fetch` es el valor por defecto y `withFetch()`
figura como obsoleto. Basta con `provideHttpClient()`. Si algún día necesitas la
API antigua (por ejemplo, para mostrar el progreso al subir archivos), se pide
con `withXhr()`.

### Errores comunes

- **No suscribirse.** El `Observable` de `HttpClient` es "perezoso": si no haces
  `subscribe()` (o no lo consumes con `async`, `toSignal`, etc.), **la petición
  nunca se envía**.
- **Olvidar `provideHttpClient()`.** Angular se queja de que no hay proveedor
  para `HttpClient`.
- **Llamar a la API directo desde la página.** Mejor un servicio: se reutiliza y
  se prueba mejor.
- **Suscribirse varias veces al mismo `Observable`.** Cada `subscribe()` lanza
  una petición nueva.
- **Llamar a `toSignal` fuera de un contexto de inyección.** Hay que usarlo al
  inicializar una propiedad de la clase o dentro del constructor; en un método
  suelto da error.
- **Creer que el tipo de `get<T>()` valida la respuesta.** No: si la API cambia,
  el tipo seguirá diciendo lo de antes.

### Resumen

Las tres opciones hacen peticiones HTTP. `fetch` es nativa y mínima, Axios agrega
comodidades, y `HttpClient` es la que Angular recomienda porque se integra con
interceptores, inyección de dependencias, observables y pruebas. Se activa con
`provideHttpClient()` y se usa desde un servicio.

### Preguntas de entrevista

#### 1. ¿Por qué se usa `HttpClient` en Angular en vez de `fetch` o Axios?

**Respuesta:**

Porque está integrado con el resto de Angular. Se inyecta como un servicio,
devuelve `Observable` (que se combina con RxJS), admite interceptores para tocar
todas las peticiones en un solo sitio y se puede sustituir fácilmente en las
pruebas. `fetch` y Axios funcionan, pero tendrías que reconstruir a mano parte de
eso.

#### 2. ¿Qué pasa con un error 404 en `fetch` y en `HttpClient`?

**Respuesta:**

En `fetch` la promesa **se cumple** aunque el servidor responda 404 o 500: sólo
falla si hay un problema de red. Hay que revisar `resp.ok`. En `HttpClient`, un
código fuera del rango 2xx llega como error (`error` del `Observable`), así que
se trata con `catchError` o con el segundo callback de `subscribe`.

#### 3. ¿Qué es un interceptor y para qué sirve?

**Respuesta:**

Es una función que se ejecuta con cada petición (y con cada respuesta) antes de
que lleguen a su destino. Se usa para agregar cabeceras comunes (por ejemplo, el
token de sesión), registrar peticiones, mostrar un indicador de carga o manejar
errores en un único lugar. Se registra con
`provideHttpClient(withInterceptors([miInterceptor]))`.

#### 4. ¿Qué diferencia hay entre `Promise` y `Observable` para una petición HTTP?

**Respuesta:**

Una promesa se ejecuta en cuanto la creas y entrega **un** valor. Un `Observable`
de `HttpClient` no hace nada hasta que alguien se suscribe, se puede cancelar
(al dejar de escuchar se aborta la petición) y se puede combinar con operadores
como `switchMap` o `retry`. Para una sola petición el resultado es parecido; la
ventaja aparece cuando hay buscadores, reintentos o varias peticiones
encadenadas.

#### 5. ¿Por qué el servicio devuelve el `Observable` y no lo suscribe él mismo?

**Respuesta:**

Porque así quien lo usa decide cómo consumirlo: con `subscribe`, con `async` en
la plantilla o convirtiéndolo en `signal`. Además, se pueden combinar varias
llamadas antes de suscribirse. Si el servicio se suscribiera dentro, perdería esa
flexibilidad.

<!-- /study-guide:section:gifs-g7-http -->

---

<!-- study-guide:section:gifs-g8-deploy-coolify -->
## Módulo G8: Desplegar en Coolify

Este módulo cuenta cómo se publicó `03-gifs-app` en
**https://angular-gifs.reskyon.com**. La receta es la misma que la de
`02-bases`, y está explicada con calma en el
[Módulo A5](02-bases#módulo-a5-desplegar-en-coolify): qué se publica, el
`Dockerfile` en dos etapas, Nginx y el DNS. Aquí sólo va lo que cambia en esta
app.

### Lo que es igual

- Un `Dockerfile` en dos etapas: Node compila y Nginx sirve los archivos.
- Un `nginx.conf` con el fallback a `index.html`, para que recargar una ruta
  como `/dashboard/trending` no dé 404.
- Un `.dockerignore` que deja fuera `node_modules`, `dist` y `.angular`.
- Un push a `main` vuelve a desplegar.

### Lo que cambia

| Tema                     | `02-bases`                 | `03-gifs-app`                         |
| ------------------------ | -------------------------- | ------------------------------------- |
| Proyecto en Coolify      | `angular-basics`           | `angular-gifs`                        |
| Dominio                  | `angular-basics.reskyon.com` | `angular-gifs.reskyon.com`          |
| Base directory           | `/02-bases`                | `/03-gifs-app`                        |
| Carpeta que se publica   | `dist/bases/browser`       | `dist/gifs-app/browser`               |
| Claves                   | No tiene                   | Sí: la de Giphy, fuera de git         |

La carpeta de salida lleva el nombre del proyecto de Angular
(`gifs-app` en `angular.json`), no el de la carpeta del repositorio. Si no
coincide con el `COPY` del `Dockerfile`, el build se corta en ese paso porque
no encuentra la carpeta.

### El problema nuevo: la clave

Esta app necesita una clave de Giphy, y no queremos subirla a git. En tu
computadora sale del `.env`, pero en Coolify no existe ese archivo. La solución
completa está en el [Módulo G5](03-gifs-app#módulo-g5-environments-y-path-alias);
en resumen:

1. En Coolify se crea cada variable con el prefijo `NG_APP_` y con
   *Available at Buildtime* marcado.
2. Coolify las pasa al build, y el script `scripts/set-env.mjs` (que corre solo
   antes de `npm run build`) las convierte en `secrets.ts`.
3. El `.dockerignore` deja fuera el `.env` y el `secrets.ts` de tu computadora,
   para que la imagen use lo que dice Coolify y no tus archivos locales.

Para agregar una variable nueva no se toca el `Dockerfile`: se crea en Coolify
con el mismo nombre que en tu `.env`, y se vuelve a desplegar.

### La configuración en Coolify

| Campo               | Valor                                       |
| ------------------- | ------------------------------------------- |
| Repositorio         | `Reskyon/angular-ufh`                       |
| Rama                | `main`                                      |
| Build pack          | Dockerfile                                  |
| Base directory      | `/03-gifs-app`                              |
| Dockerfile location | `/Dockerfile` (relativo a la base)          |
| Ports exposes       | `80`                                        |
| Dominio             | `https://angular-gifs.reskyon.com`          |
| Watch paths         | vacío (cualquier push a `main` redespliega) |

### Cómo leer un despliegue que falla

El log de Coolify cuenta qué pasó, y casi siempre basta con tres líneas:

- `[set-env] ... generated (N variables)`: el script corrió. Si `N` es 0 o el
  script termina con "No variables found", faltan variables con el prefijo.
- Una advertencia de Docker con `ARG "NG_APP_..."`: confirma que Coolify sí
  está pasando esa variable. Si el nombre que aparece es otro (por ejemplo, sin
  prefijo), esa es la que hay que renombrar.
- Un error de TypeScript del compilador: ya llegó a compilar, y el problema
  está en el código, no en Coolify.

Un despliegue que falla no reemplaza la versión que ya estaba publicada.

### Errores comunes

- Crear la variable sin el prefijo `NG_APP_`: el script la ignora a propósito.
- No marcar *Available at Buildtime*: la variable existe, pero no llega al
  build.
- Probar con `APP_ENV` (todo el `.env` en una sola variable de varias líneas):
  funciona al probar la imagen en tu computadora, pero Coolify no la entregó al
  build. Se usan variables sueltas.
- Cambiar el nombre del proyecto de Angular y olvidar el `COPY` del
  `Dockerfile`: el build se corta porque no encuentra la carpeta.
- Dejar el `.env` fuera del `.dockerignore`: la imagen termina con tu clave
  local.

### Resumen

Publicar `03-gifs-app` es la misma receta que `02-bases` con dos diferencias:
otra carpeta de salida y una clave que entra por variables de build con
prefijo `NG_APP_`. La clave sigue viajando en el JavaScript del navegador; lo
que se evita es subirla a git.

### Preguntas de entrevista

#### 1. ¿Por qué el `Dockerfile` no necesita cambiar cuando se agrega una variable nueva?

**Respuesta:**

Porque Coolify declara por su cuenta los `ARG` de las variables que se crean en
su panel, y el script que corre antes de `ng build` lee del entorno todas las
que empiezan por `NG_APP_`. Agregar una variable es crearla en Coolify con el
prefijo y volver a desplegar.

#### 2. El build falla con "No variables found". ¿Qué revisas?

**Respuesta:**

Que la variable exista en Coolify **con el prefijo** `NG_APP_` y con *Available
at Buildtime* marcado. El script ignora a propósito las que no llevan prefijo,
así que una variable con nombre correcto pero sin prefijo no se ve. En el log,
la advertencia de Docker con `ARG "..."` muestra qué nombre está llegando
realmente.

#### 3. ¿Por qué la clave sigue siendo visible si no está en git?

**Respuesta:**

Porque una SPA se ejecuta en el navegador: todo lo que necesita (incluida la
clave) tiene que estar dentro del JavaScript que se descarga. Sacarla de git
evita que quede en el historial del repositorio, pero no la oculta de quien
abra las herramientas de desarrollo. Por eso sólo sirve para claves públicas
de cliente, con límites de uso; las secretas necesitan un servidor.

#### 4. ¿Por qué el build falla en el `COPY` aunque `ng build` terminó bien?

**Respuesta:**

Porque la segunda etapa copia una carpeta de salida concreta
(`dist/gifs-app/browser`). Si el nombre del proyecto de Angular cambia, `ng
build` escribe en otra carpeta y el `COPY` no la encuentra: Docker corta el
build en ese paso con un "not found". Hay que mantener los dos nombres
sincronizados.

<!-- /study-guide:section:gifs-g8-deploy-coolify -->

---

<!-- study-guide:section:gifs-g9-servicio-signals -->
## Módulo G9: Del servicio a la pantalla con signals

### El problema que resuelve

En el [Módulo G6](03-gifs-app#módulo-g6-lista-de-gifs-con-inputrequired-y-signal)
la página *Trending* tenía los datos escritos a mano. Ahora los GIFs vienen de
una API, y eso cambia tres cosas:

- Los datos **tardan** en llegar: al principio no hay nada que mostrar.
- Pueden **fallar**: sin internet, clave mala, API caída.
- Otras pantallas (como *Search*) van a necesitar los mismos datos.

Hay que decidir **quién guarda el dato**, **quién lo dibuja** y **cómo se
entera la pantalla** cuando por fin llega.

### Las piezas

```text
GifsService            pide los GIFs a la API y los guarda en una signal
 └── TrendingPage      lee la signal del servicio
      └── GifList      recibe la lista (input.required)
           └── GifListItem   recibe una URL y dibuja la imagen
```

Y dos ayudantes: las `interfaces` (la forma de los datos) y el `GifMapper` (que
convierte lo que manda la API en lo que usa la app).

### El servicio: guarda el dato y es el único que lo escribe

```ts
// gifs.service.ts
@Injectable({ providedIn: 'root' })
export class GifsService {
  private http = inject(HttpClient)
  private apiUrl = environment.giphyApiUrl

  trendingGifs = signal<Gif[]>([])
  trendingGifsLoading = signal<boolean>(true)

  constructor() {
    this.loadTrendingGifs()
  }

  loadTrendingGifs(): void {
    this.http
      .get<GiphyResponse>(`${this.apiUrl}/gifs/trending`, {
        params: { api_key: environment.giphyApiKey, limit: '25' },
      })
      .subscribe({
        next: (response) => {
          const gifs = GifMapper.mapGiphyItemsToArray(response.data)
          this.trendingGifs.set(gifs)
          this.trendingGifsLoading.set(false)
        },
        error: (error) => {
          console.error('Error loading trending GIFs:', error)
          this.trendingGifsLoading.set(false)
        },
      })
  }
}
```

- `signal<Gif[]>([])` arranca con una **lista vacía**: es el valor inicial, lo
  que se ve mientras llega la respuesta.
- `.set(gifs)` **escribe** el valor real cuando llega. Es el único sitio donde
  se escribe.
- El servicio es `providedIn: 'root'`: hay una sola copia para toda la app. Su
  constructor corre la primera vez que alguien lo pide, así que la petición se
  hace **una vez** aunque cambies de pantalla y vuelvas.

### El mapper: la forma de la API no es la de tu app

Giphy manda objetos enormes (decenas de campos por GIF). La app sólo necesita
tres cosas, así que un mapper las extrae:

```ts
// gif.mapper.ts
export class GifMapper {
  static fromGiphyItem(item: GiphyItem): Gif {
    return { id: item.id, url: item.images.original.url, title: item.title }
  }

  static mapGiphyItemsToArray(items: GiphyItem[]): Gif[] {
    return items.map(GifMapper.fromGiphyItem)
  }
}
```

Si Giphy cambia su formato, se arregla en un solo archivo y el resto de la app
no se entera. Al ser métodos `static`, se usan sin crear la clase
(`GifMapper.fromGiphyItem(...)`).

### La página y la plantilla: sólo leen

```ts
// trending-page.component.ts
export default class TrendingPageComponent {
  gifService = inject(GifsService)
}
```

```html
<!-- trending-page.component.html -->
<gif-list [gifs]="gifService.trendingGifs()" />
```

La página **no declara nada**: inyecta el servicio y la plantilla lee su señal
con paréntesis. Los dos componentes de abajo no cambian respecto al
[Módulo G6](03-gifs-app#módulo-g6-lista-de-gifs-con-inputrequired-y-signal), sólo
que ahora la lista es de `Gif[]` y cada ítem recibe `gif.url`:

```ts
// gif-list.component.ts
public readonly gifs = input.required<Gif[]>()
```

```html
<!-- gif-list.component.html -->
@for (gif of gifs(); let idx = $index; track idx) {
  <gif-list-item [imageUrl]="gif.url" />
}
```

El `track idx` es el mismo de antes y funciona, pero con datos de una API hay una
opción mejor: ver más abajo, en *Errores comunes*.

### El flujo completo, paso a paso

```text
TIEMPO ─────────────────────────────────────────────────────────────────►

 1  Se abre /dashboard/trending
    └─ Angular crea TrendingPage ── inject(GifsService) ──┐
                                                          │ primera vez
 2  new GifsService()  ◄─────────────────────────────────┘
    ├─ trendingGifs        = signal<Gif[]>([])      ← valor inicial: vacío
    ├─ trendingGifsLoading = signal(true)
    └─ constructor → loadTrendingGifs() → http.get(...).subscribe(...)
                                           │
 3  La pantalla se pinta YA, con la lista vacía    │  (la petición va en camino)
    └─ la plantilla lee gifService.trendingGifs()  │  y queda «suscrita» a ella
                                           │
 4              ...llega la respuesta de Giphy...  ▼
    next: (response) =>
       gifs = GifMapper.mapGiphyItemsToArray(response.data)   GiphyItem[] → Gif[]
       trendingGifs.set(gifs)          ← AQUÍ se escribe
       trendingGifsLoading.set(false)

 5  Angular nota que trendingGifs cambió y marca la plantilla de
    TrendingPage como «hay que redibujar»

 6  La plantilla vuelve a leer trendingGifs()  →  [25 gifs]
    └─ <gif-list [gifs]=...>  →  input.required  →  @for  →  25 imágenes
```

### Quién depende de quién

```text
 GifsService                          TrendingPage (plantilla)          Hijos
┌──────────────────────┐             ┌────────────────────────┐        ┌────────────────────┐
│ trendingGifs         │◄───lee──────│ [gifs]=                │───────►│ GifListComponent   │
│ signal<Gif[]>([])    │             │ "gifService            │ input  │ gifs = input       │
│                      │             │    .trendingGifs()"    │        │   .required()      │
│  ▲                   │             └────────────────────────┘        │ @for (gif of ...)  │
│  └─ .set(gifs)       │                                               └─────────┬──────────┘
│     (sólo el         │                                                         │ input
│      servicio        │                                                         ▼
│      escribe)        │                                               GifListItemComponent
└──────────────────────┘                                               [imageUrl]="gif.url"
```

Los datos **bajan** (servicio → página → lista → ítem) y la escritura **ocurre
en un solo sitio**: el `set` del servicio. Por eso es fácil seguir el flujo y
saber quién cambió qué.

### `signal` y `computed`: cuál usar

La regla corta:

- **`signal`**: un dato que alguien **escribe** (`set` o `update`).
- **`computed`**: un dato que **se deriva** de otras señales. No se escribe; se
  recalcula cuando cambia algo de lo que lee.

| Pieza                        | Qué es              | Quién la toca                                   |
| ---------------------------- | ------------------- | ----------------------------------------------- |
| `trendingGifs`               | `signal`            | Sólo el servicio escribe (`set`)                |
| `gifService.trendingGifs()`  | Lectura de la señal | Cualquiera la lee; nadie la escribe desde aquí  |
| `computed(...)`              | Valor derivado      | Nadie lo escribe; se recalcula solo             |

Por eso, en este flujo, la **página no necesita un `computed`**: sólo
reenviaría lo mismo que ya da el servicio. Se justifica cuando se transforma o
combina algo:

```ts
// sólo los GIFs que tienen título
gifsWithTitle = computed(() => this.gifService.trendingGifs().filter((g) => g.title))
```

### Por qué la pantalla se actualiza sola

La app es *zoneless* (sin `zone.js`): Angular no revisa todo en cada evento.
Redibuja un componente cuando una **señal que su plantilla leyó** cambia. Al
escribir `gifService.trendingGifs()` en el HTML, la plantilla queda suscrita; en
cuanto el servicio hace `set`, Angular sabe a quién redibujar.

### El estado de carga

El servicio guarda también `trendingGifsLoading`, que empieza en `true` y pasa a
`false` cuando termina la petición, tanto si salió bien como si falló. La
plantilla puede usarla para mostrar un mensaje:

```html
@if (gifService.trendingGifsLoading()) {
  <p>Cargando...</p>
} @else {
  <gif-list [gifs]="gifService.trendingGifs()" />
}
```

Si la petición falla, la lista se queda vacía y `loading` pasa a `false`: la
pantalla no se queda cargando para siempre.

### ¿Por qué no `toSignal`?

En el [Módulo G7](03-gifs-app#módulo-g7-pedir-datos-a-una-api-fetch-axios-y-httpclient)
se vio `toSignal(http.get(...))`, que convierte el `Observable` en una señal sin
escribir `subscribe`. Aquí se usa `subscribe` y `set` porque el servicio
necesita **más control**: guardar también el estado de carga, tratar el error
y, más adelante, volver a escribir el dato (por ejemplo, al buscar). Cuando sólo
quieres mostrar el resultado de una petición, `toSignal` es más corto.

### Errores comunes

- **Olvidar los paréntesis:** `gifService.trendingGifs` es la señal (una
  función); `gifService.trendingGifs()` es su valor.
- **Cambiar el arreglo "por dentro":** `trendingGifs().push(gif)` modifica el
  arreglo pero la señal **no avisa**, porque sigue siendo el mismo arreglo. Hay
  que escribir uno nuevo: `trendingGifs.update((gifs) => [...gifs, gif])`.
- **Escribir la señal desde otro componente:** nada lo impide si la señal es
  pública. Para evitarlo, el servicio puede exponer una versión de sólo lectura
  con `asReadonly()`.
- **`track` por posición con datos de una API:** ahora cada GIF tiene `id`, así
  que `track gif.id` es mejor que `track idx` (ver el
  [Módulo G6](03-gifs-app#módulo-g6-lista-de-gifs-con-inputrequired-y-signal)).
- **Llamar a la API desde la página:** la página no debería saber de dónde vienen
  los datos; para eso está el servicio.
- **Usar `computed` sólo para reenviar:** si no transforma nada, es un paso de
  más.

### Resumen

El servicio pide los datos, los mapea y los guarda en una `signal` que **sólo él
escribe**. La página inyecta el servicio y la plantilla **lee** la señal; la
lista y el ítem reciben el dato por `input.required`. Cuando llega la
respuesta, el `set` hace que Angular redibuje lo que leyó esa señal.

### Preguntas de entrevista

#### 1. ¿Cuál es la diferencia entre `signal` y `computed`?

**Respuesta:**

Una `signal` guarda un valor que tú escribes con `set` o `update`. Un `computed`
calcula su valor a partir de otras señales: no se puede escribir, y se
recalcula solo cuando cambia algo de lo que lee. Si necesitas guardar un dato,
es una `signal`; si necesitas derivar uno, un `computed`.

#### 2. ¿Por qué el servicio escribe la señal y la página sólo la lee?

**Respuesta:**

Para que haya un solo responsable del dato. Si cualquier componente pudiera
escribirlo, sería difícil saber quién lo cambió y cuándo. El servicio pide los
datos, los guarda y los expone; los componentes sólo los muestran. Una señal de
sólo lectura (`asReadonly()`) hace que esa regla la imponga el compilador.

#### 3. ¿Por qué la pantalla se pinta primero vacía y luego se llena?

**Respuesta:**

Porque la petición HTTP es asíncrona: la señal arranca con su valor inicial
(`[]`) y la pantalla se dibuja con eso. Cuando llega la respuesta, el servicio
hace `set` con los datos reales, Angular detecta que la señal cambió y vuelve a
dibujar sólo lo que dependía de ella.

#### 4. ¿Qué pasa si se hace `push` sobre el arreglo que guarda la señal?

**Respuesta:**

El arreglo cambia, pero la señal no avisa a nadie: sigue apuntando al mismo
arreglo, y Angular sólo se entera cuando se **escribe un valor distinto**. Hay
que crear un arreglo nuevo con `set` o `update` (`[...gifs, nuevo]`).

#### 5. ¿Para qué sirve un mapper entre la API y la app?

**Respuesta:**

Para separar la forma de los datos de la API de la que usa la app. La app sólo
define lo que necesita (`id`, `url`, `title`) y el mapper hace la conversión en
un único lugar. Si la API cambia su formato, se corrige ahí y el resto de la
aplicación no se toca.

#### 6. ¿Por qué `track gif.id` y no `track $index`?

**Respuesta:**

Con `$index`, Angular identifica cada elemento por su posición: si la lista se
reordena o cambia, cree que los elementos son otros y los vuelve a dibujar. Con
el `id` propio de cada GIF, Angular reconoce cada elemento aunque cambie de
sitio y sólo mueve lo que hace falta.

<!-- /study-guide:section:gifs-g9-servicio-signals -->
