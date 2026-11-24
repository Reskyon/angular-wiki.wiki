# Plantilla de un proyecto nuevo

**Un proyecto de Angular se crea en un minuto y se deja igual que los demás en
una tarde, salvo que la receta esté escrita.** Esta página es esa receta, paso
a paso, para preparar un proyecto recién creado con las mismas herramientas
que usan los proyectos de `angular-ufh`, el repositorio de estudio de este
curso (una carpeta numerada por parte: `02-bases`, `03-gifs-app`…
`09-teslo-shop`). Al terminarla, el
proyecto tiene el formato del código automático (Prettier y ESLint), Tailwind
CSS con daisyUI, la clave de la API fuera del navegador (detrás de un proxy) y
un `Dockerfile` para publicarlo. Son pasos mecánicos: cada uno enlaza el módulo
de la guía que explica el porqué.

**Para quién es.** Para cualquiera que quiera un proyecto de Angular con esa
configuración, aunque no tenga nada que ver con este repositorio: los pasos
valen igual en tu proyecto. Y para el autor, cuando cree la carpeta siguiente
(`10-…`) y no quiera recordar nada de memoria. Cuando algo cambia entre los dos
casos, el paso lo separa en **«Dentro de `angular-ufh`»** y **«En tu propio
proyecto»**; si no lo separa, es igual para los dos.

**Qué necesitas antes.**

- **Node.js** en una versión que acepte Angular 22 (22.22 o 24.15 en adelante)
  y la **CLI de Angular** (`npm install -g @angular/cli`), que trae el comando
  `ng`.
