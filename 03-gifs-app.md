# Parte 3: GIFs App

**La primera aplicación completa de la guía es un buscador de GIFs, y en ella
aparece por primera vez casi todo lo que hace una aplicación real.** Usa la
API de Giphy: un dashboard con menú lateral, una página de tendencias, una
búsqueda, un historial que sobrevive a la recarga, una galería en columnas y
scroll infinito. Pedir datos a una API, guardarlos en señales, mostrarlos y
reaccionar a lo que escribe la persona: todo eso se aprende aquí. Es una
aplicación Angular 22 creada
con `ng new`, con SCSS para los estilos de cada componente y Tailwind CSS
para las clases de utilidad.

Esta página es la tercera parte de una guía de estudio de Angular que sigue
el repositorio `angular-ufh`: un repositorio de estudio de un curso de
Angular, con un proyecto independiente por parte (`01-typescript-intro`,
`02-bases`, `03-gifs-app`…) y una página de wiki por proyecto. Lo que enseña
cada módulo sirve para cualquier proyecto de Angular, no sólo para este.

**Proyecto:** `03-gifs-app/`. **Sitio publicado:**
[angular-gifs.reskyon.com](https://angular-gifs.reskyon.com/). Ábrelo mientras
lees: cada módulo describe algo que se puede ver ahí.

**Qué necesitas para seguirla en tu propio proyecto:**

- Node 24 (Angular 22 pide `>= 22.22.3` o `>= 24.15.0`) y Angular CLI
  (`npm install -g @angular/cli`). Si vienes de la
  [Parte 2: Angular](02-bases), ya los tienes.
- Una clave de la API de Giphy. Es gratis: creas una app en el
  [panel de desarrolladores de Giphy](https://developers.giphy.com/dashboard/)
  y copias su clave. Va en un archivo `.env` como `GIPHY_API_KEY=...`, y
  nunca en el código: cómo se usa sin que llegue al navegador lo explica el
  [Módulo G15](#módulo-g15-la-clave-de-giphy-detrás-de-un-proxy).
- Para correr el proyecto del repositorio: dentro de `03-gifs-app/`,
  `npm install`, copiar `.env.template` a `.env` con la clave y `npm start`
  (`http://localhost:4200/`, que lleva a `/dashboard/trending`). Sin el
  `.env`, `npm start` se detiene con un aviso.
- Para publicarla ([Módulo G8](#módulo-g8-desplegar-en-coolify)) hace falta
  un hosting que acepte un `Dockerfile` y variables de entorno. El autor usa
  Coolify, un panel instalado en su propio servidor; cualquier otro sirve.

**Qué vas a aprender:**

- [Módulo G1](#módulo-g1-instalar-tailwind-css-en-un-proyecto-con-scss):
  **Tailwind CSS conviviendo con SCSS.** Instalar Tailwind v4 como plugin de
  PostCSS, por qué su import va en un `.css` aparte y cómo seguir usando SCSS
  para lo propio de cada componente.
- [Módulo G2](#módulo-g2-rutas-con-carga-perezosa): **Rutas que se descargan
  al visitarlas.** `loadComponent` con `import()`, rutas hijas dentro de un
  `router-outlet`, cuándo usar `export default` y por qué `**` va al final.
- [Módulo G3](#módulo-g3-dashboard-modular-con-componentes-anidados): **Un
  dashboard partido en componentes.** Un HTML largo convertido en piezas con
  una sola responsabilidad, el `imports` de cada una y dónde van las imágenes
  propias (`public/` y `ngSrc`).
- [Módulo G4](#módulo-g4-menú-dinámico-con-for-y-routerlink): **Un menú
  generado desde datos.** Un arreglo de opciones, `@for` con `track`,
  `RouterLink` y `routerLinkActive`, y un enlace a otro sitio dentro del mismo
  menú.
- [Módulo G5](#módulo-g5-environments-y-path-alias): **Environments y path
  alias.** Los valores que cambian por modo (desarrollo y producción),
  `fileReplacements`, el alias `@environments/*` sin `baseUrl` y qué nunca va
  en estos archivos.
- [Módulo G6](#módulo-g6-lista-de-gifs-con-inputrequired-y-signal): **Pasar
  datos de padre a hijo.** `input.required`, una página que guarda los datos y
  componentes que sólo dibujan, y la cuadrícula responsive de Tailwind.
- [Módulo G7](#módulo-g7-pedir-datos-a-una-api-fetch-axios-y-httpclient):
  **`fetch`, Axios y `HttpClient`.** La misma petición de tres formas, por qué
  Angular prefiere `HttpClient` (interceptores, inyección, observables) y cómo
  se activa con `provideHttpClient()`.
- [Módulo G9](#módulo-g9-del-servicio-a-la-pantalla-con-signals): **Del
  servicio a la pantalla con señales.** El servicio pide, mapea y guarda en
  una `signal` que sólo él escribe; la página la lee y Angular redibuja solo.
  `signal` contra `computed`, el estado de carga y el mapper.
- [Módulo G10](#módulo-g10-buscar-gifs-reutilizando-el-servicio): **Buscar
  reutilizando el servicio.** Una caja de texto sin formularios, una lista por
  pantalla, `map` y `tap` antes de `subscribe`, y parámetros tipados con
  `interface` y `extends`.
- [Módulo G11](#módulo-g11-historial-de-búsquedas-menú-ruta-y-persistencia):
  **Historial de búsquedas.** Un `Record` con una clave por búsqueda, el menú
  derivado con `computed`, la ruta con parámetro `history/:query` leída con
  `toSignal` y la persistencia con `effect` y `localStorage`.
- [Módulo G12](#módulo-g12-galería-masonry-con-una-cuadrícula-y-grupos):
  **Galería masonry.** La lista plana partida en grupos de tres con un
  `computed` y dos `@for` anidados, qué limitación tiene y cómo llevarla a
  otro proyecto.
- [Módulo G13](#módulo-g13-scroll-infinito-con-paginación-por-offset):
  **Scroll infinito.** Paginación con `limit` y `offset`, una guarda contra
  pedidos repetidos, un contenedor con scroll propio, `viewChild` para medirlo
  y un servicio que recuerda la posición al volver.
- [Módulo G14](#módulo-g14-depurar-con-vs-code): **Depurar con VS Code.** Por
  qué un breakpoint no basta sin `launch.json`, el `webRoot` en un repositorio
  con varios proyectos y cómo ver el valor de una señal en el panel Watch.
- [Módulo G15](#módulo-g15-la-clave-de-giphy-detrás-de-un-proxy): **La clave
  de Giphy detrás de un proxy.** La clave nunca llega al navegador: en
  desarrollo la agrega el proxy de `ng serve` (`proxy.conf.mjs`) y en
  producción Nginx, con comprobación del `Referer` y límite de peticiones.
- [Módulo G8](#módulo-g8-desplegar-en-coolify): **Publicar la app.** Lo que
  cambia respecto a publicar la Parte 2: otra carpeta de salida, una plantilla
  de Nginx y la clave como variable de ejecución. Va al final a propósito,
  después del G15: el despliegue se cuenta con el proxy ya hecho.

Cada módulo sigue el mismo orden: el problema que resuelve, el código del
repositorio, cómo funciona por dentro, errores comunes y preguntas de
entrevista con su respuesta. Cuando un módulo cita a otro que todavía no
leíste, lo dice («más adelante»): puedes saltar y volver.

Esta página es una parte de la [guía de estudio](study-guide), el índice con
el mapa general y la ruta recomendada. Conviene haber visto antes la
[Parte 2: Angular](02-bases), donde se crea el primer proyecto con `ng new` y
se presentan componentes, señales y rutas. Cuando termines, sigue con la
[Parte 4: Country App](04-country-app), que repite esta misma estructura
(servicio, señales y proxy de la clave) con otra API.

---

<!-- study-guide:section:gifs-g1-tailwind -->
## Módulo G1: Instalar Tailwind CSS en un proyecto con SCSS

**Tailwind y SCSS pueden convivir en el mismo proyecto, pero no en el mismo
archivo.** Este módulo instala Tailwind v4 como plugin de PostCSS y explica
por qué su import va aparte.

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

**Nadie debería descargar el código de una pantalla que todavía no visitó.**
Este módulo arma las rutas con `loadComponent`, anida las hijas en un
`router-outlet` y explica cuándo conviene `export default`.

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

(Es la versión de esta etapa: la ruta `history/:query` se agrega en el
[Módulo G11](#módulo-g11-historial-de-búsquedas-menú-ruta-y-persistencia),
más adelante.)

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

**Un HTML largo se lee mal y se cambia peor; partido en piezas, cada una
cabe en una pantalla.** Este módulo convierte el dashboard en componentes
anidados y aprovecha para decidir dónde viven las imágenes propias.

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

### La foto de perfil: dónde va la imagen

El encabezado del menú muestra una foto. Al principio venía de una dirección de
internet; si esa dirección cae, la foto desaparece. Lo más seguro es guardar la
imagen dentro del proyecto, en `public/assets/img/`.

```ts
// constants/gifs.constants.ts
export const PROFILE_IMAGE_URL = '/assets/img/images.jpg'
```

```html
<img
  class="rounded-full w-8 h-8"
  ngSrc="{{ profileImageUrl }}"
  width="376"
  height="376"
  alt=""
/>
```

La dirección vive en una constante (`PROFILE_IMAGE_URL`), igual que el nombre y
el mensaje de bienvenida, y el componente la expone con `profileImageUrl`.

- **La carpeta `public/`** se copia entera a la raíz del sitio al compilar
  (`angular.json` la tiene en `assets`). Por eso `public/assets/img/images.jpg`
  se pide como `/assets/img/images.jpg`, tanto con `ng serve` como en producción.
  El `public/` no se escribe en la dirección.
- **La barra inicial** es necesaria. Una ruta relativa al archivo del componente
  (`../../../images.jpg`) no sirve: el navegador pide la imagen a una dirección
  web, no a una carpeta del disco.
- **`ngSrc` con `NgOptimizedImage`** reemplaza al `src`. Pide `width` y `height`
  para reservar el lugar antes de que cargue la imagen. Esos dos números son
  las **medidas reales de la imagen** (aquí `376` por `376`), no el tamaño en
  pantalla: si pones `32` y `32` y la imagen es rectangular, Angular avisa que la
  proporción no coincide.
- **El tamaño en pantalla** lo dan las clases (`w-8 h-8`). La foto es cuadrada,
  así que entra justo en el círculo. Si fuera rectangular, la clase `object-cover`
  la recortaría al centro en vez de estirarla.
- **Caché en producción:** Nginx (el servidor web que sirve la app publicada;
  se presenta en el [Módulo G8](#módulo-g8-desplegar-en-coolify), al final de
  esta página) guarda las imágenes un año. Si reemplazas la foto con el mismo
  nombre, quien ya la tenía sigue viendo la vieja. Para cambiarla, usa un
  nombre nuevo.

### Errores comunes

- Usar una etiqueta sin agregar el componente a `imports`.
- Cambiar el ancho del menú y olvidar el margen del contenido: el menú tapa el
  contenido.
- Escribir `public/` en la dirección de la imagen o usar una ruta relativa al
  componente: la imagen no carga.
- Poner en `width` y `height` el tamaño en pantalla en vez de las medidas reales
  de la imagen.

### Resumen

Partir una plantilla grande en componentes = HTML más corto, cada pieza con un
solo trabajo y dependencias visibles en `imports`. Las imágenes propias van en
`public/` y se piden con una ruta que empieza en `/`.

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

#### 4. ¿Dónde pones una imagen propia para que cargue en local y en producción?

**Respuesta:**

En la carpeta `public/` del proyecto (por ejemplo `public/assets/img/foto.jpg`).
Angular la copia a la raíz del sitio al compilar, así que se pide como
`/assets/img/foto.jpg` en `ng serve` y en el servidor, sin escribir `public/`.
Una ruta relativa al archivo del componente no funciona, porque el navegador
pide la imagen por dirección web.

#### 5. ¿Qué valores van en `width` y `height` de una imagen con `ngSrc`?

**Respuesta:**

Las medidas reales de la imagen, no el tamaño con el que se ve en pantalla. Con
ellas Angular reserva el espacio antes de que cargue y comprueba la proporción.
El tamaño visible se da con CSS (`w-8 h-8`), y si la proporción no coincide con
el recuadro, `object-cover` recorta la imagen en vez de estirarla. Si la imagen
ya es cuadrada, como la foto de perfil (`376` por `376`), no hace falta.

<!-- /study-guide:section:gifs-g3-dashboard -->

---

<!-- study-guide:section:gifs-g4-menu -->
## Módulo G4: Menú dinámico con `@for` y `RouterLink`

**Un menú que crece copiando HTML termina con tres versiones del mismo
enlace.** Este módulo lo genera desde un arreglo con `@for` y `RouterLink`,
y le suma un enlace a otro sitio sin romper el patrón.

### El problema que resuelve

El menú tenía un `<a>` escrito a mano por cada opción, todos casi iguales. Agregar
una opción significaba copiar y pegar HTML. La idea es guardar las opciones en un
arreglo y dejar que la plantilla dibuje un enlace por cada una.

### Los datos

```ts
// interfaces/ui.interfaces.ts
export interface MenuOption {
  icon: string
  label: string
  route: string
  subLabel: string
  target?: Target
  rel?: Rel
  externalUrl?: string
}

// constants/gifs.constants.ts
export const menuOptions: MenuOption[] = [
  { icon: 'fa-solid fa-chart-line', label: 'Trending', route: 'trending', subLabel: 'Popular gifs' },
  { icon: 'fa-solid fa-magnifying-glass', label: 'Search', route: 'search', subLabel: 'Find gifs' },
]
```

La `interface` define la forma de cada opción: TypeScript avisa si falta un campo
o si se escribe mal. Los campos con `?` son opcionales: solo los usan las opciones
que salen de la app (más abajo). El arreglo vive en un archivo de constantes y el
componente lo importa (`menuOptions: MenuOption[] = menuOptions`).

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

### Un enlace a una página fuera de la app: la wiki

El menú también tiene un enlace a la página de esta app en la wiki pública. Es
una dirección de otro sitio, así que no puede ser un `routerLink`: tiene que ser
un `<a>` normal. Es una opción más del mismo arreglo, con los campos opcionales
llenos:

```ts
{
  icon: 'fa-solid fa-book',
  label: 'Angular Wiki',
  route: '',
  subLabel: 'Theory of this app',
  externalUrl: WIKI_URL, // 'https://angular-wiki.reskyon.com/03-gifs-app/'
  target: '_blank',
  rel: 'noopener noreferrer',
}
```

La plantilla elige qué tipo de enlace dibujar según tenga `externalUrl` o no:

```html
@for (option of menuOptions; track option.route) {
  @if (option.externalUrl) {
    <a [href]="option.externalUrl" [attr.target]="option.target" [attr.rel]="option.rel">
      ...
    </a>
  } @else {
    <a [routerLink]="option.route" routerLinkActive="bg-blue-800">...</a>
  }
}
```

- `target: '_blank'` lo abre en una pestaña nueva, para no sacar al usuario de la
  app.
- `rel: 'noopener noreferrer'` evita que la página nueva pueda controlar la
  pestaña de origen.
- `Target` y `Rel` son tipos con los valores permitidos (`'_self' | '_blank'`,
  `'noopener noreferrer' | ...`): si escribes mal uno, falla al compilar.
- El enlace externo no lleva `routerLinkActive`: no es una página de la app, así
  que nunca se marca como la actual.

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
línea, no copiando HTML. Más sobre `@for` y la navegación con `RouterLink` en
el [Módulo A4 de la Parte 2 (Angular)](02-bases#módulo-a4-temas-puntuales),
que repasa esos temas uno por uno sobre un proyecto más simple.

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

#### 5. ¿Cómo pones en el menú un enlace a una página fuera de la app?

**Respuesta:**

Con un `<a [href]="...">` normal, no con `routerLink`, porque `routerLink` solo
navega entre rutas de la propia app. Como sale del sitio, se abre en una pestaña
nueva con `target="_blank"` y `rel="noopener noreferrer"`, para que la pestaña
de origen quede protegida.

<!-- /study-guide:section:gifs-g4-menu -->

---

<!-- study-guide:section:gifs-g5-environments -->
## Módulo G5: Environments y path alias

**Lo que cambia entre desarrollo y producción no debería estar repartido por
el código.** Este módulo concentra esos valores en los environments, acorta
los imports con un alias y deja claro qué nunca va en esos archivos.

### El problema que resuelve

Hay valores que cambian según dónde corre la app: el nombre de la empresa, el
eslogan, y más adelante la URL de una API. No conviene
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

| Tipo de dato                      | Ejemplo                         | Dónde va                                                             |
| --------------------------------- | ------------------------------- | -------------------------------------------------------------------- |
| Configuración normal              | URL de la API, nombre de app    | `environment.ts`, en git                                             |
| Clave que sólo gasta cuota        | Giphy, Google Maps              | Mejor detrás de un proxy; si va en el front, con límites y revocable |
| Clave secreta o que cuesta dinero | OpenAI, claves de base de datos | Nunca en el front: un servidor                                       |

La clave de Giphy no va en ningún environment. Lo que sí va es la URL del
proxy, `giphyApiUrl: '/api/giphy/v1'`, que es relativa: el servidor que sirve
la página agrega la clave y reenvía a Giphy. Cómo se hace, en el
[Módulo G15](#módulo-g15-la-clave-de-giphy-detrás-de-un-proxy), más adelante
en esta página.

### Cómo se hacía antes

En el curso, la clave de Giphy se guardaba en un `.env` local y un script la
convertía en un archivo `secrets.ts`, ignorado por git, que los environments
importaban. Así no quedaba en el historial del repositorio, pero seguía viajando
dentro del JavaScript que descarga el navegador. Por eso se reemplazó por el
proxy del [Módulo G15](#módulo-g15-la-clave-de-giphy-detrás-de-un-proxy), y esas
piezas ya no están en el proyecto.

### Errores comunes

- Dejar `baseUrl` en el `tsconfig.json`: TypeScript avisa que está obsoleto.
- Escribir el destino del alias sin `./`: sin `baseUrl`, el alias no resuelve.
- Importar `environment.development.ts` directo: el modo producción quedaría
  usando valores de desarrollo.
- Guardar una clave en estos archivos: termina dentro del código que baja el
  navegador. La de Giphy la agrega el proxy, no la aplicación.

### Resumen

Los environments agrupan los valores que cambian por modo, y Angular elige el
archivo correcto al compilar. El alias `@environments/*` acorta el import y se
configura sólo con `paths`. Las claves no van en estos archivos: la de Giphy la
agrega un proxy ([Módulo G15](#módulo-g15-la-clave-de-giphy-detrás-de-un-proxy)).

### Preguntas de entrevista

#### 1. ¿Cómo sabe Angular qué archivo de environment usar?

**Respuesta:**

Con `fileReplacements` en `angular.json`. Tú siempre importas `environment.ts`;
en el build de desarrollo, Angular reemplaza ese archivo por
`environment.development.ts` antes de compilar. El código no cambia, sólo el
archivo que entra al paquete final.

#### 2. ¿Es seguro poner una clave secreta en un environment?

**Respuesta:**

No. Todo lo que está en un environment termina en el JavaScript del navegador.
Ahí sólo van valores públicos: URLs, nombres, banderas. Una clave, aunque sea
de las que sólo gastan cuota, conviene que la agregue el servidor
([Módulo G15](#módulo-g15-la-clave-de-giphy-detrás-de-un-proxy)).

#### 3. ¿Qué es un path alias y qué ventaja tiene?

**Respuesta:**

Es un nombre corto para una carpeta, definido en `paths` de `tsconfig.json`
(`@environments/*` apunta a `./src/environments/*`). Evita cadenas de `../../..`,
que son difíciles de leer y se rompen si mueves el archivo de carpeta.

#### 4. ¿Qué hago si TypeScript avisa que `baseUrl` está obsoleto?

**Respuesta:**

Quitarlo y dejar sólo `paths`, con cada destino relativo al `tsconfig.json`
(empezando por `./`). Los alias siguen funcionando igual.

<!-- /study-guide:section:gifs-g5-environments -->

---

<!-- study-guide:section:gifs-g6-lista-gifs -->
## Módulo G6: Lista de GIFs con `input.required` y `signal`

**Quien tiene los datos y quien los dibuja no tienen por qué ser el mismo
componente.** Este módulo separa la página de la lista y del ítem, y los
conecta con `input.required`.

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
[Módulo G9](03-gifs-app#módulo-g9-del-servicio-a-la-pantalla-con-signals), más
adelante, se sustituyen por los GIFs de una API, y la página deja de guardar
los datos: los lee de un servicio.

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
fija es suficiente; cuando los datos vengan de una API, cada GIF tendrá un id y
será mejor usarlo (por qué, en el
[Módulo G9](#módulo-g9-del-servicio-a-la-pantalla-con-signals)).

### Errores comunes

- Leer una entrada sin paréntesis (`imageUrl` en vez de `imageUrl()`): se obtiene
  la función, no el valor.
- Olvidar la entrada obligatoria al usar el componente.
- Poner la cuadrícula dentro de la página: no se puede reutilizar.

### Resumen

La página guarda los datos en un `signal`; `gif-list` y `gif-list-item` sólo
reciben y dibujan, cada uno con una entrada obligatoria. Más sobre `input()` y
señales en el
[Módulo A4 de la Parte 2 (Angular)](02-bases#módulo-a4-temas-puntuales), que
los presenta con ejemplos mínimos.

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

**Hay tres formas de pedir datos a una API desde el navegador, y Angular
tiene una razón para preferir la suya.** Este módulo compara `fetch`, Axios
y `HttpClient` con la misma petición y muestra cómo se activa en el
proyecto.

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
const data = (await resp.json()) as GiphyResponse
```

```ts
// 2. Axios (librería externa)
import axios from 'axios'

const { data } = await axios.get<GiphyResponse>('https://api.example.com/gifs', {
  params: { limit: 10 },
})
```

```ts
// 3. HttpClient (Angular)
import { HttpClient } from '@angular/common/http'

private http = inject(HttpClient)

this.http
  .get<GiphyResponse>('https://api.example.com/gifs', { params: { limit: 10 } })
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
5. **Tipado.** `get<GiphyResponse>()` dice qué forma tiene la respuesta y el
   editor te ayuda con el autocompletado. Es sólo una promesa del tipo (no se
   comprueba en tiempo de ejecución), igual que con Axios.
6. **Extras que ya trae.** Progreso de subida y descarga, protección contra
   un ataque en el que otra página web manda peticiones a tu servidor
   aprovechando tu sesión (CSRF, *cross-site request forgery*) y funcionamiento
   cuando la página se genera primero en el servidor (SSR, *server-side
   rendering*), sin instalar nada más.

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

Y se usa desde un servicio, no desde la página. Esta fue la **primera
versión** del servicio, antes de las señales: devolvía el `Observable` y la
página se suscribía:

```ts
// gifs.service.ts (primera versión, antes de las señales)
@Injectable({ providedIn: 'root' })
export class GifsService {
  private http = inject(HttpClient)

  loadTrendingGifs() {
    return this.http.get<GiphyResponse>(`${environment.giphyApiUrl}/gifs/trending`)
  }
}
```

En el código actual el servicio ya no devuelve el `Observable`: se suscribe él
mismo, guarda el resultado en una señal y la página sólo la lee. El
[Módulo G9](03-gifs-app#módulo-g9-del-servicio-a-la-pantalla-con-signals), más
adelante, explica por qué conviene ese cambio.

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

#### 5. ¿Cuándo conviene que el servicio devuelva el `Observable` y cuándo que se suscriba él?

**Respuesta:**

Depende de quién es el dueño del dato. Si el servicio es sólo un «mensajero»,
conviene que devuelva el `Observable`: así quien lo usa decide cómo consumirlo
(con `subscribe`, con `async` en la plantilla o con `toSignal`) y puede
combinar varias llamadas antes de suscribirse. Si el servicio **guarda el
estado** que comparten varias pantallas, conviene que se suscriba él: escribe
el resultado en una señal, lleva el indicador de carga y trata el error en un
solo sitio, y las páginas sólo leen. Es lo que hace este proyecto a partir del
[Módulo G9](03-gifs-app#módulo-g9-del-servicio-a-la-pantalla-con-signals): la
primera versión devolvía el `Observable`; la actual se suscribe y hace `set`.

<!-- /study-guide:section:gifs-g7-http -->

---

<!-- study-guide:section:gifs-g9-servicio-signals -->
## Módulo G9: Del servicio a la pantalla con signals

**Cuando los datos tardan y pueden fallar, lo primero que hay que decidir es
quién los guarda.** Este módulo pone esa responsabilidad en el servicio,
con una señal que sólo él escribe, y sigue el dato hasta la pantalla.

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

```ts
// giphy.interfaces.ts
export interface Gif {
  id: string
  url: string
  title: string
}

export interface GiphyResponse {
  data: GiphyItem[]
  pagination: Pagination
}

export interface Pagination {
  total_count: number
  count: number
  offset: number
}

export interface GiphyItem {
  id: string
  title: string
  images: { original: { url: string } }
}
```

`Gif` es la forma que usa la app; `GiphyResponse`, `Pagination` y `GiphyItem`
son la forma en que responde Giphy. Están simplificados: el `GiphyItem` real
tiene decenas de campos más y `GiphyResponse` trae también un `meta` que la app
no usa. Aquí sólo lo que usa el mapper, más `pagination`, cuyo `total_count`
(el total de resultados) aparece en el
[Módulo G13](#módulo-g13-scroll-infinito-con-paginación-por-offset), más
adelante.

### El servicio: guarda el dato y es el único que lo escribe

```ts
// gifs.service.ts
@Injectable({ providedIn: 'root' })
export class GifsService {
  private http = inject(HttpClient)
  private apiUrl = environment.giphyApiUrl

  trendingGifs = signal<Gif[]>([])
  trendingGifsLoading = signal<boolean>(true)

  private params: GifParams = { limit: '20' }

  constructor() {
    this.loadTrendingGifs()
  }

  loadTrendingGifs(): void {
    this.http
      .get<GiphyResponse>(`${this.apiUrl}/gifs/trending`, {
        params: { ...this.params },
      })
      .subscribe({
        next: (response) => {
          this.trendingGifs.set(GifMapper.mapGiphyItemsToArray(response.data))
          this.trendingGifsLoading.set(false)
        },
        error: (error) => this.handleError(error, this.trendingGifsLoading),
      })
  }

  private handleError(error: unknown, loading: WritableSignal<boolean>): void {
    console.error('Error loading GIFs:', error)
    loading.set(false)
  }
}
```

Fíjate en que la clave de Giphy no aparece: la petición va a
`/api/giphy/v1/...`, nuestro propio servidor, y es él quien la agrega
([Módulo G15](#módulo-g15-la-clave-de-giphy-detrás-de-un-proxy), casi al
final de esta página).

Este es el servicio **en esta etapa** del curso, cuando carga las tendencias
una sola vez. La versión final, la que está hoy en el repositorio, cambia
cuatro cosas y las explica el
[Módulo G13](#módulo-g13-scroll-infinito-con-paginación-por-offset): el
`limit` sale de una constante `PAGE_SIZE`, la petición lleva un `offset`, los
GIFs nuevos se **agregan** con `update` en vez de reemplazarse con `set`, y
`trendingGifsLoading` empieza en `false`, porque una guarda al inicio del
método lo usa como candado contra pedidos repetidos.

- `signal<Gif[]>([])` arranca con una **lista vacía**: es el valor inicial, lo
  que se ve mientras llega la respuesta.
- `.set(gifs)` **escribe** el valor real cuando llega. Es el único sitio donde
  se escribe.
- El servicio es `providedIn: 'root'`: hay una sola copia para toda la app. Su
  constructor corre la primera vez que alguien lo pide, así que la petición se
  hace **una vez** aunque cambies de pantalla y vuelvas.

#### Lo que viene después

La búsqueda (`searchGifs`) también vive en este servicio y reutiliza
`handleError`; se explica en el
[Módulo G10](03-gifs-app#módulo-g10-buscar-gifs-reutilizando-el-servicio), el
siguiente.

Más adelante, la pantalla *Trending* se convierte en una galería **masonry**
([Módulo G12](03-gifs-app#módulo-g12-galería-masonry-con-una-cuadrícula-y-grupos)) con
**scroll infinito** ([Módulo G13](03-gifs-app#módulo-g13-scroll-infinito-con-paginación-por-offset)):
el servicio deja de cargar una sola vez y pide más páginas a medida que se baja.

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

(Son la página y la plantilla de esta etapa. En el repositorio, la página de
hoy dibuja por sí misma la galería del
[Módulo G12](#módulo-g12-galería-masonry-con-una-cuadrícula-y-grupos) y lleva
el scroll infinito del Módulo G13; `gif-list` sigue en uso en *Search* y en el
historial.)

La página **no declara nada**: inyecta el servicio y la plantilla lee su señal
con paréntesis. La lista casi no cambia respecto al
[Módulo G6](03-gifs-app#módulo-g6-lista-de-gifs-con-inputrequired-y-signal):
ahora es de `Gif[]` y a cada ítem le pasa `gif.url` y `gif.title`:

```ts
// gif-list.component.ts
public readonly gifs = input.required<Gif[]>()
```

```html
<!-- gif-list.component.html -->
@for (gif of gifs(); let idx = $index; track idx) {
  <gif-list-item [imageUrl]="gif.url" [imageTitle]="gif.title" />
}
```

El ítem sí suma una segunda entrada obligatoria, `imageTitle`, y la usa dos
veces en la imagen:

```ts
// gif-list-item.component.ts
public readonly imageUrl = input.required<string>()
public readonly imageTitle = input.required<string>()
```

```html
<!-- gif-list-item.component.html -->
<img class="h-full w-full rounded-base object-cover"
  [src]="imageUrl()" [alt]="imageTitle()" [title]="imageTitle()">
```

- `[title]` es el *tooltip* más simple que existe: el navegador muestra el
  texto al pasar el ratón, sin ninguna librería.
- `[alt]` es el mismo texto para los lectores de pantalla y para cuando la
  imagen no carga.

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
    ├─ trendingGifsLoading = signal(true)       ← en esta etapa (hoy: false, Módulo G13)
    └─ constructor → loadTrendingGifs() → http.get(...).subscribe(...)
                                           │
 3  La pantalla se pinta YA, con la lista vacía    │  (la petición va en camino)
    └─ la plantilla lee gifService.trendingGifs()  │  y queda «suscrita» a ella
                                           │
 4              ...llega la respuesta de Giphy...  ▼
    next: (response) =>
       gifs = GifMapper.mapGiphyItemsToArray(response.data)   GiphyItem[] → Gif[]
       this.trendingGifs.set(gifs)     ← AQUÍ se escribe
       this.trendingGifsLoading.set(false)

 5  Angular nota que trendingGifs cambió y marca la plantilla de
    TrendingPage como «hay que redibujar»

 6  La plantilla vuelve a leer trendingGifs()  →  [20 gifs]
    └─ <gif-list [gifs]=...>  →  input.required  →  @for  →  20 imágenes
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
                                                                       [imageTitle]="gif.title"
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
| `trendingGifs`       | `signal`            | Sólo el servicio escribe (`set`)                |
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

La app es *zoneless*: no usa `zone.js`, una librería que vigilaba cada clic y
cada respuesta de red para revisar toda la pantalla «por si acaso». Sin ella,
Angular sólo redibuja un componente cuando cambia una **señal que su plantilla
leyó**. Al
escribir `gifService.trendingGifs()` en el HTML, la plantilla queda suscrita; en
cuanto el servicio hace `set`, Angular sabe a quién redibujar.

### El estado de carga

El servicio guarda también `trendingGifsLoading`, que en esta etapa empieza en
`true` (la petición sale apenas se crea el servicio) y pasa a `false` cuando
termina, tanto si salió bien como si falló. En la versión final empieza en
`false`, porque el scroll infinito lo usa como candado
([Módulo G13](#módulo-g13-scroll-infinito-con-paginación-por-offset)). La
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
  que `track gif.id` es mejor que `track idx`: si la lista se reordena o crece,
  Angular reconoce cada elemento en vez de redibujarlo.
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

---

<!-- study-guide:section:gifs-g10-busqueda -->
## Módulo G10: Buscar GIFs reutilizando el servicio

**Una segunda pantalla no necesita un segundo servicio, pero sí su propia
lista.** Este módulo agrega la búsqueda reutilizando lo del Módulo G9 y
explica por qué una sola señal compartida daba problemas.

### El problema que resuelve

La pantalla *Search* tiene que mostrar una lista de GIFs igual que *Trending*,
pero con lo que el usuario escribió. No hace falta otro servicio ni otro
componente de lista: se reutiliza todo lo del
[Módulo G9](03-gifs-app#módulo-g9-del-servicio-a-la-pantalla-con-signals) y se
agrega un método de búsqueda. Lo único nuevo es que el servicio guarda **dos
listas separadas**, una por pantalla.

### La entrada de texto sin formularios

```html
<!-- search-page.component.html -->
<input type="text" placeholder="Search for gifs..."
  (keyup.enter)="onSearch(txtSearch.value)" #txtSearch />

<gif-list [gifs]="gifService.searchedGifs()" />
```

- `#txtSearch` es una **variable de referencia**: un nombre para el elemento
  `<input>` dentro de la propia plantilla. Con ella se lee su texto
  (`txtSearch.value`) sin importar los módulos de formularios.
- `(keyup.enter)` ejecuta el método sólo cuando se suelta la tecla **Enter**,
  no en cada letra.

```ts
// search-page.component.ts
export default class SearchPageComponent {
  gifService = inject(GifsService)

  onSearch(query: string) {
    this.gifService.searchGifs(query)
  }
}
```

La página sólo recoge el texto y se lo pasa al servicio. Igual que en
*Trending*, ella no sabe nada de la API.

### Una lista para cada pantalla

Al principio se usó una sola señal para las dos pantallas, y daba problemas:
buscar reemplazaba las tendencias, y *Search* mostraba las tendencias antes de
que el usuario escribiera nada. Por eso el servicio guarda cada lista por
separado, cada una con su propio indicador de carga:

```ts
trendingGifs = signal<Gif[]>([])
trendingGifsLoading = signal<boolean>(false)

searchedGifs = signal<Gif[]>([])
searchedGifsLoading = signal<boolean>(false)
```

| Señal                 | La lee            | La escribe                  | Valor inicial |
| --------------------- | ----------------- | --------------------------- | ------------- |
| `trendingGifs`        | *Trending*        | `loadTrendingGifs()`        | `[]`          |
| `trendingGifsLoading` | *Trending*        | `loadTrendingGifs()`        | `false`       |
| `searchedGifs`        | *Search*          | `searchGifs()`              | `[]`          |
| `searchedGifsLoading` | *Search*          | `searchGifs()`              | `false`       |

Fíjate en que los dos indicadores de carga empiezan en `false`, aunque sus
listas se llenan en momentos distintos:

- **Búsqueda**: todavía no se ha buscado nada. Se pone en `true` al lanzar la
  búsqueda y vuelve a `false` al terminar, salga bien o mal.
- **Tendencias**: la petición sale apenas se crea el servicio, así que en el
  [Módulo G9](03-gifs-app#módulo-g9-del-servicio-a-la-pantalla-con-signals) empezaba
  en `true`. En la versión final `loadTrendingGifs` arranca con una guarda,
  `if (this.trendingGifsLoading()) return`, para no repetir pedidos cuando
  llega el scroll infinito
  ([Módulo G13](#módulo-g13-scroll-infinito-con-paginación-por-offset), más
  adelante). Si
  el indicador empezara en `true`, esa guarda cortaría la primera llamada y
  nunca se pediría nada. Por eso empieza en `false` y es el propio método quien
  lo pone en `true` al salir la petición.

### El método de búsqueda en el servicio

```ts
searchGifs(query: string): void {
  query = query.trim()
  if (!query) return

  this.searchedGifsLoading.set(true)

  this.http
    .get<GiphyResponse>(`${this.apiUrl}/gifs/search`, {
      params: { ...this.searchParams, q: query },
    })
    .pipe(
      map(({ data }) => GifMapper.mapGiphyItemsToArray(data)),
      tap((gifs) => {
        this.searchHistory.update((history) => ({ ...history, [query.toLowerCase()]: gifs }))
      }),
    )
    .subscribe({
      next: (gifs) => {
        this.searchedGifs.set(gifs)
        this.searchedGifsLoading.set(false)
      },
      error: (error) => this.handleError(error, this.searchedGifsLoading),
    })
}
```

Paso a paso:

1. `trim()` quita espacios de los lados, y si queda vacío no se hace nada.
2. `searchedGifsLoading.set(true)` avisa a la pantalla de que hay una búsqueda
   en marcha.
3. `{ ...this.searchParams, q: query }` copia los parámetros fijos (`limit`) y
   agrega el texto. Si una clave se repite, **gana la última**.
4. `map(...)` transforma la respuesta **antes** de que llegue a `subscribe`: de
   `GiphyResponse` a `Gif[]`.
5. `tap(...)` hace algo "de paso" sin cambiar el dato: aquí, guardar la búsqueda
   en el historial. Se explica en el
   [Módulo G11](03-gifs-app#módulo-g11-historial-de-búsquedas-menú-ruta-y-persistencia),
   el siguiente.
6. En `next` se escribe sólo `searchedGifs`: *Trending* no se entera.

### Tipar los parámetros: `interface` y `extends`

Los parámetros tienen forma conocida, así que conviene tipar:

```ts
export interface GifParams {
  limit: string
}

export interface GifSearchParams extends GifParams {
  q: string
}
```

`GifSearchParams` **hereda** lo de `GifParams` y agrega `q`. Es lo que se usa
en el servicio:

```ts
params: GifParams = { limit: '20' }
searchParams: GifSearchParams = { ...this.params, q: '' }
```

(En la versión final, `limit` sale de una constante: `PAGE_SIZE.toString()`.
Es el cambio del Módulo G13; el tipo es el mismo.)

#### Por qué `params: this.params` da error y `{ ...this.params }` no

`HttpClient` quiere en `params` un objeto «nombre → valor» cualquiera. Un
objeto declarado con `interface` no le vale tal cual, porque una `interface`
puede ampliarse desde otro archivo y TypeScript no puede prometer que todas sus
claves sean texto. El spread (`{ ...this.params }`) crea un objeto nuevo y
anónimo, y eso sí le vale. Declararlo con `type` también lo arregla.

```ts
// Falla: se pasa la interfaz tal cual
http.get(url, { params: this.params })

// Funciona: el spread crea un objeto nuevo y anónimo
http.get(url, { params: { ...this.params } })
```

### Una función privada para el error

Cargar tendencias y buscar tratan el error igual: avisar en consola y apagar su
indicador de carga. Cada uno tiene **su** indicador, así que la función lo
recibe como argumento:

```ts
private handleError(error: unknown, loading: WritableSignal<boolean>): void {
  console.error('Error loading GIFs:', error)
  loading.set(false)
}
```

- `WritableSignal<boolean>` es el tipo de una `signal` que se puede cambiar con
  `set()` o `update()`.
- `private` significa que sólo se puede llamar desde dentro del servicio.
- Si la petición falla, la lista queda como estaba y el indicador de carga se
  apaga: la pantalla no se queda cargando para siempre.

### Errores comunes

- **Pasar una `interface` directo en `params`:** da el error de arriba. Usar el
  spread o un `type`.
- **Buscar con texto vacío:** sin el `if (!query) return`, se pide a la API una
  búsqueda sin término.
- **Compartir una sola señal entre pantallas:** una pantalla pisa los datos de
  la otra. Una lista por pantalla evita el problema.
- **Importar `map` o `tap` desde una ruta interna de RxJS** (`rxjs/internal/...`):
  esas rutas no son públicas y pueden cambiar. Se importa desde `rxjs`:
  `import { map, tap } from 'rxjs'`.
- **Olvidar `subscribe`:** igual que en el
  [Módulo G7](03-gifs-app#módulo-g7-pedir-datos-a-una-api-fetch-axios-y-httpclient),
  sin suscribirse la petición no sale.
- **Usar `keyup` en vez de `keyup.enter`:** se lanzaría una petición por cada
  letra.

### Resumen

La búsqueda reutiliza el servicio y el componente de lista del Módulo G9. El
servicio guarda una lista y un indicador de carga **por pantalla**, y
`searchGifs` arma los parámetros con un spread, escribe sólo `searchedGifs` y
apaga su indicador al terminar. Las `interface` tipan los parámetros, y al
pasarlos a `HttpClient` hay que usar un spread (o un `type`).

### Preguntas de entrevista

#### 1. ¿Para qué sirve una variable de referencia como `#txtSearch`?

**Respuesta:**

Para obtener, dentro de la propia plantilla, una referencia al elemento del DOM
(o a un componente). Con `txtSearch.value` se lee lo escrito sin necesidad de
formularios, útil para casos simples como una caja de búsqueda. Si hay
validaciones o varios campos, ya conviene un formulario reactivo.

#### 2. ¿Por qué `params: this.params` falla con una `interface` y con un spread no?

**Respuesta:**

Porque `HttpClient` quiere en `params` un objeto «nombre → valor» cualquiera,
y un objeto declarado con `interface` no le vale tal cual: una `interface` puede
ampliarse desde otro archivo, así que TypeScript no puede prometer que todas sus
claves sean texto. El spread (`{ ...this.params }`) crea un objeto nuevo y
anónimo, y eso sí le vale. Declararlo con `type` también lo arregla.

#### 3. ¿Qué hace `pipe(map(...))` antes de `subscribe`?

**Respuesta:**

`map` transforma el valor que emite el `Observable` antes de que llegue a
`subscribe`. Aquí convierte la respuesta de Giphy en la lista de `Gif` de la
app, de modo que `next` recibe el dato ya listo. Es la forma de aplicar
operadores de RxJS que se mencionó en el Módulo G7.

#### 4. ¿Por qué hay una lista de tendencias y otra de búsquedas, en vez de una sola?

**Respuesta:**

Porque cada pantalla debe leer lo suyo. Con una sola señal, buscar reemplazaba
las tendencias y al volver a *Trending* se veían resultados de búsqueda; además
*Search* mostraba las tendencias antes de buscar. Con una señal por pantalla
(y su propio indicador de carga) cada una se actualiza de forma independiente.

#### 5. ¿Por qué los dos indicadores de carga empiezan en `false`, si las tendencias se piden apenas arranca el servicio?

**Respuesta:**

Porque el indicador de tendencias no sólo dice «hay una petición en curso»:
también es el **candado** que evita pedidos repetidos. `loadTrendingGifs`
empieza con `if (this.trendingGifsLoading()) return`, y es el propio método
quien lo pone en `true` justo antes de pedir y en `false` al terminar. Si
empezara en `true`, la primera llamada del constructor saldría sin pedir nada
y la pantalla quedaría vacía. El de búsqueda empieza en `false` por la razón
simple: no hay búsqueda hasta que el usuario escribe. El
[Módulo G13](#módulo-g13-scroll-infinito-con-paginación-por-offset)
muestra la guarda completa.

#### 6. ¿Por qué `GifSearchParams` hereda de `GifParams` en vez de repetir los campos?

**Respuesta:**

Porque `limit` va siempre y `q` sólo en la búsqueda. Con `extends`,
lo común vive en un solo sitio: si cambia, se corrige una vez. Es el mismo
criterio que en el servicio, donde `searchParams` se construye a partir de
`params`.

<!-- /study-guide:section:gifs-g10-busqueda -->

---

<!-- study-guide:section:gifs-g11-historial -->
## Módulo G11: Historial de búsquedas: menú, ruta y persistencia

**De una sola señal pueden salir un menú, una página y una copia en el
navegador.** Este módulo guarda cada búsqueda en un `Record` y deriva de ahí
todo lo demás: con `computed`, con una ruta con parámetro y con un `effect`.

### El problema que resuelve

Cada vez que el usuario busca algo, el resultado se pierde en cuanto hace otra
búsqueda. Queremos un **historial**: que cada búsqueda quede guardada, que
aparezca en el menú lateral, que se pueda volver a ella con un clic y que siga
ahí al recargar la página.

### El camino de una búsqueda guardada

```text
SearchPage ── onSearch("Cats") ──► GifsService.searchGifs
                                    │
                                    ├─ searchedGifs.set(...)       → lista de Search
                                    │
                                    └─ searchHistory.update(...)   ← el historial cambia
                                          │
        ┌─────────────────────────────────┼───────────────────────────────┐
        ▼                                 ▼                               ▼
 SideMenuOptions                      effect()                      GifHistoryPage
 computed → MenuOption[]              guarda en localStorage        lee getHistoryGifs(query)
 (aparece en el menú)                 (sobrevive a recargar)        (ruta history/:query)
```

Todo sale de **una sola señal**: `searchHistory`. El servicio es el único que
la escribe; el menú, la persistencia y la página de historial la leen.

### Guardar en un `Record`

```ts
// gifs.service.ts (initial value at this stage; the final version, further
// down in this module, reads it from localStorage)
searchHistory = signal<Record<string, Gif[]>>({})

getHistoryGifs(query: string): Gif[] {
  return this.searchHistory()[query] ?? []
}
```

Un `Record<string, Gif[]>` es un objeto donde cada **clave** es una búsqueda
y cada **valor** son los GIFs que devolvió:

```text
{ cats: [Gif, Gif, ...], dogs: [Gif, ...] }
```

¿Por qué un objeto y no un arreglo de `{ query, gifs }`? Porque buscar por
clave es directo (`searchHistory()['cats']`) y repetir una búsqueda sólo
sobrescribe su propia entrada. `getHistoryGifs` es lo que usa la página de
historial: devuelve la lista guardada para una búsqueda, o una lista vacía si
no existe.

### La clave dinámica: `[query.toLowerCase()]`

La línea que guarda cada búsqueda está dentro del `tap` de `searchGifs`:

```ts
this.searchHistory.update((history) => ({ ...history, [query.toLowerCase()]: gifs }))
```

Se lee de izquierda a derecha:

1. `...history` copia todo lo que ya había guardado.
2. `[query.toLowerCase()]: gifs` agrega (o sobrescribe) la entrada de esta
   búsqueda.

Los **corchetes** son lo importante. Sin ellos, la clave sería la palabra
literal `query`; con ellos, la clave es el **valor** de la variable. Si el
usuario buscó "Cats":

```text
{ query: gifs }                  →  { query: [...] }   toda búsqueda pisa la misma clave
{ [query.toLowerCase()]: gifs }  →  { cats: [...] }    una clave por búsqueda
```

Se llama *computed property name* (nombre de propiedad calculado): los
corchetes significan "calcula el nombre de la clave". `toLowerCase()` hace que
"Cats", "CATS" y "cats" compartan una sola entrada.

#### Por qué `update` con un objeto nuevo

`update` recibe el historial actual y debe **devolver un objeto nuevo**. Si se
modificara el objeto existente (`searchHistory()[query] = gifs`), la señal no
se enteraría, porque sigue apuntando al mismo objeto y nadie sería avisado.
Usar `set` perdería las búsquedas anteriores; `update` con el spread las
conserva.

### `tap`: hacer algo de paso

`tap` es un operador de RxJS para **efectos secundarios**: ejecuta algo con el
valor que pasa, sin cambiarlo. Aquí guarda en el historial y deja que el mismo
dato siga su camino hasta `subscribe`, donde se escribe `searchedGifs`.

### El menú: derivar con `computed` y mapear a `MenuOption`

El menú lateral tiene dos partes:

- Las opciones **fijas** (Angular Wiki, Trending y Search): un arreglo normal,
  porque nunca cambian.
- Las del **historial**: cambian cuando hay una búsqueda nueva, así que se
  **derivan** de `searchHistory` con un `computed`.

```ts
// side-menu-options.component.ts
gifService = inject(GifsService)

searchHistoryOptions = computed(() =>
  MenuOptionsMapper.mapHistoryToMenuOptions(this.gifService.searchHistory()),
)
```

```html
@for (option of searchHistoryOptions(); track option.route) {
  <a [routerLink]="option.route"> ... </a>
}
```

No hace falta `ngOnInit`: el `computed` se recalcula solo cuando cambia
`searchHistory`, y la plantilla se redibuja porque lo leyó.

#### Dónde se mapea: en el componente, no en el servicio

El historial guarda **datos** (`Record<string, Gif[]>`). `MenuOption` (con
`icon`, `label`, `route`, `subLabel`) es lenguaje de la **vista**. Si el servicio
lo conociera, tendría que cambiar cada vez que cambie el diseño del menú. Por
eso la conversión vive en el componente (apoyada en un *mapper*):

```text
API (GiphyItem)  ── GifMapper ──────────►  Gif            mapeo de DATOS
searchHistory    ── computed + mapper ──►  MenuOption[]   mapeo de VISTA
```

```ts
// menu-options.mapper.ts
export class MenuOptionsMapper {
  static fromSearchHistory(history: Record<string, Gif[]>): MenuOption[] {
    return Object.keys(history).map((key) => ({
      icon: 'fa-solid fa-clock',
      label: key,
      route: `history/${key}`,
      subLabel: 'Recent search',
    }))
  }

  static mapHistoryToMenuOptions(history: Record<string, Gif[]>): MenuOption[] {
    return this.fromSearchHistory(history)
  }
}
```

El componente llama a `mapHistoryToMenuOptions`, que sólo delega en
`fromSearchHistory`, el método que hace el trabajo.

### La ruta con parámetro: `history/:query`

Hacer clic en una entrada del menú lleva a `history/cats`. En las rutas, los
dos puntos marcan un **parámetro**:

```ts
{
  path: 'history/:query',
  loadComponent: () => import('./gifs/pages/gif-history/gif-history-page.component'),
}
```

`:query` captura lo que haya en esa parte de la URL. El componente lo lee así:

```ts
// gif-history-page.component.ts
import { map } from 'rxjs'

gifService = inject(GifsService)

query = toSignal(
  inject(ActivatedRoute).params.pipe(map((params) => params['query'])),
)

gifsByKey = computed(() => this.gifService.getHistoryGifs(this.query()))
```

```html
<h3>Showing: {{ query() }}</h3>
<gif-list [gifs]="gifsByKey()" />
```

Este componente es una **página**: tiene su propia ruta y se carga de forma
perezosa. Por eso vive en `pages/gif-history/` y se llama
`GifHistoryPageComponent`, igual que `TrendingPageComponent` y
`SearchPageComponent`. La carpeta `components/` queda para piezas que otras
plantillas reutilizan (la lista, el ítem, el menú).

Paso a paso:

1. `ActivatedRoute.params` es un `Observable` con los parámetros de la ruta.
2. `map(...)` se queda con el valor de `query`.
3. `toSignal(...)` lo convierte en señal, para usarlo con `computed`.
4. `gifsByKey` se recalcula cuando cambia la consulta y pide al servicio la
   lista guardada.

#### Por qué un `Observable` y no leer el valor una sola vez

Si el usuario pasa de `history/cats` a `history/dogs`, Angular **reutiliza el
mismo componente**: no lo destruye y vuelve a crear. Un valor leído una sola
vez quedaría viejo. El `Observable` emite cada vez que el parámetro cambia, y
`toSignal` mantiene la señal al día.

### Persistir con `effect` y `localStorage`

El historial vive en memoria, así que se perdería al recargar. Para guardarlo
en el navegador:

```ts
const GIF_KEY = 'searchHistory'

const loadFromLocalStorage = (): Record<string, Gif[]> => {
  const data = localStorage.getItem(GIF_KEY) ?? '{}'
  return JSON.parse(data)
}

searchHistory = signal<Record<string, Gif[]>>(loadFromLocalStorage())

saveToLocalStorage = effect(() => {
  localStorage.setItem(GIF_KEY, JSON.stringify(this.searchHistory()))
})
```

- **`GIF_KEY`** es el nombre con el que se guarda en `localStorage`. Va en una
  constante fuera de la clase para escribirlo una sola vez: leer y guardar
  usan la misma clave.
- **Al arrancar**, la señal toma como valor inicial lo que haya guardado (o
  `{}` si no hay nada).
- **`effect`** es un bloque que se ejecuta cada vez que cambia una señal que lee
  dentro. Aquí lee `searchHistory()`, así que se vuelve a guardar con cada
  búsqueda nueva.
- Un `effect` es para **efectos secundarios** (guardar, registrar, llamar a
  algo externo), no para calcular valores: para eso está `computed`.

### Errores comunes

- **Olvidar los corchetes en la clave:** `{ query: gifs }` guarda todo bajo la
  palabra "query" y cada búsqueda pisa a la anterior.
- **Mutar el objeto del historial** en vez de crear uno nuevo: la señal no
  avisa y el menú no se actualiza.
- **Poner `MenuOption` en el servicio:** mezcla datos con presentación. El
  mapeo a opciones de menú va en el componente.
- **Un `track` inestable:** si se usa el objeto entero (`track option`), Angular
  redibuja todas las entradas en cada búsqueda. Un identificador estable como
  `option.route` evita eso.
- **Leer el parámetro de la ruta una sola vez:** al cambiar de `cats` a `dogs`
  la pantalla se queda con el valor viejo.
- **`JSON.parse` sin cuidado:** si el valor guardado está corrupto, lanza un
  error al arrancar. Conviene envolverlo en un `try/catch` con `{}` como
  respaldo.
- **Guardar demasiado en `localStorage`:** tiene un límite de tamaño (unos
  megabytes). Aquí sólo se guardan `id`, `url` y `title` de cada GIF, pero con
  muchos resultados puede crecer.
- **Rutas que pierden un `/`:** si una búsqueda lleva una barra, la ruta la
  interpreta como otro segmento. Pasar el parámetro como argumento separado
  (`['history', key]`) lo codifica correctamente.

### Resumen

Una búsqueda guardada es una entrada en una única señal, `searchHistory`, que
sólo escribe el servicio. De ahí se derivan tres cosas: las opciones del menú
(`computed` y un mapper, en el componente), la página de historial (ruta con
parámetro `:query` leída con `toSignal`) y la persistencia (`effect` hacia
`localStorage`). Los corchetes en `[query.toLowerCase()]` son lo que hace que
cada búsqueda tenga su propia clave.

### Preguntas de entrevista

#### 1. ¿Qué diferencia hay entre `{ query: gifs }` y `{ [query]: gifs }`?

**Respuesta:**

En el primero, la clave es la palabra literal `query`; en el segundo, los
corchetes (*computed property name*) hacen que la clave sea el **valor** de la
variable. Si `query` vale `"cats"`, el primero produce `{ query: [...] }` y el
segundo `{ cats: [...] }`. Para un historial con una entrada por búsqueda se
necesita el segundo.

#### 2. ¿Por qué el historial se actualiza con `update` y un objeto nuevo?

**Respuesta:**

Porque una señal sólo avisa cuando se le asigna un valor **distinto**.
Modificar el objeto existente deja la misma referencia y nadie se entera.
`update` recibe el valor actual y devuelve uno nuevo (`{ ...history, ... }`),
con lo que se conservan las búsquedas anteriores y el cambio se propaga.

#### 3. ¿Dónde conviene convertir el historial en opciones de menú?

**Respuesta:**

En el componente del menú, con un `computed` y un mapper. El servicio guarda
datos (`Record<string, Gif[]>`); `MenuOption` es un concepto de la vista
(iconos, etiquetas, rutas). Si el servicio lo conociera, cambiaría cada vez que
cambie el diseño del menú. Al derivarlo con `computed`, además, siempre queda
sincronizado con el historial.

#### 4. ¿Por qué el parámetro de la ruta se lee como `Observable` y no una vez?

**Respuesta:**

Porque al navegar entre rutas que usan el mismo componente (de `history/cats` a
`history/dogs`) Angular reutiliza la instancia. Un valor leído una vez quedaría
desactualizado. `ActivatedRoute.params` emite cada vez que el parámetro cambia,
y `toSignal` lo convierte en una señal que se mantiene al día.

#### 5. ¿Cuál es la diferencia entre `computed` y `effect`?

**Respuesta:**

`computed` **calcula un valor** a partir de otras señales y se usa para leerlo:
no debería tener efectos secundarios. `effect` **ejecuta una acción** cada vez
que cambia una señal que lee (guardar en `localStorage`, registrar, llamar a
algo externo) y no devuelve un valor. Si necesitas un dato derivado, usa
`computed`; si necesitas "hacer algo cuando cambie", `effect`.

<!-- /study-guide:section:gifs-g11-historial -->

---

<!-- study-guide:section:gifs-g12-masonry -->
## Módulo G12: Galería masonry con una cuadrícula y grupos

**Las imágenes de tamaños distintos no caben en filas del mismo alto.** Este
módulo las apila en columnas con un `computed` y dos `@for` anidados, y dice
dónde se queda corto el truco.

Este módulo está escrito como **instructivo**: al final hay una lista de pasos
para llevar la misma galería a otro proyecto de Angular.

### El problema que resuelve

Una cuadrícula normal (como la del
[Módulo G6](03-gifs-app#módulo-g6-lista-de-gifs-con-inputrequired-y-signal))
reparte las imágenes en filas del mismo alto. Cuando las imágenes tienen
tamaños distintos, quedan huecos o hay que recortarlas. Un diseño **masonry**
(como un muro de ladrillos o el tablero de Pinterest) apila las imágenes en
columnas, cada una con su propio alto, y se ve más compacto.

```text
Cuadrícula normal            Masonry
┌────┐ ┌────┐ ┌────┐        ┌────┐ ┌────┐ ┌────┐
│ 1  │ │ 2  │ │ 3  │        │ 1  │ │ 2  │ │ 3  │
└────┘ └────┘ └────┘        │    │ └────┘ └────┘
┌────┐ ┌────┐ ┌────┐        └────┘ ┌────┐ ┌────┐
│ 4  │ │ 5  │ │ 6  │        ┌────┐ │ 5  │ │ 6  │
└────┘ └────┘ └────┘        │ 4  │ └────┘ └────┘
                             └────┘
```

### La idea que se usa aquí

En vez de una lista plana de GIFs, se trabaja con una **lista de grupos**, y
cada grupo es una columna pequeña de tres imágenes apiladas:

```text
Lista plana:      [g1, g2, g3, g4, g5, g6, g7, g8, g9, ...]

Lista de grupos:  [ [g1, g2, g3],  [g4, g5, g6],  [g7, g8, g9], ... ]
                     └ grupo 1       └ grupo 2       └ grupo 3
```

Una cuadrícula de 2 o 4 columnas coloca esos grupos uno al lado del otro, y
dentro de cada grupo las imágenes van una debajo de la otra. Es el mismo
esquema de los ejemplos de la
[galería masonry de Flowbite](https://flowbite.com/docs/components/gallery/):
una cuadrícula externa con columnas, y dentro de cada columna otra cuadrícula
con las imágenes.

### Paso 1: agrupar los datos con un `computed`

En el servicio, junto a la señal con la lista plana, se agrega un `computed`
que la parte en grupos de tres:

```ts
// gifs.service.ts
trendingGifs = signal<Gif[]>([])

trendingGifsGroup = computed<Gif[][]>(() => {
  const groups = []

  for (let i = 0; i < this.trendingGifs().length; i += 3) {
    groups.push(this.trendingGifs().slice(i, i + 3))
  }
  return groups
})
```

Cómo funciona:

1. El bucle avanza de **3 en 3** (`i += 3`).
2. `slice(i, i + 3)` toma un trozo de tres elementos desde la posición `i`.
3. Cada trozo se guarda en `groups`. Con 7 GIFs salen 3 grupos: dos de tres y
   uno de uno.

Se usa un `computed` y no una lista guardada aparte porque los grupos
**dependen** de la lista plana: cuando llegan GIFs nuevos, los grupos se
recalculan solos (es el caso de uso del `computed`: derivar un valor de otra
señal, como se vio en el
[Módulo G9](03-gifs-app#módulo-g9-del-servicio-a-la-pantalla-con-signals)).

### Paso 2: la plantilla con dos `@for` anidados

```html
<div class="grid grid-cols-2 md:grid-cols-4 gap-4 py-3.5">

  @for (group of gifService.trendingGifsGroup(); track $index) {
    <div class="grid gap-4">
      @for (gif of group; track gif.id) {
        <div>
          <img class="h-full w-full rounded-base object-cover"
               [src]="gif.url" [alt]="gif.title" [title]="gif.title">
        </div>
      }
    </div>
  }

</div>
```

(Es la plantilla de esta etapa. El
[Módulo G13](#módulo-g13-scroll-infinito-con-paginación-por-offset), el
siguiente, agrega a este mismo `div` la altura fija, `overflow-y-scroll` y el
evento `(scroll)`; en el repositorio ya está así.)

Se lee de fuera hacia dentro:

| Nivel | Qué es | Qué hace |
| ----- | ------ | -------- |
| `div.grid.grid-cols-2.md:grid-cols-4` | Contenedor externo | Reparte los **grupos** en 2 columnas (4 desde pantallas medianas) |
| Primer `@for` | Uno por grupo | Crea un `div` por cada grupo |
| `div.grid.gap-4` | El grupo | Apila sus imágenes una debajo de otra, con separación |
| Segundo `@for` | Uno por GIF | Dibuja cada imagen del grupo |

### Paso 3: las clases de Tailwind

| Clase | Para qué |
| ----- | -------- |
| `grid` | Activa el modo cuadrícula |
| `grid-cols-2` | Dos columnas por defecto (móvil) |
| `md:grid-cols-4` | Cuatro columnas desde el ancho `md` en adelante |
| `gap-4` | Separación entre elementos |
| `py-3.5` | Margen vertical dentro del contenedor |
| `h-full w-full` | La imagen ocupa todo el ancho de su columna |
| `object-cover` | La imagen se recorta para llenar su caja sin deformarse |
| `rounded-base` | Bordes redondeados |

Tailwind parte del móvil, como en el
[Módulo G6](#módulo-g6-lista-de-gifs-con-inputrequired-y-signal): `grid-cols-2` vale
para todo y `md:` lo cambia desde ese ancho hacia arriba.

### Paso 4: el `track` de cada nivel

- En el `@for` de **grupos** se usa `track $index`: un grupo no tiene
  identificador propio, y su posición alcanza.
- En el `@for` de **imágenes** se usa `track gif.id`: cada GIF sí tiene un id
  (por qué importa, en el [Módulo G9](#módulo-g9-del-servicio-a-la-pantalla-con-signals)).

### Paso 5 (opcional): el tooltip

`[title]="gif.title"` hace que el navegador muestre el nombre del GIF al dejar
el cursor encima. `[alt]` usa el mismo texto para lectores de pantalla y para
cuando la imagen no carga.

### Instructivo: llevarlo a otro proyecto

1. Ten una **señal con la lista plana** de elementos (`signal<Item[]>([])`).
2. Agrega un **`computed`** que la parta en grupos con el bucle de
   `slice(i, i + N)`. `N` es cuántos elementos caben apilados en cada columna.
3. En la plantilla, un **contenedor `grid`** con `grid-cols-2 md:grid-cols-4`
   (o las columnas que quieras).
4. Dentro, un `@for` por **grupo**, y en cada grupo un `div.grid.gap-4` con un
   `@for` por **elemento**.
5. En las imágenes, `h-full w-full object-cover` y un `[alt]` real.
6. Para la lista plana, cualquier fuente sirve: una API, un archivo local, un
   servicio. El `computed` no sabe de dónde vienen.

### Una limitación que conviene conocer

Este masonry se arma por **filas de grupos**: la cuadrícula externa alinea los
grupos de una misma fila por arriba, y la siguiente fila empieza debajo del
grupo **más alto** de la anterior. Si los grupos de una fila tienen alturas
muy distintas, quedan huecos debajo de los más cortos. Es un masonry
aproximado, suficiente para una galería.

Si necesitas un masonry real, hay dos caminos:

- **Columnas CSS:** en el contenedor, `columns-2 md:columns-4` y en cada imagen
  `break-inside-avoid`. El navegador las reparte en columnas sin huecos, sin
  `computed` ni `@for` anidado. El orden de lectura baja por cada columna en vez
  de ir por filas.
- **Repartir en columnas a mano:** agrupar los elementos en N columnas
  (el elemento 0 a la columna 0, el 1 a la 1, y así), de modo que cada columna
  sea una lista independiente.

### Errores comunes

- **Olvidar que `computed` es una señal:** en la plantilla se lee con
  paréntesis, `gifService.trendingGifsGroup()`.
- **Agrupar dentro de la plantilla:** hacer el cálculo en el HTML (con una
  función llamada desde ahí) lo repite en cada ciclo de revisión. Va en el
  `computed`.
- **Mutar la lista plana** con `push`: la señal no avisa y los grupos no se
  recalculan (ver el [Módulo G9](#módulo-g9-del-servicio-a-la-pantalla-con-signals)).
- **No ponerle altura ni scroll al contenedor** cuando se quiere scroll
  infinito: ver el
  [Módulo G13](03-gifs-app#módulo-g13-scroll-infinito-con-paginación-por-offset).

### Resumen

Para hacer un masonry con una cuadrícula, se parte la lista plana en grupos con
un `computed`, y la plantilla usa dos `@for` anidados: uno por grupo (una
columna) y otro por imagen. La cuadrícula externa decide cuántas columnas hay,
y Tailwind lo adapta al ancho de pantalla. Es aproximado: para un masonry sin
huecos conviene `columns-*` de CSS.

### Preguntas de entrevista

#### 1. ¿Por qué se agrupan los datos con un `computed` y no en la plantilla?

**Respuesta:**

Porque el agrupamiento es un valor **derivado** de la lista plana. Con un
`computed` se calcula una vez y se recalcula sólo cuando esa lista cambia; si se
hiciera en la plantilla con una función, se repetiría en cada revisión de la
vista. Además, el servicio queda con la lógica de datos y la plantilla sólo
dibuja.

#### 2. ¿Por qué un `@for` anidado y no una sola cuadrícula plana?

**Respuesta:**

Porque cada grupo funciona como una columna que apila sus imágenes. Con una
sola cuadrícula plana, cada imagen sería una celda y se alinearían en filas del
mismo alto, que es justo lo que el masonry quiere evitar. El segundo `@for` es
lo que permite que cada columna tenga su propio alto.

#### 3. ¿Qué limitación tiene este enfoque frente a un masonry real?

**Respuesta:**

Los grupos de una misma fila se alinean por arriba, y la fila siguiente
empieza debajo del grupo más alto. Si las alturas son muy distintas, quedan
huecos. Un masonry real reparte cada elemento en la columna más corta, o usa
columnas CSS (`columns-*`), que el navegador equilibra solo.

<!-- /study-guide:section:gifs-g12-masonry -->

---

<!-- study-guide:section:gifs-g13-scroll-infinito -->
## Módulo G13: Scroll infinito con paginación por offset

**Una lista que crece sola mientras bajas son tres piezas coordinadas, no un
truco de scroll.** Este módulo las arma una por una: pedir por páginas,
detectar el final y recordar la posición al volver.

Este módulo está escrito como **instructivo**: al final hay una lista de pasos
para llevarlo a otro proyecto de Angular. Se apoya en el
[Módulo G12](03-gifs-app#módulo-g12-galería-masonry-con-una-cuadrícula-y-grupos),
pero funciona con cualquier lista.

### El problema que resuelve

La API devuelve los GIFs de tendencia por **páginas** (aquí, 20 cada vez). Hay
dos formas de mostrar más: un botón "Cargar más", o que la lista **siga
creciendo sola** cuando el usuario baja y se acerca al final. Eso es el scroll
infinito.

### Las tres piezas

```text
1. Paginación       El servicio sabe pedir "20 más, a partir de la posición N"
2. Detección        El componente avisa cuando el usuario está cerca del final
3. Anexar y cuidar  El servicio AGREGA los nuevos y evita pedidos repetidos
```

### Pieza 1: pedir por páginas con `offset`

Giphy (como muchas APIs) acepta dos parámetros: `limit` (cuántos) y `offset`
(desde cuál). Con ellos, "la página 3" es `offset = 3 × 20`:

```text
Página 0 → offset 0   (GIFs 0 a 19)
Página 1 → offset 20  (GIFs 20 a 39)
Página 2 → offset 40  (GIFs 40 a 59)
```

En el servicio:

```ts
const PAGE_SIZE = 20

private params: GifParams = { limit: PAGE_SIZE.toString() }
private trendingPage = signal<number>(0)
```

- `PAGE_SIZE` es una constante: así el tamaño de la página y el cálculo del
  `offset` usan el mismo número.
- `trendingPage` es la página que **toca pedir**. Empieza en 0.

### Pieza 2: anexar y evitar pedidos repetidos

```ts
loadTrendingGifs(): void {
  // 1) Si ya hay un pedido en camino, no se hace otro.
  if (this.trendingGifsLoading()) return
  this.trendingGifsLoading.set(true)

  this.http.get<GiphyResponse>(`${this.apiUrl}/gifs/trending`, {
    // 2) El offset sale de la página actual.
    params: { ...this.params, offset: this.trendingPage() * PAGE_SIZE },
  }).subscribe({
    next: (response) => {
      const gifs = GifMapper.mapGiphyItemsToArray(response.data)

      // 3) Se AGREGAN a los que ya había (no se reemplazan).
      this.trendingGifs.update((currentGifs) => [...currentGifs, ...gifs])
      this.trendingGifsLoading.set(false)

      // 4) Sólo al terminar bien se avanza a la página siguiente.
      this.trendingPage.update((currentPage) => currentPage + 1)
    },
    error: (error) => this.handleError(error, this.trendingGifsLoading),
  })
}
```

Los cuatro números del código:

1. **La guarda** `if (loading) return`: mientras el scroll dispara muchos
   eventos por segundo, sólo el primero hace el pedido.
2. **El `offset`** se calcula a partir de la página.
3. **`update` con spread** (`[...currentGifs, ...gifs]`) crea un arreglo nuevo
   con los anteriores más los nuevos. Si se usara `set(gifs)`, cada página
   reemplazaría a la anterior.
4. **La página avanza sólo en éxito.** Si el pedido falla, la próxima vez se
   vuelve a intentar la **misma** página y no se salta ninguna.

#### Por qué `trendingGifsLoading` empieza en `false`

Antes empezaba en `true` porque el servicio cargaba una sola vez al crearse.
Ahora la guarda `if (loading) return` lo usa como **candado**: si empezara en
`true`, la primera llamada del constructor ya saldría sin pedir nada. Empieza
en `false`, y cada pedido lo cierra al empezar y lo abre al terminar.

### Pieza 3: el contenedor con scroll

El scroll infinito necesita un elemento que **tenga su propio scroll**: con
altura fija y `overflow-y-scroll`.

```html
<div
  class="h-screen overflow-y-scroll grid grid-cols-2 md:grid-cols-4 gap-4 py-3.5"
  (scroll)="onScroll()" #groupDiv>
  ...
</div>
```

| Parte | Para qué |
| ----- | -------- |
| `h-screen` | Altura fija (la de la pantalla). Sin ella el div crece con el contenido y nunca hace scroll |
| `overflow-y-scroll` | Activa el scroll vertical dentro del div |
| `(scroll)="onScroll()"` | Llama al método cada vez que el usuario hace scroll |
| `#groupDiv` | Nombre para poder pedir este elemento desde el componente |

### Pieza 4: detectar que se llegó (casi) al final

```ts
scrollDivRef = viewChild<ElementRef<HTMLDivElement>>('groupDiv')

onScroll() {
  const scrollDiv = this.scrollDivRef()?.nativeElement
  if (!scrollDiv) return

  const scrollTop = scrollDiv.scrollTop
  const scrollHeight = scrollDiv.scrollHeight
  const clientHeight = scrollDiv.clientHeight
  const margin = 300

  const isAtBottom = scrollTop + clientHeight >= scrollHeight - margin

  if (isAtBottom) {
    this.gifService.loadTrendingGifs()
  }
}
```

Tres medidas del elemento:

```text
┌──────────────────────┐ ─┐
│ parte ya recorrida   │  │ scrollTop      cuánto se ha bajado
├──────────────────────┤ ─┘
│ ┌──────────────────┐ │
│ │ parte VISIBLE    │ │    clientHeight   lo que se ve en pantalla
│ └──────────────────┘ │
│ parte por recorrer   │
└──────────────────────┘    scrollHeight   alto TOTAL del contenido
```

La condición `scrollTop + clientHeight >= scrollHeight - margin` dice: "lo que
ya bajé más lo que veo llega hasta el final, menos un margen". El **margen** (300
px) hace que el pedido salga **antes** de tocar el fondo, para que el usuario
casi nunca vea el final de la lista.

Dos detalles:

- `viewChild()` devuelve una **señal**: se lee con paréntesis
  (`this.scrollDivRef()`), y es `undefined` hasta que la vista está dibujada.
  Por eso el `if (!scrollDiv) return`.
- Se tipa como `ElementRef<HTMLDivElement>` para que el editor sugiera
  `scrollTop`, `scrollHeight` y `clientHeight`.
- El método **no recibe `$event`**: no hace falta, porque el elemento se obtiene
  con `viewChild` y de él se leen las tres medidas. Un parámetro que no se usa
  sólo estorba.

### Pieza 5: recordar la posición al volver

Si el usuario sale de *Trending* (por ejemplo, a *Search*) y vuelve, Angular
**destruye y vuelve a crear** el componente: el scroll se pierde y la lista
parece empezar de cero, aunque los datos sigan en el servicio.

Ojo con la diferencia respecto al
[Módulo G11](#módulo-g11-historial-de-búsquedas-menú-ruta-y-persistencia): ahí
la ruta era la misma (`history/:query`) y sólo cambiaba el parámetro, por eso
Angular reutilizaba el componente. Aquí se cambia a otra ruta (`search`), y la
página de *Trending* se destruye del todo.

La solución es guardar la posición en un servicio, que **no** se destruye:

```ts
// scroll-state.service.ts
@Injectable({ providedIn: 'root' })
export class ScrollStateService {
  trendingScrollState = signal<number>(0)
}
```

```ts
// trending-page.component.ts
scrollStateService = inject(ScrollStateService)

onScroll() {
  ...
  // Guardar la posición en cada scroll.
  this.scrollStateService.trendingScrollState.set(scrollTop)
  ...
}

ngAfterViewInit(): void {
  // Restaurarla cuando la vista ya existe.
  const scrollDiv = this.scrollDivRef()?.nativeElement
  if (!scrollDiv) return
  scrollDiv.scrollTop = this.scrollStateService.trendingScrollState()
}
```

- **Por qué en un servicio:** el componente se destruye al navegar, pero un
  servicio `providedIn: 'root'` vive mientras viva la aplicación.
- **Por qué `ngAfterViewInit`:** el `div` con scroll sólo existe cuando la vista
  ya se dibujó. En el constructor o en `ngOnInit` todavía no está.
- **Por qué funciona la restauración:** los GIFs ya cargados siguen en
  `trendingGifs` (también vive en el servicio), así que el contenido está
  completo cuando se asigna `scrollTop`.

### El flujo completo

```text
usuario baja ──► (scroll) ──► onScroll()
                                 │
                 guarda scrollTop en ScrollStateService
                                 │
              ¿scrollTop + clientHeight >= scrollHeight - 300?
                      │ no               │ sí
                      ▼                  ▼
                   (nada)       gifService.loadTrendingGifs()
                                         │
                       ¿ya hay un pedido? ── sí ──► return
                                         │ no
                              loading = true
                              GET trending?offset = página × 20
                                         │
                              llegan 20 GIFs más
                                         │
                       trendingGifs.update([...anteriores, ...nuevos])
                       página + 1, loading = false
                                         │
                       computed (grupos) se recalcula ──► la lista crece
```

### Instructivo: llevarlo a otro proyecto

**En el servicio**

1. Una constante `PAGE_SIZE` y una señal `page = signal(0)`.
2. Una señal con la lista (`items`) y otra con el candado (`loading`, en `false`).
3. Un método `loadMore()` que:
   1. sale si `loading()` es `true`;
   2. pone `loading` en `true`;
   3. pide con `limit: PAGE_SIZE` y `offset: page() * PAGE_SIZE`;
   4. en éxito: `items.update(c => [...c, ...nuevos])`, `page` + 1 y
      `loading` en `false`;
   5. en error: `loading` en `false` (sin avanzar la página).
4. Llamar a `loadMore()` una vez al inicio (en el constructor).

**En el componente**

5. Un contenedor con **altura fija y `overflow-y-scroll`**, con
   `(scroll)="onScroll()"` y una variable de referencia (`#miDiv`).
6. `viewChild<ElementRef<HTMLDivElement>>('miDiv')` y, en `onScroll`, la
   condición `scrollTop + clientHeight >= scrollHeight - margin` para llamar a
   `loadMore()`.

**Para recordar la posición (opcional)**

7. Un servicio con una señal numérica; guardar `scrollTop` en cada scroll y
   restaurarlo en `ngAfterViewInit`.

### Qué mejorar después

- **Detectar el final de verdad.** La respuesta trae
  `pagination.total_count` (el total de resultados). Si la lista ya alcanzó ese
  número, no hay más que pedir: conviene dejar de llamar y, quizá, mostrar un
  mensaje.
- **Un indicador de carga** visible al final de la lista, usando
  `trendingGifsLoading()`.
- **`IntersectionObserver`** en vez del evento `scroll`: en lugar de calcular
  medidas en cada scroll, se observa un elemento "centinela" al final de la
  lista y el navegador avisa cuando entra en pantalla. Es menos código en el
  componente y no dispara tantos eventos.
- **Reiniciar** la página y la lista si cambian los filtros o la búsqueda.

### Errores comunes

- **Contenedor sin altura:** si el `div` no tiene altura fija, crece con su
  contenido, no hay scroll interno y el evento `scroll` nunca ocurre.
- **Olvidar la guarda de `loading`:** el evento `scroll` se dispara muchas
  veces por segundo y se lanzarían decenas de pedidos de la misma página.
- **Reemplazar en vez de anexar:** con `set(gifs)` cada página borra la
  anterior. Hay que usar `update` con el spread.
- **Avanzar la página antes de tiempo:** si se incrementa antes de la respuesta
  y el pedido falla, se salta una página.
- **Leer `viewChild` sin paréntesis:** `this.scrollDivRef.nativeElement` es un
  error de tipos; es `this.scrollDivRef()?.nativeElement`.
- **Restaurar el scroll en el constructor:** el elemento aún no existe. Va en
  `ngAfterViewInit`.
- **Guardar el estado dentro del componente:** se pierde al navegar. Debe vivir
  en un servicio.
- **Un margen de 0:** el usuario llega al fondo, ve el final y recién entonces
  empieza a cargar. Un margen de varios cientos de píxeles lo evita.

### Resumen

El scroll infinito son tres cosas coordinadas: un servicio que pide por páginas
con `limit` y `offset` y **agrega** los resultados con una guarda contra pedidos
repetidos; un contenedor con scroll propio cuyo evento calcula si el usuario
está cerca del final; y, para volver donde se estaba, un servicio que guarda la
posición y la restaura en `ngAfterViewInit`.

### Preguntas de entrevista

#### 1. ¿Qué es el `offset` y cómo se calcula la página siguiente?

**Respuesta:**

Es la posición desde la que la API empieza a devolver resultados. Con un
`limit` fijo (20), la página `n` se pide con `offset = n × 20`. El servicio
guarda el número de página y lo incrementa sólo cuando una respuesta llega bien.

#### 2. ¿Por qué hace falta la guarda `if (loading) return`?

**Respuesta:**

Porque el evento `scroll` se dispara muchas veces por segundo y, mientras el
usuario esté cerca del final, la condición se cumple en todas. Sin la guarda se
lanzarían varios pedidos de la misma página a la vez y se duplicarían los
resultados. La señal `loading` actúa como candado.

#### 3. ¿Por qué se agrega con `update` y un spread y no con `set`?

**Respuesta:**

`set(gifs)` reemplazaría la lista por los 20 nuevos y se perderían los
anteriores. `update((current) => [...current, ...gifs])` crea un arreglo nuevo
con los anteriores más los nuevos; además, al ser un arreglo nuevo, la señal
avisa del cambio a quien la lee.

#### 4. ¿Qué miden `scrollTop`, `clientHeight` y `scrollHeight`?

**Respuesta:**

`scrollTop` es cuántos píxeles se ha bajado; `clientHeight` es el alto de la
parte visible; `scrollHeight` es el alto total del contenido. Se llegó al final
cuando `scrollTop + clientHeight` iguala (o supera) a `scrollHeight`. Para
anticiparse se resta un margen.

#### 5. ¿Por qué la posición del scroll se guarda en un servicio?

**Respuesta:**

Porque al navegar a otra ruta Angular destruye el componente y al volver crea
uno nuevo, con su estado vacío. Un servicio `providedIn: 'root'` vive mientras
viva la aplicación, así que conserva la posición y se puede restaurar cuando
la vista nueva está lista.

#### 6. ¿Por qué se restaura el scroll en `ngAfterViewInit` y no en el constructor?

**Respuesta:**

Porque el elemento con scroll sólo existe cuando la vista ya se dibujó. En el
constructor, `viewChild` todavía es `undefined`. `ngAfterViewInit` se ejecuta
una vez que la plantilla está en el DOM y el elemento ya se puede usar.

#### 7. ¿Qué ventaja tiene `IntersectionObserver` frente al evento `scroll`?

**Respuesta:**

Con `scroll` se ejecuta código y se leen medidas del DOM en cada movimiento. Con
`IntersectionObserver` se observa un elemento al final de la lista y el
navegador avisa una sola vez cuando entra en pantalla, sin cálculos continuos.
Es más eficiente y suele requerir menos código.

<!-- /study-guide:section:gifs-g13-scroll-infinito -->

---

<!-- study-guide:section:gifs-g14-debug-vscode -->
## Módulo G14: Depurar con VS Code

**Un breakpoint no detiene nada hasta que VS Code está conectado al
navegador.** Este módulo explica esa conexión, el `launch.json` que la hace
posible y cómo ver el valor de una señal mientras la app está parada.

### El problema que resuelve

Para entender por qué un valor no es el esperado, `console.log` sirve pero
obliga a editar el código, guardar y volver a mirar. Un **breakpoint** (punto
de interrupción) hace algo mejor: **detiene** la aplicación justo en esa línea
y te deja ver el valor de todas las variables en ese instante.

Hay un detalle que confunde a casi todos: poner el punto rojo **no basta**. Con
sólo `npm start`, el navegador corre la app y VS Code ni se entera. Para que
pare, VS Code tiene que estar **conectado al navegador**, y eso lo hace un
archivo llamado `launch.json`.

### Las piezas

```text
VS Code ──(launch.json)──► abre Chrome en http://localhost:4200
   │                              │
   │  breakpoint en                │  el navegador corre el JavaScript
   │  trending-page.component.ts   │  y avisa a VS Code al pasar por la línea
   ▼                              ▼
 se detiene y muestra las variables
```

Para unir los dos mundos se usan los *source maps*: archivos que dicen "esta
línea del JavaScript compilado viene de esta línea de tu TypeScript".

### El `launch.json` según la carpeta que abras

Depende de qué carpeta tengas abierta en VS Code:

| Carpeta abierta | Qué `launch.json` se usa | Qué hay que hacer |
| --------------- | ------------------------ | ----------------- |
| `03-gifs-app/` | El de `03-gifs-app/.vscode/`, que Angular CLI ya generó | Nada: la configuración `ng serve` arranca el servidor sola |
| La **raíz** del repositorio | El de `<raíz>/.vscode/` | Crearlo y apuntar `webRoot` a la carpeta del proyecto |

`.vscode/` está ignorado por git en todo el repositorio, así que cada
`launch.json` es **local** de tu computadora: hay que crearlo en cada una.

#### Configuración para la raíz del repositorio

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "chrome",
      "request": "launch",
      "name": "Launch Chrome against localhost",
      "url": "http://localhost:4200",
      "webRoot": "${workspaceFolder}/03-gifs-app"
    }
  ]
}
```

| Campo | Para qué |
| ----- | -------- |
| `type: "chrome"` | Usa el depurador de Chrome (para Edge, `msedge`) |
| `request: "launch"` | VS Code **abre** el navegador (con `attach` se conectaría a uno ya abierto) |
| `url` | La dirección de la app, la del servidor de desarrollo |
| `webRoot` | La carpeta donde están los archivos fuente tal como los ve el navegador |

#### Por qué `webRoot` es lo que casi siempre falla

Los *source maps* de Angular nombran los archivos como `src/app/app.ts`:
**relativos al proyecto**. VS Code los busca dentro de `webRoot`:

```text
webRoot = la raíz del repo   →  busca  <raíz>\src\app\...             no existe
webRoot = 03-gifs-app        →  busca  <raíz>\03-gifs-app\src\app\... existe
```

Si no encuentra el archivo, el breakpoint no se "enlaza": queda **gris** (o con
un triángulo) y nunca para. Esto es lo que pasa cuando abres la raíz de un
repositorio con varios proyectos y dejas `webRoot` como `${workspaceFolder}`.

### Paso a paso

1. Abre la carpeta correcta (o crea el `launch.json` de arriba si abres la raíz).
2. Si abriste la raíz, levanta el servidor: en `03-gifs-app`, `npm start`
   (necesita el `.env` con `GIPHY_API_KEY`, porque el proxy de desarrollo la lee
   al arrancar; ver el [Módulo G15](#módulo-g15-la-clave-de-giphy-detrás-de-un-proxy),
   el siguiente).
3. Abre **Run and Debug** (`Ctrl+Shift+D`), elige la configuración y pulsa `F5`.
   Se abre una ventana nueva de Chrome con la app.
4. Pon un breakpoint: clic en el margen junto al número de línea, o `F9`.
5. Haz lo que ejecuta esa línea (por ejemplo, hacer scroll en la galería, para
   `onScroll()`). VS Code se detiene.
6. Mira los valores y avanza con los controles.

### Controles y paneles

| Tecla | Acción | Qué hace |
| ----- | ------ | -------- |
| `F5` | Continue | Sigue hasta el próximo breakpoint |
| `F10` | Step over | Ejecuta la línea y pasa a la siguiente, sin entrar en las funciones que llame |
| `F11` | Step into | Entra a la función que se llama en esa línea |
| `Shift+F11` | Step out | Termina la función actual y sale a quien la llamó |

| Panel | Para qué sirve |
| ----- | -------------- |
| **Variables** | Los valores locales en el punto donde paró |
| **Watch** | Expresiones que tú escribes y se reevalúan en cada parada |
| **Call Stack** | La cadena de llamadas que llegó hasta aquí |
| **Breakpoints** | La lista de todos (también para desactivarlos o borrarlos) |

### Depurar signals

Una señal es una **función**, así que en el panel *Variables* la verás como
`[Function]` y no como su valor. Para verlo, agrega al panel **Watch** la
**llamada**:

```text
this.gifService.trendingGifs()
this.gifService.trendingGifsGroup().length
this.scrollDivRef()?.nativeElement.scrollTop
```

Leer una señal desde *Watch* es inofensivo (no la cambia). Evita en cambio
escribir ahí métodos como `loadTrendingGifs()`: se ejecutarían de verdad y
pedirían datos a la API.

### Cómo se ve cada estado del breakpoint

| Se ve | Significa |
| ----- | --------- |
| Punto **rojo** | Enlazado y activo |
| Punto **gris o hueco** | Desactivado, o sin sesión de depuración, o `webRoot` mal puesto |
| Triángulo con aviso | VS Code no pudo asociarlo con el código compilado |

### Alternativas

- **DevTools del navegador:** `F12` → pestaña **Sources**. Sirve sin configurar
  nada, y los breakpoints se ponen ahí.
- **`debugger;`:** escrito en el código, detiene la ejecución si las
  herramientas del navegador están abiertas. Hay que quitarlo antes de subir.
- **`console.log`:** para ver valores sin detener nada. Útil, pero hay que
  acordarse de quitarlos.

### Errores comunes

- **Poner breakpoints y ejecutar sólo `npm start`:** nada se detiene, porque no
  hay una sesión de depuración.
- **`webRoot` apuntando a la raíz del repositorio** en un repositorio con varios
  proyectos: los breakpoints quedan grises.
- **Abrir una carpeta y esperar el `launch.json` de otra:** VS Code lee el de la
  carpeta que abriste.
- **Usar `preLaunchTask: "npm: start"` desde la raíz:** el `package.json` de
  la raíz no tiene script `start` (el que lo tiene es el del proyecto), y la
  tarea falla. Se levanta el servidor a mano.
- **Depurar una pestaña normal de Chrome:** la sesión de `launch` abre su propia
  ventana; los breakpoints sólo valen en esa.
- **Olvidar que el código se vuelve a compilar:** si cambias un archivo con la
  sesión abierta, el navegador recarga y el breakpoint se vuelve a enlazar solo,
  pero la ejecución parte de cero.

### Resumen

Un breakpoint sólo detiene la app cuando VS Code está conectado al navegador,
y eso lo hace el `launch.json`. Si abres la carpeta del proyecto, el que
generó Angular CLI funciona; si abres la raíz de un repositorio con varios
proyectos, hay que crearlo y poner `webRoot` en la carpeta del proyecto, porque
los *source maps* nombran los archivos de forma relativa a él. Las señales se
inspeccionan añadiendo su **llamada** al panel Watch.

### Preguntas de entrevista

#### 1. Puse un breakpoint pero no se detiene y el punto está gris. ¿Qué miras?

**Respuesta:**

Primero, que haya una **sesión de depuración** activa (F5 con una
configuración `launch` o `attach`): sin ella, el punto no se enlaza. Después,
el `webRoot` del `launch.json`: debe apuntar a la carpeta donde viven los
archivos fuente tal como los nombran los *source maps*. Con un repositorio de
varios proyectos, suele estar apuntando a la raíz en vez de a la carpeta del
proyecto.

#### 2. ¿Para qué sirven los *source maps* al depurar?

**Respuesta:**

El navegador ejecuta JavaScript compilado, no tu TypeScript. Un *source map*
es un archivo que relaciona cada línea del código compilado con su línea en el
archivo original. Gracias a él, un breakpoint puesto en el `.ts` se traduce a
la posición correcta del JavaScript y las variables se muestran con sus
nombres originales.

#### 3. ¿Cuál es la diferencia entre `F10` y `F11`?

**Respuesta:**

Ambos avanzan una línea. `F10` (*step over*) ejecuta la línea completa, aunque
llame a funciones, y pasa a la siguiente. `F11` (*step into*) entra dentro de
la función que se llama en esa línea para seguirla paso a paso. `Shift+F11`
(*step out*) termina la función actual y vuelve a quien la llamó.

#### 4. ¿Por qué una signal aparece como `[Function]` en el panel de variables?

**Respuesta:**

Porque en Angular una señal **es** una función: se lee llamándola (`miSignal()`).
El depurador muestra el objeto que ve, la función, no su resultado. Para ver el
valor hay que evaluar la llamada, añadiendo `miSignal()` al panel **Watch** o
escribiéndola en la consola de depuración.

<!-- /study-guide:section:gifs-g14-debug-vscode -->

---

<!-- study-guide:section:gifs-g15-api-key-proxy -->
## Módulo G15: La clave de Giphy detrás de un proxy

**Una clave que viaja en el JavaScript está publicada, aunque no esté en
git.** Este módulo la saca del navegador con un proxy: en desarrollo el de
`ng serve`, en producción Nginx.

### El problema que resuelve

En el curso, la clave de Giphy se sacaba de git con un `.env` y un script (el
[Módulo G5](#módulo-g5-environments-y-path-alias) lo cuenta en «Cómo se
hacía antes»), pero viajaba igual en el JavaScript de la aplicación:
cualquiera que abriera la pestaña *Network* del navegador en
`angular-gifs.reskyon.com` la veía en cada petición (`?api_key=…`). Para una clave de Giphy el daño es pequeño (alguien
podría gastar la cuota), pero la costumbre es mala: con una clave de OpenAI o
de una base de datos sería un problema de verdad.

Lo ideal sería decirle a Giphy «esta clave sólo vale desde mi dominio», como
permite Google con sus claves. Giphy no ofrece esa opción. Entonces la
protección se hace de nuestro lado.

Este módulo cuenta el cambio; el [Módulo G8](#módulo-g8-desplegar-en-coolify),
al final de esta página, muestra el despliegue ya con esta forma nueva.

### Definición simple

Un **proxy** es un intermediario: el navegador le pide los datos a nuestro
propio servidor, y nuestro servidor, que es el único que conoce la clave, se
los pide a Giphy y devuelve la respuesta. La clave nunca sale del servidor.

```text
Antes:    navegador --(api_key en la URL)--> api.giphy.com

Después:  navegador --> nuestro servidor /api/giphy/... --(+ api_key)--> api.giphy.com
```

### Cómo queda en el código

En la aplicación cambian dos cosas: la URL pasa a ser relativa y la petición
ya no lleva la clave.

```ts
// environment.ts y environment.development.ts
giphyApiUrl: '/api/giphy/v1'

// gifs.service.ts
private params: GifParams = { limit: PAGE_SIZE.toString() }
```

Una URL relativa (`/api/giphy/v1/gifs/trending`) va al mismo servidor que
sirvió la página. Quien reciba esa petición tiene que hacer de proxy, y eso
depende de dónde corre la aplicación.

### En desarrollo: el proxy del servidor de Angular

En local no hay Nginx: `ng serve` es el servidor. Angular CLI trae un proxy
para esto, que se configura con un archivo y se registra en `angular.json`:

```json
"serve": {
  "options": { "proxyConfig": "proxy.conf.mjs" }
}
```

```js
// proxy.conf.mjs
import { existsSync, readFileSync } from 'node:fs'
import { parseEnv } from 'node:util'

const env = existsSync('.env') ? parseEnv(readFileSync('.env', 'utf8')) : {}
const apiKey = process.env.GIPHY_API_KEY ?? env.GIPHY_API_KEY

if (!apiKey) {
  console.error('[proxy] GIPHY_API_KEY is missing. Copy .env.template to .env and fill it in.')
  process.exit(1)
}

export default {
  '/api/giphy': {
    target: 'https://api.giphy.com',
    changeOrigin: true,
    rewrite: (path) => {
      const url = new URL(path.replace(/^\/api\/giphy/, ''), 'https://api.giphy.com')
      url.searchParams.set('api_key', apiKey)
      return url.pathname + url.search
    },
  },
}
```

- `target`: a dónde reenviar lo que empiece por `/api/giphy`.
- `rewrite`: recibe la ruta pedida por el navegador y devuelve la que se le
  manda a Giphy: sin el prefijo `/api/giphy` y con `api_key` agregada.
- `changeOrigin`: le dice a Giphy que la petición es para `api.giphy.com` y
  no para `localhost`.

Es un archivo `.mjs` y no `.json` porque necesita código: leer `.env` y
modificar la URL. Corre en Node, dentro de `ng serve`, así que la clave se
queda ahí. Si falta, el proxy detiene el arranque con un mensaje.

### En producción: Nginx como proxy

En producción la app corre en un contenedor de Docker (una imagen que se
construye con el `Dockerfile` del proyecto; el Módulo G8 la explica) y el
servidor es Nginx, que sabe hacer de proxy. La configuración pasa a ser una
plantilla, `nginx.conf.template`, con un bloque nuevo:

```nginx
location ^~ /api/giphy/ {
    valid_referers server_names;
    if ($invalid_referer) {
        return 403;
    }

    limit_req zone=giphy burst=20 nodelay;

    set $args $args&api_key=${GIPHY_API_KEY};
    proxy_pass https://api.giphy.com/;
    proxy_set_header Host api.giphy.com;
    proxy_ssl_server_name on;
}
```

Leído de arriba abajo:

1. **`valid_referers`**: sólo acepta peticiones cuyo encabezado `Referer` sea
   una página nuestra. El navegador pone ese encabezado solo cuando la página
   hace una petición, y no deja cambiarlo. Si viene de otro sitio o sin
   `Referer`, responde 403.
2. **`limit_req`**: como máximo 5 peticiones por segundo por dirección IP
   (la zona `giphy` se define arriba del bloque `server`). Es la red de
   seguridad para quien falsifique el `Referer` con un script.
3. **`set $args`**: agrega `api_key` a los parámetros que ya traía la
   petición (`limit`, `offset`, `q`).
4. **`proxy_pass`**: reenvía a Giphy. Como la `location` termina en `/` y
   `proxy_pass` también, Nginx quita el prefijo `/api/giphy/` y manda el
   resto: `/api/giphy/v1/gifs/trending` llega como `/v1/gifs/trending`.

**De dónde sale `${GIPHY_API_KEY}`.** Nginx no lee variables de entorno, pero
la imagen oficial de Docker sí: al arrancar, toma los archivos de
`/etc/nginx/templates/`, reemplaza las variables de entorno que encuentre y
deja el resultado en `/etc/nginx/conf.d/`. Por eso el `Dockerfile` copia la
plantilla ahí y no a `conf.d/` directamente. Las variables propias de Nginx
(`$args`, `$uri`) no se tocan, porque no son variables de entorno.

En Coolify (el panel con el que el autor compila y publica cada app en su
dominio; en cualquier otro hosting es lo mismo: una variable de entorno del
contenedor) la clave se crea como variable **de ejecución** (sin marcar
*Available at Buildtime*): la usa Nginx cuando el contenedor arranca, no el
build. De hecho, el build ya no necesita ninguna clave. La receta general,
para repetirla en otro proyecto, está en el
[Módulo P5 de la página CI/CD y despliegue](ci-cd-y-despliegue#módulo-p5-proteger-las-claves-env-variables-y-proxy),
que cuenta paso a paso cómo proteger una clave con `.env`, variables de
entorno y un proxy. La misma receta aplicada a otra API está en el
[Módulo C10 de la Parte 4 (Country App)](04-country-app#módulo-c10-la-clave-de-rest-countries-detrás-de-un-proxy).

### Lo que desaparece

Con el proxy, la clave no tiene que entrar a la aplicación, así que se quitan
las piezas que la metían: el script `set-env.mjs`, el archivo generado
`secrets.ts`, los scripts `prestart`/`prebuild`/`pretest` y el prefijo
`NG_APP_`. Queda un único `.env` con `GIPHY_API_KEY`, que lee el proxy de
desarrollo. Menos piezas, y la clave en un solo lugar.

### Qué protege y qué no

| Medida                 | Protege de...                                   | No protege de...                          |
| ---------------------- | ----------------------------------------------- | ----------------------------------------- |
| Proxy                  | Que la clave se vea en el navegador o en git    | Nada: es la base de todo lo demás         |
| `valid_referers`       | Que otro sitio web use nuestro proxy desde un navegador | Un script o `curl` que falsifique el encabezado |
| `limit_req`            | Que un script gaste la cuota a toda velocidad   | Un abuso lento, repartido entre muchas IPs |

Lo importante es la primera fila. Las otras dos ponen el abuso tan caro que no
vale la pena para una API gratuita.

### Comparación con una clave secreta

Esta receta es exactamente la que necesita una clave secreta (OpenAI, Stripe,
una base de datos). La diferencia es que ahí no es una buena práctica: es
obligatoria. La prueba mental: «si esta clave aparece en Twitter mañana, ¿qué
pierdo?». Si la respuesta es «cuota», la clave es pública y el proxy es
opcional. Si es «dinero o datos», es secreta y el proxy (o un backend) es la
única opción.

### Errores comunes

- Esconder la clave de git y creer que está protegida. Si va en el JavaScript,
  está en el navegador.
- Marcar `GIPHY_API_KEY` como variable de build en Coolify. No falla, pero
  Nginx no la ve en ejecución y Giphy responde 401 a todo.
- Olvidar el `/` final en `proxy_pass https://api.giphy.com/`. Sin él, Nginx
  manda la ruta completa (`/api/giphy/v1/...`) y Giphy responde 404.
- Probar el proxy con `curl` sin `Referer` y pensar que está roto: el 403 es
  la protección funcionando.

### Resumen

La clave vive en el servidor y nunca en el navegador: la aplicación llama a
`/api/giphy`, y un proxy agrega la clave y reenvía a Giphy. En desarrollo el
proxy es `ng serve` con `proxy.conf.mjs`; en producción es Nginx con una
plantilla que la imagen rellena al arrancar. `valid_referers` y `limit_req`
hacen que abusar del proxy no valga la pena.

### Preguntas de entrevista (senior)

#### 1. Una clave de API «pública de cliente» está en `.env` y fuera de git. ¿Está protegida?

**Respuesta:**

No. Fuera de git sólo evita que quede en el historial del repositorio. Si la
aplicación la pone en una petición desde el navegador, cualquiera la ve en la
pestaña *Network*. Lo que protege de verdad es que la clave no salga del
servidor: un proxy o un backend la agrega a la petición. Para una clave que
sólo gasta cuota es una buena práctica; para una que cobra o lee datos
privados, es obligatorio.

#### 2. ¿Por qué el proxy de desarrollo y el de producción son distintos, y cómo evitas que la aplicación se entere?

**Respuesta:**

Porque el servidor es distinto: en local `ng serve` (Node) y en producción
Nginx. La aplicación no se entera porque en los dos casos llama a la misma
URL relativa (`/api/giphy/v1`), y quien sirve la página es quien hace de
proxy. Así los `environment` no cambian entre modos y el código del servicio
es uno solo. El precio es mantener dos configuraciones de proxy que tienen
que hacer lo mismo; conviene probar las dos con una misma petición.

#### 3. ¿Qué garantiza y qué no garantiza revisar el encabezado `Referer`?

**Respuesta:**

Garantiza que un navegador no pueda usar el proxy desde otra página web,
porque el navegador escribe ese encabezado solo y el JavaScript de la página
no puede cambiarlo. No garantiza nada frente a un cliente que no es un
navegador: `curl` o un script ponen el `Referer` que quieran. Por eso se
combina con un límite de peticiones por IP, que hace que el abuso sea lento y
poco rentable, y en servicios que importan, con autenticación de usuarios.
También hay que saber que algunos navegadores o extensiones de privacidad
recortan el `Referer`; con la política por defecto de los navegadores, una
petición al mismo origen lo manda completo, así que la aplicación no se ve
afectada.

#### 4. La imagen de Nginx rellena `${GIPHY_API_KEY}` en la plantilla. ¿Qué pasaría con `$args` o `$uri`, y cómo lo evita?

**Respuesta:**

Si la sustitución reemplazara cualquier `$nombre`, destruiría las variables
propias de Nginx y la configuración dejaría de funcionar. El script de
arranque de la imagen sólo sustituye las variables de entorno que existen en
el contenedor, así que `$args` y `$uri` quedan intactos salvo que alguien
defina una variable de entorno con ese nombre. Si hiciera falta, la imagen
permite acotar la sustitución a un prefijo con `NGINX_ENVSUBST_FILTER`, por
ejemplo a las variables que empiezan por `GIPHY_`.

<!-- /study-guide:section:gifs-g15-api-key-proxy -->

---

<!-- study-guide:section:gifs-g8-deploy-coolify -->
## Módulo G8: Desplegar en Coolify

**Publicar esta app es la misma receta que la de la Parte 2, con una pieza
nueva: una clave que sólo conoce el servidor.** Este módulo cuenta cómo se
publicó `03-gifs-app` en
**https://angular-gifs.reskyon.com** con Coolify: el panel que el autor tiene
instalado en su propio servidor y que, con cada push a `main`, construye la
imagen de Docker del proyecto y la publica en un dominio. No hace falta
Coolify para seguir el módulo: cualquier hosting que acepte un `Dockerfile` y
variables de entorno hace lo mismo, y lo que importa es la idea. La receta es
la misma que la de `02-bases`, y está explicada con calma en el
[Módulo A5 de la Parte 2 (Angular)](02-bases#módulo-a5-desplegar-en-coolify):
qué se publica, el `Dockerfile` en dos etapas, Nginx (el servidor web que
sirve los archivos compilados) y el DNS con Cloudflare (el servicio que apunta
el dominio al servidor y pone el certificado HTTPS). Aquí sólo va lo que
cambia en esta app.

### Lo que es igual

- Un `Dockerfile` en dos etapas: Node compila y Nginx sirve los archivos.
- La configuración de Nginx con el fallback a `index.html`, para que recargar
  una ruta como `/dashboard/trending` no dé 404.
- Un `.dockerignore` que deja fuera `node_modules`, `dist` y `.angular`.
- Un push a `main` vuelve a desplegar.

### Lo que cambia

| Tema                     | `02-bases`                 | `03-gifs-app`                         |
| ------------------------ | -------------------------- | ------------------------------------- |
| Proyecto en Coolify      | `angular-basics`           | `angular-gifs`                        |
| Dominio                  | `angular-basics.reskyon.com` | `angular-gifs.reskyon.com`          |
| Base directory           | `/02-bases`                | `/03-gifs-app`                        |
| Carpeta que se publica   | `dist/bases/browser`       | `dist/gifs-app/browser`               |
| Configuración de Nginx   | `nginx.conf`               | `nginx.conf.template`, con un proxy   |
| Claves                   | No tiene                   | Sí: la de Giphy, en el contenedor     |

La carpeta de salida lleva el nombre del proyecto de Angular
(`gifs-app` en `angular.json`), no el de la carpeta del repositorio. Si no
coincide con el `COPY` del `Dockerfile`, el build se corta en ese paso porque
no encuentra la carpeta.

### El problema nuevo: la clave

Esta app necesita la clave de Giphy, y en el
[Módulo G15](#módulo-g15-la-clave-de-giphy-detrás-de-un-proxy) viste que la
agrega Nginx, no el navegador: la clave vive sólo en el servidor. Para el
despliegue, eso se traduce en tres cosas:

1. La configuración de Nginx es una plantilla, `nginx.conf.template`, con
   `${GIPHY_API_KEY}` donde va la clave. El `Dockerfile` la copia a
   `/etc/nginx/templates/`, y la imagen la rellena al arrancar el contenedor.
2. En Coolify se crea una sola variable, `GIPHY_API_KEY`, **de ejecución**
   (sin marcar *Available at Buildtime*). El build no necesita la clave.
3. El `.dockerignore` deja fuera el `.env` de tu computadora, para que la
   clave local no entre a la imagen.

Para cambiar la clave no se toca nada del código: se edita la variable en
Coolify y se vuelve a desplegar.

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
| Variables           | `GIPHY_API_KEY`, de ejecución               |

### Cómo leer un despliegue que falla

El log de Coolify cuenta qué pasó, y casi siempre basta con mirar tres cosas:

- `Importing Reskyon/angular-ufh:main (commit sha …)`: qué commit se está
  desplegando. Si no es el último, el despliegue lo disparó otra cosa (por
  ejemplo, un cambio de variables) y el código puede ser viejo.
- Un error de TypeScript del compilador: ya llegó a compilar, y el problema
  está en el código, no en Coolify.
- `Deployment failed. Removing the new version`: queda la versión anterior
  publicada; el sitio no se cae.

Si el despliegue sale bien pero la app no carga GIFs, el problema es la
variable: sin `GIPHY_API_KEY` Nginx arranca igual y Giphy responde 401 a cada
petición de `/api/giphy`.

### Errores comunes

- Marcar `GIPHY_API_KEY` como variable de build: no falla, pero Nginx no la
  ve en ejecución y Giphy responde 401 a todo.
- Cambiar el nombre del proyecto de Angular y olvidar el `COPY` del
  `Dockerfile`: el build se corta porque no encuentra la carpeta.
- Dejar el `.env` fuera del `.dockerignore`: la imagen termina con tu clave
  local.
- Cambiar las variables en Coolify antes del `push` que las usa: se
  redespliega el código viejo con las variables nuevas y falla. No pasa nada
  (queda el contenedor anterior), pero conviene crear la variable nueva,
  hacer `push` y borrar la vieja al final.

### Resumen

Publicar `03-gifs-app` es la misma receta que `02-bases` con dos diferencias:
otra carpeta de salida y una clave que entra como variable de ejecución y
sólo conoce Nginx. El navegador nunca la ve: llama a `/api/giphy` y el
contenedor reenvía a Giphy con la clave.

### Preguntas de entrevista

#### 1. ¿Por qué la clave es una variable de ejecución y no de build?

**Respuesta:**

Porque quien la usa es Nginx cuando el contenedor ya está corriendo, no
`ng build`. Una variable de build quedaría grabada en la imagen o en el
JavaScript; una de ejecución se le entrega al contenedor al arrancar, no está
en la imagen y se puede cambiar sin reconstruir. Además, el build de una SPA
no debería necesitar claves: si las necesita, es que van a terminar en el
navegador.

#### 2. El despliegue sale en verde pero la app no muestra GIFs. ¿Qué revisas?

**Respuesta:**

La variable `GIPHY_API_KEY` en Coolify: que exista, que no esté marcada como
de build y que el valor sea el correcto. Nginx arranca igual sin ella, así que
el despliegue no falla; lo que falla es cada petición a `/api/giphy`, con un
401 de Giphy que se ve en la pestaña *Network*. Un `curl` al proxy con el
`Referer` del sitio confirma el diagnóstico en segundos.

#### 3. ¿Por qué el build falla en el `COPY` aunque `ng build` terminó bien?

**Respuesta:**

Porque la segunda etapa copia una carpeta de salida concreta
(`dist/gifs-app/browser`). Si el nombre del proyecto de Angular cambia, `ng
build` escribe en otra carpeta y el `COPY` no la encuentra: Docker corta el
build en ese paso con un "not found". Hay que mantener los dos nombres
sincronizados.

<!-- /study-guide:section:gifs-g8-deploy-coolify -->