- **Un proyecto recién creado con `ng new`.** Ese comando crea la carpeta con
  lo mínimo para arrancar y hace cuatro preguntas: el nombre del proyecto, el
  sistema de estilos (aquí, SCSS), si quieres renderizado en el servidor (aquí,
  no: la aplicación es una SPA, una sola página que se dibuja en el navegador)
  y qué herramientas de IA configurar. Qué significa cada pregunta y qué se
  eligió en el repositorio está, pregunta por pregunta, en el
  [Módulo A2 de la Parte 2 (Angular)](02-bases#módulo-a2-crear-un-proyecto-con-ng-new).
- **Docker Desktop**, sólo para probar en local la imagen del paso 4, y una
  cuenta en algún servicio de publicación para el paso 5. Los pasos 1 a 3 no
  piden nada más.

**Dentro de `angular-ufh`:** los proyectos se crean **en la raíz** del
repositorio, al mismo nivel que `01-typescript-intro/`; `ng new` detecta el
repositorio padre y no crea otro repositorio git dentro. La carpeta lleva
número (`05-pipes-app/`) y el proyecto de Angular no (`pipes-app`, que es lo
que figura en `angular.json` y `package.json`). **En tu propio proyecto** la
carpeta y el proyecto suelen llamarse igual: donde la página distingue los dos
nombres, usa el tuyo en los dos.

En esta página, `<nombre>` es el nombre del proyecto sin número (`pipes-app`)
y `<carpeta>` la carpeta con número (`05-pipes-app`).

**Sobre `ng-setup` y `add-proxy-env`.** Son automatizaciones locales del
autor (*skills* de Claude Code y Codex, dos asistentes de IA que trabajan desde
la terminal): **no vienen con el repositorio ni con Angular**. Si no las
tienes, sigue los pasos de esta página, que hacen lo mismo a mano. `ng-setup`
(`/ng-setup <carpeta>`) pregunta el kit de UI, el tema de daisyUI, si hay una
API con clave y el subdominio, y cubre los pasos 1 a 4 y 6.1 a 6.3; se puede
repetir sin miedo, porque lo que ya está hecho lo deja igual. Quedan a mano el
paso 5 (los paneles de publicación; imprime la lista al final) y el 6.4 (la
página de la wiki). `add-proxy-env` (`/add-proxy-env <carpeta>`) agrega sólo
el paso 3 y la parte del proxy del paso 4, para cuando la clave de la API llega
con el proyecto ya hecho. El comando completo, para el autor:

```bash
py ~/.codex/skills/ng-setup/scripts/setup.py <carpeta> --ui daisyui --theme sunset --domain angular-<nombre>
# con una API con clave, además:
#   --api-name NOMBRE_API_KEY --api-target https://api.ejemplo.com
#   --api-prefix api/<nombre> --api-path v1 --api-key-mode header   # o query
```

Los prefijos van sin la barra inicial (`api/<nombre>`): en Git Bash un
argumento que empieza por `/` se convierte en una ruta de Windows.

Al final hay tres pasos opcionales: los cursores propios
([sección 7](#7-opcional-cursores-propios)), que cambian cómo se ve el
proyecto y no cómo funciona; cómo armar una skill como `ng-setup` para tus
propias carpetas ([sección 8](#8-opcional-arma-tu-propia-skill-de-configuración));
y un script para crear la carpeta de un módulo
([sección 9](#9-opcional-un-script-para-crear-la-carpeta-de-un-módulo)).

## Lista de control

Nueve pasos, tres de ellos opcionales. La tabla dice qué deja hecho cada uno y
cuándo se puede saltar; es para marcar el avance, no para leerla de corrido.

| Paso | Qué queda hecho                                                   | Se puede saltar si...                      |
| ---- | ----------------------------------------------------------------- | ------------------------------------------ |
| 1    | Prettier y ESLint con los scripts `format` y `lint`, alias y `shared/` | Nunca                                 |
| 2    | Tailwind CSS y daisyUI con un tema elegido                        | El proyecto no lleva estilos de daisyUI    |
| 3    | La clave de la API en `.env` y un proxy en `ng serve`             | El proyecto no llama a una API con clave   |
| 4    | `Dockerfile`, Nginx y `.dockerignore`                             | El proyecto no se publica                  |
| 5    | Publicar: Coolify y el subdominio (o tu propio hosting)           | El proyecto no se publica                  |
| 6    | README y, dentro de `angular-ufh`, `AGENTS.md` y la página de la wiki | Nunca                                  |
| 7    | Cursores propios (SVG en `public/`, reglas en `src/styles/`)      | Siempre: es opcional                       |
| 8    | Tu propia skill de configuración, según tus carpetas              | Siempre: es opcional                       |
| 9    | Un script para crear la carpeta de un módulo                      | Siempre: es opcional                       |

## 1. Formato del código: Prettier y ESLint

La convención del repositorio es comillas simples y sin punto y coma. Prettier
es la herramienta que **reescribe** los archivos con ese estilo; ESLint es la
que **avisa** cuando algo no cumple (un subrayado en el editor, un error en
`npm run lint`), pero no cambia nada. La explicación completa, con el porqué
de cada opción, está en [Formato del código](formato-del-codigo); aquí, sólo
los pasos.

**1.1. Un solo `.prettierrc`.** Prettier busca su configuración subiendo
desde cada archivo y usa **la primera que encuentra**, sin mezclarla con otras.
`ng new` 22 crea un `.prettierrc` dentro del proyecto (sin `semi: false`).

- **Dentro de `angular-ufh`:** bórralo. Ya existe uno en la raíz del
  repositorio, y si el proyecto tuviera el suyo lo reemplazaría por completo.
  Compruébalo desde la carpeta del proyecto:

  ```bash
  npx prettier --find-config-path src/app/app.ts
  # ../.prettierrc
  ```

- **En tu propio proyecto:** reemplaza su contenido por este (es el de la raíz
  de `angular-ufh`; con `endOfLine: "auto"` Prettier respeta el final de línea
  que ya tiene cada archivo, lo que evita falsos errores en Windows):

  ```json
  {
    "printWidth": 100,
    "singleQuote": true,
    "semi": false,
    "endOfLine": "auto",
    "overrides": [{ "files": "*.html", "options": { "parser": "angular" } }]
  }
  ```

**1.2. Instala las herramientas** (Prettier para formatear, ESLint con el
parser de TypeScript y el plugin de estilo para la regla del punto y coma):

```bash
npm install -D prettier eslint typescript-eslint @stylistic/eslint-plugin
```

Versiones que usan los proyectos actuales, por si una nueva rompe algo:
`prettier ^3.8`, `eslint ^10`, `typescript-eslint ^8.71`,
`@stylistic/eslint-plugin ^5.10`.

**1.3. Agrega los scripts** a `package.json`, junto a `start` y `build`:

```json
"format": "prettier --write \"src/**/*.{ts,html,scss}\"",
"format:check": "prettier --check \"src/**/*.{ts,html,scss}\"",
"lint": "eslint \"src/**/*.ts\"",
"lint:fix": "eslint \"src/**/*.ts\" --fix"
```

Sólo `.ts`, `.html` y `.scss`: el `.css` de Tailwind se deja fuera a propósito
(Prettier cambiaría sus comillas y reordenaría la lista de temas).

**1.4. Crea `eslint.config.mjs`** en la carpeta del proyecto:

```js
import { defineConfig, globalIgnores } from 'eslint/config'
import stylistic from '@stylistic/eslint-plugin'
import tseslint from 'typescript-eslint'

// Only code style rules live here. Prettier formats the files; ESLint makes the "no
// semicolons" convention visible (editor underline, `npm run lint`) even if a file was
// saved without formatting.
export default defineConfig([
  globalIgnores(['dist/', '.angular/', 'node_modules/', 'coverage/']),
  {
    files: ['**/*.ts'],
    languageOptions: { parser: tseslint.parser },
    plugins: { '@stylistic': stylistic },
    rules: {
      '@stylistic/semi': ['error', 'never'],
    },
  },
])
```

**1.5. Primera pasada.** El código que genera `ng new` trae punto y coma, así
que la primera vez cambia muchos archivos. Hazlo en un commit aparte, para no
mezclarlo con cambios de verdad:

```bash
npm run format
npm run lint
```

Si formateas al guardar en VS Code, la receta está en
[Formato del código](formato-del-codigo#formatear-al-guardar-en-vs-code); es
configuración local de cada computadora.

**1.6. Sufijos de los archivos generados.** Desde Angular 20,
`ng generate component demo` crea `demo.ts` (sin `.component`). En este
repositorio se conservan los nombres con sufijo (`demo.component.ts`,
`data.service.ts`, `upper.pipe.ts`), porque dicen qué es cada archivo de un
vistazo. Es una convención, no una obligación: en tu propio proyecto puedes
quedarte con los nombres cortos y saltar este paso. Aquí los archivos se
generan con la extensión de VS Code **Angular Schematics** (clic derecho sobre
una carpeta → *Angular Schematics: Generate a file*). Esa extensión no usa el CLI ni lee
`angular.json`: tiene su propia configuración, que se fija una vez por
repositorio con `Ctrl+Shift+P` → *Angular Schematics: Configuration helper*
(*Use legacy naming conventions*, *Enable SCSS*...). El resultado queda en
`.vscode/settings.json` de la raíz, bajo
`angular-schematics.schematicsDefaultOptions`. Esta es la configuración del
repositorio:

```json
"angular-schematics.schematicsDefaultOptions": {
  "angular-*": { "externalTemplate": true, "skipStyle": true, "style": "scss" },
  "angular-component": { "ngOnInit": false, "suffix": "component", "fileNameSuffix": ".component" },
  "angular-page": { "ngOnInit": false, "fileNameSuffix": ".page" },
  "angular-directive": { "suffix": "directive", "fileNameSuffix": ".directive" },
  "angular-service": { "suffix": "service", "fileNameSuffix": ".service" },
  "angular-pipe": { "fileNameSuffix": ".pipe" },
  "angular-guard": { "fileNameSuffix": ".guard" },
  "angular-interceptor": { "fileNameSuffix": ".interceptor" },
  "angular-resolver": { "fileNameSuffix": ".resolver" },
  "angular-async-reactive-service": { "fileNameSuffix": ".service" },
  "angular-sync-reactive-service": { "fileNameSuffix": ".service" },
  "angular-material-dialog": { "fileNameSuffix": ".dialog" },
  "angular-material-table": { "suffix": "component", "fileNameSuffix": ".component" }
}
```

Qué hace cada clave:

- `suffix`: el sufijo de la clase (`DemoComponent`, `DataService`);
  `fileNameSuffix`, el del archivo (`demo.component.ts`). Los pipes, guards,
  interceptors y resolvers ya llevan el sufijo en la clase, así que sólo
  cambian el del archivo.
- `externalTemplate: true`: la plantilla va en `demo.component.html`, no en
  línea.
- `skipStyle: true`: no crea el archivo de estilos; cuando un componente lo
  necesita se agrega a mano (`styleUrl: './demo.component.scss'`). `style:
  "scss"` es la extensión que usaría si se crea.
- `ngOnInit: false`: la clase sale vacía, sin `constructor` ni `ngOnInit`.
- No hay `skipChangeDetectionOnPush`: con esa clave la extensión escribía
  `changeDetection` en el decorador; sin ella no agrega nada.

`.vscode/` está ignorado en todo el repositorio, así que esta configuración es
local de cada computadora: en una máquina nueva se copia este bloque o se
repite el *configuration helper*. `ng generate` en la terminal no la ve y sigue
creando `demo.ts`.

**1.7. Alias de importación, `environments` y la carpeta `shared/`.** Tres
cosas pequeñas que `ng new` no trae y que los proyectos del repositorio tienen
(con estos nombres exactos de `07-lifecycle-hooks` en adelante; los anteriores
usan alias parecidos, como `@utils/*`). El porqué de las dos primeras está en el
[Módulo G5 de la Parte 3 (GIFs App)](03-gifs-app#módulo-g5-environments-y-path-alias).

- **Alias** (*path alias*): rutas de importación cortas, para escribir
  `@shared/utils/...` en vez de `../../shared/utils/...`. Van en
  `compilerOptions.paths` de `tsconfig.json`:

  ```json
  "paths": {
    "@shared/*": ["./src/app/shared/*"],
    "@environments/*": ["./src/environments/*"]
  }
  ```

  Y en `tsconfig.app.json` y `tsconfig.spec.json`, `"rootDir": "./src"` dentro
  de `compilerOptions`, para que el compilador tome `src/` como raíz.

- **`environments`**: dos archivos con los valores que cambian entre
  desarrollo y producción (`src/environments/environment.ts` y
  `environment.development.ts`, cada uno con `export const environment = { production: ... }`),
  y en `angular.json`, dentro de `build.configurations.development`, el
  reemplazo de uno por otro:

  ```json
  "fileReplacements": [
    { "replace": "src/environments/environment.ts", "with": "src/environments/environment.development.ts" }
  ]
  ```

  Estos archivos van en git y **nunca llevan claves**: la clave va en `.env`
  (paso 3).

- **`src/app/shared/`** con seis carpetas vacías, `components`, `constants`,
  `interfaces`, `pages`, `services` y `utils`, cada una con un archivo
  `.gitkeep` (un archivo vacío que hace que git guarde la carpeta aunque no
  tenga nada más). Es el lugar de lo que usan varias pantallas; qué va ahí y
  qué no está en el
  [Módulo C5 de la Parte 4 (Country App)](04-country-app#módulo-c5-componentes-compartidos-y-de-funcionalidad).

## 2. Tailwind CSS y daisyUI

Tailwind da las clases pequeñas (`text-3xl`, `flex`) y daisyUI agrega encima
las clases de componentes (`btn`, `card`, `navbar`). El porqué de cada archivo
está en el
[Módulo C1 de la Parte 4 (Country App)](04-country-app#módulo-c1-instalar-tailwind-css-y-daisyui)
y la elección del tema en el
[Módulo C2](04-country-app#módulo-c2-elegir-y-cambiar-el-tema-de-daisyui) de la
misma parte.

**2.1. Instala los paquetes:**

```bash
npm install tailwindcss @tailwindcss/postcss postcss
npm install -D daisyui
```

**2.2. Crea `.postcssrc.json`** en la carpeta del proyecto, para que Angular
procese el CSS con Tailwind:

```json
{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}
```

**2.3. Crea `src/tailwind.css`** con Tailwind, daisyUI y los temas que vas a
generar. Sólo se puede activar un tema que esté en esta lista:

```css
@import "tailwindcss";
@plugin "daisyui" {
  themes: light --default, dark --prefersdark, sunset;
}
```

- `--default`: el tema cuando no se indica ninguno.
- `--prefersdark`: el que se usa si el sistema está en modo oscuro.
- `sunset` (o el que elijas): el que vas a activar a mano en el paso 2.5. En
  el repositorio, `04-country-app` usa `sunset` y de `05-pipes-app` en
  adelante, `cyberpunk`. La lista completa está en la documentación de daisyUI.

**2.4. Carga el archivo en `angular.json`**, antes de los estilos propios, en
`projects.<nombre>.architect.build.options.styles`:

```json
"styles": [
  "src/tailwind.css",
  "src/styles.scss"
]
```

No pongas `@import "tailwindcss"` dentro de `styles.scss`: Sass intenta
resolver ese `@import` él mismo y avisa de que está obsoleto. Por eso Tailwind
vive en su propio `.css`.

**2.5. Activa el tema en `src/index.html`**, en la etiqueta `<html>`:

```html
<html lang="en" data-theme="sunset">
```

Con `data-theme` en `<html>` toda la aplicación usa ese tema. También se puede
poner en cualquier elemento para cambiar sólo esa parte.

**2.6. Reinicia `ng serve`** (los cambios en `.postcssrc.json` y
`angular.json` no se recargan solos) y prueba una clase de cada uno en una
plantilla: `class="btn btn-primary"` tiene que verse como un botón del tema.

VS Code marca `@plugin` como regla CSS desconocida: es un aviso del editor, no
del build.

**2.7. Opcional: una fuente propia (Montserrat como ejemplo).** Tailwind trae
tres familias (`sans`, `serif` y `mono`) y la de `sans` es la que se aplica a
toda la página. Para cambiarla por una fuente tuya se necesitan dos cosas, y las
dos van en `src/tailwind.css`:

1. Copia el archivo de la fuente a `public/fonts/` (por ejemplo,
   `montserrat-medium.ttf`). Angular sirve `public/` desde la raíz del sitio,
   así que en el CSS se nombra como `/fonts/montserrat-medium.ttf`.
2. Declárala con `@font-face` (le dice al navegador de dónde bajar el archivo) y
   con `@theme` (le dice a Tailwind que ese es su nombre de fuente):

```css
@font-face {
  font-family: 'Montserrat';
  src: url('/fonts/montserrat-medium.ttf') format('truetype');
  font-weight: 500;
  font-style: normal;
  font-display: swap;
}

@theme {
  --font-sans: 'Montserrat', sans-serif;
}
```

- `font-family` del `@font-face` lleva **un solo nombre**, sin `sans-serif`: el
  respaldo va en el `@theme`. El nombre tiene que ser idéntico en los dos.
- `--font-sans` cambia la fuente de **toda** la página, sin tocar ninguna
  plantilla (Tailwind la aplica a `<html>` y los componentes de daisyUI la
  heredan). Si la quieres solo donde la pidas, usa otro nombre, por ejemplo
  `--font-montserrat`: Tailwind crea la clase `font-montserrat`, igual que
  existe `font-bold`.
- `font-display: swap` muestra el texto con la fuente de respaldo mientras baja
  la tuya, para que la página no quede en blanco.
- Con un solo archivo (peso 500), el negrita (`font-bold`) lo inventa el
  navegador y se ve peor. Para pesos reales, suma un `@font-face` por archivo
  con su `font-weight`, o usa una fuente variable.
- El `@font-face` y el `@theme` van en `tailwind.css`, **no** en un parcial de
  Sass (`styles/_fonts.scss`): `tailwind.css` y `styles.scss` son dos archivos
  distintos en `angular.json`, y Tailwind solo lee el `@theme` del archivo donde
  hizo el `@import "tailwindcss"`. En otro archivo la clase no se genera.

Si la fuente no cambia, abre las herramientas del navegador, pestaña *Network*,
filtra por «font» y mira que el `.ttf` cargue con 200: casi siempre es un error
de escritura en la ruta.

**2.8. Opcional: clases que se arman en tiempo de ejecución (`@source inline`).**
Tailwind no ejecuta tu código: lee los archivos como texto y genera solo las
clases que encuentra escritas enteras. Si una plantilla arma la clase con una
variable, Tailwind no la ve y no genera el CSS:

```html
<!-- Tailwind lee «{{ breakpoint() }}:flex», no «lg:flex»: no genera nada -->
<div class="hidden {{ breakpoint() }}:flex">...</div>
```

Para esos casos, `@source inline(...)` en `tailwind.css` le dice qué clases
generar aunque no las encuentre. Las llaves `{a,b}` se expanden solas:

```css
@source inline("{sm,md,lg,xl,2xl}:{hidden,flex,w-auto}");
@source inline("max-{sm,md,lg,xl,2xl}:{collapse,peer-checked:block}");
```

La primera línea genera `sm:hidden`, `sm:flex`, `md:hidden`… (15 clases) y la
segunda, `max-sm:collapse`, `max-sm:peer-checked:block`… (10 clases). El ejemplo
es el de la barra de navegación de `09-teslo-shop`, donde un `input()` decide en
qué tamaño de pantalla aparece el menú de escritorio.

- **Cada valor nuevo exige su entrada.** Si el tipo `Breakpoint` suma `3xl` y la
  lista no, la clase no existe y la barra se rompe sin ningún error.
- Si los valores se conocen de antemano, suele ser mejor escribir las clases
  enteras en un objeto tipado (`Record<Breakpoint, string>`) y no mantener una
  lista aparte. Esa alternativa y cuándo conviene cada una están en el
  [Módulo MP16 de la Parte 8 (Maps App)](08-maps-app#módulo-mp16-las-clases-de-los-badges-con-una-sola-fuente).
- `@source` es una directiva de Tailwind 4: VS Code puede marcarla como
  desconocida, y es un aviso del editor, no del build.

**2.9. Opcional: cursores propios.** Si quieres reemplazar la flecha del
sistema por un juego de cursores propio, está en la sección
[7. Opcional: cursores propios](#7-opcional-cursores-propios), al final: no
depende de Tailwind y vale para cualquier kit de UI.

## 3. La clave de la API: `.env` y un proxy

Si la aplicación llama a una API que pide una clave (*API key*), esa clave no
puede ir en el código: todo lo que llega al navegador se puede leer. La
solución es un **proxy**, un intermediario: la aplicación llama a una URL
relativa de su propio servidor (`/api/<nombre>/...`), y es el servidor quien
agrega la clave y reenvía la petición a la API. En desarrollo ese
intermediario es `ng serve`; en producción, Nginx (paso 4). La explicación
completa y qué protege cada pieza están en el
[Módulo P5 de la página CI/CD y despliegue](ci-cd-y-despliegue#módulo-p5-proteger-las-claves-env-variables-y-proxy);
los dos casos concretos, en el
[Módulo G15 de la Parte 3 (GIFs App)](03-gifs-app#módulo-g15-la-clave-de-giphy-detrás-de-un-proxy)
(Giphy, clave en la URL) y el
[Módulo C10 de la Parte 4 (Country App)](04-country-app#módulo-c10-la-clave-de-rest-countries-detrás-de-un-proxy)
(REST Countries, clave en un encabezado). El paso es igual dentro y fuera de
`angular-ufh`; sólo cambian el nombre de la variable y la URL de tu API.

**3.1. `.env` y `.env.template`.** En la carpeta del proyecto, `.env` guarda
la clave y está ignorado por git; `.env.template` va en git con el mismo
nombre de variable y un marcador en lugar del valor:

```text
# .env.template (documentación: copia este archivo a .env y pon el valor)
NOMBRE_API_KEY=<NOMBRE_API_KEY>
```

```bash
cp .env.template .env   # y escribe la clave real
```

`ng new` no lo trae: agrega `.env` a `.gitignore` antes de crear el archivo,
para que no entre en git ni por error. En el paso 4 lo agregas también a
`.dockerignore`.

**3.2. La aplicación usa una URL relativa**, sin clave, en
`src/environments/environment.ts` y `environment.development.ts`:

```ts
nombreApiUrl: '/api/<nombre>/v1'
```

El servicio pide `${nombreApiUrl}/...` con sus parámetros normales. Como la
URL es relativa, la petición va al servidor que sirvió la página, en local y
en producción.

**3.3. Crea `proxy.conf.mjs`** en la carpeta del proyecto. Hay dos variantes
según cómo pida la clave la API. Si la pide en la URL (`?api_key=...`), como
Giphy:

```js
import { existsSync, readFileSync } from 'node:fs'
import { parseEnv } from 'node:util'

const env = existsSync('.env') ? parseEnv(readFileSync('.env', 'utf8')) : {}
const apiKey = process.env.NOMBRE_API_KEY ?? env.NOMBRE_API_KEY

if (!apiKey) {
  console.error('[proxy] NOMBRE_API_KEY is missing. Copy .env.template to .env and fill it in.')
  process.exit(1)
}

export default {
  '/api/<nombre>': {
    target: 'https://api.ejemplo.com',
    changeOrigin: true,
    // Strips the /api/<nombre> prefix and appends the key as a query parameter.
    rewrite: (path) => {
      const url = new URL(path.replace(/^\/api\/<nombre>/, ''), 'https://api.ejemplo.com')
      url.searchParams.set('api_key', apiKey)
      return url.pathname + url.search
    },
  },
}
```

Si la pide en un encabezado (`Authorization: Bearer ...`), como REST
Countries, cambia el bloque exportado por:

```js
export default {
  '/api/<nombre>': {
    target: 'https://api.ejemplo.com',
    changeOrigin: true,
    // Replaces the /api/<nombre> prefix with the real path of the API.
    rewrite: (path) => path.replace(/^\/api\/<nombre>/, '/v1'),
    headers: { Authorization: `Bearer ${apiKey}` },
  },
}
```

Cambia `https://api.ejemplo.com`, el prefijo `/api/<nombre>` y la ruta real de
la API por los de tu caso. Los dos archivos reales están en
`03-gifs-app/proxy.conf.mjs` y `04-country-app/proxy.conf.mjs`.

**3.4. Regístralo en `angular.json`**, en `projects.<nombre>.architect.serve`:

```json
"serve": {
  "builder": "@angular/build:dev-server",
  "options": {
    "proxyConfig": "proxy.conf.mjs"
  },
  ...
}
```

**3.5. Prueba** con `npm start` y una petición directa al proxy desde el
navegador o con `curl`: `http://localhost:4200/api/<nombre>/v1/...` tiene que
devolver el JSON de la API. Si falta la clave en `.env`, `ng serve` se detiene
con el mensaje del proxy.

## 4. Despliegue: Dockerfile, Nginx y `.dockerignore`

Una aplicación de Angular compilada son archivos estáticos (HTML, CSS y
JavaScript), y para publicarla hace falta un servidor web que los sirva.
Docker empaqueta ese servidor junto con los archivos en una **imagen**, que
corre igual en tu computadora y en el servidor de producción. El `Dockerfile`
es la receta de esa imagen: en una etapa construye la aplicación con Node y en
otra la sirve con Nginx, un servidor web ligero que además hace de proxy de la
API con la clave que recibe del contenedor. Cómo una SPA se convierte en
archivos estáticos y qué hace cada pieza está en el
[Módulo A5 de la Parte 2 (Angular)](02-bases#módulo-a5-desplegar-en-coolify);
el montaje completo, en el
[Módulo P3 de la página CI/CD y despliegue](ci-cd-y-despliegue#módulo-p3-cómo-se-configura-todo-en-coolify).
Este paso es igual dentro y fuera de `angular-ufh`.

**4.1. Crea `Dockerfile`** en la carpeta del proyecto:

```dockerfile
# Build: Angular 22 requires Node >= 22.22.3 or >= 24.15.0.
# Nixpacks pins Node 22.11.0, so the build uses the official Node image instead.
FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Runtime: the static files served by Nginx, plus a proxy for the API.
FROM nginx:alpine
# The image renders /etc/nginx/templates/*.template into /etc/nginx/conf.d/ at
# startup, replacing ${NOMBRE_API_KEY} with the container's environment variable.
COPY nginx.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist/<nombre>/browser /usr/share/nginx/html
EXPOSE 80
```

La carpeta de salida lleva el nombre del proyecto de Angular
(`dist/<nombre>/browser`), no el de la carpeta con número. Si no coincide, el
build se corta en ese `COPY`. Nixpacks es el constructor automático que
Coolify (el panel del paso 5) propone por defecto en vez de un `Dockerfile`:
no lo uses, porque instala un Node más viejo que el mínimo de Angular 22.

**4.2. Crea `nginx.conf.template`.** Es una plantilla porque la imagen de
Nginx reemplaza `${NOMBRE_API_KEY}` al arrancar con la variable del
contenedor; sus propias variables (`$uri`, `$args`) no se tocan. Pon el
dominio real en `server_name`:

```nginx
limit_req_zone $binary_remote_addr zone=api:1m rate=5r/s;

server {
    listen 80;
    server_name angular-<nombre>.reskyon.com localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Proxy for the API. The browser calls /api/<nombre>/... and Nginx forwards the
    # request adding the key, which only exists in this container.
    location ^~ /api/<nombre> {
        # Only requests that come from our own pages (the browser sets the Referer
        # header itself). A script can fake it, which is why the rate limit exists.
        valid_referers server_names;
        if ($invalid_referer) {
            return 403;
        }

        limit_req zone=api burst=20 nodelay;

        # Key in the URL (Giphy): add it to the query string.
        set $args $args&api_key=${NOMBRE_API_KEY};
        proxy_pass https://api.ejemplo.com/;
        proxy_set_header Host api.ejemplo.com;
        proxy_ssl_server_name on;
    }

    # Files with a hash in their name: long-lived cache.
    location ~* \.(?:js|css|woff2?|ttf|svg|png|jpg|jpeg|gif|ico|webp)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        try_files $uri =404;
    }

    # SPA: any Angular router path falls back to index.html.
    location / {
        add_header Cache-Control "no-cache";
        try_files $uri $uri/ /index.html;
    }
}
```

Para una clave en encabezado (REST Countries), reemplaza las cuatro líneas
desde `set $args` por:

```nginx
        rewrite ^/api/<nombre>(.*)$ /v1$1 break;
        proxy_pass https://api.ejemplo.com;
        proxy_set_header Host api.ejemplo.com;
        proxy_set_header Authorization "Bearer ${NOMBRE_API_KEY}";
        proxy_ssl_server_name on;
```

Sin ese bloque `location`, una petición a `/api/<nombre>` cae en el fallback
de la SPA y el navegador recibe `index.html` en vez de JSON. Si el proyecto no
usa ninguna API con clave, quita el bloque del proxy y la línea
`limit_req_zone`, deja `server_name _;` (cualquier dominio), llama al archivo
`nginx.conf` y cópialo en el `Dockerfile` a `/etc/nginx/conf.d/default.conf`
(así están `02-bases`, `05-pipes-app` y `07-lifecycle-hooks`).

**4.3. Crea `.dockerignore`**, para que ni los paquetes de tu computadora ni
la clave local entren a la imagen:

```text
node_modules
dist
.angular
.vscode
.claude
.git
.env
```

**4.4. Prueba la imagen en local** antes de tocar Coolify. Con Docker Desktop
abierto, desde la carpeta del proyecto:

```bash
docker build -t angular-<nombre> .
docker run --rm -p 8080:80 -e NOMBRE_API_KEY=<NOMBRE_API_KEY> angular-<nombre>
```

Tres comprobaciones: `http://localhost:8080/` muestra la app; recargar una
ruta interna (`/alguna-pagina`) no da 404; `/api/<nombre>/...` responde 403
sin `Referer` y con JSON si le pasas `Referer: http://localhost:8080/`.

## 5. Coolify y el subdominio

Con la imagen lista, falta un servidor que la construya y la sirva en un
dominio. En `angular-ufh` eso lo hace **Coolify**, un panel de publicación de
código abierto instalado en un servidor del autor: con cada push a `main`
descarga el repositorio, construye la imagen del `Dockerfile` y la publica en
un subdominio de `reskyon.com`. Delante del servidor está **Cloudflare**, el
servicio que administra el DNS del dominio (qué nombre apunta a qué servidor)
y hace de intermediario con certificado HTTPS. El camino completo del navegador
al contenedor está en el
[Módulo P3 de la página CI/CD y despliegue](ci-cd-y-despliegue#módulo-p3-cómo-se-configura-todo-en-coolify).

**En tu propio proyecto** sirve cualquier servicio que construya un
`Dockerfile` (Railway, Render, Fly.io, un servidor con Docker…) y cualquier
DNS. Lo que importa es lo mismo en todos: que construya desde el `Dockerfile`,
que exponga el puerto `80`, que la clave de la API sea una variable **de
ejecución** del contenedor (no del build) y que el dominio apunte al servidor.
Lo que sigue es el caso concreto de `angular-ufh`, donde los nombres siguen un
patrón: carpeta `<carpeta>/` → proyecto de Coolify `angular-<nombre>` → dominio
`angular-<nombre>.reskyon.com`.

**5.1. Crea el recurso en Coolify** (*New resource* → *Public/Private
repository*) con estos valores:

| Campo               | Valor                                          |
| ------------------- | ---------------------------------------------- |
| Repositorio         | `Reskyon/angular-ufh`                          |
| Rama                | `main`                                         |
| Build pack          | Dockerfile                                     |
| Base directory      | `/<carpeta>` (por ejemplo `/05-pipes-app`)     |
| Dockerfile location | `/Dockerfile` (relativo a la base directory)   |
| Ports exposes       | `80`                                           |
| Domain              | `https://angular-<nombre>.reskyon.com`         |
| Watch paths         | vacío (cualquier push a `main` redespliega)    |

**5.2. La variable de la clave**, en *Environment Variables*: crea
`NOMBRE_API_KEY` con el mismo nombre que en `.env` y **sin** marcar
*Available at Buildtime*. La lee Nginx cuando el contenedor arranca, no el
build. Si el proyecto no tiene clave, no hay nada que crear.

**5.3. El subdominio en Cloudflare.** En el DNS de `reskyon.com`, agrega un
registro `A` (el que une un nombre con la IP de un servidor) con nombre
`angular-<nombre>`, la IP del servidor (la misma que usan los otros registros
`angular-*`) y el proxy de Cloudflare activado (nube naranja). El modo SSL de
la zona ya está en *Full (strict)*; no hay que tocarlo. El certificado del
servidor lo pide Traefik (el proxy que Coolify trae dentro) a Let's Encrypt
cuando el contenedor ya corre.

**5.4. Despliega y comprueba.** El primer despliegue se lanza a mano desde
Coolify (*Deploy*); los siguientes, con cada push. Cuando esté en verde, abre
el dominio. Un error 526 de Cloudflare («certificado no válido») casi siempre
significa que el despliegue falló y no hay contenedor detrás: se mira el log
de Coolify, no Cloudflare. Si la app carga pero la API responde 401, falta la
variable del paso 5.2.

Ojo con el orden cuando cambies variables más adelante: crear la variable
nueva, hacer push, y recién después borrar la vieja. Cambiar variables en
Coolify dispara un redespliegue por sí solo, con el código que haya en `main`
en ese momento.

## 6. Documentar el proyecto

Un proyecto sin documentar sólo lo entiende quien lo hizo, y sólo mientras se
acuerda. Este paso deja escrito cómo se ejecuta y cómo se publica, en el
README y, dentro de `angular-ufh`, en los lugares que el repositorio ya tiene
para eso.

**6.1. README del proyecto.** Vale para los dos casos: una sección *Code
style* (los scripts del paso 1) y una sección *Deployment* con la configuración
del servicio de publicación (la tabla del paso 5.1), la variable de la clave y
el comando para probar la imagen en local (`03-gifs-app/README.md` sirve de
modelo).

Los pasos 6.2 a 6.5 son **sólo dentro de `angular-ufh`**: documentan el
proyecto en los lugares que el repositorio ya tiene para eso. En tu propio
proyecto, el README basta.

**6.2. `AGENTS.md` de la raíz.** Es el archivo de contexto que leen los
asistentes de IA del autor (Claude Code y Codex) para saber cómo está armado el
repositorio: una tabla con cada carpeta y una sección por proyecto. Se agrega
una fila en la tabla de carpetas y una sección `## <carpeta>` con lo que no se
deduce del código (nombre del proyecto en Coolify, dominio, variable,
decisiones). Es el único archivo de contexto: Codex lo lee directamente y
Claude Code lo lee a través de `CLAUDE.md`, que sólo contiene la línea
`@AGENTS.md` (una importación). Por eso se edita siempre `AGENTS.md`, nunca
`CLAUDE.md`.

**6.3. Los archivos de contexto del proyecto: no se dejan.** Si al crear el
proyecto se marcó la opción de IA, `ng new` escribe tres copias iguales de sus
reglas de buenas prácticas para asistentes dentro de la carpeta: `AGENTS.md`,
`.claude/CLAUDE.md` y `.github/copilot-instructions.md`. Ningún proyecto las
conserva: esas reglas ya están una sola vez en el `AGENTS.md` de la raíz
(sección «Reglas de Angular»), y Claude y Codex lo leen desde cualquier carpeta
del repositorio. Tener copias en cada proyecto sólo las desactualiza y suma
tamaño, y Codex lee como máximo 32 KiB. Se borran esos tres archivos del
proyecto; **los de la raíz del repositorio nunca se tocan**.

`ng-setup` los borra sola, y sólo si todavía tienen el texto que escribió
`ng new` (si alguno tiene contenido propio, lo avisa y no lo borra). Otra
automatización local del autor, `agent-context` (`/agent-context`), comprueba
que en todo el repositorio sólo haya un `AGENTS.md` real por nivel:

```bash
py ~/.codex/skills/agent-context/scripts/check_context.py --fix
```

**6.4. La wiki.** Cada proyecto tiene su página con el nombre de la carpeta
(`05-pipes-app`), que abre con una introducción propia (qué construye, carpeta,
enlace al sitio publicado, lista «Qué vas a aprender» con un enlace por módulo
y enlaces a la parte anterior y siguiente). Además se agrega la parte al
índice ([study-guide](study-guide): tabla de páginas, mapa general y ruta
recomendada) y a la navegación de la portada ([Home](Home)). La página se
escribe y se mantiene con `/wiki-study-guide-update`, otra automatización
local del autor que revisa la wiki contra el código del proyecto.

**6.5. Publicar la wiki.** No hay nada que configurar: la wiki se escribe en
el repositorio privado y una Action de GitHub (`mirror-wiki`, un flujo
automático) la copia a la wiki pública y hace que el sitio web se reconstruya
(se lanza a mano desde la pestaña *Actions* o sola una vez al día). Una página
con nombre `NN-nombre` entra al menú del sitio por sí sola; sólo una página sin
número (como esta) hay que declararla en `site/scripts/prepare.py` del
repositorio `github.com/Reskyon/angular-wiki`. Cómo funciona todo eso, paso a
paso, está en el
[Módulo P2 de la página CI/CD y despliegue](ci-cd-y-despliegue#módulo-p2-de-la-edición-de-la-wiki-al-sitio-web).

## 7. Opcional: cursores propios

**Este paso no es parte de la receta obligatoria: el proyecto funciona igual
sin él.** Es un detalle de identidad que todos los proyectos de Angular del
repositorio comparten, así que si quieres que el nuevo se vea como los demás,
aquí está cómo.

La flecha del sistema a veces casi no se ve sobre un tema de fondo claro, o
simplemente quieres darle tu toque. CSS no puede cambiarle el color a esa
flecha, pero sí reemplazarla por una imagen. El repositorio usa un juego de 12
SVG de 32×32 px, uno por tipo de cursor:

| Archivo en `public/cursors/` | Cursor de respaldo | Cuándo sale                                  |
| ---------------------- | ------------------ | -------------------------------------------- |
| `cursor.svg`           | `auto`             | La flecha normal (todo el `body`)            |
| `cursor-pointer.svg`   | `pointer`          | Enlaces y botones                            |
| `cursor-text.svg`      | `text`             | Texto e inputs                               |
| `cursor-not-allowed.svg` | `not-allowed`    | Elementos deshabilitados                     |
| `cursor-wait.svg`      | `wait`             | Algo cargando (`aria-busy="true"`)           |
| `cursor-grab.svg`      | `grab`             | Elementos arrastrables (`draggable="true"`)  |
| `cursor-grabbing.svg`  | `grabbing`         | Mientras se arrastra (`:active`)             |
| `cursor-move.svg`      | `move`             | Clase `.cursor-move`                         |
| `cursor-cross.svg`     | `crosshair`        | Clase `.cursor-cross`                        |
| `cursor-zoom.svg`      | `zoom-in`          | Clase `.cursor-zoom`                         |
| `cursor-help.svg`      | `help`             | Clase `.cursor-help`                         |
| `cursor-resize.svg`    | `nwse-resize`      | Clase `.cursor-resize`                       |

**7.1. Copia los 12 archivos a `public/cursors/`** (por ejemplo, desde
`05-pipes-app/public/cursors/`): Angular los sirve desde la raíz del sitio, así
que en el CSS se nombran como `/cursors/cursor.svg`. Si dibujas los tuyos, ponles
un color explícito, como `fill="#111"`, y un contorno blanco
(`stroke="#fff" paint-order="stroke"`): con `currentColor` se ven negros, porque
dentro de un cursor la imagen no hereda el color del texto, y un solo color se
pierde sobre algún fondo (el contorno blanco los hace visibles en tema claro y
oscuro). Y deja siempre
`width="32" height="32"` en la etiqueta `<svg>`: sin tamaño, algunos
navegadores ignoran la imagen.

**7.2. Guarda las rutas en `src/styles/_tokens.scss`.** Una variable por
imagen, con el patrón `$cursor-<nombre>-url`: cada ruta se escribe una sola vez
y las reglas de abajo no la repiten.

```scss
$cursor-url: url('/cursors/cursor.svg');
$cursor-pointer-url: url('/cursors/cursor-pointer.svg');
$cursor-text-url: url('/cursors/cursor-text.svg');
$cursor-not-allowed-url: url('/cursors/cursor-not-allowed.svg');
$cursor-wait-url: url('/cursors/cursor-wait.svg');
$cursor-grab-url: url('/cursors/cursor-grab.svg');
$cursor-grabbing-url: url('/cursors/cursor-grabbing.svg');
/* $cursor-move-url, $cursor-cross-url, $cursor-zoom-url, $cursor-help-url
   y $cursor-resize-url siguen el mismo patrón */
```

**7.3. Escribe las reglas en `src/styles/_cursors.scss`:**

```scss
@use 'tokens' as *;

body {
  cursor:
    $cursor-url 4 2,
    auto;
}

a,
button,
[role='button'] {
  cursor:
    $cursor-pointer-url 13 2,
    pointer;
}

p,
h1,
h2,
h3,
input,
textarea {
  cursor:
    $cursor-text-url 16 16,
    text;
}

:disabled,
[aria-disabled='true'] {
  cursor:
    $cursor-not-allowed-url 16 16,
    not-allowed;
}

[aria-busy='true'] {
  cursor:
    $cursor-wait-url 16 16,
    wait;
}

[draggable='true'] {
  cursor:
    $cursor-grab-url 16 16,
    grab;

  &:active {
    cursor:
      $cursor-grabbing-url 16 16,
      grabbing;
  }
}

.cursor-move {
  cursor:
    $cursor-move-url 16 16,
    move;
}

/* .cursor-cross, .cursor-zoom, .cursor-help y .cursor-resize siguen el mismo patrón */
```

- Cada cursor lleva dos números después de la imagen, el punto activo
  (*hotspot*): el lugar de la imagen que hace clic, en píxeles desde su esquina
  superior izquierda. En la flecha es la punta (`4 2`), en la manita la punta
  del dedo (`13 2`) y en los demás el centro de la imagen (`16 16`). Si el clic
  se siente desplazado, es lo primero que hay que ajustar.
- El último valor (`auto`, `pointer`, `text`…) es el cursor de respaldo si la
  imagen no carga.
- Los navegadores limitan la imagen a 128×128 px; 32×32 es lo seguro.
- `@use 'tokens' as *;` trae las variables sin prefijo. Está en
  `_tokens.scss` y no en cada regla porque Sass no puede leer constantes de
  TypeScript: si el código también necesita la ruta (el pin de
  `08-maps-app` usa `/cursors/cursor.svg` desde `map.constants.ts`), esa
  constante es aparte.

**7.4. Impórtalo desde `src/styles.scss`**, con una línea al principio del
archivo (un `@use` siempre va antes de cualquier regla):

```scss
@use 'styles/cursors';
```

`styles.scss` queda para lo propio de la aplicación y los cursores se
mantienen en su archivo. Si otra regla de `styles.scss` necesita una variable
de `_tokens.scss` (como `$header-height` en `08-maps-app`), suma antes
`@use 'styles/tokens' as *;`.

**7.5. Ajustes según el kit de UI.**

- Con **Tailwind y daisyUI** no hace falta nada más: las clases de daisyUI
  (`.btn`) viven en una capa de CSS (`@layer`) y los estilos de `styles.scss`
  y de sus parciales, que no tienen capa, les ganan.
- Con **Bootstrap** hay que sumar dos selectores a la regla de la manita en
  `_cursors.scss`, `.btn` y `button:not(:disabled)`, porque Bootstrap no usa
  capas y pone su propio `cursor: pointer` en ellos. El `@use` de los cursores
  va **después** del de Bootstrap (el ejemplo está en
  `06-reactive-forms-app/`).
- Con **`styles.css`** (sin Sass) no hay `@use`, variables de Sass ni
  anidación: las reglas van directo en `styles.css`, con la ruta escrita en
  cada `url(...)`, y `&:active` se escribe como una regla aparte,
  `[draggable='true']:active { ... }`.

**7.6. Compruébalo** con `npm start`: la flecha cambia en toda la página, la
manita sale sobre los botones y los enlaces, y el cursor de texto sobre los
párrafos y los campos. Si alguno no cambia, revisa que el archivo esté en
`public/` y que la ruta de la variable en `_tokens.scss` empiece con `/cursors/`.

Un ejemplo real está en `05-pipes-app/` (`public/` y `src/styles/`), y su
README tiene la misma receta en inglés.

## 8. Opcional: arma tu propia skill de configuración

Este paso tampoco es obligatorio, y sólo tiene sentido si usas Claude Code o
Codex, los asistentes de IA que trabajan desde la terminal. Una **skill**
(*skill*) es una carpeta con un archivo `SKILL.md` que le explica al asistente
una tarea que repites, y casi siempre un script que la hace. `ng-setup` es una:
hace sola los pasos 1 a 4 y 6 de esta página. No se da para clonar, porque está
escrita para la estructura de **este** repositorio (sus carpetas, sus dominios,
su despliegue). Lo que sirve es el método, y aquí se arma una skill de cero a
partir de **tu** estructura de carpetas: empieza con tres pasos de la receta y
después se suma el resto con el mismo patrón. Cada paso se vuelve una función
pequeña que primero mira si ya está hecho, para poder repetir la skill sin
miedo.

**8.1. Mira qué se repite en tu estructura.** Abre dos proyectos tuyos y
compáralos: lo que está igual en todos es mecánico y entra en la skill; lo que
cambia es una pregunta o una opción. En este repositorio, por ejemplo, todos
tienen los mismos scripts de formato y las mismas seis carpetas en
`src/app/shared/`; lo que cambia es el kit de UI y el subdominio. Haz tu propia
lista, con tus carpetas y tus archivos, antes de escribir código. Así queda la
de este repositorio, con el nombre que tiene cada paso en `ng-setup`:

| Paso de la receta    | Qué hace la skill                             | Función en `ng-setup`                                            |
| -------------------- | --------------------------------------------- | ---------------------------------------------------------------- |
| 1. Prettier y ESLint | Borra el `.prettierrc` propio, agrega scripts | `remove_local_prettierrc`, `update_package_json`, `write_eslint` |
| 2. Tailwind y daisyUI | Instala el kit elegido                       | `setup_ui`, `setup_tsconfig`                                     |
| 3. Clave de API      | `.env`, proxy y URL en los `environments`     | `setup_environments`, `setup_api`                                |
| 4. Docker y Nginx    | `Dockerfile`, Nginx, `.dockerignore`          | `setup_docker`, `setup_gitignore`                                |
| Carpetas comunes     | Crea `src/app/shared/`                        | `setup_shared`                                                   |
| 6. Documentar        | README y `AGENTS.md`                          | `setup_readme`, `setup_root_agents`                              |

El paso 5 (Coolify y Cloudflare) se hace en sus paneles: la skill sólo imprime
la lista de lo que falta.

**8.2. Crea la carpeta de la skill.** Codex lee las skills de
`~/.codex/skills/` y Claude Code de `~/.claude/skills/`. Se escribe en un solo
lugar (aquí, el de Codex) y el otro apunta a él (8.9):

```text
~/.codex/skills/ng-setup/
├── SKILL.md
└── scripts/
    └── setup.py
```

**8.3. Escribe el esqueleto de `scripts/setup.py`.** Primero lo que usarán todos
los pasos: tres funciones para informar qué pasó, una para escribir un archivo
sólo si cambió, y un `--dry-run` que muestra los cambios sin hacerlos. Las dos
listas de arriba (`SCRIPTS` y `SHARED_DIRS`) son **tu** estructura: cámbialas
por tus scripts y tus carpetas.

```python
"""Leaves a project created with `ng new` ready: Prettier scripts and the shared/ folders."""

import argparse
import json
import sys
from pathlib import Path

SCRIPTS = {
    'format': 'prettier --write "src/**/*.{ts,html,scss}"',
    'format:check': 'prettier --check "src/**/*.{ts,html,scss}"',
}
SHARED_DIRS = ['components', 'interfaces', 'services', 'utils', 'pages', 'constants']

DRY_RUN = False
changes: list[str] = []

# Windows consoles default to cp1252; the messages have accents.
sys.stdout.reconfigure(encoding='utf-8', errors='replace')


def note(msg: str) -> None:
    changes.append(msg)
    print(f'  + {msg}')


def skip(msg: str) -> None:
    print(f'  = {msg}')


def write(path: Path, content: str, label: str) -> None:
    """Write `content` to `path` only when it differs."""
    existed = path.exists()
    if existed and path.read_text(encoding='utf-8') == content:
        skip(f'{label} ya está')
        return
    if not DRY_RUN:
        path.parent.mkdir(parents=True, exist_ok=True)
        path.write_text(content, encoding='utf-8', newline='\n')
    note(f'{label} {"actualizado" if existed else "creado"}')
```

`note` cuenta un cambio, `skip` avisa que ya estaba hecho y `write` es la que
hace posible repetir la skill: si el archivo ya tiene ese contenido, no lo toca.

**8.4. Primer paso: borrar el `.prettierrc` del proyecto.** `ng new` crea uno, y
Prettier usa el archivo más cercano, así que reemplazaría al de la raíz y se
perdería la regla de «sin punto y coma» (paso 1.1). Si en tu estructura no hay
un `.prettierrc` común, salta este paso.

```python
def remove_local_prettierrc(project: Path) -> None:
    f = project / '.prettierrc'
    if not f.exists():
        skip('no hay .prettierrc propio')
        return
    if not DRY_RUN:
        f.unlink()
    note('.prettierrc borrado (reemplazaría al de la raíz)')
```

**8.5. Segundo paso: los scripts de `package.json`.** Se agregan sólo los que
faltan, así que un script que cambiaste a mano no se pisa:

```python
def add_scripts(project: Path) -> None:
    path = project / 'package.json'
    pkg = json.loads(path.read_text(encoding='utf-8-sig'))
    scripts = pkg.setdefault('scripts', {})
    missing = {k: v for k, v in SCRIPTS.items() if k not in scripts}
    if not missing:
        skip('los scripts de formato ya están')
        return
    scripts.update(missing)
    write(path, json.dumps(pkg, indent=2, ensure_ascii=False) + '\n', 'package.json')
```

**8.6. Tercer paso: las carpetas comunes.** Una carpeta que ya existe se deja
como está; las nuevas llevan un `.gitkeep`, un archivo vacío que hace que git
guarde la carpeta aunque no tenga nada más:

```python
def add_shared(project: Path) -> None:
    for name in SHARED_DIRS:
        folder = project / 'src' / 'app' / 'shared' / name
        if folder.exists():
            skip(f'shared/{name} ya está')
            continue
        write(folder / '.gitkeep', '', f'shared/{name}')
```

**8.7. Júntalo en `main` y pruébalo.** La función `main` lee el argumento,
comprueba que la carpeta sea un proyecto de `ng new` (que tenga `angular.json`)
y llama a los pasos en orden. Agregar un paso nuevo será una función más y una
línea aquí:

```python
def main() -> int:
    global DRY_RUN
    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument('project', help='project folder (e.g. 07-lifecycle-hooks)')
    p.add_argument('--dry-run', action='store_true', help='only print what would change')
    args = p.parse_args()
    DRY_RUN = args.dry_run

    project = Path(args.project).resolve()
    if not (project / 'angular.json').exists():
        print(f'{project} no tiene angular.json: ¿es un proyecto de `ng new`?')
        return 1

    remove_local_prettierrc(project)
    add_scripts(project)
    add_shared(project)

    print(f'\n{len(changes)} cambio(s).' if changes else '\nSin cambios: el proyecto ya estaba configurado.')
    return 0


if __name__ == '__main__':
    sys.exit(main())
```

Pruébalo en un proyecto recién creado, con `--dry-run` primero:

```bash
py ~/.codex/skills/ng-setup/scripts/setup.py 10-demo-app --dry-run   # sólo muestra
py ~/.codex/skills/ng-setup/scripts/setup.py 10-demo-app             # lo hace
py ~/.codex/skills/ng-setup/scripts/setup.py 10-demo-app             # no cambia nada
```

Cada cambio sale con un `+`; en la tercera ejecución todo sale con `=` y
termina con «Sin cambios: el proyecto ya estaba configurado.». Si no, algún
paso no comprueba su estado antes de escribir. (`py` es el lanzador de Python
en Windows; en macOS y Linux es `python3`.)

**8.8. Escribe `SKILL.md`.** Arriba, entre `---`, van el `name` y la
`description`: el agente lee la descripción para decidir cuándo usar la skill,
así que incluye las frases que tú dirías («deja el proyecto listo»). Abajo, lo
que el agente hace en orden:

````markdown
---
name: ng-setup
description: Leave a project just created with `ng new` ready to run, with the same scripts and folders as my other projects. Use right after `ng new`, when the user says "deja el proyecto listo" or "ng-setup <carpeta>".
---

# ng-setup

Runs `scripts/setup.py` on a folder created with `ng new`. Safe to run twice.

```bash
py ~/.codex/skills/ng-setup/scripts/setup.py <carpeta> [--dry-run]
```

## Steps

1. Do not run `ng new`: the folder must already exist. If it does not, say so
   and stop.
2. Ask once, in one round, anything the request did not answer.
3. Run the script, first with `--dry-run` if the user wants to see the changes.
4. Verify inside the project: `npm run format`, `npm run lint`, `ng build`.
5. Tell the user what is left to do by hand.
````

El paso de las preguntas es la diferencia con un script suelto: el agente
pregunta lo que cambia entre proyectos (kit de UI, subdominio) y lo pasa al
script como opciones (`--ui`, `--domain`).

**8.9. Hazla visible para los dos agentes.** Con un enlace simbólico no hay dos
copias que mantener:

```bash
ln -s ~/.codex/skills/ng-setup ~/.claude/skills/ng-setup
```

En Windows crear enlaces simbólicos exige el modo desarrollador; si no lo
tienes, copia la carpeta y repite la copia cada vez que edites la skill. En
Claude Code se usa como `/ng-setup 10-demo-app`; en Codex, pidiendo «deja listo
el proyecto 10-demo-app». Si el agente no la encuentra, cierra y abre la sesión.

**8.10. Suma el resto de la receta.** Cada paso que sigue repite el patrón de
8.4 a 8.6: una función que mira el estado, hace el cambio con `write` y avisa
con `note` o `skip`, y una línea en `main`. Lleva en este orden la lista de
8.1: ESLint, el kit de UI, los `environments`, el proxy de la API, Docker y
Nginx, el README. Reglas que te ahorran problemas:

- Pregunta **una sola vez** lo que cambia entre proyectos y pásalo como
  opciones del script, no como preguntas sueltas.
- Cada paso comprueba si ya está hecho: es lo que permite repetir la skill.
- Nunca pongas una clave dentro de la skill: el `.env` lleva un valor de
  ejemplo y el valor real se escribe a mano.
- Un script que borra archivos (como el de 8.4) sólo borra los que él mismo
  conoce, dentro de la carpeta del proyecto.
- Si más adelante la compartes, quita antes lo que sea tuyo: dominios, nombres
  de repositorios privados y rutas de tu máquina.

## 9. Opcional: un script para crear la carpeta de un módulo

Cada módulo de la aplicación (`home`, `products`…) lleva las mismas seis
carpetas que `src/app/shared/` del paso 8.6. Crearlas a mano es repetitivo, y
no hace falta una skill para eso: un script de Bash de veinte líneas basta,
también si ya tienes la skill del paso 8.

Guarda esto como `mkmodule.sh` en una carpeta tuya (por ejemplo `~/scripts/`):

```bash
#!/usr/bin/env bash
# Creates a feature module folder with the same subfolders as src/app/shared/,
# each with an empty .gitkeep.
#
# Usage: mkmodule.sh <name>     # creates ./<name>/{components,...}/.gitkeep
#   <name> can be a path: mkmodule.sh 08-maps-app/src/app/home
# Idempotent: a subfolder that already has content is skipped, never touched.
set -euo pipefail

if [ $# -ne 1 ] || [ -z "$1" ]; then
  echo "uso: mkmodule <nombre>   (crea <nombre>/ con components, constants, interfaces, pages, services y utils)" >&2
  exit 1
fi
module="$1"

for sub in components constants interfaces pages services utils; do
  dir="$module/$sub"
  if [ -d "$dir" ] && [ -n "$(ls -A "$dir")" ]; then
    echo "skip  $dir (ya tiene contenido)"
    continue
  fi
  mkdir -p "$dir"
  : > "$dir/.gitkeep"
  echo "ok    $dir/.gitkeep"
done
```

La lista de `for sub in ...` es la de **tu** estructura: si en 8.3 cambiaste
`SHARED_DIRS`, cámbiala también aquí. Para llamarlo corto, agrega un alias a
`~/.bashrc` (Git Bash en Windows, Bash en macOS y Linux):

```bash
alias mkmodule='bash ~/scripts/mkmodule.sh'
```

Abre una terminal nueva, entra en `src/app` y ejecuta `mkmodule home`: aparece
`home/` con sus seis carpetas. Ejecútalo otra vez y todo sale como `skip`.
