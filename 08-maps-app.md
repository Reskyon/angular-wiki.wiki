# Parte 8: Maps App

**Conectar una librería que no es de Angular es un trabajo distinto de usar un
componente ya hecho, y un mapa es el mejor ejemplo.** Esta parte construye
una aplicación de **mapas** con Angular. Es la octava parte de `angular-ufh`,
un repositorio de estudio de un curso de Angular: cada carpeta
numerada (`01-typescript-intro`, `02-bases`, … `08-maps-app`) es un proyecto
independiente, y cada una tiene su página en esta wiki. Lo que se explica aquí
sirve para cualquier proyecto de Angular que quiera dibujar un mapa, no sólo
para el del repositorio.

El mapa lo dibuja **Mapbox GL JS**, una librería de JavaScript que pinta el
mapa dentro de la página usando WebGL (el motor gráfico del navegador). Es la
primera parte que usa una librería de afuera que no es de Angular: no hay un
componente listo, así que hay que **conectarla a mano** con el ciclo de vida
del componente y con las señales. La app es Angular 22 creada con `ng new`, con
Tailwind CSS y daisyUI (tema `cyberpunk`), igual que la
[Parte 5: Pipes App](05-pipes-app) y la
[Parte 7: Lifecycle Hooks](07-lifecycle-hooks). Tiene tres rutas: `fullscreen`
(un mapa a pantalla completa con un pin, un control de zoom, las coordenadas del
centro y un botón para volver al inicio), `markers` (un clic en el mapa agrega un
pin arrastrable; un panel los lista con su color y sus coordenadas, y permite
volar hasta uno o borrarlo) y `houses` (una grilla de tarjetas, cada una con su
propio mini mapa centrado en la casa).

**Qué necesitas para seguirla en tu propio proyecto.** Una cuenta en
[mapbox.com](https://www.mapbox.com/) (el plan gratuito alcanza para estudiar) y
un **token público** de Mapbox: un texto largo que empieza por `pk.` y que se
crea desde el panel de la cuenta. Sin token, el mapa no carga. Qué token usar,
por qué este sí viaja al navegador y cómo guardarlo sin subirlo a git es el
primer módulo.

**Proyecto:** `08-maps-app/`. **Sitio publicado:**
[angular-maps.reskyon.com](https://angular-maps.reskyon.com/fullscreen).
Ábrelo con la consola del navegador a la vista. Para correrlo en local usa
`npm start` dentro de la carpeta (`http://localhost:4200/`), después de crear el
`.env` con la clave de Mapbox (se explica en el
[Módulo MP1](#módulo-mp1-la-clave-de-mapbox-y-el-script-set-envs)).

**Esta app tuvo un refactor.** Los Módulos MP1 a MP8 construyen la app pieza
por pieza y muestran el código **tal como estaba en ese momento**; los Módulos
MP9 a MP17 lo reordenan (un componente `app-map`, un servicio para los
marcadores, `localStorage`, un pipe). Por eso algunos fragmentos de los primeros
módulos ya no coinciden con los archivos del repositorio: llevan una nota
«**Versión antes del refactor**» que dice en qué archivo está el código actual y
en qué módulo se explica el cambio. Lo que esos módulos explican sigue siendo
cierto; sólo cambió de lugar. El
[Resumen del refactor](#resumen-del-refactor-cómo-estaba-y-cómo-quedó), al
final, junta el antes y el después en una sola tabla.

Esta página va creciendo: cada módulo nuevo se agrega al final.

**Qué vas a aprender:**

- [Módulo MP1](#módulo-mp1-la-clave-de-mapbox-y-el-script-set-envs): **La clave
  de Mapbox.** Por qué aquí no sirve el proxy de las partes anteriores, qué token
  usar y cómo llega al navegador sin subirlo a git, con un script que genera los
  `environments`.
- [Módulo MP2](#módulo-mp2-el-mapa-en-pantalla): **El mapa en pantalla.** Cargar
  el CSS de la librería, crear el mapa cuando el `div` ya existe, poner un pin,
  liberar el mapa al salir y los dos tropiezos del build de producción.
- [Módulo MP3](#módulo-mp3-el-zoom-una-señal-un-effect-y-los-eventos-del-mapa):
  **El zoom.** Una sola señal que mantiene de acuerdo al deslizador y al mapa,
  con un `effect` hacia el mapa y el evento `zoomend` hacia la señal, sin bucle.
- [Módulo MP4](#módulo-mp4-el-título-de-la-página-con-titlestrategy): **El
  título de la página.** Mostrar el título de la ruta en un navbar que vive fuera
  del `router-outlet`, con `TitleStrategy`.
- [Módulo MP5](#módulo-mp5-coordenadas-controles-nativos-y-volver-al-inicio):
  **Coordenadas, controles y volver al inicio.** El centro del mapa en pantalla
  con `moveend`, los controles que trae Mapbox y un botón que vuela al punto de
  partida con `flyTo`.
- [Módulo MP6](#módulo-mp6-marcadores-arrastrar-el-pin-y-un-pin-propio):
  **Marcadores.** Un pin que el usuario arrastra, el evento que avisa dónde lo
  soltó y un pin con imagen propia.
- [Módulo MP7](#módulo-mp7-una-lista-de-marcadores-agregar-con-clic-volar-borrar):
  **Una lista de marcadores.** Agregar pines con un clic, guardarlos en una
  señal con un color en orden, volar hasta uno, borrarlo, y por qué Tailwind no
  pinta una clase armada en tiempo de ejecución.
- [Módulo MP8](#módulo-mp8-casas-un-mini-mapa-reutilizable-con-input): **Un
  mini mapa reutilizable.** El mapa como componente con `input.required`, una
  vista previa sin interacción, un mapa por tarjeta y por qué en la plantilla
  sólo van funciones puras.
- [Módulo MP9](#módulo-mp9-limpieza-antes-del-refactor): **Limpieza antes del
  refactor.** Textos en constantes, el panel con clases del tema, el pin propio
  como fábrica y lo que sobraba.
- [Módulo MP10](#módulo-mp10-el-mapa-como-componente-app-map): **El mapa como
  componente.** `app-map` posee el mapa; inputs de una vez, un `model()` para el
  zoom y un `output` que entrega el mapa.
- [Módulo MP11](#módulo-mp11-fullscreen-sobre-app-map-zoom-y-mapready):
  **`fullscreen` sobre `app-map`.** Enlazar una señal con un `model()` con
  `[(zoom)]`, recibir el centro por un `output` y el mapa por `mapReady`.
- [Módulo MP12](#módulo-mp12-markers-sobre-app-map-mapready-como-vía-de-escape):
  **`markers` sobre `app-map`.** El mapa crudo por `mapReady` como vía de escape
  para lo que sólo una página necesita (el clic que agrega pines).
- [Módulo MP13](#módulo-mp13-markersservice-los-datos-en-un-servicio-los-pines-como-proyección):
  **Los marcadores en un servicio.** Datos planos en una señal raíz que
  sobrevive a la navegación, y un `effect` que dibuja los pines a partir de ella.
- [Módulo MP14](#módulo-mp14-persistedsignal-guardar-en-localstorage-sin-pensar-en-ello):
  **Guardar en `localStorage`.** Una función que devuelve una señal que lee al
  crearse y escribe con un `effect`; qué se persiste y qué no.
- [Módulo MP15](#módulo-mp15-la-última-vista-de-cada-mapa-guardada): **La
  última vista de cada mapa.** Zoom y centro persistidos por página, y el centro
  guardado como `[center]` inicial de `app-map`.
- [Módulo MP16](#módulo-mp16-las-clases-de-los-badges-con-una-sola-fuente):
  **Las clases de los badges con una sola fuente.** Un `Record<ColorKey, string>`
  con las clases escritas enteras, `[class]` en la plantilla y adiós al `@source`.
- [Módulo MP17](#módulo-mp17-un-pipe-propio-lnglat): **Un pipe propio.**
  `lngLat` formatea un punto como «lng, lat» en las dos páginas, con el mismo
  formato que `number` y puro por defecto.
- [Resumen del refactor](#resumen-del-refactor-cómo-estaba-y-cómo-quedó):
  **Cómo estaba y cómo quedó.** Antes y después de cada cambio de MP9 a MP17, con
  su justificación, y el orden para repetirlo en otro proyecto.
- [Despliegue de la app](#despliegue-de-la-app-qué-tiene-de-diferente): **Qué
  tiene de diferente.** Qué cambia respecto de las otras apps (token público en
  el build, el worker sin hash, rutas perezosas), la configuración para que el
  mapa se vea, cómo proteger la URL del token y la documentación de Mapbox.

Cada módulo sigue el mismo orden: el problema que resuelve, el código del
repositorio, cómo funciona por dentro, errores comunes y preguntas de
entrevista con su respuesta.

Esta página es una parte de la [guía de estudio](study-guide); allí están el
mapa general y la ruta recomendada. Conviene haber visto antes la
[Parte 7: Lifecycle Hooks](07-lifecycle-hooks) (`ngAfterViewInit` y `effect`) y
el [Módulo P5 de la página CI/CD y despliegue](ci-cd-y-despliegue#módulo-p5-proteger-las-claves-env-variables-y-proxy),
que explica cómo las otras apps guardan una clave en `.env` y la agregan con un
proxy para que nunca llegue al navegador: aquí se verá por qué con Mapbox no se
puede hacer eso.

---

<!-- study-guide:section:maps-mp1-mapbox-key -->

## Módulo MP1: La clave de Mapbox y el script set-envs

**La clave de Mapbox viaja al navegador, y eso cambia todo lo que las partes
anteriores enseñaron sobre claves.** Este módulo explica qué token usar, por
qué no sirve un proxy y cómo un script genera los `environments` sin subir el
token a git.

### El problema

Para dibujar el mapa, Mapbox pide un **token**: un texto largo que dice de qué
cuenta es la petición (y a quién cobrarle). Hay que resolver dos cosas a la vez:
que el token **no se suba a git** y que **llegue al navegador**, porque Mapbox lo
necesita allí.

En las partes anteriores la clave nunca llegaba al navegador: un proxy la
agregaba en el servidor (la receta completa, con `.env`, variables de entorno y
el proxy de Nginx, está en el
[Módulo P5 de la página CI/CD y despliegue](ci-cd-y-despliegue#módulo-p5-proteger-las-claves-env-variables-y-proxy)).
Aquí no se puede: Mapbox GL JS pide los pedazos del mapa (los *tiles*) **directo
desde el navegador**, con el token en cada petición. Si pasara por un proxy,
habría que reenviar también el estilo, las fuentes y los íconos.

### Dos tipos de token

Mapbox tiene dos tipos y se distinguen por el principio del texto:

| Token | Empieza con | ¿Puede ir en el navegador? |
| ----- | ----------- | -------------------------- |
| Público | `pk.` | Sí, está hecho para eso |
| Secreto | `sk.` | **Nunca** |

Como un token público acaba dentro del JavaScript que baja cualquiera que abra
la página, no se protege escondiéndolo, sino **limitándolo**: en tu cuenta de
Mapbox puedes restringir el token a ciertas direcciones (`localhost:4200` y tu
dominio) y poner alertas de uso. Así, si alguien lo copia, no le sirve en otro
sitio.

### El código del repositorio

El token vive en un archivo `.env` (que git ignora). La plantilla
[`.env.template`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/.env.template)
sólo dice qué variable existe, sin valor:

```text
MAPBOX_KEY=your_mapbox_key_here
```

Un script de Node,
[`set-envs.mjs`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/scripts/set-envs.mjs),
lee esa variable y **genera** los archivos de `environments`:

```js
import { existsSync, writeFileSync, mkdirSync } from 'fs'

// Node loads .env by itself (no dotenv needed); in CI the variables come from the environment
if (existsSync('.env')) process.loadEnvFile()

const envDir = './src/environments'

const targetPath = `${envDir}/environment.ts`
const targetPathDev = `${envDir}/environment.development.ts`
const mapboxKey = process.env['MAPBOX_KEY']

if (!mapboxKey) {
  throw new Error('MAPBOX_KEY is not defined in the environment variables.')
}

const envFileContent = `export const environment = {
  mapboxKey: '${mapboxKey}'
}
`
// Create the environments directory if it doesn't exist and write the environment files
mkdirSync(envDir, { recursive: true })
writeFileSync(targetPath, envFileContent)
writeFileSync(targetPathDev, envFileContent)
```

El resultado, `src/environments/environment.ts`, es un objeto con el token, que
el componente importa con el alias `@environments/environment`:

```ts
export const environment = {
  mapboxKey: '<el token>'
}
```

Como esos archivos contienen el token, **no van en git**. El `.gitignore` de la
carpeta lo dice:

```gitignore
# Generated by scripts/set-envs.mjs from .env (they contain the Mapbox key)
/src/environments/
```

Para no tener que acordarse de correr el script, `package.json` lo engancha a
los comandos de siempre:

```json
"set-envs": "node ./scripts/set-envs.mjs",
"prestart": "npm run set-envs",
"start": "ng serve",
"prebuild": "npm run set-envs",
"build": "ng build",
"prewatch": "npm run set-envs",
"watch": "ng build --watch --configuration development",
```

Y el `Dockerfile` recibe la variable para que el build en **Coolify** también
pueda generar los archivos. Coolify es el panel que el autor usa para compilar y
publicar cada app en un dominio propio: con cada push construye la imagen de
Docker y la pone a servir. Cualquier otro hosting que construya una imagen de
Docker hace lo mismo; lo que importa es que la variable exista cuando corre el
build:

```dockerfile
# The build generates src/environments/ from this variable (see scripts/set-envs.mjs).
ARG MAPBOX_KEY
ENV MAPBOX_KEY=$MAPBOX_KEY
RUN npm run build
```

### Cómo funciona por dentro

```text
.env  ──►  scripts/set-envs.mjs  ──►  src/environments/environment.ts
(local)    (lo corre prestart          (no va en git)        │
            o prebuild)                                      ▼
                                          import { environment } from '@environments/environment'
```

La cadena funciona sola gracias a los scripts `pre…` de npm: si existe un
script llamado `prestart`, npm lo ejecuta **solo, antes** de `start`, y por eso
`npm start` y `npm run build` generan los archivos sin que lo pidas (para
generarlos sin arrancar nada: `npm run set-envs`). El script lee el `.env` con
`process.loadEnvFile()`: Node sabe hacerlo por sí mismo, así que no hace falta
instalar `dotenv`, y el `if (existsSync('.env'))` evita el error cuando no hay
archivo, porque en Docker y en CI la variable llega directo del entorno. Si no
hay `MAPBOX_KEY`, el script **falla a propósito**: es mejor que se corte el
build a publicar un mapa sin token.

En Coolify, la variable `MAPBOX_KEY` se crea con la opción *Available at
Buildtime* («disponible en el build»): sin ella, Coolify sólo pasa la variable
al contenedor ya construido, y aquí hace falta **antes**, cuando `npm run build`
genera los `environments`. En la [Parte 3 (GIFs App)](03-gifs-app), la
[Parte 4 (Country App)](04-country-app) y la
[Parte 6 (Reactive Forms App)](06-reactive-forms-app) es al revés (**sin** esa
opción), porque allí la clave la lee Nginx al arrancar el contenedor; aquí la
usa el build.

Esta app es la excepción a la regla de las otras: en las partes 3, 4 y 6 los
`environment*.ts` **sí** van en git, porque no llevan ninguna clave.

### Errores comunes

- **Usar un token `sk.` en el navegador.** Es un secreto y quedaría a la vista
  de todos. Usa siempre un `pk.`.
- **Dejar el token público sin restricciones.** Funciona, pero cualquiera que lo
  copie lo puede usar en su propio sitio y gastar tu cuota. Restríngelo por
  dirección.
- **Correr el script desde otra carpeta.** Lee `.env` y escribe `src/environments/`
  respecto a la carpeta donde estás. Ejecútalo dentro de `08-maps-app/`, con
  `npm run set-envs`.
- **Escribir `set-envs.js` en vez de `set-envs.mjs`.** El archivo usa `import`,
  así que es un módulo de ES y se llama `.mjs`; con otro nombre, Node no lo
  encuentra.
- **Olvidar *Available at Buildtime* en Coolify.** Sin esa opción, el build no ve
  la variable y se corta con el mensaje del script.
- **Crear la variable después del primer despliegue.** Hay que crearla antes: sin
  ella el build falla y queda publicada la versión anterior.

### Resumen

El token de Mapbox va en el navegador, así que debe ser público (`pk.`) y
estar restringido por dirección. El camino es `.env` (ignorado) →
`set-envs.mjs` → `src/environments/` (ignorado), y `prestart`, `prebuild` y
`prewatch` lo generan solos. En Coolify, la variable se crea con *Available at
Buildtime*.

### Preguntas de entrevista

#### 1. ¿Por qué esta app no usa un proxy para la clave, como las partes 3 y 4?

**Respuesta:**

Porque Mapbox GL JS pide los tiles directo desde el navegador con el token en
cada petición, así que el token tiene que estar en el navegador de todos modos
(en GIFs App y Country App la clave la agregaba un proxy en el servidor y nunca
salía de ahí).
Un proxy obligaría a reenviar también estilos, fuentes e íconos. Lo que protege
aquí es usar un token público (`pk.`) restringido por dirección, no esconderlo.

#### 2. ¿Qué diferencia hay entre un token `pk.` y uno `sk.`, y cómo proteges el público?

**Respuesta:**

El `pk.` está pensado para ir en el navegador; el `sk.` da permisos de
administración y nunca debe salir del servidor. Al `pk.` se le restringe la
dirección desde la que puede usarse (`localhost:4200` y el dominio de la app) y
se configuran alertas de uso, así que copiarlo no le sirve a un tercero.

#### 3. ¿Por qué `src/environments/` está en el `.gitignore` aquí y en otras apps no?

**Respuesta:**

Porque aquí esos archivos contienen el token y en las otras no llevan ninguna
clave (la clave va por el proxy). Lo que se sube es la receta para generarlos
(`set-envs.mjs` y `.env.template`), no el resultado.

#### 4. ¿Cómo llega el token al build en Coolify?

**Respuesta:**

La variable `MAPBOX_KEY` se crea en Coolify con *Available at Buildtime*.
Coolify se la pasa al `Dockerfile` como argumento (`ARG`), el `Dockerfile` la
convierte en variable de entorno (`ENV`) y `prebuild` ejecuta `set-envs.mjs`, que
genera `src/environments/` antes de `ng build`.

#### 5. ¿Para qué sirve el prefijo `pre` en `prestart` y `prebuild`?

**Respuesta:**

npm ejecuta automáticamente el script `preX` justo antes del script `X`. Así
`npm start` y `npm run build` generan los archivos de `environments` sin que
nadie tenga que recordarlo.

<!-- /study-guide:section:maps-mp1-mapbox-key -->

<!-- study-guide:section:maps-mp2-map-on-screen -->

## Módulo MP2: El mapa en pantalla

**Un mapa de Mapbox necesita un `div` real con alto, y Angular no lo tiene
listo hasta `ngAfterViewInit`.** Lo que sigue crea el mapa en ese momento, le pone
un pin, lo libera al salir y cuenta los dos tropiezos del build de producción.

### El problema

Mapbox no se puede usar como un componente de Angular: es una librería que
necesita **un elemento real de la página** donde dibujar. Eso trae tres
preguntas: ¿cuándo existe ese elemento?, ¿cómo lo encuentro? y ¿quién limpia el
mapa cuando el usuario se va?

### El código del repositorio

> **Versión antes del refactor.** Los fragmentos de
> `fullscreen-map-page.component.ts` y de su plantilla de este módulo son la
> primera versión de la página, que creaba el mapa a mano. El código actual está
> en `src/app/maps/components/map/map.component.ts` (`app-map`), con las mismas
> líneas; el cambio se explica en el
> [Módulo MP10](#módulo-mp10-el-mapa-como-componente-app-map), más adelante. La
> página de hoy sólo pone `<app-map>` y enlaza `[(zoom)]`, `(centerChange)` y
> `(mapReady)` ([Módulo MP11](#módulo-mp11-fullscreen-sobre-app-map-zoom-y-mapready)).
> Lo que se explica acá es lo que sigue pasando adentro del componente.

Primero, el CSS de la librería. Sin él, los controles y los pines se ven rotos.
Se carga en `angular.json`, antes de los estilos de la app:

```json
"styles": [
  "node_modules/mapbox-gl/dist/mapbox-gl.css",
  "src/tailwind.css",
  "src/styles.scss"
]
```

La plantilla de
[`fullscreen-map-page.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/fullscreen-map-page/fullscreen-map-page.component.html)
tiene un `div` vacío (el control de zoom se explica en el
[Módulo MP3](#módulo-mp3-el-zoom-una-señal-un-effect-y-los-eventos-del-mapa)):

```html
<!-- Mapbox draws the map inside this div; it needs a height, or the map is invisible -->
<div #map class="map-container"></div>
```

La clase `map-container` está en `src/styles.scss` (es global porque la usan
las dos páginas con mapa) y le da el tamaño: todo el ancho y el alto de la
ventana menos el navbar de 64 px. El `$header-height` vive en
`src/styles/_tokens.scss` y `styles.scss` lo trae con
`@use 'styles/tokens' as *;`:

```scss
.map-container {
  width: 100%;
  // Subtract the height of the header (64px) from the viewport height
  height: calc(99vh - #{$header-height});
}
```

Y el componente,
[`fullscreen-map-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/fullscreen-map-page/fullscreen-map-page.component.ts)
(aquí se omiten el zoom, las coordenadas y los controles, que son de los módulos
siguientes). Fíjate en el `import`: Mapbox no se importa de `mapbox-gl` sino de
un archivo propio, `mapbox.utils.ts`; el motivo está en «Errores comunes»:

```ts
import mapboxgl from '../../utils/mapbox.utils'
import { environment } from '@environments/environment'
import { FS_MAP_CONFIG, FS_MARKER_CONFIG } from '../../constants/fullscreen.constants'

export default class FullscreenMapPageComponent implements AfterViewInit {
  // The <div #map> where Mapbox draws the map. It must exist in the DOM before the map is created
  private readonly mapContainer = viewChild.required<ElementRef<HTMLDivElement>>('map')
  private readonly destroyRef = inject(DestroyRef)
  // ... las señales del zoom y de las coordenadas

  // The view is ready here, so the map container already exists
  ngAfterViewInit(): void {
    // The public token (pk.) generated by scripts/set-envs.mjs from MAPBOX_KEY
    mapboxgl.accessToken = environment.mapboxKey
    const mapContainer = this.mapContainer().nativeElement

    if (!mapContainer) return

    const map = new mapboxgl.Map({
      container: mapContainer,
      style: FS_MAP_CONFIG.style,
      center: FS_MAP_CONFIG.center, // [lng, lat]
      zoom: this.zoomLevel(),
      pitch: FS_MAP_CONFIG.pitch,
    })
    // The pin: it is only visible once it is added to the map. Nothing reads it afterwards,
    // so there is no variable to keep
    new mapboxgl.Marker({
      color: FS_MARKER_CONFIG.color,
      draggable: FS_MARKER_CONFIG.draggable,
    })
      .setLngLat(FS_MARKER_CONFIG.position)
      .addTo(map)

    this.mapListeners(map)
    // Free the map (and its WebGL context) when the user leaves the page
    this.destroyRef.onDestroy(() => map.remove())
  }
}
```

Los valores iniciales no están en el componente. La base compartida está en
[`map.constants.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/constants/map.constants.ts),
con sus tipos en
[`mapbox.interfaces.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/interfaces/mapbox.interfaces.ts):

```ts
// A point on the map: [longitude, latitude]
export type Location = [number, number]

// Base map shared by the pages: Mapbox streets style, centered on COORDINATES;
// zoom goes from 0 (the world) to 22 (a building); pitch is the tilt in degrees,
// 0 = seen from above (the houses page passes its own)
export const MAP_CONFIG: MapOptions = {
  style: 'mapbox://styles/mapbox/streets-v12',
  center: COORDINATES,
  zoom: 15,
  pitch: 0,
}

// Base marker: the default Mapbox pin, red and fixed
export const MARKER_CONFIG: MarkerOptions = {
  color: 'red',
  position: COORDINATES,
  draggable: false,
}
```

Y cada página tiene su propio archivo que parte de esa base y cambia sólo el
centro. El de esta página es
[`fullscreen.constants.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/constants/fullscreen.constants.ts):

```ts
// Fullscreen page: the shared config, centered on Barquisimeto, with the default red pin
export const FS_COORDINATES: Location = LOCATIONS['BTO']
export const FS_MAP_CONFIG: MapOptions = { ...MAP_CONFIG, center: FS_COORDINATES }

export const FS_MARKER_CONFIG: MarkerOptions = { ...MARKER_CONFIG, position: FS_COORDINATES }
```

`LOCATIONS` es un diccionario de lugares (`FKH`, `BTO`, `HTX`, `SMO`) que vive
en `map.constants.ts`; los tres puntos (`...MAP_CONFIG`) copian la base y lo
que viene después la pisa. El `pitch` (la inclinación del mapa en grados) se
explica en el [Módulo MP9](#módulo-mp9-limpieza-antes-del-refactor), más
adelante; por ahora, 0 es «visto desde arriba».

### Cómo funciona por dentro

Piensa en una televisión: Mapbox es la señal y el `div` es la pantalla. Sin
pantalla no hay dónde dibujar, y una pantalla sin alto no se ve. La comparación
se queda corta en algo: la «pantalla» la crea Angular, no tú, así que tienes que
esperar a que exista.

| Pieza | Para qué sirve |
| ----- | -------------- |
| `#map` y `viewChild.required` | Angular te entrega el `div` de la plantilla. `.required` avisa si no existe, y `.nativeElement` es el elemento real del navegador |
| `ngAfterViewInit` | Es el momento en que la vista ya está dibujada y el `div` existe (el orden de todos los hooks, con un ejemplo que los imprime, está en el [Módulo LH1 de la Parte 7 (Lifecycle Hooks)](07-lifecycle-hooks#módulo-lh1-el-orden-de-los-hooks-del-ciclo-de-vida)). En el constructor todavía no |
| `mapboxgl.accessToken` | Le dice a la librería con qué token pedir los datos (hoy se pone una sola vez en `mapbox.utils.ts`, [Módulo MP10](#módulo-mp10-el-mapa-como-componente-app-map)) |
| `new mapboxgl.Map({...})` | Crea el mapa dentro de `container`, con un estilo, un centro y un zoom |
| `new mapboxgl.Marker(...)` | Crea el pin; no se ve hasta que le haces `.addTo(map)` |
| `map.remove()` | Destruye el mapa y libera su memoria gráfica |

`destroyRef.onDestroy(...)` registra una función que Angular llama justo antes
de destruir el componente. Sin ella, cada vez que el usuario sale de la página y
vuelve quedaría un mapa más en memoria.

El orden de las coordenadas es **`[longitud, latitud]`**, al revés que en Google
Maps. La longitud va primero.

### Errores comunes

- **No cargar el CSS de Mapbox.** El mapa se dibuja, pero con los controles
  desordenados.
- **Un contenedor sin alto.** El mapa existe pero mide cero y no se ve. Por eso la
  clase `map-container` de `styles.scss` fija el alto.
- **Poner la latitud primero.** Un pin en Los Ángeles aparece en medio del
  océano: Mapbox espera `[lng, lat]`.
- **No llamar a `map.remove()`.** El navegador limita cuántos contextos gráficos
  puede tener abiertos y la página termina fallando después de navegar varias
  veces.
- **Que el mapa quede vacío al guardar un estilo.** Con `ng serve`, Angular
  parchea la página en caliente (HMR) sin recargarla; el mapa se crea una sola
  vez, al cargar, y a veces no se vuelve a crear. Se nota porque el `div` sigue
  ahí pero sin el `<canvas>` adentro. Se arregla arrancando con
  `npx ng serve --no-hmr`: cada cambio recarga la página completa y el mapa se
  crea siempre.
- **Cada recarga cuenta como una carga de mapa.** Mapbox cobra por cada mapa que
  se crea y el plan gratuito tiene un tope mensual (el número vigente está en tu
  cuenta). Para desarrollar sobra, pero conviene poner una alerta de uso.
- **Que el build de producción falle por el tamaño.** Mapbox pesa unos 1,7 MB y
  Angular corta el build si lo que se descarga al inicio pasa el tope de 1 MB
  (el aviso salta a los 500 kB). Se arregla cargando las páginas de forma
  perezosa en `app.routes.ts`, con `loadComponent: () => import(...)`: así Mapbox
  no está en el paquete inicial y sólo se baja al entrar a una página con mapa.
  Para eso cada página lleva `export default class` (es la forma que pide
  `loadComponent` con un `import` sin llaves). Con las rutas perezosas el inicio
  de esta app pesa unos 350 kB y Mapbox queda en un paquete aparte.
- **Que el mapa funcione con `ng serve` y falle en el sitio publicado.** En la
  consola del navegador aparecen errores como `$ is not defined` o
  `B is not defined`, y el mapa se ve a medias. Mapbox hace su trabajo pesado en un
  proceso aparte del navegador (un *web worker*) y lo arma con el texto de sus
  propias funciones. El build de producción reescribe y acorta ese texto, y el
  worker queda con piezas que ya no existen. El build de desarrollo no lo toca, por
  eso allí todo anda. La solución que da Mapbox es su versión «CSP», que carga el
  worker desde un archivo ya hecho (`mapbox-gl-csp-worker.js`). Aquí se resuelve
  en tres lugares: `angular.json` copia ese archivo a la raíz del sitio, un archivo
  pequeño
  ([`mapbox.utils.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/utils/mapbox.utils.ts))
  importa la versión CSP y le indica dónde está el worker, y las páginas importan
  Mapbox desde ahí y no desde `mapbox-gl`. Nginx sirve ese archivo con
  `Cache-Control: no-cache`, porque su nombre no cambia entre versiones.

### Resumen

Hacen falta un `div` con alto, `viewChild` para encontrarlo, `ngAfterViewInit`
para esperar a que exista y `new mapboxgl.Map` para dibujar. El CSS de la
librería va en `angular.json`, las coordenadas son `[lng, lat]` y
`map.remove()` libera el mapa al destruir el componente.

### Preguntas de entrevista

#### 1. ¿Por qué el mapa se crea en `ngAfterViewInit` y no en el constructor o en `ngOnInit`?

**Respuesta:**

Porque Mapbox necesita el `div` ya dibujado en la página. En el constructor y en
`ngOnInit` la vista todavía no existe, así que `viewChild` no tiene el elemento.
`ngAfterViewInit` es el primer momento en que está garantizado.

#### 2. ¿Qué te devuelve `viewChild.required` y por qué hace falta `.nativeElement`?

**Respuesta:**

Devuelve una señal con un `ElementRef`, que es el envoltorio que Angular pone
alrededor del elemento. `.nativeElement` es el elemento real del navegador (un
`HTMLDivElement`), que es lo que Mapbox necesita como `container`. `.required`
lanza un error si el elemento no existe, en vez de devolver `undefined`.

#### 3. ¿Qué pasa si no llamas a `map.remove()` al salir de la página?

**Respuesta:**

El mapa sigue vivo en memoria con su contexto gráfico (WebGL). Cada vez que se
entra a la página se crea otro y el navegador acaba por no poder abrir más:
fugas de memoria y mapas en blanco. `DestroyRef.onDestroy` es el lugar para
limpiarlo.

#### 4. ¿En qué orden se pasan las coordenadas a Mapbox?

**Respuesta:**

`[longitud, latitud]`: longitud primero, al revés que Google Maps. En el
repositorio el tipo `Location = [number, number]` lo deja anotado para no
confundirse. El mismo archivo define también `Coordinates`, la misma posición
escrita con nombres (`{ lng, lat }`), que el componente usa para guardar el
centro del mapa.

#### 5. ¿Qué es el HMR y por qué puede dejar el mapa vacío?

**Respuesta:**

HMR (*Hot Module Replacement*) es la función de `ng serve` que, al guardar un
archivo, cambia sólo esa pieza en la página sin recargarla. El mapa se crea una
sola vez al cargar la página, así que, si el componente se parchea sin
recargar, a veces no se vuelve a crear. Es un asunto del desarrollo y no afecta
al sitio publicado; con `ng serve --no-hmr` desaparece.

<!-- /study-guide:section:maps-mp2-map-on-screen -->

<!-- study-guide:section:maps-mp3-zoom -->

## Módulo MP3: El zoom: una señal, un effect y los eventos del mapa

**Dos controles que muestran el mismo número necesitan una sola fuente de
verdad.** Este módulo conecta el deslizador y el mapa a una señal, con un
`effect` en una dirección y el evento `zoomend` en la otra, y explica por qué
no hay bucle.

### El problema

El zoom lo puede cambiar el usuario de dos maneras: moviendo el deslizador de la
pantalla o haciendo zoom en el mapa (rueda del ratón, botones o doble clic). Los
dos tienen que mostrar **el mismo número**. Si cada uno guardara su propio valor,
acabarían contradiciéndose.

La solución es tener **un solo valor**, una señal, y dos caminos:

```text
deslizador ──► zoomLevel (señal) ──► effect ──► map.zoomTo(...)    el mapa se mueve
mapa (zoomend) ──► zoomLevel (señal) ──► el deslizador y el número se actualizan
```

### El código del repositorio

> **Versión antes del refactor.** Los fragmentos de
> `fullscreen-map-page.component.ts` de este módulo son la primera versión de la
> página, que creaba el mapa a mano. El código actual está repartido: la señal
> `map`, el `effect` y el listener `zoomend` viven en
> `src/app/maps/components/map/map.component.ts` (`app-map`), con las mismas
> líneas, y el cambio se explica en el
> [Módulo MP10](#módulo-mp10-el-mapa-como-componente-app-map), más adelante; la
> página conserva `zoomLevel` y `zoomLevelHandler`, enlaza el zoom con `[(zoom)]`
> ([Módulo MP11](#módulo-mp11-fullscreen-sobre-app-map-zoom-y-mapready)) y, desde el
> [Módulo MP15](#módulo-mp15-la-última-vista-de-cada-mapa-guardada), `zoomLevel`
> es una señal persistida. Lo que se explica acá es lo que sigue pasando adentro
> del componente.

En
[`fullscreen-map-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/fullscreen-map-page/fullscreen-map-page.component.ts),
las dos señales y el `effect` (de deslizador a mapa):

```ts
// The map lives in a signal so the effect below can react when it is ready (null until then)
map = signal<mapboxgl.Map | null>(null)
// Single source of truth for the zoom: the slider and the map both read and write it
zoomLevel = signal(FS_MAP_CONFIG.zoom)
// Slider -> map: every time zoomLevel changes, move the map to that zoom
zoomEffect = effect(() => {
  if (!this.map()) return

  // zoomTo is a Mapbox GL JS method to smoothly animate the map to a specified zoom level
  this.map()!.zoomTo(this.zoomLevel())
})
```

El método que recibe el valor del deslizador y el que escucha al mapa (de mapa a
deslizador):

```ts
// Called by the slider: saves the new value (an <input> gives a string, hence Number)
zoomLevelHandler(value?: number) {
  if (value !== undefined) {
    this.zoomLevel.set(Number(value))
  }
  return this.zoomLevel()
}

mapListeners(map: mapboxgl.Map) {
  // Map -> slider: when the user zooms with the wheel or the +/- buttons, update the signal.
  // If the new value equals the current one the signal does not notify, so there is no loop
  map.on('zoomend', (event) => {
    const newZoomLevel = map.getZoom()
    this.zoomLevel.set(newZoomLevel)
  })

  // Shows the real reason in the console when the map does not load
  // (invalid token, blocked request, style not found...)
  map.on('error', (event) => console.error('Mapbox error:', event.error))

  // ... the 'moveend' and 'load' listeners and the native controls: Módulo MP5

  // Publish the map so the effect can start using it
  this.map.set(map)
}
```

Y el deslizador en la plantilla:

```html
<!-- #txtZoom is a reference to this input, so (input) can read its current value -->
<input
  type="range"
  min="1"
  max="19"
  [value]="zoomLevel()"
  (input)="zoomLevelHandler(+txtZoom.value)"
  class="range range-primary"
  #txtZoom
/>
```

El número que se ve junto al título sale de `{{ zoomLevel() | number: '1.0-0' }}`:
el pipe `number` lo muestra sin decimales (con la rueda el zoom puede valer 15,37).

### Cómo funciona por dentro

**¿Por qué el mapa va dentro de una señal?** Porque un `effect` sólo se entera de
lo que cambia si lee una señal. El mapa no existe hasta `ngAfterViewInit`, así
que empieza en `null`; cuando `mapListeners` hace `this.map.set(map)`, el
`effect` se vuelve a ejecutar y ya puede usarlo. (Qué es un `effect` y en qué
momento corre respecto de los hooks se explica en el
[Módulo LH1 de la Parte 7 (Lifecycle Hooks)](07-lifecycle-hooks#módulo-lh1-el-orden-de-los-hooks-del-ciclo-de-vida).)

**Qué lee el `effect` cada vez.** La primera vez, `this.map()` es `null` y el
`effect` sale con el `return`: sólo se suscribió a `map`. Cuando el mapa llega,
corre otra vez, lee también `zoomLevel()` y desde entonces reacciona a los dos.

**Por qué no hay un bucle infinito.** Mover el deslizador cambia `zoomLevel`, el
`effect` hace `zoomTo`, el mapa termina de moverse y dispara `zoomend`, que
vuelve a escribir `zoomLevel`. Pero ese valor ya es el mismo, y una señal no
avisa cuando se le escribe lo que ya tiene. Ahí se corta.

**`zoomend` y no `zoom`.** El evento `zoom` se dispara muchas veces mientras el
mapa se anima; `zoomend` sólo cuando el zoom terminó, sea por la rueda, por los
botones o por nuestro propio `zoomTo`.

**El deslizador.** `[value]="zoomLevel()"` lleva la señal hacia el `input`, y
`(input)` lleva el valor del `input` hacia la señal. `#txtZoom` es una
referencia a ese elemento para leer `txtZoom.value`; como un `input` entrega
texto, se convierte a número con `+` y con `Number(...)`.

### Errores comunes

- **Escuchar `zoom` en vez de `zoomend`.** Actualizas la señal decenas de veces
  por segundo y el `effect` empieza a pelearse con la animación.
- **Guardar el mapa en una propiedad normal.** El `effect` no se entera cuando
  llega y el deslizador no mueve el mapa.
- **Olvidar convertir a número.** El `input` entrega `"10"` (texto) y `zoomTo`
  espera un número.
- **Quitar el `if (!this.map()) return`.** Antes de que exista el mapa el
  `effect` intentaría usar `null` y fallaría. El `!` de `this.map()!` es seguro
  sólo por ese `if`.

### Resumen

Una señal (`zoomLevel`) es la única fuente de verdad del zoom. Del deslizador
al mapa va un `effect` con `zoomTo`; del mapa al deslizador, el evento `zoomend`
con `zoomLevel.set(...)`. El mapa vive en una señal para que el `effect` se
entere de cuándo llega.

### Preguntas de entrevista

#### 1. ¿Por qué el mapa se guarda en una señal y no en una propiedad normal?

**Respuesta:**

Porque el `effect` sólo reacciona a las señales que lee. El mapa se crea después
(en `ngAfterViewInit`); si estuviera en una propiedad normal, el `effect` nunca
se enteraría de que ya existe. Con una señal que empieza en `null`, el `effect`
vuelve a correr cuando se publica el mapa.

#### 2. ¿Por qué no se genera un bucle entre el `effect` y el evento `zoomend`?

**Respuesta:**

Porque una señal no notifica cuando se le escribe un valor igual al actual. El
`effect` mueve el mapa a ese zoom, `zoomend` escribe ese mismo valor y la señal
no cambia, así que el `effect` no vuelve a ejecutarse.

#### 3. ¿Por qué se escucha `zoomend` y no `zoom`?

**Respuesta:**

`zoom` se dispara en cada fotograma de la animación; `zoomend`, una sola vez al
terminar. Escuchar `zoom` actualizaría la señal muchas veces por segundo y haría
que el `effect` interrumpiera la animación con nuevos `zoomTo`.

#### 4. ¿Qué lee el `effect` la primera vez que corre?

**Respuesta:**

Sólo `this.map()`. Como todavía es `null`, sale con el `return` antes de llegar a
`this.zoomLevel()`, así que en esa primera ejecución depende únicamente del mapa.
Cuando se publica el mapa, corre de nuevo, lee las dos señales y desde entonces
reacciona a ambas.

<!-- /study-guide:section:maps-mp3-zoom -->

<!-- study-guide:section:maps-mp4-title-strategy -->

## Módulo MP4: El título de la página con TitleStrategy

**Un navbar que vive fuera del `router-outlet` no sabe en qué ruta está.** Este
módulo le avisa con una `TitleStrategy` propia, que guarda el título de la ruta
en una señal y escribe la pestaña del navegador.

### El problema

El navbar muestra el título de la página donde estás («Fullscreen Map», «Markers
Map»…). Cada ruta ya lo trae en `app.routes.ts`:

```ts
{
  path: 'fullscreen',
  loadComponent: () => import('./maps/pages/fullscreen-map-page/fullscreen-map-page.component'),
  title: 'Fullscreen Map',
},
```

La pregunta es cómo leerlo **desde el navbar**. En el
[Módulo PP1 de la Parte 5 (Pipes App)](05-pipes-app#módulo-pp1-pipes-de-texto-y-el-título-de-la-ruta)
un componente de página lo leía con `this.route.snapshot.title` y lo mostraba
en su propio encabezado. En el navbar eso no funciona.

Piensa en un edificio. Las páginas son las **salas** y el `<router-outlet>` es
la puerta por donde se cambia de sala. El navbar está en el **vestíbulo**, fuera
de las salas. El `ActivatedRoute` que se inyecta en un componente es el de la
sala donde vive; el navbar, que vive en el vestíbulo, recibe la ruta raíz, que no
tiene título. Además, `snapshot` es una foto tomada una vez, y el navbar no se
vuelve a crear al navegar, así que la foto quedaría vieja.

### Tres maneras de resolverlo

| Manera | Cómo | Cuándo conviene |
| ------ | ---- | --------------- |
| `snapshot.title` | Una foto de la ruta al crear el componente | Un componente **de página**, que se crea al entrar a la ruta |
| Escuchar los eventos del router | `router.events` + `NavigationEnd`, y leer la ruta activa | Un componente fijo fuera del outlet. Funciona, pero hay que escribir el recorrido a mano |
| `TitleStrategy` | El router le avisa a una clase propia en cada navegación | Lo más limpio: el título ya viene calculado y se comparte con quien lo necesite |

Las dos primeras quedan comentadas en
[`navbar.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/shared/components/navbar/navbar.component.ts)
como referencia (la primera, que busca el título comparando la URL con la lista
de rutas, es frágil: falla con parámetros y con rutas hijas). La que se usa es
la tercera.

### El código del repositorio

[`app-title-strategy.service.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/shared/services/app-title-strategy.service.ts)
es una clase que extiende `TitleStrategy`:

```ts
@Service()
export class AppTitleStrategy extends TitleStrategy {
  // Angular service that writes the browser tab title (document.title).
  private readonly title = inject(Title)
  // Title of the current page ("Home"), so other components (the navbar) can read it.
  readonly pageTitle = signal(DEFAULT_TITLE)

  // The router calls this after every navigation.
  override updateTitle(snapshot: RouterStateSnapshot) {
    // buildTitle returns the `title` of the active route, or undefined if it has none.
    const routeTitle = this.buildTitle(snapshot) ?? DEFAULT_TITLE
    // The navbar shows only the page title; the browser tab adds the app name in front
    const fullTitle = `${DEFAULT_TITLE} - ${routeTitle}`
    this.pageTitle.set(routeTitle)
    this.title.setTitle(fullTitle)
  }
}
```

Se le avisa al router que use esta clase en
[`app.config.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/app.config.ts):

```ts
// TitleStrategy is the router's base class that decides the document title on every navigation.
// Here we tell the router to use our AppTitleStrategy instead of the default one,
// so the same instance (and its pageTitle signal) is shared with the rest of the app.
{ provide: TitleStrategy, useExisting: AppTitleStrategy },
```

Y el navbar sólo lee la señal:

```ts
// 3. Title strategy (the one in use): the router already computes the title on each navigation,
//    so we just read the signal that AppTitleStrategy keeps up to date. No router events needed.
pageTitle = inject(AppTitleStrategy).pageTitle
```

```html
<a class="btn btn-ghost text-xl">{{ pageTitle() }}</a>
```

### Cómo funciona por dentro

`TitleStrategy` es una clase abstracta del router: una plantilla base que no
se usa directamente. Tú creas una clase que la extiende y completas lo que
falta, `updateTitle`. Angular ya trae una por defecto (`DefaultTitleStrategy`)
que pone el `title` de la ruta en la pestaña del navegador, y por eso tus
títulos ya aparecían en la pestaña sin hacer nada.

`updateTitle(snapshot)` es el método que el router llama después de cada
navegación. Aquí hace dos cosas: guarda el título de la ruta en la señal
`pageTitle` (para el navbar) y escribe «Angular Maps - Título» en la pestaña.
Para saber cuál es el título usa `buildTitle(snapshot)`, que ya viene en la
clase base: recorre las rutas hasta la activa y devuelve su `title`, también
cuando es un título calculado; si la ruta no tiene, devuelve `undefined`, y por
eso el `?? DEFAULT_TITLE`. La pestaña la escribe `Title`, un servicio de Angular
que cambia `document.title`.

Falta decirle al router que use esta clase. La línea
`{ provide: TitleStrategy, useExisting: AppTitleStrategy }` dice: «cuando el
router pida una `TitleStrategy`, dale la instancia de `AppTitleStrategy`».
`useExisting` reutiliza **la misma instancia** que se inyecta en el navbar, así
que el router y el navbar comparten la misma señal. Y `@Service()` (Angular 22)
declara la clase como servicio y Angular la provee solo, sin tener que
registrarla.

### Errores comunes

- **Usar `this.route.snapshot.title` en el navbar.** Recibe la ruta raíz y no
  tiene título.
- **Buscar el título comparando la URL** con la lista de rutas. Se rompe con
  parámetros de ruta (`/casa/5`), con parámetros de consulta (`?x=1`) y con rutas
  hijas.
- **Crear la clase y olvidar el `provide: TitleStrategy`.** El router sigue
  usando la de por defecto, `updateTitle` nunca se llama y la señal se queda con
  `DEFAULT_TITLE`.
- **Una ruta sin `title`.** No falla: `buildTitle` devuelve `undefined` y se usa
  `DEFAULT_TITLE`.

### Resumen

El navbar vive fuera del outlet, así que `snapshot.title` no le sirve. Una
clase que extiende `TitleStrategy` recibe el aviso en cada navegación, guarda
el título en una señal que el navbar lee y escribe la pestaña con un prefijo.
Se registra con `{ provide: TitleStrategy, useExisting: ... }`.

### Preguntas de entrevista

#### 1. ¿Por qué `this.route.snapshot.title` no sirve en un navbar que está fuera del `router-outlet`?

**Respuesta:**

Porque el `ActivatedRoute` que se inyecta es el de la ruta donde vive el
componente, y el navbar vive fuera del outlet, así que recibe la ruta raíz, que
no tiene título. Además `snapshot` es una foto tomada una sola vez, y el navbar no
se vuelve a crear al navegar.

#### 2. ¿Cuándo sí conviene `snapshot.title`?

**Respuesta:**

En un componente de página, que se crea al entrar a la ruta y se destruye al
salir: la foto es correcta y no hay que escuchar nada. Si la ruta tiene
parámetros y el componente puede reutilizarse sin recrearse (de `/casa/1` a
`/casa/2`), la foto queda vieja y hace falta un observable.

#### 3. ¿Qué es `TitleStrategy` y qué hace `buildTitle`?

**Respuesta:**

Es la clase base con la que el router decide el título del documento tras cada
navegación. Tú la extiendes e implementas `updateTitle(snapshot)`. `buildTitle`
viene hecho en la clase base y devuelve el título de la ruta activa, o
`undefined` si no tiene.

#### 4. ¿Para qué sirve `useExisting` en el `provide`?

**Respuesta:**

Para que el router y el resto de la app usen **la misma instancia** de
`AppTitleStrategy`. Si se usara `useClass`, el router crearía la suya y el navbar
leería la señal de otra distinta, que nunca se actualizaría.

#### 5. ¿Qué ventaja tiene `TitleStrategy` sobre escuchar `NavigationEnd`?

**Respuesta:**

El router ya calculó el título, así que no hay que filtrar eventos ni recorrer
las rutas a mano, y funciona con rutas hijas y con títulos calculados. Además deja
un solo lugar que decide el título de la pestaña y del navbar.

<!-- /study-guide:section:maps-mp4-title-strategy -->

<!-- study-guide:section:maps-mp5-coordinates-controls-reset -->

## Módulo MP5: Coordenadas, controles nativos y volver al inicio

**Casi todo lo que el panel muestra sale de un evento del mapa.** Este módulo
lee el centro con `moveend`, agrega los controles nativos con `addControl` y
vuelve al inicio con `flyTo` sin escribir ninguna señal a mano.

### El problema

Después del zoom, el panel flotante de `fullscreen` muestra tres cosas más:
las coordenadas del centro del mapa, que cambian al arrastrarlo; los botones
que trae Mapbox (zoom, brújula, pantalla completa, escala y «dónde estoy»); y
un botón **Reset** para volver al punto de partida. Las tres se resuelven con
las mismas piezas del módulo anterior: una señal, un evento del mapa y un
método de Mapbox.

### El código del repositorio

> **Versión antes del refactor.** Los fragmentos de
> `fullscreen-map-page.component.ts` y de su plantilla de este módulo son la
> primera versión de la página, que creaba el mapa a mano. El código actual: el
> listener `moveend`, el `load` y los cuatro controles están en
> `src/app/maps/components/map/map.component.ts` (`app-map`), que emite el centro
> por `(centerChange)` ([Módulo MP10](#módulo-mp10-el-mapa-como-componente-app-map)
> y [Módulo MP11](#módulo-mp11-fullscreen-sobre-app-map-zoom-y-mapready), más
> adelante); `coordinates` es hoy una señal persistida sin `null`
> ([Módulo MP15](#módulo-mp15-la-última-vista-de-cada-mapa-guardada)); y las dos
> líneas de `Lng` y `Lat` de la plantilla son una sola con el pipe `lngLat`
> ([Módulo MP17](#módulo-mp17-un-pipe-propio-lnglat)). `reset()` no cambió.

En
[`fullscreen-map-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/fullscreen-map-page/fullscreen-map-page.component.ts),
la señal del centro arranca con el centro inicial, y un listener la actualiza
cada vez que el mapa termina de moverse:

```ts
// Center of the map as { lng, lat }, shown in the controls panel; the map writes it on every move
coordinates = signal<Coordinates | null>({
  lng: FS_MAP_CONFIG.center[0],
  lat: FS_MAP_CONFIG.center[1],
})
```

```ts
// Map -> coordinates: when the user moves the map, update the coordinates signal
map.on('moveend', (event) => {
  const center = map.getCenter()
  console.log('Map center:', center)
  this.coordinates.set({ lng: center.lng, lat: center.lat })
})

// 'load' fires once, when the style and the first tiles are ready: the place to add
// layers or sources (not needed here, so it only logs)
map.on('load', (event) => {
  console.log('Map loaded:', event)
})

// Native controls: zoom and rotation (+/- and the compass), fullscreen, a scale bar
// and a "find me" button. Each one is a small widget that Mapbox draws over the map
map.addControl(new mapboxgl.NavigationControl())
map.addControl(new mapboxgl.FullscreenControl())
map.addControl(new mapboxgl.ScaleControl({ unit: 'metric' }))
map.addControl(new mapboxgl.GeolocateControl())
```

`Coordinates` es la segunda forma de escribir un punto, con nombres, en
`mapbox.interfaces.ts`; es la forma en que Mapbox devuelve el centro:

```ts
// The same point with names, as Mapbox returns it from getCenter() or getLngLat()
export interface Coordinates {
  lng: number
  lat: number
}
```

El botón para volver llama a un método que mueve el mapa; no toca las señales:

```ts
// Move the map back to the initial center and zoom. The 'moveend' and 'zoomend'
// listeners update the signals when the animation finishes
reset() {
  this.map()?.flyTo({ center: FS_MAP_CONFIG.center, zoom: FS_MAP_CONFIG.zoom })
}
```

Y la parte nueva del panel en la plantilla:

```html
<!-- Center of the map, updated by the 'moveend' listener; the number pipe keeps 4 decimals -->
<h3 class="text-lg font-bold mt-4">{{ FS_TEXTS.COORDINATES_LABEL }}</h3>
<span class="text-base-content/70 font-normal mx-4 text-sm">
  Lng: <span class="font-bold">{{ coordinates()?.lng | number: '1.4-4' }}</span>
</span>
<span class="text-base-content/70 font-normal mx-4 text-sm">
  Lat: <span class="font-bold">{{ coordinates()?.lat | number: '1.4-4' }}</span>
</span>

<!-- Flies back to the initial center and zoom; the signals follow the map, not the other way round -->
<button class="btn btn-accent mt-4 w-full" (click)="reset()">{{ FS_TEXTS.RESET }}</button>
```

Los textos (`FS_TEXTS`) viven en `fullscreen.constants.ts` y las clases del panel
son de daisyUI (el porqué de esas clases, y de los textos en constantes, está en
el [Módulo MP9](#módulo-mp9-limpieza-antes-del-refactor), más adelante).

### Cómo funciona por dentro

**Las coordenadas.** `moveend` se dispara una sola vez, cuando el mapa termina
de moverse (al soltar el arrastre o al acabar una animación). `map.getCenter()`
devuelve un objeto de Mapbox con `lng` y `lat`; se copia a un objeto propio para
que la señal guarde datos simples. El pipe `number: '1.4-4'` muestra siempre
cuatro decimales (en una coordenada, el cuarto decimal son unos 10 metros).

**Los controles.** `addControl` recibe un control ya construido y lo dibuja
sobre el mapa, arriba a la derecha si no se le dice otra cosa. Cada uno es
independiente: `NavigationControl` son los botones de zoom y la brújula,
`FullscreenControl` pone el mapa a pantalla completa, `ScaleControl` dibuja la
barra de escala (`unit: 'metric'` para metros y kilómetros) y
`GeolocateControl` pide al navegador la posición del usuario y centra el mapa
allí. Se ven bien porque el CSS de Mapbox está cargado (Módulo MP2).

**Volver al inicio.** `flyTo` anima el mapa hasta un centro y un zoom con un
vuelo en arco. Cuando termina, el mapa dispara `moveend` y `zoomend`, y los
listeners que ya existen actualizan las señales: por eso el método no hace
`zoomLevel.set(...)`. Otras dos variantes de Mapbox: `easeTo` (un desplazamiento
suave y directo) y `jumpTo` (un salto sin animación; también dispara los
eventos).

```text
Reset ──► map.flyTo({ center, zoom })
              ├─ termina el movimiento ──► 'moveend' ──► coordinates.set(...)
              └─ termina el zoom       ──► 'zoomend' ──► zoomLevel.set(...)
```

### Errores comunes

- **Escuchar `move` en vez de `moveend`.** `move` se dispara en cada fotograma
  del arrastre; actualizar una señal tantas veces por segundo redibuja el panel
  sin parar.
- **Volver al inicio escribiendo las señales.** `zoomLevel.set(15)` hace que el
  `effect` llame a `zoomTo`, que cambia el zoom pero **no el centro**. Para
  volver hay que mover el mapa y dejar que los eventos pongan al día las
  señales.
- **Controles «rotos».** Botones sin icono, apilados o fuera de lugar casi
  siempre son el CSS de Mapbox sin cargar.
- **`GeolocateControl` sin HTTPS.** El navegador sólo entrega la posición en
  páginas seguras (y en `localhost`); en un `http://` cualquiera el botón no hace
  nada.

### Resumen

El centro sale de `moveend` y `getCenter()`, pasa por la señal `coordinates` y
se muestra con el pipe `number`. `addControl` agrega los controles que trae
Mapbox y el CSS los dibuja. Para volver al inicio se mueve el mapa con `flyTo`,
y las señales siguen al mapa.

### Preguntas de entrevista

#### 1. ¿Por qué `reset()` no escribe las señales del zoom y de las coordenadas?

**Respuesta:**

Porque el mapa ya avisa cuando termina de moverse: `flyTo` dispara `moveend` y
`zoomend`, y los listeners existentes actualizan las señales. Si `reset()` las
escribiera a mano se tendría el mismo valor por dos caminos, y escribir sólo
`zoomLevel` ni siquiera movería el centro.

#### 2. ¿Qué diferencia hay entre `move` y `moveend`, y cuál usarías para mostrar el centro?

**Respuesta:**

`move` se dispara muchas veces por segundo mientras el mapa se desplaza;
`moveend`, una sola vez al terminar. Para mostrar el centro basta `moveend`:
el valor final es el que importa y no se redibuja el panel en cada fotograma.

#### 3. ¿Qué hace `addControl` y por qué hace falta el CSS de la librería?

**Respuesta:**

Dibuja un control (zoom, brújula, pantalla completa, escala, geolocalización)
como un pequeño widget sobre el mapa. Los controles son HTML que Mapbox
inyecta en el contenedor; sin su hoja de estilos quedan sin iconos ni posición.

#### 4. ¿Qué diferencia hay entre `flyTo`, `easeTo` y `jumpTo`?

**Respuesta:**

Los tres llevan el mapa a un centro y un zoom. `flyTo` lo anima con un vuelo en
arco (se aleja y vuelve a acercarse), `easeTo` lo desliza en línea recta y
`jumpTo` salta sin animación. Los tres disparan `moveend` y `zoomend` al
terminar.

<!-- /study-guide:section:maps-mp5-coordinates-controls-reset -->

<!-- study-guide:section:maps-mp6-markers -->

## Módulo MP6: Marcadores: arrastrar el pin y un pin propio

**Un marcador es un objeto propio, con sus eventos y su elemento, no una parte
del mapa.** Este módulo hace el pin arrastrable, escucha `dragend` en el
marcador y reemplaza la gota de Mapbox por una imagen propia.

### El problema

En `fullscreen` el pin está clavado donde dice la configuración. La página
`markers` responde dos preguntas nuevas: ¿cómo dejar que el usuario **arrastre**
el pin y saber dónde lo soltó?, y ¿cómo poner **una imagen propia** en vez de la
gota de Mapbox?

### El código del repositorio

> **Versión antes del refactor.** Los fragmentos de `markers-page.component.ts`
> de este módulo son la versión de la página que creaba el mapa a mano y los
> pines en `addMarker`. El código actual: el mapa está en
> `src/app/maps/components/map/map.component.ts` (`app-map`) y la página lo
> recibe por `mapReady` ([Módulo MP10](#módulo-mp10-el-mapa-como-componente-app-map)
> y [Módulo MP12](#módulo-mp12-markers-sobre-app-map-mapready-como-vía-de-escape),
> más adelante); `addMarker` y `markerListeners` son hoy `createPin` en la misma
> página, llamado desde un `effect` que dibuja los pines a partir de un servicio
> ([Módulo MP13](#módulo-mp13-markersservice-los-datos-en-un-servicio-los-pines-como-proyección)).
> Lo que se explica acá sigue valiendo: cómo se crea un marcador, cómo se
> arrastra y qué evento dispara no cambiaron. Las constantes y `createPinElement`
> sí son el código actual.

La página,
[`markers-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/markers-page/markers-page.component.ts),
monta el mapa igual que `fullscreen` (contenedor, señales, listeners, controles
y limpieza). Lo distinto es el marcador, que se crea en `addMarker` (la lista
de marcadores en la que termina se explica en el
[Módulo MP7](#módulo-mp7-una-lista-de-marcadores-agregar-con-clic-volar-borrar),
más adelante):

```ts
// The whole config object goes to Marker: it reads color, draggable and element and ignores
// the rest. Swap MK_MARKER_CONFIG for mkMarkerConfigPin() to get the custom pin
addMarker(position: mapboxgl.LngLatLike, color: string) {
  const mapboxMarker = new mapboxgl.Marker({ ...MK_MARKER_CONFIG, color })
    .setLngLat(position)
    .addTo(this.map()!)

  this.markerListeners(mapboxMarker)
  // ...
}
```

```ts
markerListeners(marker: mapboxgl.Marker) {
  // Dragging the pin does not move the map, so the map never fires 'dragend' for it:
  // the event belongs to the marker. The Mapbox object already knows its new position
  // (marker.getLngLat()), but the signal does not know anything changed: replacing the
  // entry with a fresh object makes the template read getLngLat() again
  marker.on('dragend', () => {
    // ... (Módulo MP7)
  })
}
```

Las dos configuraciones están en
[`markers.constants.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/constants/markers.constants.ts):

```ts
// Markers page: the shared config, centered on Buenos Aires
export const MK_COORDINATES: Location = LOCATIONS['SMO']
export const MK_MAP_CONFIG: MapOptions = { ...MAP_CONFIG, center: MK_COORDINATES }

const PIN_SIZE = '50px'

// Two ways to draw the marker. The page uses one of them (see markers-page.component.ts)

// 1. Mapbox's default pin, in the neutral color of the theme, that the user can drag
export const MK_MARKER_CONFIG: MarkerOptions = {
  ...MARKER_CONFIG,
  position: MK_COORDINATES,
  color: COLOR_LIST.neutral,
  draggable: true,
}

// 2. Our own pin: `element` replaces the default drawing (color is ignored then).
// A function, not an object: each call creates a new div, because one DOM element cannot
// sit on two markers at once, and nothing touches `document` while the module loads
export const mkMarkerConfigPin = (): MarkerOptions => ({
  ...MARKER_CONFIG,
  position: MK_COORDINATES,
  // The pin is the cursor icon from public/ (served from the site root)
  backgroundImage: MARKER_BG_IMG,
  element: createPinElement(MARKER_BG_IMG, PIN_SIZE),
  draggable: true,
})
```

`createPinElement` está en `maps/utils/marker.utils.ts`:

```ts
// Builds the element of a custom pin: an empty div whose background is the image.
// Mapbox places it on the map instead of its own pin; it is only visible once it is added
export function createPinElement(backgroundImage: string, size: string): HTMLDivElement {
  const pin = document.createElement('div')
  pin.style.backgroundImage = backgroundImage
  pin.style.backgroundSize = 'contain'
  pin.style.width = size
  pin.style.height = size
  return pin
}
```

`MARKER_BG_IMG` es `'url(/cursors/cursor.svg)'` en `map.constants.ts`: la misma imagen
que la app usa como cursor del ratón, que está en `public/cursors/` y se sirve desde
`/cursors/`. `COLOR_LIST.neutral` es el hex del color *neutral* del tema
`cyberpunk` (`shared.constants.ts`). Los dos campos nuevos están en
`mapbox.interfaces.ts`:

```ts
export interface MarkerOptions {
  position: Location
  // Color of the default pin (a CSS color); Mapbox ignores it when `element` is set
  color: string
  draggable?: boolean
  // For a custom pin: the image (a CSS url(...)) and the element Mapbox places instead of its own pin
  backgroundImage?: string
  element?: HTMLDivElement
}
```

### Cómo funciona por dentro

**El objeto entero va a `Marker`.** Mapbox mira las opciones que conoce
(`color`, `draggable`, `element`) y pasa por alto las demás (`position`,
`backgroundImage`, que son nuestras). Por eso la página puede pasar la
configuración tal cual, sin desarmarla, y la posición se da aparte con
`setLngLat`.

**Arrastrar.** Con `draggable: true` el pin se puede tomar con el ratón. Al
soltarlo, el marcador dispara su propio `dragend`. Es un evento **del
marcador**, no del mapa: arrastrar el pin no mueve el mapa, así que
`map.on('dragend', ...)` nunca se entera. `marker.getLngLat()` devuelve dónde
quedó, como `{ lng, lat }`. El marcador tiene también `dragstart` y `drag`
(este último, muchas veces mientras se arrastra). Qué hace la página con esa
posición se ve en el
[Módulo MP7](#módulo-mp7-una-lista-de-marcadores-agregar-con-clic-volar-borrar).

**Un pin propio.** Si se pasa `element`, Mapbox no dibuja su gota: coloca ese
elemento en la posición y lo mueve con el mapa. Aquí el elemento es un `div`
vacío con la imagen de fondo; `backgroundSize: 'contain'` la escala al tamaño
del `div`. Con `element`, `color` deja de tener efecto. El `cursor.svg` va relleno
de `#111` con contorno blanco, porque como imagen de fondo no hereda ningún color.

**Un archivo de constantes por página.** `fullscreen.constants.ts` y
`markers.constants.ts` parten de la misma base (`MAP_CONFIG`, `MARKER_CONFIG`)
y cambian sólo el centro y el marcador. Así cada página elige su lugar en
`LOCATIONS` sin repetir el estilo ni el zoom.

### Errores comunes

- **Escuchar `dragend` en el mapa para enterarse del pin.** No se dispara: el
  evento es del marcador (`marker.on('dragend', ...)`).
- **Poner `color` y `element` a la vez** y esperar que el color cambie el pin
  propio: con `element` el color se ignora.
- **Olvidar `backgroundSize`.** La imagen se dibuja a su tamaño natural y queda
  cortada o diminuta dentro del `div`.
- **Crear el `div` con `document.createElement` al cargar el módulo**, en una
  constante. Corre aunque la página no se abra, en una app con renderizado en
  el servidor (SSR) no habría `document`, y un solo elemento no puede estar en
  dos marcadores. Por eso `createPinElement` es una función y
  `mkMarkerConfigPin()` también
  ([Módulo MP9](#módulo-mp9-limpieza-antes-del-refactor), más adelante).

### Resumen

`new mapboxgl.Marker(config)` lee `color`, `draggable` y `element`, y la
posición va aparte con `setLngLat`. Con `draggable: true`,
`marker.on('dragend', ...)` y `marker.getLngLat()` se sabe dónde quedó el pin.
`element` reemplaza la gota por un elemento propio, y entonces `color` deja de
valer. Cada página tiene su archivo de constantes sobre la misma base.

### Preguntas de entrevista

#### 1. ¿Por qué `map.on('dragend', ...)` no se dispara al soltar el pin?

**Respuesta:**

Porque arrastrar el pin no mueve el mapa. El `dragend` del mapa avisa cuando el
usuario termina de arrastrar **el mapa**; el del marcador, cuando suelta **el
pin**. Son dos objetos con sus propios eventos, y el que interesa aquí es
`marker.on('dragend', ...)`.

#### 2. ¿Cómo se pone una imagen propia como marcador y qué pasa con `color`?

**Respuesta:**

Se crea un elemento (un `div` con la imagen de fondo y un tamaño) y se pasa en
`element` al crear el `Marker`. Mapbox coloca ese elemento en vez de su gota y
lo mueve con el mapa. `color` sólo pinta la gota por defecto; con `element` se
ignora.

#### 3. ¿Qué devuelve `marker.getLngLat()` y cuándo conviene leerlo?

**Respuesta:**

La posición actual del marcador como un objeto con `lng` y `lat`. Conviene
leerlo en `dragend`, una vez que el usuario soltó el pin; leerlo en `drag`
daría decenas de valores por segundo mientras se arrastra.

#### 4. ¿Por qué la configuración del marcador se pasa entera a `Marker` si tiene campos que Mapbox no conoce?

**Respuesta:**

Porque Mapbox toma las opciones que conoce (`color`, `draggable`, `element`) e
ignora el resto. Así el objeto de configuración puede llevar también datos
propios, como `position` o `backgroundImage`, y la página no tiene que
desarmarlo; la posición se aplica aparte con `setLngLat`.

<!-- /study-guide:section:maps-mp6-markers -->

<!-- study-guide:section:maps-mp7-markers-list -->

## Módulo MP7: Una lista de marcadores: agregar con clic, volar, borrar

**Una lista de pines es una señal con un arreglo nuevo en cada cambio, y los
pines del mapa tienen que seguirla.** Lo que sigue agrega marcadores con un
clic, los guarda con un `id` y un color en orden, vuela hasta ellos, los borra
y muestra por qué Tailwind no ve una clase armada al ejecutar.

### El problema

Un pin solo no alcanza. La página `markers` ahora deja que el usuario haga
**clic en cualquier punto** del mapa para agregar un pin ahí, y muestra todos
en un panel flotante con sus coordenadas, un color distinto para cada uno y dos
botones: volar hasta el pin y borrarlo. Las preguntas nuevas son: ¿dónde se
guarda la lista?, ¿cómo se entera la plantilla de que un pin se movió?, y ¿por
qué daisyUI no pinta un badge cuyo color se arma en tiempo de ejecución?

### El código del repositorio

> **Versión antes del refactor.** Este módulo es el que más cambió después. Los
> fragmentos de `markers-page.component.ts` son la versión que creaba el mapa a
> mano (hoy lo hace `app-map`,
> [Módulo MP10](#módulo-mp10-el-mapa-como-componente-app-map) y
> [Módulo MP12](#módulo-mp12-markers-sobre-app-map-mapready-como-vía-de-escape),
> más adelante) y guardaba la lista en la página con el objeto de Mapbox adentro.
> El código actual tiene la lista como datos planos en
> `src/app/maps/services/markers.service.ts` y la página sólo dibuja los pines;
> el cambio se explica en el
> [Módulo MP13](#módulo-mp13-markersservice-los-datos-en-un-servicio-los-pines-como-proyección).
> Cada fragmento que ya no coincide lleva su nota abajo. Lo que se explica sobre
> señales, `track`, el color en orden y `type="button"` sigue valiendo.

> **Versión antes del refactor (2).** El `badge-{{ ... }}` de la plantilla y la
> línea `@source inline(...)` de `tailwind.css` que se ven abajo fueron la primera
> solución al color del badge. Desde el
> [Módulo MP16](#módulo-mp16-las-clases-de-los-badges-con-una-sola-fuente), más
> adelante, las clases están escritas enteras en `BADGE_CLASS`
> (`src/app/shared/constants/shared.constants.ts`) y la plantilla usa `[class]`;
> el `@source` ya no existe. Lo que se explica sobre cómo Tailwind busca las
> clases sigue siendo cierto.

**La forma de cada marcador.** En
[`mapbox.interfaces.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/interfaces/mapbox.interfaces.ts):

```ts
// A marker as the markers page keeps it: the Mapbox object plus what the list needs to draw it.
// `id` lets @for track each row and `color` is kept here so the template does not have to dig
// into the Mapbox object (which does not expose its color through a public method)
export interface Marker {
  id: string
  color: string
  mapboxMarker: mapboxgl.Marker
}
```

> **Versión antes del refactor.** Hoy `Marker` es `{ id, color, lngLat }`, sin
> el objeto de Mapbox (`src/app/maps/interfaces/mapbox.interfaces.ts`); el cambio
> se explica en el
> [Módulo MP13](#módulo-mp13-markersservice-los-datos-en-un-servicio-los-pines-como-proyección),
> más adelante.

**Los colores.** En
[`shared.constants.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/shared/constants/shared.constants.ts)
y
[`colorization.utils.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/shared/utils/colorization.utils.ts):

```ts
// Colors for the markers. The keys are daisyUI color names, so the list can build a class from
// them (badge-primary); the values are the hex of the cyberpunk theme, because Mapbox needs a
// real CSS color to paint the pin. A new key here goes also in the @source line of tailwind.css
export const COLOR_LIST = {
  primary: '#ff6596',
  secondary: '#00e8ff',
  success: '#00a96e',
  accent: '#ce74ff',
  warning: '#ffc107',
  info: '#00b6ff',
  neutral: '#111a3b',
}
```

```ts
// Position of the next color. It lives on the class, so it survives between calls
private static nextColorIndex = 0

// Returns the names of COLOR_LIST ('primary', 'secondary'...) one after another and starts
// over at the end. Each call moves the index, so call it once per item when the data is
// created (in a .ts), never from a template: a binding runs on every render and would get
// a different color each time
static colorKeyFromList(): ColorKey {
  const keys = Object.keys(COLOR_LIST) as ColorKey[]
  const key = keys[ColorizationUtils.nextColorIndex]
  ColorizationUtils.nextColorIndex = (ColorizationUtils.nextColorIndex + 1) % keys.length
  return key
}

// Same sequence, but the hex value (what Mapbox needs to paint a pin)
static colorFromList() {
  return COLOR_LIST[ColorizationUtils.colorKeyFromList()]
}

// Name of a color in COLOR_LIST ('primary', 'info'...) given its hex value, or null if it is not there.
// The template uses it to build the daisyUI class (badge-primary); Tailwind only emits those
// classes if it finds them written in full somewhere, so they are listed in tailwind.css
static colorKeyByName(hexColor: string): keyof typeof COLOR_LIST | null {
  const entry = Object.entries(COLOR_LIST).find(
    ([, value]) => value.toLowerCase() === hexColor.toLowerCase(),
  )
  return entry ? (entry[0] as keyof typeof COLOR_LIST) : null
}
```

> **Versión antes del refactor.** Los comentarios de `COLOR_LIST` y de
> `colorKeyByName` hablan del `@source` de `tailwind.css`, que ya no existe; hoy
> `colorKeyByName` devuelve `ColorKey | null` (el tipo vive en
> `shared.constants.ts`) y lo acompaña `badgeClassByName`. El cambio se explica
> en el [Módulo MP16](#módulo-mp16-las-clases-de-los-badges-con-una-sola-fuente),
> más adelante. `colorKeyFromList` y `colorFromList` son el código actual.

**La página.** En
[`markers-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/markers-page/markers-page.component.ts),
la lista es una señal y todo pasa por `addMarker`:

```ts
// Every marker on the map, newest first. The template draws the panel from this list
markers = signal<Marker[]>([])
```

```ts
// A click anywhere on the map adds a marker there. Mapbox gives the point as `lngLat`
map.on('click', (event) => this.addMarker(event.lngLat, ColorizationUtils.colorFromList()))
```

```ts
// Creates the Mapbox marker, puts it on the map and adds it to the list.
// The whole config object goes to Marker: it reads color, draggable and element and ignores
// the rest. Swap MK_MARKER_CONFIG for mkMarkerConfigPin() to get the custom pin
addMarker(position: mapboxgl.LngLatLike, color: string) {
  const mapboxMarker = new mapboxgl.Marker({ ...MK_MARKER_CONFIG, color })
    .setLngLat(position)
    .addTo(this.map()!)

  this.markerListeners(mapboxMarker)
  // uuid gives each marker an id that never repeats, so @for can track the rows by it
  this.markers.update((markers) => [{ id: uuidv4(), color, mapboxMarker }, ...markers])
}

markerListeners(marker: mapboxgl.Marker) {
  // Dragging the pin does not move the map, so the map never fires 'dragend' for it:
  // the event belongs to the marker. The Mapbox object already knows its new position
  // (marker.getLngLat()), but the signal does not know anything changed: replacing the
  // entry with a fresh object makes the template read getLngLat() again
  marker.on('dragend', () => {
    this.markers.update((markers) =>
      markers.map((m) => (m.mapboxMarker === marker ? { ...m } : m)),
    )
  })
}

// Animates the map to the marker; getLngLat() is a LngLat, which flyTo accepts as center
flyToMarker(marker: mapboxgl.Marker) {
  this.map()?.flyTo({ center: marker.getLngLat(), zoom: this.zoomLevel() })
}

// Two steps, two owners: remove() takes the pin off the map, filter takes it off the list
markerRemove(marker: mapboxgl.Marker) {
  marker.remove()
  this.markers.update((markers) => markers.filter((m) => m.mapboxMarker !== marker))
}

markerRemoveAll() {
  this.markers().forEach((m) => m.mapboxMarker.remove())
  this.markers.set([])
}
```

El primer pin, el del centro, también entra por `addMarker` desde
`ngAfterViewInit` con la posición y el color de `MK_MARKER_CONFIG`.

> **Versión antes del refactor.** Nada de esto está hoy en la página: la lista
> y sus operaciones (`add`, `move`, `remove`, `removeAll`) viven en
> `src/app/maps/services/markers.service.ts`, y en
> `markers-page.component.ts` quedan `createPin` (lo que era `addMarker` más
> `markerListeners`), un `effect` que concilia los pines con la lista y
> `flyToMarker`, que recibe el `Marker` de datos. El cambio se explica en el
> [Módulo MP13](#módulo-mp13-markersservice-los-datos-en-un-servicio-los-pines-como-proyección),
> más adelante.

**El panel.** En
[`markers-page.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/markers-page/markers-page.component.html),
un `fieldset` de daisyUI (sin lógica de formulario: sólo la apariencia):

```html
<!-- Floating panel with the list of markers: a daisyUI fieldset. It only exists while there
     are markers; "Delete all" empties the list and the panel goes away with it -->
@if (markers().length > 0) {
  <form class="fieldset fixed top-20 left-10 w-1/3 bg-base-100 border border-base-300 rounded-box p-4 shadow-lg">
    <legend class="fieldset-legend text-lg">{{ MARKERS_TEXTS.TITLE }}</legend>

    <label class="label mt-4">{{ MARKERS_TEXTS.COORDINATES_LABEL }}</label>
    <ul class="list bg-base-200 rounded-box">
      <!-- track by id: the rows keep their DOM node when the list changes -->
      @for (marker of markers(); track marker.id) {
        <li class="list-row items-center py-2">
          <!-- A badge in the color of the pin. The hex becomes a daisyUI name (badge-primary);
               those classes are listed in tailwind.css, or Tailwind would not generate them -->
          <span class="badge badge-{{ ColorizationUtils.colorKeyByName(marker.color) }} badge-sm"></span>
          <!-- Read from the Mapbox object on every render, so a dragged pin shows where it landed -->
          <span class="text-xs"
            >{{ marker.mapboxMarker.getLngLat().lng | number: '1.4-4' }},
            {{ marker.mapboxMarker.getLngLat().lat | number: '1.4-4' }}</span>
          <!-- type="button": inside a <form>, a button without it would submit and reload the page -->
          <button type="button" class="btn btn-ghost btn-xs"
            [attr.aria-label]="MARKERS_TEXTS.DELETE_MARKER" (click)="markerRemove(marker.mapboxMarker)">
            ✕
          </button>
          <button type="button" class="btn btn-ghost btn-xs"
            [attr.aria-label]="MARKERS_TEXTS.FLY_TO_MARKER" (click)="flyToMarker(marker.mapboxMarker)">
            <img src="/cursors/cursor.svg" [attr.alt]="MARKERS_TEXTS.FLY_TO_MARKER" width="16" height="16" />
          </button>
        </li>
      }
    </ul>

    <button type="button" class="btn btn-error btn-sm mt-4 w-full text-amber-50" (click)="markerRemoveAll()">
      {{ MARKERS_TEXTS.DELETE_ALL }}
    </button>
  </form>
}
```

> **Versión antes del refactor.** La plantilla actual
> (`src/app/maps/pages/markers-page/markers-page.component.html`) tiene cuatro
> diferencias: los botones llaman al servicio (`markersService.remove(marker.id)`,
> `markersService.removeAll()`) y la fila lee `marker.lngLat`
> ([Módulo MP13](#módulo-mp13-markersservice-los-datos-en-un-servicio-los-pines-como-proyección));
> el badge usa `[class]="ColorizationUtils.badgeClassByName(marker.color)"`
> ([Módulo MP16](#módulo-mp16-las-clases-de-los-badges-con-una-sola-fuente)); las
> coordenadas se formatean con `{{ marker.lngLat | lngLat }}`
> ([Módulo MP17](#módulo-mp17-un-pipe-propio-lnglat)); y el panel lleva clases
> responsive (abajo y a todo el ancho en un celular, flotando arriba a la
> izquierda desde `md`), que no tienen módulo propio. Todo, más adelante.

Los textos (`MARKERS_TEXTS`) viven en `markers.constants.ts`, y la clase expone
`MARKERS_TEXTS` y `ColorizationUtils` como propiedades para que la plantilla pueda
leerlos. El `id` lo da el paquete `uuid` (`import { v4 as uuidv4 } from 'uuid'`).

**La línea que hace que los badges tengan color.** En
[`tailwind.css`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/tailwind.css):

```css
/* Classes built at runtime (badge-{{ color }} in markers-page) never appear written in full in
   the sources, so Tailwind would skip them. This line adds them to the scan.
   Keep it in sync with the keys of COLOR_LIST (shared.constants.ts). */
@source inline("badge-{primary,secondary,success,accent,warning,info,neutral}");
```

### Cómo funciona por dentro

**La lista vive en una señal.** `markers` es un `signal<Marker[]>`. Cada cambio
(agregar, mover, borrar) crea **un arreglo nuevo** con `update` o `set`; nunca
se hace `push` sobre el que ya está. Es la regla de las señales: sólo avisan
cuando el valor cambia de identidad, y un `push` deja el mismo arreglo.

**Un `id` por marcador y `track`.** `@for` necesita saber qué fila es cada
marcador para no redibujar la lista entera. Como dos pines pueden tener el mismo
color y hasta las mismas coordenadas, se les da un identificador único con
`uuid` al crearlos, y `track marker.id` usa ese valor.

**El color en orden.** `colorKeyFromList` guarda la posición del próximo color
en una propiedad **estática** de la clase (`nextColorIndex`), así sobrevive
entre llamadas sin crear una instancia; el módulo (`%`) la hace volver a cero
al llegar al final. `colorFromList` devuelve el hex de ese mismo nombre
(`ColorKey` es el tipo `'primary' | 'secondary' | ...`). `COLOR_LIST` cumple dos funciones a la vez: el valor (`#ff6596`)
lo usa Mapbox para pintar el pin, y la clave (`primary`) la usa la plantilla
para armar la clase del badge.

**Por qué `color` se guarda en nuestro `Marker`.** El objeto de Mapbox sabe su
color, pero no lo ofrece con un método público (lo guarda como `_color`, un
detalle interno que puede cambiar). Guardarlo en nuestra interfaz evita depender
de eso.

**Un pin que se arrastra no avisa a la señal.** Al soltar el pin, Mapbox
actualiza su propia posición, y `getLngLat()` ya devuelve la nueva. Pero la
señal sigue con el mismo arreglo y los mismos objetos, así que Angular no
vuelve a leer la plantilla. Por eso `dragend` reemplaza la entrada por una copia
(`{ ...m }`): el arreglo es nuevo, la señal avisa, y la fila (que `track`
reconoce por el `id`) vuelve a llamar a `getLngLat()`.

**Volar al pin.** `flyTo` acepta como `center` cualquier `LngLatLike`, y
`getLngLat()` devuelve justo eso; no hace falta desarmarlo en `[lng, lat]`. El
zoom se mantiene en el valor actual de la señal.

**Borrar tiene dos dueños.** El pin está en dos lugares: en el mapa (lo puso
`addTo`) y en la lista. `marker.remove()` lo saca del mapa y `filter` lo saca
de la lista. Si falta uno de los dos, el pin queda huérfano en pantalla o en el
panel. `markerRemoveAll` hace lo mismo con todos y deja la lista vacía, y el
`@if` del panel lo oculta.

**Tailwind no genera lo que no ve.** Tailwind v4 recorre los archivos fuente
buscando nombres de clase escritos tal cual; `badge-{{ ... }}` nunca aparece
como `badge-success`, así que esa clase no entraría al CSS y el badge saldría
sin color. `@source inline(...)` le dice qué clases generar aunque no las
encuentre. Es el mismo mecanismo que en Tailwind v3 se llamaba *safelist*.

**`type="button"` dentro de un `form`.** Un botón sin `type` dentro de un
formulario es `submit`: al hacer clic enviaría el formulario y recargaría la
página. Con `type="button"` sólo dispara su `(click)`.

### Errores comunes

- **Hacer `this.markers().push(nuevo)`.** El arreglo es el mismo, la señal no
  avisa y el panel no cambia. Siempre `update` con un arreglo nuevo.
- **`track $index`** en una lista que se reordena o se filtra: Angular reutiliza
  las filas por posición y los datos se mezclan. Con el `id` único no pasa.
- **Olvidar la clase en `@source inline(...)`** al agregar un color a
  `COLOR_LIST`: el pin sale bien (Mapbox usa el hex) pero el badge del panel
  sale sin color.
- **Borrar sólo de la lista o sólo del mapa.** Queda un pin en pantalla sin fila
  en el panel, o al revés.
- **Esperar que la fila se actualice sola al arrastrar.** `getLngLat()` ya es
  correcto, pero la plantilla no vuelve a leerlo hasta que la señal cambia.

### Resumen

La lista de marcadores es un `signal<Marker[]>`, y cada cambio crea un arreglo
nuevo. `addMarker(position, color)` es el único camino: crea el pin, lo pone en
el mapa, le pone los listeners y lo agrega a la lista con un `id` de `uuid`;
`colorKeyFromList` recorre `COLOR_LIST` en orden con un índice estático y
`colorFromList` da el hex del mismo color. `dragend` reemplaza la entrada por
una copia para que la plantilla relea `getLngLat()`; borrar es `marker.remove()`
más `filter`, y volar es `flyTo` con `getLngLat()`. Las clases armadas en tiempo
de ejecución van en `@source inline(...)` de `tailwind.css`.

### Preguntas de entrevista

#### 1. ¿Por qué después de arrastrar un pin la fila del panel no muestra las coordenadas nuevas, si `getLngLat()` ya devuelve la posición correcta?

**Respuesta:**

Porque la señal no cambió. Angular vuelve a leer la plantilla cuando una señal
que usa recibe un valor nuevo; el objeto de Mapbox cambió por dentro, pero el
arreglo y los objetos de la señal son los mismos. La solución es reemplazar la
entrada por una copia dentro de `update`: el arreglo es nuevo, la señal avisa y
la fila vuelve a llamar a `getLngLat()`.

#### 2. ¿Por qué `badge-{{ color }}` no se pinta aunque la clase exista en daisyUI?

**Respuesta:**

Porque Tailwind v4 sólo genera las clases que encuentra escritas completas en
los archivos fuente, y una clase armada por interpolación nunca aparece así.
Hay que declararlas con `@source inline("badge-{primary,secondary,...}")` en el
CSS de Tailwind (lo que en v3 era la *safelist*), o escribirlas completas en
algún lugar que Tailwind recorra.

#### 3. ¿Qué pasa si un botón dentro de un `<form>` no lleva `type="button"`?

**Respuesta:**

Es `submit` por defecto: al hacer clic envía el formulario y el navegador
recarga la página, además de ejecutar el `(click)`. Con `type="button"` el
botón sólo ejecuta su manejador. Aquí el `form` es sólo por la apariencia del
`fieldset` de daisyUI, así que todos los botones lo llevan.

#### 4. ¿Por qué cada marcador lleva un `id` propio en vez de usar `track $index`?

**Respuesta:**

Porque la lista cambia de forma: se agregan al principio, se borran del medio.
Con `$index`, Angular reutiliza las filas por posición y los datos de una fila
pueden quedar en el nodo de otra. Con un identificador que no se repite (aquí lo
da `uuid`), cada fila sigue a su marcador aunque cambie de lugar.

<!-- /study-guide:section:maps-mp7-markers-list -->

<!-- study-guide:section:maps-mp8-houses-mini-map -->

## Módulo MP8: Casas: un mini mapa reutilizable con `input`

**Cuando un mapa se repite en cada tarjeta, deja de ser una página y pasa a ser
un componente.** Este módulo recibe las coordenadas con `input.required`,
apaga la interacción para una vista previa y explica por qué en una plantilla
sólo van funciones puras.

### El problema

Las dos páginas anteriores tienen **un** mapa que ocupa la pantalla. La página
`houses` muestra una grilla de tarjetas, una por casa, y cada tarjeta quiere su
propio mapa pequeño, centrado en esa casa y con un pin, en el lugar donde iría
la foto. Las preguntas nuevas: ¿cómo se convierte el mapa en un **componente**
que recibe sus coordenadas desde afuera?, ¿qué sobra de las páginas anteriores
cuando el mapa es sólo una vista previa?, y ¿cómo se le da un color a cada
etiqueta desde la plantilla sin que cambie en cada render?

### El código del repositorio

**Los datos.** En
[`houses.interfaces.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/interfaces/houses.interfaces.ts)
y
[`houses.constants.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/constants/houses.constants.ts):

```ts
// One house of the listing. lngLat is where its mini map centers and puts the pin
export interface HouseProperty {
  id: string
  name: string
  description: string
  price: number
  lngLat: Coordinates
  tags: string[]
}
```

```ts
// Fake data for the houses page, as a signal so the page can treat it like data that could
// change later. A real app would get it from a service; here a constant keeps the lesson short.
// uuid gives every house an id that never repeats, so @for can track the cards by it
export const PROPERTY_LISTING = signal<HouseProperty[]>([
  {
    id: uuid(),
    name: 'Serenity Villa',
    description: 'A relaxing retreat with panoramic sea views and lush gardens.',
    price: 500_000,
    lngLat: { lng: -0.861526, lat: 41.65649 },
    tags: ['Villa', 'Sea', 'Gardens'],
  },
  // ... three more houses
])

// View of every mini map: close enough to see the streets, tilted for a bit of perspective
export const HOUSES_ZOOM = 15
export const HOUSES_PITCH = 60
```

**El mini mapa.** En
[`mini-map.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/components/mini-map/mini-map.component.ts).
El mapa en sí lo pone `app-map`, el componente compartido del
[Módulo MP10](#módulo-mp10-el-mapa-como-componente-app-map) (más adelante; este
módulo ya muestra la versión final del mini mapa, que es la que está en el
repositorio); este sólo dice dónde y agrega el pin:

```ts
// A small, static preview of one place: the map centered on it and a pin on top.
// Each card of the houses page has its own. The map itself comes from app-map (no
// interaction, no controls); this component only adds the pin once the map is ready
@Component({
  selector: 'app-mini-map',
  imports: [MapComponent],
  template: `
    <app-map
      class="h-64"
      [center]="lngLat()"
      [zoom]="zoom()"
      [pitch]="pitch()"
      [interactive]="false"
      [controls]="false"
      (mapReady)="addPin($event)"
    />
  `,
})
export class MiniMapComponent {
  // The place to show, as { lng, lat }. Required: a mini map without a place makes no sense
  lngLat = input.required<Coordinates>()
  // Optional: a card can ask for a closer or wider view
  zoom = input(MAP_CONFIG.zoom)
  // Tilt in degrees: 0 is seen from above
  pitch = input(MAP_CONFIG.pitch)

  // The map arrives through the output once it is loaded; the pin goes on it
  addPin(map: mapboxgl.Map) {
    new mapboxgl.Marker({ ...MARKER_CONFIG }).setLngLat(this.lngLat()).addTo(map)
  }
}
```

La plantilla va en línea: es sólo el `<app-map>` con un alto (`h-64`, 16 rem).

**La página.** En
[`houses-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/houses-page/houses-page.component.ts)
y su
[plantilla](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/houses-page/houses-page.component.html):

```ts
// A grid of cards, one per house, each with its own small map (MiniMapComponent).
// There is no map code here: the page only passes each house's position to the mini map
@Component({
  selector: 'app-houses-page',
  imports: [MiniMapComponent],
  templateUrl: './houses-page.component.html',
})
export default class HousesPageComponent {
  houses = PROPERTY_LISTING
  // Exposed so the template can pick a badge color by position
  readonly ColorizationUtils = ColorizationUtils
  readonly BADGE_CLASS = BADGE_CLASS
  // Every card uses the same zoom and tilt
  readonly HOUSES_ZOOM = HOUSES_ZOOM
  readonly HOUSES_PITCH = HOUSES_PITCH
}
```

```html
<!-- One daisyUI card per house; the grid goes from one column to three as the screen grows -->
<section class="w-full grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4 p-4">
  @for (house of houses(); track house.id; let i = $index) {
    <div class="card bg-base-100 w-96 shadow-sm">
      <!-- One map per card, centered on the house with a pin on it, where the photo would go -->
      <app-mini-map [lngLat]="house.lngLat" [zoom]="HOUSES_ZOOM" [pitch]="HOUSES_PITCH" />
      <div class="card-body">
        <h2 class="card-title">
          {{ house.name }}
          <!-- Only the first house of the list is marked as new -->
          @if (i === 0) {
            <div class="badge badge-secondary rounded-3xl">NEW</div>
          }
        </h2>
        <p>
          {{ house.description }}
        </p>
        <div class="card-actions justify-end">
          <!-- A color per tag, by position: colorKeyAt has no state, so it is safe in a binding
               (colorKeyFromList moves an index on every call and would change on each render).
               BADGE_CLASS turns the name into the class written in full, so Tailwind emits it -->
          @for (tag of house.tags; track tag; let j = $index) {
            <div class="badge badge-soft" [class]="BADGE_CLASS[ColorizationUtils.colorKeyAt(j)]">
              {{ tag }}
            </div>
          }
        </div>
      </div>
    </div>
  }
</section>
```

**Las dos formas de pedir un color.** En
[`colorization.utils.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/shared/utils/colorization.utils.ts):

```ts
// Returns the names of COLOR_LIST ('primary', 'secondary'...) one after another and starts
// over at the end. Each call moves the index, so call it once per item when the data is
// created (in a .ts), never from a template: a binding runs on every render and would get
// a different color each time
static colorKeyFromList(): ColorKey {
  const keys = Object.keys(COLOR_LIST) as ColorKey[]
  const key = keys[ColorizationUtils.nextColorIndex]
  ColorizationUtils.nextColorIndex = (ColorizationUtils.nextColorIndex + 1) % keys.length
  return key
}

// The name at a position, wrapping around. No state, so it is safe in a template with $index
static colorKeyAt(index: number): ColorKey {
  const keys = Object.keys(COLOR_LIST) as ColorKey[]
  return keys[index % keys.length]
}
```

### Cómo funciona por dentro

**El mapa recibe su lugar con `input.required`.** El componente no sabe de
casas: recibe unas coordenadas y las usa para centrar el mapa y poner el pin.
`input.required` obliga a pasarlas (`<app-mini-map [lngLat]="house.lngLat" />`);
si falta el binding, el compilador avisa. Los inputs son señales: se leen con
`this.lngLat()`, y la plantilla lo pasa tal cual a `app-map` con `[center]`.

**Mapbox acepta `{ lng, lat }` tal cual.** `center` y `setLngLat` reciben un
`LngLatLike`: sirve `[lng, lat]`, `{ lng, lat }` o un `LngLat`. Por eso el
`Coordinates` de la casa va directo, sin convertirlo a arreglo.

**`[interactive]="false"` y `[controls]="false"`.** El mini mapa es una vista
previa: no se arrastra, no hace zoom con la rueda ni con doble clic, y no
muestra los botones de Mapbox. Los dos son inputs de `app-map`; con
`interactive: false` Mapbox no registra esos manejadores.

**Un mapa por tarjeta.** Cada `<app-mini-map>` es una instancia del componente
con su propio `Map` de Mapbox. Cuatro casas, cuatro mapas, cuatro descargas de
teselas (las imágenes del mapa). Para una grilla corta está bien; con cientos
de tarjetas habría que mostrar una imagen estática y crear el mapa sólo al
pasar el ratón o al entrar en pantalla. Cada `app-map` libera el suyo con
`map.remove()` en `onDestroy`.

**El pin llega por `mapReady`.** `app-map` emite el mapa cuando terminó de
cargar, y `addPin` lo recibe como `$event` y le pone el pin. El mini mapa no
guarda el mapa en ninguna señal: lo usa una vez y listo. (La primera versión
del componente creaba el mapa a mano y copió de `markers` un `addMarker` con
`if (!this.map()) return`; como nadie hacía `this.map.set(map)`, el pin nunca
aparecía. Un `return` temprano sin error es difícil de ver.)

**Un color por etiqueta, desde la plantilla.** `colorKeyFromList()` avanza un
índice en cada llamada. Si se usara en el binding de la clase, Angular lo
evaluaría en cada render y cada etiqueta cambiaría de color sola. `colorKeyAt(j)`
no tiene estado: para la misma posición devuelve siempre el mismo nombre, así
que es la que va en la plantilla, con `let j = $index` del `@for` interno. La
regla general: en una plantilla, sólo funciones puras.

**`PROPERTY_LISTING` es una señal en un archivo de constantes.** Es un atajo de
la lección: la página la trata como si viniera de un servicio (`houses()`), y
el día que haya servicio sólo cambia de dónde sale. `uuid()` se llama al cargar
el módulo, una vez por casa.

### Errores comunes

- **Guardar el mapa en una señal que nadie setea.** Un `if (!this.map()) return`
  se traga el pin sin error. Con `app-map`, el mapa llega por `mapReady`; si
  hace falta después, se guarda ahí
- **Pasar `house.lngLat` como `[lng, lat]`** a mano: no hace falta, Mapbox
  acepta el objeto.
- **Una función con estado en la plantilla** (`colorKeyFromList()` en el
  `badge-{{ ... }}`): los colores cambian en cada render.
- **Olvidar la altura del `div`.** Igual que en el Módulo MP2: sin `h-64` (o
  una altura cualquiera) el mapa mide cero y no se ve.
- **Dejar `interactive` y `controls` por defecto** en una vista previa: la
  rueda del ratón hace zoom en el mapa en vez de desplazar la página y cada
  tarjeta muestra cuatro botones.

### Resumen

`input.required<Coordinates>()` convierte el mapa en un componente que recibe
su lugar y lo lee como señal (`this.lngLat()`); `center` y `setLngLat` aceptan
`{ lng, lat }` directo. `[interactive]="false"` y `[controls]="false"` lo dejan
como vista previa, y el pin se agrega en `(mapReady)` con el mapa que entrega
`app-map`. En la plantilla va `colorKeyAt($index)`; `colorKeyFromList()` sólo
en el `.ts`.

### Preguntas de entrevista

#### 1. ¿Qué diferencia hay entre `input()` e `input.required()` y cómo se lee el valor?

**Respuesta:**

Los dos declaran un input como señal. `input(valorPorDefecto)` es opcional y
arranca con ese valor; `input.required<T>()` obliga a que el padre pase el
binding, y el compilador avisa si falta. Se lee llamándolo, `this.lngLat()`,
igual que cualquier señal, y se puede usar en un `computed` o un `effect`.

#### 2. ¿Por qué no conviene llamar una función con estado desde un binding de la plantilla?

**Respuesta:**

Porque Angular evalúa los bindings en cada ciclo de detección de cambios, no
una vez. Una función que cambia algo al llamarse (un contador, un índice)
devuelve un valor distinto cada vez, y la vista cambia sola sin que los datos
hayan cambiado. En la plantilla van funciones puras: el mismo argumento, el
mismo resultado.

#### 3. ¿Qué pasa con una grilla de cien tarjetas si cada una crea su mapa de Mapbox?

**Respuesta:**

Cien instancias de `Map`, cada una con su contexto WebGL y sus teselas: la
página se vuelve lenta y el navegador puede quedarse sin contextos. La salida
habitual es mostrar una imagen estática del mapa en la tarjeta y crear el mapa
real sólo cuando la tarjeta entra en pantalla o el usuario interactúa con ella.

#### 4. ¿Por qué el mini mapa no guarda el mapa en una señal, si `app-map` sí?

**Respuesta:**

Porque nadie lo necesita después. `app-map` lo guarda porque su `effect` del
zoom corre antes de que el mapa exista y necesita enterarse cuando aparece. El
mini mapa lo usa una sola vez, en `addPin`, con el objeto que le llega por
`mapReady`; una señal sería estado que nadie lee.

<!-- /study-guide:section:maps-mp8-houses-mini-map -->

<!-- study-guide:section:maps-mp9-cleanup -->

## Módulo MP9: Limpieza antes del refactor

**Un refactor empieza por quitar lo que estorba, sin cambiar lo que se ve.**
Este módulo saca textos a constantes, cambia colores fijos por clases del
tema, convierte el pin en una fábrica y borra lo que nadie lee.

### El problema

Las tres páginas con mapa (`fullscreen`, `markers` y el mini mapa de `houses`)
repiten el mismo código para crear el mapa, y los marcadores de `markers` se
pierden al cambiar de ruta. Los módulos que siguen sacan eso a un componente
`app-map` y a un servicio. Antes de mover nada conviene quitar lo que estorba:
textos sueltos en una plantilla, un panel con su propio SCSS y colores fijos,
un elemento del DOM creado al cargar un módulo, una variable que nadie lee, un
`pitch` que nadie pasa y un test que buscaba la plantilla de `ng new`. Ninguno
de estos cambios altera lo que se ve; dejan el terreno parejo.

### El código del repositorio

**Textos en constantes.** `markers` ya tenía `MARKERS_TEXTS`; `fullscreen`
tenía «Zoom Level», «Coordinates» y «Reset» escritos en la plantilla. Ahora
están en
[`fullscreen.constants.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/constants/fullscreen.constants.ts):

```ts
// Texts of the controls panel, in one place so the template has no loose strings
export const FS_TEXTS = {
  ZOOM_LABEL: 'Zoom Level',
  COORDINATES_LABEL: 'Coordinates',
  RESET: 'Reset',
}
```

**El panel con clases del tema.** El `section.controls` de `fullscreen` tenía su
estilo en `styles.scss`, con un fondo `#f8f8f8` y un borde `#e2e8f0` fijos que
no seguían al tema `cyberpunk`. Ahora usa las mismas clases de daisyUI que el
panel de `markers`
([`fullscreen-map-page.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/fullscreen-map-page/fullscreen-map-page.component.html)):

```html
<!-- Floating zoom control: the slider moves the map and the map moves the slider.
     daisyUI classes (bg-base-100, border-base-300...) follow the theme; z-10 keeps it over the map -->
<section
  class="fixed bottom-10 right-5 z-10 w-72 bg-base-100 border border-base-300 rounded-box p-4 shadow-lg"
>
  <h2 class="text-xl font-bold mb-2">
    {{ FS_TEXTS.ZOOM_LABEL }}
    <small class="text-base-content/70 font-normal mx-4">{{ zoomLevel() | number: '1.0-0' }}</small>
  </h2>
```

De `styles.scss` se fueron `.controls` y sus ocho variables; queda
`.map-container`, con `$header-height` en `styles/_tokens.scss`.

**El pin propio como fábrica.** `markers.constants.ts` creaba el `div` del pin
con `document.createElement` al cargar el módulo y lo guardaba en una constante.
Ahora lo crea una función en
[`marker.utils.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/utils/marker.utils.ts),
y la configuración del pin propio es también una función:

```ts
// Builds the element of a custom pin: an empty div whose background is the image.
// Mapbox places it on the map instead of its own pin; it is only visible once it is added
export function createPinElement(backgroundImage: string, size: string): HTMLDivElement {
  const pin = document.createElement('div')
  pin.style.backgroundImage = backgroundImage
  pin.style.backgroundSize = 'contain'
  pin.style.width = size
  pin.style.height = size
  return pin
}
```

```ts
// 2. Our own pin: `element` replaces the default drawing (color is ignored then).
// A function, not an object: each call creates a new div, because one DOM element cannot
// sit on two markers at once, and nothing touches `document` while the module loads
export const mkMarkerConfigPin = (): MarkerOptions => ({
  ...MARKER_CONFIG,
  position: MK_COORDINATES,
  // The pin is the cursor icon from public/ (served from the site root)
  backgroundImage: MARKER_BG_IMG,
  element: createPinElement(MARKER_BG_IMG, PIN_SIZE),
  draggable: true,
})
```

**`pitch` con un valor que se usa.** `MAP_CONFIG` tenía `pitch: 45`, pero
`fullscreen` y `markers` no lo pasaban al mapa y `houses` pasa el suyo
(`HOUSES_PITCH = 60`). Ahora la base es `pitch: 0` (visto desde arriba), las
dos páginas lo pasan, y el que quiere inclinar lo dice.

**Lo que sobraba.** En `fullscreen`, `const marker = new mapboxgl.Marker(...)`
guardaba un pin que nadie leía: queda la expresión sin la variable. En
`app.ts`, la señal `title` que deja `ng new`. En `app.spec.ts`, el test que
buscaba un `<h1>` con «Hello, maps-app» (la plantilla inicial, que ya no
existe); el que queda comprueba que la app se crea.

### Cómo funciona por dentro

**Textos en un objeto.** Un texto escrito en la plantilla es fácil de escribir
y difícil de encontrar después: para cambiarlo o traducirlo hay que buscar en
el HTML. En un objeto de constantes están todos juntos, y la plantilla los lee
como `FS_TEXTS.RESET`; el componente lo expone con `readonly FS_TEXTS = FS_TEXTS`
para que la plantilla lo vea.

**Clases del tema en vez de colores fijos.** `bg-base-100`, `border-base-300` y
`text-base-content/70` son variables de daisyUI que cambian con el tema: en
`cyberpunk` dan un fondo claro y en `dark` uno oscuro. Un `#f8f8f8` en SCSS se
queda igual con cualquier tema y desentona. La regla: en una app con daisyUI,
los colores salen del tema.

**Una función que crea el DOM.** Un `document.createElement` en el nivel
superior de un archivo corre cuando el archivo se importa, aunque la página no
se abra, y crea **un solo** elemento. Mapbox pone ese elemento en el mapa; si
dos marcadores usaran la misma constante, el segundo se lo quitaría al primero
(un nodo no puede estar en dos lugares). Con una función, cada llamada devuelve
un `div` nuevo, y nada toca `document` hasta que hace falta.

**`pitch`.** Es la inclinación del mapa en grados: 0 es un plano visto desde
arriba, 60 es casi una vista en perspectiva. Una opción que está en la
configuración y no se pasa al mapa es una promesa que no se cumple; o se pasa o
se quita.

### Errores comunes

- **Mezclar colores de Tailwind con los del tema** (`text-gray-500`,
  `text-amber-50`): se ven bien en un tema y mal en otro. Con daisyUI, usar
  `base-content`, `primary-content`, etc.
- **Guardar un elemento del DOM en una constante** para reutilizarlo en varios
  marcadores: sólo el último lo tiene.
- **Dejar el test de `ng new`** que busca el `<h1>` de bienvenida: falla en
  cuanto se cambia la plantilla y no prueba nada propio.
- **Una variable para un valor que nadie lee.** El linter no siempre avisa
  (`const marker` sí se «usa» al encadenar `.addTo`); conviene preguntarse
  quién la lee después.

### Resumen

`FS_TEXTS` queda en `fullscreen.constants.ts`, como `MARKERS_TEXTS`, y el
panel de `fullscreen` usa clases de daisyUI, con `.controls` fuera de
`styles.scss`. `createPinElement()` y `mkMarkerConfigPin()` crean el `div` del
pin al pedirlo, uno por marcador, y `MAP_CONFIG.pitch = 0` ahora sí se pasa al
mapa. Se fueron `const marker` en `fullscreen`, `title` en `app.ts` y el test
del `<h1>`.

### Preguntas de entrevista

#### 1. ¿Por qué un elemento del DOM creado en una constante no sirve para dos marcadores?

**Respuesta:**

Porque un nodo del DOM sólo puede tener un padre. Cuando Mapbox coloca el
elemento en el segundo marcador, lo saca del primero. Además, una constante se
evalúa al importar el módulo, antes de que haga falta. Una función que devuelve
un elemento nuevo en cada llamada resuelve las dos cosas.

#### 2. ¿Qué gana una app con daisyUI al usar `bg-base-100` en vez de un color fijo?

**Respuesta:**

Que el color sigue al tema. `base-100`, `base-content`, `primary`... son
variables que daisyUI redefine por tema; un hex fijo en SCSS no. Con `cyberpunk`
y `dark` en la configuración, un panel con `#f8f8f8` quedaría claro sobre el
tema oscuro.

#### 3. ¿Por qué quitar un test que falla en vez de arreglarlo?

**Respuesta:**

Depende de qué prueba. El test «should render title» de `ng new` comprobaba la
plantilla de bienvenida, que se reemplazó a propósito; arreglarlo sería escribir
un test de un texto cualquiera de la app. Se quita porque no prueba una regla
propia, y se deja el que sí vale («should create the app»). Un test se arregla
cuando lo que prueba sigue importando.

#### 4. ¿Dónde conviene poner los textos que ve el usuario en una app de Angular?

**Respuesta:**

Fuera de la plantilla, en un objeto de constantes por página o por componente
(`FS_TEXTS`, `MARKERS_TEXTS`), expuesto a la plantilla como propiedad. Así se
encuentran todos en un lugar, se cambian sin tocar el HTML y, si un día hay que
traducir, ya están separados del marcado. Para traducción real se usa
`@angular/localize` o una librería de i18n, con la misma idea de fondo.

<!-- /study-guide:section:maps-mp9-cleanup -->

<!-- study-guide:section:maps-mp10-map-component -->

## Módulo MP10: El mapa como componente: `app-map`

**Tres copias de sesenta líneas son la señal de que falta un componente.** Este
módulo crea `app-map`, que posee el mapa, recibe lo que no cambia por inputs,
comparte el zoom con un `model()` y entrega el mapa crudo por un `output`.

### El problema

`fullscreen`, `markers` y el mini mapa de `houses` repetían lo mismo: poner el
token, buscar el `div` con `viewChild`, crear el `Map` de Mapbox, guardarlo en
una señal, el `effect` del zoom, los listeners `zoomend`, `error` y `moveend`,
los cuatro controles y `map.remove()` al salir. Tres copias de unas sesenta
líneas. ¿Cómo se saca eso a un solo lugar sin perder lo que cada página hace
distinto (el pin fijo, los pines por clic, la vista previa sin interacción)?

Hay tres caminos: un componente que posea el mapa, un servicio que lo cree, o
una función o clase base que cada página llame. Se eligió el **componente**: el
mapa está atado a un elemento del DOM y a un ciclo de vida (crear cuando el
`div` existe, borrar al destruir), y eso es exactamente lo que un componente
posee. Un servicio raíz viviría más que la página y se quedaría con un mapa de
un `div` que ya no está; una clase base esconde el ciclo de vida y es más
difícil de explicar. Este módulo crea `app-map` y migra el mini mapa, que es el
caso más simple; los dos siguientes migran `fullscreen` y `markers`.

### El código del repositorio

El componente, en
[`map.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/components/map/map.component.ts):

```ts
// One Mapbox map, owned by this component: it creates the map when its <div> exists, keeps
// the zoom in sync in both directions, adds the native controls and removes the map when the
// component dies. A page says where and how through the inputs, and gets the raw map back
// through mapReady for what is specific to that page (pins, its own listeners)
@Component({
  selector: 'app-map',
  // The host element gets `block` so the page can size it with a class (map-container, h-64...)
  // and the div fills it. Without a height the map is invisible
  template: `<div #map class="h-full w-full"></div>`,
  host: { class: 'block' },
})
export class MapComponent implements AfterViewInit {
  private readonly mapContainer = viewChild.required<ElementRef<HTMLDivElement>>('map')
  private readonly destroyRef = inject(DestroyRef)

  // Read once, when the map is created: changing them afterwards does nothing, on purpose.
  // center accepts both shapes Mapbox understands: [lng, lat] and { lng, lat }
  center = input.required<Location | Coordinates>()
  style = input(MAP_CONFIG.style)
  pitch = input(MAP_CONFIG.pitch)
  // false for a preview: no drag, no scroll zoom, no double-click zoom
  interactive = input(true)
  // The four native widgets: zoom and compass, fullscreen, scale bar and "find me"
  controls = input(true)
  // The only live input, and two-way: the page moves the map with [(zoom)] and the map
  // writes back what the user did with the wheel or the +/- buttons
  zoom = model(MAP_CONFIG.zoom)

  // Emits the map once its style and first tiles are ready (Mapbox 'load')
  mapReady = output<mapboxgl.Map>()
  // Emits the new center every time the user stops moving the map (Mapbox 'moveend')
  centerChange = output<Coordinates>()

  // The map lives in a signal so the effect below can react once it exists (null until then)
  private readonly map = signal<mapboxgl.Map | null>(null)

  // Page -> map: every time zoom changes, move the map to that zoom. When the value comes
  // from the map itself (zoomend below) zoomTo gets the zoom the map already has
  private readonly zoomEffect = effect(() => {
    const map = this.map()
    if (!map) return

    map.zoomTo(this.zoom())
  })

  // The view is ready here, so the <div> already exists
  ngAfterViewInit(): void {
    const map = new mapboxgl.Map({
      container: this.mapContainer().nativeElement,
      style: this.style(),
      center: this.center(),
      zoom: this.zoom(),
      pitch: this.pitch(),
      interactive: this.interactive(),
    })

    // Shows the real reason in the console when the map does not load
    // (invalid token, blocked request, style not found...)
    map.on('error', (event) => console.error('Mapbox error:', event.error))

    // Map -> page: a value equal to the current one does not notify, so there is no loop
    map.on('zoomend', () => this.zoom.set(map.getZoom()))

    map.on('moveend', () => {
      const center = map.getCenter()
      this.centerChange.emit({ lng: center.lng, lat: center.lat })
    })

    // 'load' fires once; from here on the page can add pins, sources or layers
    map.on('load', () => this.mapReady.emit(map))

    if (this.controls()) {
      map.addControl(new mapboxgl.NavigationControl())
      map.addControl(new mapboxgl.FullscreenControl())
      map.addControl(new mapboxgl.ScaleControl({ unit: 'metric' }))
      map.addControl(new mapboxgl.GeolocateControl())
    }

    // Publish the map so the zoom effect can start using it
    this.map.set(map)
    // Free the map (and its WebGL context) when the component is destroyed
    this.destroyRef.onDestroy(() => map.remove())
  }
}
```

El token sale de los componentes y se pone una sola vez en
[`mapbox.utils.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/utils/mapbox.utils.ts),
junto al `workerUrl`:

```ts
mapboxgl.workerUrl = '/mapbox-gl-csp-worker.js'
// The public token (pk.) generated by scripts/set-envs.mjs from MAPBOX_KEY. Set once here,
// when the wrapper is imported, so no component has to remember it
mapboxgl.accessToken = environment.mapboxKey
```

Y el mini mapa queda en veinte líneas
([`mini-map.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/components/mini-map/mini-map.component.ts)):

```ts
// A small, static preview of one place: the map centered on it and a pin on top.
// Each card of the houses page has its own. The map itself comes from app-map (no
// interaction, no controls); this component only adds the pin once the map is ready
@Component({
  selector: 'app-mini-map',
  imports: [MapComponent],
  template: `
    <app-map
      class="h-64"
      [center]="lngLat()"
      [zoom]="zoom()"
      [pitch]="pitch()"
      [interactive]="false"
      [controls]="false"
      (mapReady)="addPin($event)"
    />
  `,
})
export class MiniMapComponent {
  // The place to show, as { lng, lat }. Required: a mini map without a place makes no sense
  lngLat = input.required<Coordinates>()
  // Optional: a card can ask for a closer or wider view
  zoom = input(MAP_CONFIG.zoom)
  // Tilt in degrees: 0 is seen from above
  pitch = input(MAP_CONFIG.pitch)

  // The map arrives through the output once it is loaded; the pin goes on it
  addPin(map: mapboxgl.Map) {
    new mapboxgl.Marker({ ...MARKER_CONFIG }).setLngLat(this.lngLat()).addTo(map)
  }
}
```

Su `mini-map.component.html` desapareció: la plantilla es tan corta que va en
línea, como dicen las reglas del repositorio.

### Cómo funciona por dentro

**Inputs que se leen una vez.** `center`, `style`, `pitch`, `interactive` y
`controls` se leen dentro de `ngAfterViewInit`, cuando se crea el mapa, y nunca
más. Si la página cambiara `[center]` después, el mapa no se movería. Es una
decisión, no un descuido: mover el mapa es `flyTo`, y para eso está `mapReady`.
Documentarlo en el comentario evita que alguien espere lo contrario.

**`model()` para el zoom.** Un `input()` va en una sola dirección: del padre al
hijo. El zoom tiene que ir en las dos: el deslizador de `fullscreen` mueve el
mapa, y la rueda del ratón mueve el deslizador. `model()` es una señal de
escritura que el padre puede enlazar con `[(zoom)]`: cuando el hijo hace
`this.zoom.set(...)`, el padre recibe el valor nuevo. El par `effect` +
`zoomend` del Módulo MP3 vive ahora dentro del componente, y la regla contra
el bucle es la misma: una señal con el mismo valor no notifica.

**`output()` para devolver el mapa.** El componente posee el mapa, pero cada
página necesita hacer algo propio con él: un pin, un listener de clic, un
`flyTo`. En vez de exponer métodos para cada caso, `mapReady` entrega el objeto
crudo una vez, dentro de `map.on('load')`, cuando el estilo y las primeras
teselas ya cargaron. Es una vía de escape a propósito: la página hace lo suyo y
el componente no tiene que saber de pines ni de marcadores.

**Por qué el mapa sigue en una señal.** El `effect` del zoom se declara al crear
la clase (un `effect` necesita contexto de inyección, así que no puede esperar
a `ngAfterViewInit`), pero el mapa aparece más tarde. La señal `map` es el
puente: el efecto corre, ve `null`, no hace nada; cuando `ngAfterViewInit` hace
`map.set(map)`, el efecto vuelve a correr con el mapa en mano.

**`host: { class: 'block' }`.** Un elemento personalizado (`<app-map>`) es
`display: inline` por defecto, y un `inline` no tiene alto. Con `block` en el
host, la página le da tamaño con una clase (`map-container`, `h-64`) y el `div`
de adentro lo llena con `h-full w-full`. Es el objeto `host` del decorador, no
`@HostBinding`, como piden las reglas del repositorio.

**El token en el envoltorio.** `mapboxgl.accessToken` es una propiedad global
de la librería; ponerla en cada componente era repetirse. Ahora está en
`mapbox.utils.ts`, que ya era el único lugar desde donde se importa Mapbox
(Módulo MP2): quien importa el mapa, importa el token.

### Errores comunes

- **Leer `input.required` antes de tiempo.** En el constructor o en un
  inicializador de campo el input todavía no tiene valor y Angular lanza un
  error. Dentro de `ngAfterViewInit` (o un `effect`) ya está.
- **Esperar que `[center]` mueva el mapa** después de creado. No lo hace; se usa
  `flyTo` sobre el mapa de `mapReady`.
- **Usar el mapa antes de `mapReady`.** Un pin agregado antes de `load` puede
  funcionar, pero una capa o una fuente no; la salida ordena las cosas.
- **Olvidar `host: { class: 'block' }`** y poner `h-64` en `<app-map>`: la clase
  está, pero un elemento `inline` la ignora y el mapa mide cero.
- **Un `input()` donde hace falta `model()`.** El hijo puede escribir la señal,
  pero el padre no se entera; el deslizador quedaría desincronizado.

### Resumen

`app-map` posee el mapa: lo crea en `ngAfterViewInit`, lo borra en `onDestroy`
y lleva el `effect` del zoom, los listeners y los controles. Recibe inputs de
una vez (`center`, `style`, `pitch`, `interactive`, `controls`) y un `model()`
vivo (`zoom`); entrega `mapReady` (el mapa crudo, en `load`) y `centerChange`
(en `moveend`). `host: { class: 'block' }` deja que la página le dé alto, el
token vive en `mapbox.utils.ts` y el mini mapa queda en veinte líneas.

### Preguntas de entrevista

#### 1. ¿Por qué un componente y no un servicio para envolver una librería que dibuja en el DOM?

**Respuesta:**

Porque lo que dibuja está atado a un elemento y a un ciclo de vida: hay que
crearlo cuando el elemento existe y destruirlo cuando desaparece. Un componente
tiene exactamente esos dos momentos (`ngAfterViewInit` y `onDestroy`). Un
servicio raíz vive toda la sesión y no sabe cuándo se fue el elemento; un
servicio por componente agrega una capa sin reutilizar nada.

#### 2. ¿Cuál es la diferencia entre `input()` y `model()`?

**Respuesta:**

`input()` es de solo lectura para el hijo: el padre manda el valor y el hijo lo
lee como señal. `model()` es una señal de escritura enlazable en dos
direcciones: el padre la pasa con `[(prop)]` y, cuando el hijo hace
`prop.set(...)`, el padre recibe el cambio. Se usa cuando el hijo también es
fuente del valor, como el zoom que cambia con la rueda del ratón.

#### 3. ¿Por qué `app-map` entrega el mapa crudo por un `output` en vez de exponer métodos?

**Respuesta:**

Porque cada página hace algo distinto con el mapa (un pin, un listener de clic,
`flyTo`) y envolver cada caso en un método haría crecer el componente sin fin.
Entregar el objeto una vez, cuando está listo, mantiene al componente pequeño y
deja a la página hacer lo suyo. El costo es que la página conoce la API de
Mapbox; en una app de estudio sobre Mapbox, eso es lo que se quiere.

#### 4. ¿Qué pasa si una página cambia `[center]` después de que el mapa se creó?

**Respuesta:**

Nada: el componente lo lee una sola vez, al crear el mapa. Está documentado en
el input. Para mover el mapa se usa `flyTo` (o `jumpTo`) sobre el mapa recibido
por `mapReady`. Si se quisiera un `center` vivo, habría que agregar un `effect`
que llame a `flyTo` cuando cambie, y decidir qué hacer cuando el cambio viene
del propio mapa.

<!-- /study-guide:section:maps-mp10-map-component -->

<!-- study-guide:section:maps-mp11-fullscreen-on-app-map -->

## Módulo MP11: `fullscreen` sobre `app-map`: `[(zoom)]` y `mapReady`

**Enlazar una página con `app-map` es escribir bindings en vez de crear el
mapa.** Lo que sigue migra `fullscreen`: `[(zoom)]` conecta una señal con el
`model()` del hijo, `(centerChange)` trae el centro y `mapReady` entrega el
mapa para el pin y el reset.

### El problema

`app-map` ya existe y el mini mapa lo usa. `fullscreen` seguía creando su mapa a
mano, con las mismas sesenta líneas que ahora viven en el componente. Al
migrarla aparecen dos cosas que el mini mapa no necesitaba: el zoom tiene que
ir **en las dos direcciones** (el deslizador mueve el mapa y la rueda mueve el
deslizador), y el botón de volver necesita **el mapa** para hacer `flyTo`.

### El código del repositorio

> **Versión de este módulo.** Así quedó la página al migrarla a `app-map`. El
> archivo actual tiene dos cambios más, que se explican más adelante: `zoomLevel`
> y `coordinates` son señales persistidas y `[center]` recibe `coordinates()`
> ([Módulo MP15](#módulo-mp15-la-última-vista-de-cada-mapa-guardada)), y el panel
> usa el pipe `lngLat`, así que `imports` es `[DecimalPipe, LngLatPipe, MapComponent]`
> ([Módulo MP17](#módulo-mp17-un-pipe-propio-lnglat)). El resto es igual.

La página entera, en
[`fullscreen-map-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/fullscreen-map-page/fullscreen-map-page.component.ts):

```ts
// The map itself comes from app-map (creation, zoom sync, controls, cleanup). This page
// keeps what is its own: the controls panel, the pin at the center and the reset button
@Component({
  selector: 'app-fullscreen-map-page',
  templateUrl: './fullscreen-map-page.component.html',
  imports: [DecimalPipe, MapComponent],
})
export default class FullscreenMapPageComponent {
  // The map, once app-map hands it over (null until then); reset() needs it for flyTo
  map = signal<mapboxgl.Map | null>(null)
  // Single source of truth for the zoom: the slider writes it, [(zoom)] carries it to the
  // map, and the map writes it back when the user zooms with the wheel or the +/- buttons
  zoomLevel = signal(FS_MAP_CONFIG.zoom)
  // Center of the map as { lng, lat }, shown in the panel; (centerChange) writes it on every move
  coordinates = signal<Coordinates | null>({
    lng: FS_MAP_CONFIG.center[0],
    lat: FS_MAP_CONFIG.center[1],
  })

  // Exposed so the template can read the config and the texts
  readonly FS_MAP_CONFIG = FS_MAP_CONFIG
  readonly FS_TEXTS = FS_TEXTS

  // Called by the slider: saves the new value (an <input> gives a string, hence Number)
  zoomLevelHandler(value?: number) {
    if (value !== undefined) {
      this.zoomLevel.set(Number(value))
    }
    return this.zoomLevel()
  }

  // app-map emits the map once it is loaded: keep it and put the pin on it
  onMapReady(map: mapboxgl.Map) {
    this.map.set(map)
    // The pin: it is only visible once it is added to the map
    new mapboxgl.Marker({
      color: FS_MARKER_CONFIG.color,
      draggable: FS_MARKER_CONFIG.draggable,
    })
      .setLngLat(FS_MARKER_CONFIG.position)
      .addTo(map)
  }

  // Move the map back to the initial center and zoom. The map tells app-map when the
  // animation ends ('zoomend', 'moveend'), and app-map updates the signals through its bindings
  reset() {
    this.map()?.flyTo({ center: FS_MAP_CONFIG.center, zoom: FS_MAP_CONFIG.zoom })
  }
}
```

Y el principio de la plantilla, donde antes estaba el `<div #map>`
([`fullscreen-map-page.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/fullscreen-map-page/fullscreen-map-page.component.html)):

```html
<!-- The shared map component. map-container gives it the height (full viewport minus the navbar).
     [(zoom)] is two-way: the slider moves the map and the map moves the slider.
     (centerChange) follows the map; (mapReady) hands the map over once it is loaded -->
<app-map
  class="map-container"
  [center]="FS_MAP_CONFIG.center"
  [pitch]="FS_MAP_CONFIG.pitch"
  [(zoom)]="zoomLevel"
  (centerChange)="coordinates.set($event)"
  (mapReady)="onMapReady($event)"
/>
```

El panel de abajo no cambió: el deslizador sigue llamando a `zoomLevelHandler`
y las coordenadas siguen leyendo `coordinates()`.

Desapareció todo lo demás: `viewChild`, `DestroyRef`, `ngAfterViewInit`,
`zoomEffect`, `mapListeners` con sus cuatro listeners y sus cuatro controles.
La página pasó de 119 líneas a 60, y ya no importa `environment`.

### Cómo funciona por dentro

**`[(zoom)]="zoomLevel"` enlaza una señal con un `model()`.** Es la sintaxis de
dos vías («banana en una caja»): `[zoom]` manda el valor de la página al hijo y
`(zoomChange)` recibe lo que el hijo escribe. Como `zoom` es un `model()` y
`zoomLevel` es una señal de escritura, Angular las conecta directo: se escribe
`zoomLevel`, **sin paréntesis**. Si la página hace `zoomLevel.set(10)`, el
`effect` de `app-map` llama a `map.zoomTo(10)`; si el usuario usa la rueda,
`app-map` hace `zoom.set(map.getZoom())` y `zoomLevel` recibe el valor nuevo.
Una sola señal, dos dueños, sin bucle: un valor igual al actual no notifica
(Módulo MP3).

**`(centerChange)="coordinates.set($event)"`.** `app-map` emite `{ lng, lat }`
en cada `moveend`, y la página lo guarda en su señal sin pasar por un método.
`$event` es lo que el hijo emitió. Es un `output()` común, de una vía: el centro
no vuelve al mapa (para moverlo está `flyTo`).

**`mapReady` para el pin y el reset.** La página necesita el mapa dos veces:
para poner el pin al arrancar y para `flyTo` cuando aprietan «Reset». Las dos
salen del mismo objeto que `app-map` entrega en `(mapReady)`: `onMapReady` lo
guarda en la señal `map` y pone el pin. `reset()` usa `this.map()?.flyTo(...)`;
el `?.` cubre el caso de apretar antes de que el mapa cargue.

**El viaje de un «Reset».** `flyTo` anima el mapa hasta el centro y el zoom
iniciales. Al terminar, Mapbox dispara `zoomend` y `moveend` **dentro de
`app-map`**; el componente hace `zoom.set(15)` y `centerChange.emit(...)`; los
bindings `[(zoom)]` y `(centerChange)` llevan los valores a `zoomLevel` y
`coordinates`; el deslizador y los números del panel se actualizan. La página
no tocó ninguna señal: el mapa es el que manda, igual que en el Módulo MP5.

**Lo que la página ya no sabe.** No sabe cómo se crea un mapa, cuándo se borra
ni qué controles tiene. Si mañana cambia el estilo o se agrega un control, se
cambia en `app-map` y las tres páginas lo reciben. Eso es lo que se gana con un
componente: un lugar para cada decisión.

### Errores comunes

- **`[zoom]="zoomLevel()"` en vez de `[(zoom)]="zoomLevel"`.** El deslizador
  mueve el mapa, pero la rueda del ratón no mueve el deslizador: el valor va en
  una sola dirección.
- **`[(zoom)]="zoomLevel()"` con paréntesis.** No compila: una llamada no se
  puede asignar. La sintaxis de dos vías con señales recibe la señal, no su
  valor.
- **Llamar a `flyTo` antes de `mapReady`.** `this.map()` todavía es `null`; con
  `?.` no rompe, pero tampoco hace nada. Si hace falta mover el mapa al cargar,
  se hace dentro de `onMapReady`.
- **Olvidar `MapComponent` en `imports`.** Angular avisa que `app-map` no es un
  elemento conocido.

### Resumen

`fullscreen` ya no crea el mapa: enlaza `app-map` con `[center]`, `[pitch]`,
`[(zoom)]`, `(centerChange)` y `(mapReady)`. `[(zoom)]="zoomLevel"` conecta una
señal de la página con el `model()` del hijo, sin paréntesis. `onMapReady`
guarda el mapa y pone el pin, y `reset()` hace `flyTo` con él; los eventos del
mapa llegan a las señales a través de los bindings, así que la página no
escribe señales al resetear.

### Preguntas de entrevista

#### 1. ¿Qué hace exactamente `[(zoom)]="zoomLevel"` cuando `zoom` es un `model()`?

**Respuesta:**

Es azúcar para dos bindings: `[zoom]="zoomLevel()"` (del padre al hijo) y
`(zoomChange)="zoomLevel.set($event)"` (del hijo al padre). Con un `model()` en
el hijo y una señal de escritura en el padre, Angular los conecta directo, y
por eso se pasa la señal sin llamarla. Cualquiera de los dos que escriba, el
otro se entera.

#### 2. ¿Por qué la página guarda el mapa en una señal si `app-map` ya lo tiene?

**Respuesta:**

Porque `reset()` corre más tarde, cuando el usuario aprieta el botón, y necesita
el objeto para `flyTo`. `app-map` no expone un método «volver al inicio» (sería
decidir por cada página qué es el inicio); entrega el mapa una vez por
`mapReady` y la página lo guarda donde lo pueda leer después. Es una señal por
costumbre del proyecto; una propiedad normal también serviría, porque ningún
`effect` la lee.

#### 3. Al apretar «Reset», ¿quién actualiza el deslizador y las coordenadas?

**Respuesta:**

El mapa, a través de `app-map`. `flyTo` anima el mapa; al terminar, Mapbox
dispara `zoomend` y `moveend` dentro de `app-map`, que escribe su `model()` y
emite `centerChange`; los bindings de la plantilla llevan esos valores a las
señales de la página. `reset()` no toca ninguna señal: si lo hiciera, el panel
cambiaría antes de que termine la animación.

#### 4. ¿Qué se ganó al sacar el mapa de la página, además de líneas?

**Respuesta:**

Un lugar para cada decisión. El estilo, los controles, el token, cuándo se
crea y cuándo se borra el mapa están en un solo archivo, y las tres páginas
reciben cualquier cambio. La página queda con lo que la distingue (el panel, el
pin, el reset) y se lee entera en una pantalla. Y el mismo componente sirve
para el mini mapa, que necesita un subconjunto, con dos inputs en `false`.

<!-- /study-guide:section:maps-mp11-fullscreen-on-app-map -->

<!-- study-guide:section:maps-mp12-markers-on-app-map -->

## Módulo MP12: `markers` sobre `app-map`: `mapReady` como vía de escape

**Un componente envoltorio no tiene que cubrir toda la API de la librería.**
Este módulo migra `markers` y usa el mapa crudo de `mapReady` como vía de
escape para lo que sólo esa página necesita: el clic que agrega pines.

### El problema

Quedaba `markers`, la página con más código propio: el clic que agrega pines,
los pines arrastrables y el panel. `app-map` no sabe nada de marcadores, y no
debería: si cada página le pidiera un input o un método nuevo, el componente
crecería sin fin. La pregunta de este módulo es cómo una página hace **lo
suyo** con un mapa que no creó.

### El código del repositorio

> **Versión de este módulo.** Aquí la página todavía crea los pines ella misma
> (`addMarker`). En el archivo actual los datos están en un servicio y un
> `effect` dibuja los pines
> ([Módulo MP13](#módulo-mp13-markersservice-los-datos-en-un-servicio-los-pines-como-proyección),
> más adelante); `zoomLevel` es una señal persistida y vuelve `coordinates`, que
> alimenta `[center]` y recibe `(centerChange)`
> ([Módulo MP15](#módulo-mp15-la-última-vista-de-cada-mapa-guardada)); y la
> página importa `LngLatPipe` en vez de `DecimalPipe`
> ([Módulo MP17](#módulo-mp17-un-pipe-propio-lnglat)). `onMapReady` y el `click`
> siguen igual.

En
[`markers-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/markers-page/markers-page.component.ts),
lo que cambió:

```ts
// The map comes from app-map (creation, zoom sync, controls, cleanup). This page keeps the
// markers: a list in a signal, a click on the map that adds one (with the next color of the
// list), a floating panel that shows them, and buttons to fly to a marker, remove it or
// remove them all
@Component({
  selector: 'app-markers-page',
  imports: [DecimalPipe, MapComponent],
  templateUrl: './markers-page.component.html',
})
export default class MarkersPageComponent {
  // The map, once app-map hands it over (null until then); addMarker and flyToMarker need it
  map = signal<mapboxgl.Map | null>(null)
  // Every marker on the map, newest first. The template draws the panel from this list
  markers = signal<Marker[]>([])
  // Bound to app-map with [(zoom)]; flyToMarker keeps the zoom the user has
  zoomLevel = signal(MK_MAP_CONFIG.zoom)

  // Exposed as properties so the template can read the config, the texts and the color helper
  readonly MK_MAP_CONFIG = MK_MAP_CONFIG
  readonly MARKERS_TEXTS = MARKERS_TEXTS
  readonly ColorizationUtils = ColorizationUtils

  // app-map emits the map once it is loaded: keep it, listen for clicks and add the first marker
  onMapReady(map: mapboxgl.Map) {
    this.map.set(map)
    // A click anywhere on the map adds a marker there. Mapbox gives the point as `lngLat`.
    // This listener is specific to this page, so it lives here and not in app-map
    map.on('click', (event) => this.addMarker(event.lngLat, ColorizationUtils.colorFromList()))
    // The first marker, at the center, goes through the same path as the ones added by click
    this.addMarker(MK_MARKER_CONFIG.position, MK_MARKER_CONFIG.color)
  }

  // Creates the Mapbox marker, puts it on the map and adds it to the list.
  // The whole config object goes to Marker: it reads color, draggable and element and ignores
  // the rest. Swap MK_MARKER_CONFIG for mkMarkerConfigPin() to get the custom pin
  addMarker(position: mapboxgl.LngLatLike, color: string) {
    const map = this.map()
    if (!map) return

    const mapboxMarker = new mapboxgl.Marker({ ...MK_MARKER_CONFIG, color })
      .setLngLat(position)
      .addTo(map)

    this.markerListeners(mapboxMarker)
    // uuid gives each marker an id that never repeats, so @for can track the rows by it
    this.markers.update((markers) => [{ id: uuidv4(), color, mapboxMarker }, ...markers])
  }

  // ... markerListeners, flyToMarker, markerRemove and markerRemoveAll as in Módulo MP7
}
```

Y el principio de la plantilla
([`markers-page.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/markers-page/markers-page.component.html)):

```html
<!-- The shared map component, sized like in fullscreen. [(zoom)] keeps the zoom the user has
     for flyToMarker; (mapReady) hands the map over so the page can listen for clicks and add pins -->
<app-map
  class="map-container"
  [center]="MK_MAP_CONFIG.center"
  [pitch]="MK_MAP_CONFIG.pitch"
  [(zoom)]="zoomLevel"
  (mapReady)="onMapReady($event)"
/>
```

Se fueron `viewChild`, `DestroyRef`, `ngAfterViewInit`, el `effect` del zoom,
`mapListeners` con sus controles y la señal `coordinates`, que la plantilla
nunca leía. Quedó lo que es de la página: 83 líneas en vez de 133.

### Cómo funciona por dentro

**El listener de clic va en la página.** `app-map` escucha `zoomend`,
`moveend` y `error` porque todas las páginas los quieren. El `click` que agrega
un pin lo quiere sólo `markers`. Por eso no es un input ni una salida del
componente: la página recibe el mapa por `mapReady` y le cuelga el listener ella
misma, con `map.on('click', ...)`. Es la **vía de escape**: cuando una página
necesita algo de Mapbox que el componente no envuelve, usa el objeto crudo.

**El primer pin espera al mapa.** Antes, `ngAfterViewInit` creaba el mapa y en
la línea siguiente agregaba el pin. Ahora el pin se agrega en `onMapReady`,
cuando el mapa ya cargó. `addMarker` lee `this.map()` y, si todavía es `null`,
no hace nada: un clic no puede llegar antes que el mapa, pero el `return`
protege a quien llame a `addMarker` desde otro lugar.

**`[(zoom)]` sin deslizador.** `markers` no tiene deslizador, pero enlaza
`zoomLevel` igual, en las dos direcciones, para que `flyToMarker` vuele al pin
**con el zoom que el usuario dejó** (si hizo zoom con la rueda, `app-map` ya
escribió el valor nuevo en la señal). Un `[zoom]` de una vía dejaría la señal
en 15 para siempre.

**Lo que no se enlaza, no existe.** `markers` no pasa `(centerChange)`: el panel
no muestra el centro. El `output` se emite igual dentro de `app-map`, pero sin
nadie suscrito no cuesta nada. Cada página toma del componente lo que usa.

**Los pines no son de `app-map`.** El componente no sabe que hay marcadores:
cuando `markers` se destruye, `app-map` hace `map.remove()`, que se lleva el
mapa y, con él, los pines que colgaban de ese mapa. La lista en la señal muere
con la página. Guardarla en otro lado es el tema del módulo siguiente.

### Errores comunes

- **Pedirle a `app-map` un input `clickable` o un output `mapClick`** para cada
  cosa que una página necesite. El componente termina envolviendo toda la API
  de Mapbox. `mapReady` existe para eso.
- **Agregar el primer pin en el constructor o en `ngOnInit`.** El mapa todavía
  no existe; `addMarker` sale por el `return` y el pin no aparece.
- **Enlazar `[zoom]="zoomLevel()"`** y volar siempre al zoom inicial: la señal
  no se entera de la rueda del ratón.
- **Dejar `coordinates` y su listener** porque «estaban»: la señal que nadie lee
  es código que hay que mantener sin motivo.

### Resumen

`markers` recibe el mapa por `(mapReady)` y le cuelga su propio `click`. El
primer pin se agrega en `onMapReady`, y `addMarker` protege con `if (!map)`.
`[(zoom)]` va aunque no haya deslizador, para que `flyToMarker` respete el zoom
del usuario; `coordinates` no va, porque lo que la plantilla no lee no se
guarda. Los pines viven con el mapa y mueren con la página.

### Preguntas de entrevista

#### 1. ¿Cuándo conviene que un componente envoltorio exponga el objeto de la librería en vez de envolver cada función?

**Respuesta:**

Cuando las necesidades de los consumidores son distintas entre sí y van a
crecer: un pin aquí, un listener allá, una capa después. Envolver cada caso
agranda el componente y lo acopla a cada página. Exponer el objeto una vez, en
el momento en que está listo, mantiene el componente chico y deja a cada página
hacer lo suyo. El costo es que la página conoce la librería; se acepta cuando
esa librería es parte del dominio de la app.

#### 2. ¿Por qué `markers` enlaza `[(zoom)]` si no tiene deslizador?

**Respuesta:**

Porque necesita **leer** el zoom actual para `flyToMarker`, y el zoom lo cambia
el usuario con la rueda o los botones. Con el enlace de dos vías, `app-map`
escribe cada cambio en la señal de la página; con `[zoom]` de una vía la señal
se quedaría en el valor inicial. No importa que la página nunca escriba el
zoom: lo que importa es que lo recibe.

#### 3. ¿Qué pasa con los pines cuando el usuario cambia de ruta?

**Respuesta:**

Se van con el mapa. `app-map` hace `map.remove()` al destruirse, y Mapbox quita
el mapa y todo lo que colgaba de él, pines incluidos. La señal `markers` también
muere con la página. Para que los pines sobrevivan a la navegación, la lista
tiene que vivir fuera de la página, en un servicio, y la página volver a
dibujarlos al entrar: es el Módulo MP13.

#### 4. ¿Por qué `addMarker` chequea `this.map()` si el clic no puede llegar antes que el mapa?

**Respuesta:**

Porque `addMarker` es un método público que cualquiera puede llamar desde otro
lugar (otro listener, un botón, un test), y el tipo de la señal es
`Map | null`. El `if (!map) return` deja el método seguro en cualquier momento y
le da a TypeScript un `map` sin `null` para el `addTo`. Un `!` haría lo mismo
en el compilador, pero no en tiempo de ejecución.

<!-- /study-guide:section:maps-mp12-markers-on-app-map -->

<!-- study-guide:section:maps-mp13-markers-service -->

## Módulo MP13: `MarkersService`: los datos en un servicio, los pines como proyección

**Los datos duran; el DOM, no.** Este módulo saca los marcadores a un servicio
raíz como datos planos y deja que un `effect` dibuje los pines a partir de
ellos, así sobreviven a la navegación.

### El problema

La lista de marcadores vivía en la página. Al ir a `fullscreen` y volver, la
página se destruye y se crea de nuevo: lista vacía, pines perdidos. Y cada
entrada guardaba el objeto `mapboxgl.Marker`, un elemento del DOM atado a un
mapa que ya no existe. Hacen falta dos cosas: que los **datos** vivan fuera de
la página, en algo que dure toda la sesión, y que la página sepa **dibujar
otra vez** esos datos sobre un mapa nuevo.

### El código del repositorio

**El marcador como datos.** En
[`mapbox.interfaces.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/interfaces/mapbox.interfaces.ts),
`Marker` ya no tiene el objeto de Mapbox:

```ts
// A marker as data: what the list needs to draw it and the pin needs to be placed, nothing
// from Mapbox. `id` lets @for track each row and the service find it; `color` is the hex the
// pin is painted with; `lngLat` is where it is (the service updates it after a drag)
export interface Marker {
  id: string
  color: string
  lngLat: Coordinates
}
```

**El servicio.** Nuevo, en
[`markers.service.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/services/markers.service.ts):

> **Versión de este módulo.** En el archivo actual `markers` es
> `persistedSignal<Marker[]>('markers', [...])`, con la misma forma y los mismos
> métodos; el cambio se explica en el
> [Módulo MP14](#módulo-mp14-persistedsignal-guardar-en-localstorage-sin-pensar-en-ello),
> más adelante.

```ts
// The markers as data: id, color and position, nothing from Mapbox. A root service lives for
// the whole session, so the list survives leaving the markers page and coming back; the page
// draws the pins from this list and asks the service for every change.
// Every method creates a new array (update/set): a signal only notifies when its value changes
@Service()
export class MarkersService {
  // The first marker, at the center of the markers page, is there from the start
  readonly markers = signal<Marker[]>([
    {
      id: uuidv4(),
      color: MK_MARKER_CONFIG.color,
      lngLat: { lng: MK_MARKER_CONFIG.position[0], lat: MK_MARKER_CONFIG.position[1] },
    },
  ])

  // Newest first, so the panel shows the last one on top. Only lng and lat are kept: a Mapbox
  // LngLat has methods too, and plain data is what can be saved or compared
  add(lngLat: Coordinates, color: string) {
    const marker: Marker = { id: uuidv4(), color, lngLat: { lng: lngLat.lng, lat: lngLat.lat } }
    this.markers.update((markers) => [marker, ...markers])
  }

  // Called after a drag: the pin already moved, the data follows
  move(id: string, lngLat: Coordinates) {
    this.markers.update((markers) =>
      markers.map((m) =>
        m.id === id ? { ...m, lngLat: { lng: lngLat.lng, lat: lngLat.lat } } : m,
      ),
    )
  }

  remove(id: string) {
    this.markers.update((markers) => markers.filter((m) => m.id !== id))
  }

  removeAll() {
    this.markers.set([])
  }
}
```

**La página como puente.** En
[`markers-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/markers-page/markers-page.component.ts):

> **Versión de este módulo.** El archivo actual suma dos cosas que vienen
> después: `zoomLevel` es `persistedSignal('markers.zoom', ...)` y hay una señal
> `coordinates` persistida para `[center]`
> ([Módulo MP15](#módulo-mp15-la-última-vista-de-cada-mapa-guardada)), y
> `imports` es `[LngLatPipe, MapComponent]` en vez de `[DecimalPipe, MapComponent]`
> ([Módulo MP17](#módulo-mp17-un-pipe-propio-lnglat)). El `effect`, `onMapReady`,
> `createPin` y `flyToMarker` son el código actual.

```ts
// The map comes from app-map and the markers come from MarkersService (plain data that
// survives navigation). This page is the bridge: it draws a Mapbox pin for every marker of
// the service, and turns clicks, drags and buttons into calls to the service.
// The service is the source of truth; the pins are a projection of it
@Component({
  selector: 'app-markers-page',
  imports: [DecimalPipe, MapComponent],
  templateUrl: './markers-page.component.html',
})
export default class MarkersPageComponent {
  readonly markersService = inject(MarkersService)
  // The map, once app-map hands it over (null until then)
  map = signal<mapboxgl.Map | null>(null)
  // The list the panel draws; same signal as the service, under a short name
  markers = this.markersService.markers
  // Bound to app-map with [(zoom)]; flyToMarker keeps the zoom the user has
  zoomLevel = signal(MK_MAP_CONFIG.zoom)
  // The Mapbox pins, by marker id. They belong to this page (and die with its map), not to
  // the service: a pin is a DOM element, and the service keeps only data
  private readonly pins = new Map<string, mapboxgl.Marker>()

  // ... MK_MAP_CONFIG, MARKERS_TEXTS and ColorizationUtils exposed to the template

  // Service -> map. Runs when the map arrives and on every change of the list: creates a pin
  // for each marker that has none, moves the ones that exist, removes the ones that left.
  // Comparing by id is what lets the same list be drawn again on a new map (back navigation)
  private readonly syncPins = effect(() => {
    const map = this.map()
    const markers = this.markers()
    if (!map) return

    const ids = new Set(markers.map((m) => m.id))
    for (const [id, pin] of this.pins) {
      if (!ids.has(id)) {
        pin.remove()
        this.pins.delete(id)
      }
    }
    for (const marker of markers) {
      const pin = this.pins.get(marker.id)
      if (pin) {
        pin.setLngLat(marker.lngLat)
      } else {
        this.pins.set(marker.id, this.createPin(marker, map))
      }
    }
  })

  // app-map emits the map once it is loaded: keep it (the effect takes it from here) and listen
  // for clicks. A click anywhere on the map adds a marker there; Mapbox gives the point as lngLat
  onMapReady(map: mapboxgl.Map) {
    map.on('click', (event) =>
      this.markersService.add(event.lngLat, ColorizationUtils.colorFromList()),
    )
    this.map.set(map)
  }

  // The whole config object goes to Marker: it reads color, draggable and element and ignores
  // the rest. Swap MK_MARKER_CONFIG for mkMarkerConfigPin() to get the custom pin.
  // Dragging the pin does not move the map, so the map never fires 'dragend' for it: the event
  // belongs to the pin. Where it landed goes to the service, and the row in the panel follows
  private createPin(marker: Marker, map: mapboxgl.Map) {
    const pin = new mapboxgl.Marker({ ...MK_MARKER_CONFIG, color: marker.color })
      .setLngLat(marker.lngLat)
      .addTo(map)

    pin.on('dragend', () => this.markersService.move(marker.id, pin.getLngLat()))
    return pin
  }

  // Animates the map to the marker, keeping the zoom the user has
  flyToMarker(marker: Marker) {
    this.map()?.flyTo({ center: marker.lngLat, zoom: this.zoomLevel() })
  }
}
```

En la plantilla, las filas leen los datos y los botones hablan con el servicio
(desde el [Módulo MP17](#módulo-mp17-un-pipe-propio-lnglat) los dos `number` son un solo `lngLat`):

```html
<!-- Plain data from the service; after a drag the service updates it and the row follows -->
<span class="text-xs"
  >{{ marker.lngLat.lng | number: '1.4-4' }}, {{ marker.lngLat.lat | number: '1.4-4' }}</span
>
```

```html
(click)="markersService.remove(marker.id)"
...
(click)="flyToMarker(marker)"
...
(click)="markersService.removeAll()"
```

Se fueron `addMarker`, `markerListeners`, `markerRemove` y `markerRemoveAll` de
la página, y con ellos el truco del `{ ...m }` en `dragend`.

### Cómo funciona por dentro

**Dos capas con dueños distintos.** El servicio guarda **datos**: tres campos
planos por marcador, en una señal, con cuatro operaciones. La página guarda
**pines**: objetos de Mapbox en un `Map<id, Marker>` que no es una señal. Los
datos duran toda la sesión (el servicio es raíz); los pines duran lo que dura
el mapa de esa página. La regla de una frase: el servicio es la fuente de la
verdad, los pines son una proyección.

**El `effect` que concilia.** `syncPins` lee dos señales, `map` y `markers`, y
vuelve a correr cuando cualquiera cambia. Cada vez hace lo mismo, de principio
a fin: quita los pines cuyo `id` ya no está en la lista, mueve los que siguen
(`setLngLat` con la posición de los datos; si no cambió, Mapbox no hace nada) y
crea los que faltan. No distingue «agregaron uno» de «borraron todos»: compara
y arregla. Por eso también sirve para **volver a la página**: el mapa nuevo
llega por `mapReady`, `map.set(map)` dispara el efecto, el `Map` de pines está
vacío, y los pines se crean otra vez desde la lista que el servicio conservó.

**El clic ya no crea pines.** `onMapReady` escucha `click` y llama a
`markersService.add(...)`. El servicio actualiza su señal, el efecto ve un `id`
nuevo sin pin y lo crea. La página nunca llama a `new mapboxgl.Marker` desde un
manejador de eventos: sólo desde el efecto. Un solo camino para crear pines,
sin importar quién pidió el marcador.

**El arrastre cierra el círculo.** `dragend` es un evento del pin (Módulo
MP6). El manejador llama a `markersService.move(id, pin.getLngLat())`; el
servicio reemplaza esa entrada por una copia con la posición nueva; la fila del
panel, que lee `marker.lngLat`, se actualiza sola; y el efecto, al correr, hace
`setLngLat` con la posición que el pin ya tiene. Desapareció el `{ ...m }` del
Módulo MP7: antes había que «tocar» la señal para que la plantilla releyera
`getLngLat()`; ahora la señal cambia porque los datos cambiaron.

**Por qué `lngLat` se copia campo por campo.** `event.lngLat` y
`pin.getLngLat()` devuelven un `LngLat` de Mapbox, que además de `lng` y `lat`
tiene métodos (`toArray`, `distanceTo`...). El servicio guarda
`{ lng: lngLat.lng, lat: lngLat.lat }`: datos planos, sin referencia a la
librería, que se pueden comparar, copiar y, en el módulo siguiente, guardar en
`localStorage`.

**`markers = this.markersService.markers`.** La página expone la señal del
servicio con un nombre corto para la plantilla. No la copia: es la misma señal,
y la plantilla se actualiza con cada cambio del servicio.

### Errores comunes

- **Guardar el `mapboxgl.Marker` en el servicio.** Es un elemento del DOM
  atado a un mapa; al volver a la página el mapa es otro y el pin apunta a uno
  que ya no existe. Además no se puede serializar.
- **Crear el pin en el manejador del clic y también en el efecto.** Pines
  duplicados. Un solo lugar crea pines: el efecto.
- **Olvidar `pin.remove()` al sacar un marcador de la lista.** El dato se va,
  el pin queda huérfano en el mapa. El efecto quita por `id` lo que ya no está.
- **Conciliar por posición en el arreglo** (`pins[i]`) en vez de por `id`: la
  lista se reordena (los nuevos van primero) y los pines se mezclan.
- **Leer `this.pins` como si fuera una señal.** No lo es, a propósito: es un
  detalle interno del efecto, y nadie más tiene que reaccionar a él.

### Resumen

`Marker` es `{ id, color, lngLat }`: datos planos, sin Mapbox. `MarkersService`
(`@Service()`, raíz) guarda la lista en una señal con `add`, `move`, `remove` y
`removeAll`, y cada cambio crea un arreglo nuevo. La página guarda los pines en
un `Map<id, mapboxgl.Marker>` y un `effect` concilia: quita, mueve y crea por
`id`. El clic llama a `add`, `dragend` a `move` y los botones a `remove` y
`removeAll`; nadie crea pines fuera del efecto, y por eso los marcadores
sobreviven a la navegación y se redibujan sobre el mapa nuevo.

### Preguntas de entrevista

#### 1. ¿Por qué los pines de Mapbox no se guardan en el servicio, junto con los datos?

**Respuesta:**

Porque un pin es un elemento del DOM atado a un mapa concreto, y el mapa se
destruye con la página. Si el servicio guardara pines, al volver tendría
referencias a un mapa que ya no existe. Y los datos planos se pueden
serializar, comparar y probar sin un navegador; un objeto de Mapbox, no. La
separación es: el servicio sabe **qué** hay, la página sabe **cómo** se
dibuja.

#### 2. ¿Qué hace el `effect` de conciliación y por qué compara por `id`?

**Respuesta:**

Cada vez que cambia el mapa o la lista, recorre las dos colecciones y deja los
pines iguales a los datos: quita los que sobran, mueve los que están, crea los
que faltan. Compara por `id` porque es lo único estable: la posición en el
arreglo cambia al agregar o borrar, y las coordenadas cambian al arrastrar.
Con `id`, el mismo marcador conserva su pin aunque la lista se reordene.

#### 3. ¿Qué pasa al arrastrar un pin, paso a paso?

**Respuesta:**

Mapbox mueve el pin y, al soltarlo, dispara `dragend` en el pin. El manejador
llama a `markersService.move(id, pin.getLngLat())`. El servicio reemplaza esa
entrada por una copia con la posición nueva y la señal notifica. La fila del
panel vuelve a leer `marker.lngLat` y muestra las coordenadas nuevas. El
`effect` corre, encuentra el pin por `id` y le hace `setLngLat` con la misma
posición que ya tiene; Mapbox no hace nada.

#### 4. ¿Por qué un servicio raíz y no uno provisto en la página?

**Respuesta:**

Porque el objetivo es que la lista sobreviva a la página. Un servicio provisto
en el componente (`providers: [...]`) se crea y se destruye con él, igual que
una propiedad. Un servicio raíz se crea una vez y vive toda la sesión; la
página siguiente lo inyecta y encuentra la lista como estaba. El costo es que
el estado queda en memoria aunque nadie lo mire; aquí son unos pocos objetos.

<!-- /study-guide:section:maps-mp13-markers-service -->

<!-- study-guide:section:maps-mp14-persisted-signal -->

## Módulo MP14: `persistedSignal`: guardar en `localStorage` sin pensar en ello

**Guardar en `localStorage` debería ser una decisión de una línea, no un
`getItem` en cada servicio.** Lo que sigue escribe `persistedSignal`, una señal
que lee al crearse y escribe con un `effect`, y decide qué se guarda y qué no.

### El problema

Los marcadores ya sobreviven a la navegación, pero no a una recarga: el
servicio raíz vive en memoria, y al recargar la pestaña la memoria se vacía.
`localStorage` es el lugar del navegador para guardar texto que dure entre
visitas. La pregunta es cómo usarlo sin llenar el servicio de
`getItem`/`setItem`, y qué conviene guardar y qué no.

### El código del repositorio

**La función.** Nueva, en
[`persisted-signal.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/shared/utils/persisted-signal.ts):

```ts
// A writable signal whose value is saved in localStorage and read back on the next visit.
// Use it like signal(): set, update and read as usual; saving is automatic.
// Call it where inject() is allowed (a field initializer of a service or a component): the
// effect that writes needs an injection context. JSON only: no Mapbox objects, no DOM nodes
export function persistedSignal<T>(key: string, initial: T): WritableSignal<T> {
  const fullKey = STORAGE_KEY_PREFIX + key
  const state = signal<T>(readStored(fullKey, initial))

  // Runs on every change of the signal (and once at the start, which rewrites the same value).
  // The browser can refuse to write (private mode, quota): log it, the app keeps working
  effect(() => {
    try {
      localStorage.setItem(fullKey, JSON.stringify(state()))
    } catch (error) {
      console.error('Could not save', fullKey, error)
    }
  })

  return state
}

// What is stored for that key, or the initial value if there is nothing or it is not valid JSON
function readStored<T>(key: string, initial: T): T {
  try {
    const raw = localStorage.getItem(key)
    return raw === null ? initial : (JSON.parse(raw) as T)
  } catch {
    return initial
  }
}
```

**El prefijo.** En
[`shared.constants.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/shared/constants/shared.constants.ts):

```ts
// Prefix of every localStorage key of this app. The version is part of it: when the shape
// of a saved value changes, bump it and the old entries are simply ignored
export const STORAGE_KEY_PREFIX = 'maps-app.v1.'
```

**El uso.** En
[`markers.service.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/services/markers.service.ts)
cambia una línea:

```ts
  // Saved in localStorage under 'markers'. The first visit starts with one marker at the
  // center of the markers page; after that, whatever the user left (an empty list included)
  readonly markers = persistedSignal<Marker[]>('markers', [
    {
      id: uuidv4(),
      color: MK_MARKER_CONFIG.color,
      lngLat: { lng: MK_MARKER_CONFIG.position[0], lat: MK_MARKER_CONFIG.position[1] },
    },
  ])
```

`add`, `move`, `remove` y `removeAll` no cambian: siguen haciendo `update` y
`set` sobre la misma señal. Nadie en el servicio ni en la página sabe que hay
un `localStorage` detrás.

### Cómo funciona por dentro

**Una señal normal con dos añadidos.** `persistedSignal` crea una `signal()`
como cualquier otra y devuelve esa misma señal; por eso el servicio la usa
igual que antes. Los añadidos son: el **valor inicial** sale de `localStorage`
si hay algo guardado, y un **`effect`** escribe el valor cada vez que cambia.
Leer, una vez; escribir, en cada cambio.

**Por qué necesita contexto de inyección.** `effect()` registra el efecto en
el inyector actual para poder destruirlo con él; si se llama desde cualquier
función suelta, Angular lanza un error. Un inicializador de campo de un
servicio o un componente corre durante la construcción, dentro del contexto, y
por eso `readonly markers = persistedSignal(...)` funciona. La misma regla que
`inject()`.

**El primer `effect` reescribe lo mismo.** Un efecto corre una vez al crearse,
así que la primera escritura guarda el valor que acaba de leerse. Es inofensivo
y evita un caso especial: la primera visita guarda el marcador inicial sin que
nadie lo pida.

**`try/catch` en los dos lados.** `localStorage` puede no estar disponible
(modo privado en algunos navegadores, cuota llena, permisos) y lo guardado
puede no ser JSON válido (otra versión de la app, alguien lo editó). Si leer
falla, se usa el valor inicial; si escribir falla, se registra en la consola y
la app sigue en memoria. Un error de almacenamiento nunca debe romper la
página.

**La versión en la clave.** `maps-app.v1.markers`. Si un día `Marker` cambia
de forma (un campo nuevo obligatorio, un nombre distinto), el JSON guardado con
la forma vieja rompería la app al leerlo. Subir a `v2` hace que la clave vieja
no se lea más: la app arranca con el valor inicial y la entrada vieja queda
huérfana hasta que el navegador la limpie. Es la migración más simple posible:
descartar.

**Qué se guarda y qué no.** Se guarda lo que es **dato y es del usuario**: la
lista de marcadores, con la posición a la que arrastró cada uno, y también la
lista vacía si borró todo (ese fue su último estado). No se guardan los objetos
de Mapbox (DOM, referencias circulares, `JSON.stringify` falla o devuelve
basura), el índice de color (es una ayuda de la sesión, sin sentido después),
ni `PROPERTY_LISTING` (es una constante, siempre igual).

**Lo que se perdió al guardar la lista vacía.** Antes, cada visita arrancaba
con un pin en el centro. Ahora, si el usuario borra todo y recarga, no hay pin:
`[]` es un valor guardado válido. Es lo correcto (se respeta lo que hizo) y
tiene un costo (una página sin pin parece vacía). Si molesta, la solución es
un botón «Agregar pin aquí», no volver a sembrar el pin a escondidas.

### Errores comunes

- **Llamar a `persistedSignal` fuera de un contexto de inyección** (en una
  función de utilidad, en un `setTimeout`): `effect()` lanza un error.
  Se llama en un inicializador de campo.
- **Guardar objetos con métodos o referencias al DOM.** `JSON.stringify` los
  deja a medias o lanza. Primero se convierten a datos planos (Módulo MP13).
- **Leer sin `try/catch`.** Un JSON roto en `localStorage` rompe la app en el
  arranque, y el usuario no tiene cómo arreglarlo.
- **Cambiar la forma de los datos sin subir la versión.** La app lee la forma
  vieja y falla en algún punto lejano del código, difícil de rastrear.
- **Persistir todo por costumbre.** Lo derivado, lo constante y lo que sólo
  tiene sentido en una sesión, no.

### Resumen

`persistedSignal(key, initial)` devuelve una señal normal que lee
`localStorage` al crearse y lo escribe con un `effect` en cada cambio. Se llama
en un inicializador de campo (contexto de inyección), como `inject()`. Guarda
sólo JSON, con `try/catch` al leer y al escribir, y una clave con prefijo y
versión (`maps-app.v1.`). Se persisten los marcadores como datos planos, lista
vacía incluida; no los objetos de Mapbox, ni el índice de color, ni las
constantes.

### Preguntas de entrevista

#### 1. ¿Cómo persistirías una señal en `localStorage` sin tocar a quien la usa?

**Respuesta:**

Con una función que cree la señal con el valor leído de `localStorage` (o el
inicial si no hay nada) y registre un `effect` que escriba el valor en cada
cambio, y que devuelva esa misma señal. Quien la usa hace `set` y `update` como
siempre; la escritura es automática. Hay que llamarla en un contexto de
inyección, porque `effect()` lo exige.

#### 2. ¿Por qué la clave lleva una versión?

**Respuesta:**

Porque lo guardado sobrevive a los despliegues. Si la app cambia la forma de
los datos y sigue leyendo la clave vieja, arranca con datos que ya no
entiende. Con la versión en la clave, la app nueva lee una clave nueva, no
encuentra nada y arranca con el valor inicial; lo viejo queda sin usar. Es la
migración más barata; una migración real leería lo viejo y lo convertiría.

#### 3. ¿Qué pasa si `localStorage` no está disponible?

**Respuesta:**

Leer lanza o devuelve `null`, y escribir lanza. Con `try/catch` en los dos
lados, la lectura cae al valor inicial y la escritura registra el error y
sigue; la señal funciona en memoria y la app no se entera, salvo por la
consola. Sin los `try/catch`, la página rompería en el arranque o en el primer
cambio.

#### 4. ¿Qué no conviene guardar en `localStorage` y por qué?

**Respuesta:**

Objetos con métodos o referencias al DOM (no son JSON), datos derivados (se
recalculan), constantes (siempre iguales), estado que sólo tiene sentido en
una sesión (un índice de color, una pestaña abierta) y, por otro motivo,
cualquier secreto o dato sensible: `localStorage` es texto plano al alcance
de cualquier script de la página.

<!-- /study-guide:section:maps-mp14-persisted-signal -->

<!-- study-guide:section:maps-mp15-persisted-view -->

## Módulo MP15: La última vista de cada mapa, guardada

**Si el usuario deja el mapa en una esquina, ahí tiene que encontrarlo al
volver.** Este módulo persiste el zoom y el centro de cada página y los
entrega a `app-map` como valor inicial.

### El problema

Los marcadores vuelven después de recargar, pero el mapa vuelve al centro y al
zoom de la configuración: el usuario había hecho zoom sobre una esquina de
Buenos Aires y la recarga lo devuelve a la vista inicial. Con `persistedSignal`
ya hecho, guardar la vista es cuestión de decidir **qué señales** y **cómo
entra el valor guardado al mapa**, porque `app-map` lee `center` una sola vez.

### El código del repositorio

En
[`fullscreen-map-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/fullscreen-map-page/fullscreen-map-page.component.ts),
las dos señales pasan a ser persistidas:

```ts
  // Single source of truth for the zoom: the slider writes it, [(zoom)] carries it to the
  // map, and the map writes it back when the user zooms with the wheel or the +/- buttons.
  // Persisted: the next visit opens the map at the zoom the user left
  zoomLevel = persistedSignal('fullscreen.zoom', FS_MAP_CONFIG.zoom)
  // Center of the map as { lng, lat }, shown in the panel; (centerChange) writes it on every
  // move. Persisted too, and passed to app-map as the initial [center]: the map starts where
  // the user left it (app-map reads center once, so the signal never moves the map afterwards)
  coordinates = persistedSignal<Coordinates>('fullscreen.center', {
    lng: FS_MAP_CONFIG.center[0],
    lat: FS_MAP_CONFIG.center[1],
  })
```

Y en la plantilla, el centro guardado es el centro inicial del mapa:

```html
<app-map
  class="map-container"
  [center]="coordinates()"
  [pitch]="FS_MAP_CONFIG.pitch"
  [(zoom)]="zoomLevel"
  (centerChange)="coordinates.set($event)"
  (mapReady)="onMapReady($event)"
/>
```

`markers` hace lo mismo con las claves `markers.zoom` y `markers.center`
([`markers-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/markers-page/markers-page.component.ts)):

```ts
  // Bound to app-map with [(zoom)]; flyToMarker keeps the zoom the user has. Persisted, like
  // the center below: the next visit opens the map where the user left it
  zoomLevel = persistedSignal('markers.zoom', MK_MAP_CONFIG.zoom)
  // Initial [center] of app-map (read once) and updated by (centerChange) on every move
  coordinates = persistedSignal<Coordinates>('markers.center', {
    lng: MK_MAP_CONFIG.center[0],
    lat: MK_MAP_CONFIG.center[1],
  })
```

`markers` no mostraba el centro y había perdido la señal `coordinates` en el
Módulo MP12; vuelve, pero ahora con un motivo: alimentar `[center]`.

### Cómo funciona por dentro

**Un ciclo que se cierra solo.** Al cargar, `persistedSignal` lee
`maps-app.v1.fullscreen.center`; la plantilla pasa ese valor a `[center]`;
`app-map` crea el mapa ahí. Cuando el usuario arrastra, `app-map` emite
`centerChange`, la página hace `coordinates.set(...)`, y el `effect` de
`persistedSignal` lo escribe en `localStorage`. En la próxima visita el ciclo
empieza desde ese valor. Lo mismo con `zoomLevel`, con `[(zoom)]` en vez de un
`output`.

**Por qué funciona aunque `app-map` lea `center` una sola vez.** La señal
`coordinates` cambia en cada `moveend`, pero `app-map` no la vuelve a mirar: el
mapa ya se movió solo, y `[center]` no tiene que empujarlo. El valor guardado
importa **al crear** el mapa, y en ese momento `coordinates()` es lo que se
leyó de `localStorage`. Una señal que sólo se lee al principio sirve igual como
valor inicial.

**Claves por página.** `fullscreen.zoom` y `markers.zoom` son dos entradas
distintas: cada mapa recuerda su propia vista. Si compartieran clave, volver
de `markers` a `fullscreen` abriría Barquisimeto con el zoom de Buenos Aires.
El prefijo `maps-app.v1.` sigue siendo común.

**El `effect` muere con la página.** `persistedSignal` llama a `effect()` en
el contexto de inyección del componente, así que el efecto se destruye con él.
Cada visita crea una señal y un efecto nuevos, que leen lo que la visita
anterior dejó. En el servicio de marcadores (Módulo MP14) el efecto vive toda
la sesión, porque el servicio es raíz. Misma función, dos ciclos de vida: el
del lugar donde se llama.

**«Reset» también se guarda.** Volar al inicio dispara `moveend` y `zoomend`,
que actualizan las señales, que se escriben. Después de un reset y una
recarga, el mapa abre en el inicio: lo guardado siempre es la última vista,
cualquiera sea.

### Errores comunes

- **Esperar que `[center]="coordinates()"` mueva el mapa** al cambiar la señal.
  No lo hace; es sólo el valor inicial. Para mover el mapa, `flyTo`.
- **Una clave para las dos páginas.** Cada mapa pisa la vista del otro.
- **Persistir `coordinates` pero seguir pasando `FS_MAP_CONFIG.center` a
  `[center]`.** Se guarda y nunca se usa: el mapa abre siempre en el inicio.
- **Guardar el `LngLat` de Mapbox** en vez de `{ lng, lat }`. `app-map` ya emite
  el objeto plano en `centerChange`; si se tomara `map.getCenter()` directo
  habría que convertirlo.

### Resumen

`zoomLevel` y `coordinates` de cada página son `persistedSignal`, con clave
propia (`fullscreen.*`, `markers.*`). El centro guardado entra como `[center]`
inicial de `app-map`, `(centerChange)` lo mantiene al día y `[(zoom)]` hace lo
mismo con el zoom. `app-map` no cambió: leer `center` una vez alcanza para un
valor inicial, y el efecto de cada señal vive lo que vive la página.

### Preguntas de entrevista

#### 1. ¿Cómo se consigue que el mapa abra donde el usuario lo dejó, si `app-map` sólo lee `center` al crearse?

**Respuesta:**

Guardando el centro en una señal persistida y pasándola a `[center]`. Al
crear el mapa, la señal ya tiene el valor leído de `localStorage`, y eso es lo
único que `app-map` necesita. Que la señal siga cambiando después no importa:
el mapa se mueve solo con el usuario, y la señal sólo lo sigue para guardarlo.

#### 2. ¿Por qué cada página tiene sus propias claves de `localStorage`?

**Respuesta:**

Porque son vistas de lugares distintos. `fullscreen` arranca en Barquisimeto y
`markers` en Buenos Aires; con una clave compartida, la última página visitada
pisaría la vista de la otra. Una clave por página (`fullscreen.center`,
`markers.center`) deja que cada mapa recuerde lo suyo, bajo el mismo prefijo de
la app.

#### 3. ¿Qué diferencia hay entre llamar a `persistedSignal` en un servicio raíz y en un componente?

**Respuesta:**

El ciclo de vida del `effect` que escribe. En un servicio raíz vive toda la
sesión; en un componente se destruye con él y se vuelve a crear en la próxima
visita, leyendo lo que quedó guardado. La función es la misma; el contexto de
inyección desde donde se llama decide cuánto dura.

#### 4. ¿Conviene guardar también el `pitch` y el `bearing` (rotación) del mapa?

**Respuesta:**

Si el usuario puede cambiarlos, sí, con el mismo mecanismo: una señal
persistida por valor, un `output` de `app-map` que los emita (hoy no existe) y
un input inicial. En esta app `pitch` es fijo por página y la rotación no se
usa en los paneles, así que no se guardan: se persiste lo que el usuario
cambia y espera encontrar igual.

<!-- /study-guide:section:maps-mp15-persisted-view -->

<!-- study-guide:section:maps-mp16-badge-class -->

## Módulo MP16: Las clases de los badges con una sola fuente

**Dos listas mantenidas a mano se desincronizan tarde o temprano.** Este módulo
reemplaza `badge-{{ nombre }}` y el `@source inline` por un objeto tipado con
las clases escritas enteras, para que el compilador avise cuando falta una.

### El problema

El Módulo MP7 resolvió el badge de color con `badge-{{ nombre }}` en la
plantilla y una línea `@source inline(...)` en `tailwind.css` que le decía a
Tailwind qué clases generar aunque no las viera escritas. Funcionaba, pero
dejaba **dos listas que había que mantener a mano**: las claves de
`COLOR_LIST` y las clases del `@source`. Al agregar `neutral` a una se olvidó
la otra, y el badge salió sin color sin que nada avisara. ¿Se puede tener una
sola fuente, y que el compilador avise?

### El código del repositorio

**Las clases escritas enteras, en un objeto tipado.** En
[`shared.constants.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/shared/constants/shared.constants.ts):

```ts
// 'primary' | 'secondary' | ... : the keys of COLOR_LIST as a type
export type ColorKey = keyof typeof COLOR_LIST

// The daisyUI badge class of each color, written in full: Tailwind only generates a class it
// finds as text in the sources, so a template cannot build 'badge-' + key at runtime.
// Record<ColorKey, string> makes the compiler ask for a new entry when COLOR_LIST grows
export const BADGE_CLASS: Record<ColorKey, string> = {
  primary: 'badge-primary',
  secondary: 'badge-secondary',
  success: 'badge-success',
  accent: 'badge-accent',
  warning: 'badge-warning',
  info: 'badge-info',
  neutral: 'badge-neutral',
}
```

`ColorKey` se mudó aquí desde `colorization.utils.ts` (que ahora lo importa),
para que las constantes no dependan de los utils.

**Un ayudante para el hex.** En
[`colorization.utils.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/shared/utils/colorization.utils.ts):

```ts
  // The badge class for a hex color of COLOR_LIST ('badge-primary'), or none if it is not there.
  // For a template: the class names live in BADGE_CLASS, written in full, so Tailwind emits them
  static badgeClassByName(hexColor: string): string {
    const key = ColorizationUtils.colorKeyByName(hexColor)
    return key ? BADGE_CLASS[key] : ''
  }
```

**Las plantillas con `[class]`.** En `markers`
([`markers-page.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/markers-page/markers-page.component.html)):

```html
<!-- A badge in the color of the pin. [class] adds the daisyUI class of that color
     (badge-primary...) to the static ones; the names come from BADGE_CLASS -->
<span
  class="badge badge-sm"
  [class]="ColorizationUtils.badgeClassByName(marker.color)"
></span>
```

Y en `houses`
([`houses-page.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/houses-page/houses-page.component.html)),
con `BADGE_CLASS` expuesto por el componente:

```html
<!-- A color per tag, by position: colorKeyAt has no state, so it is safe in a binding
     (colorKeyFromList moves an index on every call and would change on each render).
     BADGE_CLASS turns the name into the class written in full, so Tailwind emits it -->
@for (tag of house.tags; track tag; let j = $index) {
  <div class="badge badge-soft" [class]="BADGE_CLASS[ColorizationUtils.colorKeyAt(j)]">
    {{ tag }}
  </div>
}
```

**Y `tailwind.css` sin el `@source`.** Quedó sólo el `@import` y el `@plugin`
del tema.

### Cómo funciona por dentro

**Tailwind lee texto, no ejecuta código.** Tailwind v4 recorre los archivos
del proyecto (`.ts`, `.html`, `.css`) buscando cadenas que parezcan nombres de
clase, y genera CSS sólo para las que encuentra. No importa dónde esté la
cadena: `'badge-primary'` dentro de un objeto de TypeScript cuenta igual que en
un `class="..."`. Lo que **no** cuenta es `'badge-' + key`: esa cadena no existe
hasta que corre el programa. Por eso el objeto escribe cada clase completa.

**`Record<ColorKey, string>` es el aviso que faltaba.** `ColorKey` es la unión
de las claves de `COLOR_LIST`. Un `Record` con ese tipo de clave **exige** una
entrada por cada una: si mañana se agrega `error` a `COLOR_LIST`, `BADGE_CLASS`
deja de compilar hasta que tenga `error: 'badge-error'`. Antes, olvidar la
clase en `@source` se notaba a ojo; ahora lo nota `ng build`.

**`[class]` con una cadena se suma a `class`.** Angular combina el atributo
`class` estático (`badge badge-sm`) con el binding `[class]` (una cadena con
una o más clases): el elemento termina con todas. Es la forma de agregar una
clase calculada sin perder las fijas, y sin `ngClass` (que las reglas del
repositorio evitan). Si el binding devuelve `''`, no agrega nada.

**Dos caminos, el mismo objeto.** `markers` parte de un hex (el color del pin)
y pasa por `badgeClassByName`, que busca la clave y consulta `BADGE_CLASS`.
`houses` parte de una posición y pasa por `colorKeyAt`, que devuelve una clave,
y consulta `BADGE_CLASS` directo desde la plantilla. Las dos terminan en el
mismo objeto, que es la única fuente de los nombres de clase.

**Qué pasó con `@source inline`.** Sigue siendo una herramienta válida de
Tailwind v4 para clases que de verdad no se pueden escribir en los fuentes
(por ejemplo, nombres que llegan de una API). Aquí no hacía falta: los
nombres se conocen de antemano, y escribirlos en un objeto tipado es más
simple y además se verifica solo.

### Errores comunes

- **Volver a `badge-{{ key }}`** por comodidad: compila, se ve bien en
  desarrollo si la clase aparece en otro lado, y falla en el primer color
  nuevo.
- **Escribir `BADGE_CLASS` como `Record<string, string>`.** Compila con
  cualquier contenido; se pierde el aviso de la clave que falta.
- **Armar la clase en el ayudante** (`'badge-' + key`) en vez de leerla del
  objeto: Tailwind no la ve, aunque el objeto exista.
- **Olvidar exponer `BADGE_CLASS`** en el componente de `houses`: la
  plantilla no puede importar; lee propiedades de la clase.

### Resumen

`BADGE_CLASS: Record<ColorKey, string>` tiene las clases escritas enteras:
Tailwind las encuentra y el compilador exige una por color. `markers` llega a
él por `badgeClassByName(hex)` y `houses` por `BADGE_CLASS[colorKeyAt(i)]`; en
la plantilla, `[class]="..."` suma la clase calculada a las estáticas.
`tailwind.css` queda sin `@source inline`: una lista menos que mantener.

### Preguntas de entrevista

#### 1. ¿Por qué Tailwind no genera una clase construida como `'badge-' + color`?

**Respuesta:**

Porque Tailwind no ejecuta el código: escanea los archivos como texto y
genera CSS para las cadenas que parecen clases. `'badge-' + color` no contiene
`badge-primary` en ninguna parte del texto, así que esa clase no entra al CSS.
Hay que escribirla completa en algún archivo que Tailwind lea, o declararla
con `@source inline`.

#### 2. ¿Qué aporta tipar el objeto como `Record<ColorKey, string>`?

**Respuesta:**

Que el compilador exija una entrada por cada clave de `COLOR_LIST`. Si la
lista de colores crece y el objeto no, `ng build` falla con un error claro
(«falta la propiedad X»). Convierte un olvido que sólo se veía en pantalla en
un error en tiempo de compilación.

#### 3. ¿Cómo se agrega una clase calculada sin perder las clases fijas del elemento?

**Respuesta:**

Con el atributo `class` para las fijas y `[class]` con una cadena para la
calculada: Angular las combina. Si hace falta encender o apagar una clase
concreta, `[class.nombre]="condición"`. `ngClass` hace lo mismo con un objeto,
pero las reglas del proyecto prefieren los bindings nativos.

#### 4. ¿Cuándo sí usarías `@source inline` de Tailwind v4?

**Respuesta:**

Cuando los nombres de clase no se pueden escribir en los fuentes porque no se
conocen hasta que la app corre: vienen de una API, de un CMS, de una
configuración del usuario. Para un conjunto cerrado y conocido, como los
colores de una app, un objeto con las clases escritas es más simple y queda
verificado por el tipo.

<!-- /study-guide:section:maps-mp16-badge-class -->

<!-- study-guide:section:maps-mp17-lnglat-pipe -->

## Módulo MP17: Un pipe propio: `lngLat`

**El mismo formato en dos plantillas es trabajo de un pipe.** Este módulo
escribe `lngLat`, que reutiliza `formatNumber` para salir igual que `number` y
es puro por defecto.

### El problema

El panel de `fullscreen` y las filas de `markers` mostraban el mismo formato
de dos maneras: dos `number: '1.4-4'` por punto, uno para `lng` y otro para
`lat`, con la coma y los espacios escritos a mano en cada plantilla. Es poco
código, pero es el mismo código en dos lugares, y si un día se quieren tres
decimales hay que acordarse de los dos. En Angular, transformar un valor para
mostrarlo es trabajo de un **pipe**.

### El código del repositorio

El pipe, en
[`lng-lat.pipe.ts`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/shared/pipes/lng-lat.pipe.ts):

```ts
// Formats a point as "lng, lat" with a fixed number of decimals: {{ point | lngLat }} gives
// four, {{ point | lngLat: 2 }} gives two. It takes any object with lng and lat (our Coordinates,
// a Mapbox LngLat...). Pure, like every pipe by default: Angular runs it again only when the
// input changes, so it is cheap in a list
@Pipe({ name: 'lngLat' })
export class LngLatPipe implements PipeTransform {
  // Same locale the number pipe uses, so the decimal separator matches the rest of the app
  private readonly locale = inject(LOCALE_ID)

  transform(value: { lng: number; lat: number } | null | undefined, decimals = 4): string {
    if (!value) return ''

    // The digits info of the number pipe: at least 1 integer digit, exactly `decimals` decimals
    const digits = `1.${decimals}-${decimals}`
    return `${formatNumber(value.lng, this.locale, digits)}, ${formatNumber(value.lat, this.locale, digits)}`
  }
}
```

En `markers`, la fila
([`markers-page.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/markers-page/markers-page.component.html)):

```html
<!-- Plain data from the service; after a drag the service updates it and the row follows.
     The lngLat pipe formats the point as "lng, lat" with four decimals -->
<span class="text-xs">{{ marker.lngLat | lngLat }}</span>
```

En `fullscreen`, el panel
([`fullscreen-map-page.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/08-maps-app/src/app/maps/pages/fullscreen-map-page/fullscreen-map-page.component.html)):

```html
<!-- Center of the map, updated through (centerChange); the lngLat pipe formats it as
     "lng, lat" with four decimals -->
<h3 class="text-lg font-bold mt-4">{{ FS_TEXTS.COORDINATES_LABEL }}</h3>
<span class="text-base-content/70 font-normal mx-4 text-sm">
  Lng, Lat: <span class="font-bold">{{ coordinates() | lngLat }}</span>
</span>
```

Cada página lo declara en `imports: [LngLatPipe, ...]`. `markers` ya no
importa `DecimalPipe`; `fullscreen` lo conserva para el número del zoom.

### Cómo funciona por dentro

**Un pipe es una clase con `transform`.** `@Pipe({ name: 'lngLat' })` registra
el nombre que se usa en la plantilla; `transform(valor, ...argumentos)` recibe
lo que está a la izquierda del `|` y los argumentos que siguen a los `:`.
`{{ punto | lngLat: 2 }}` llama a `transform(punto, 2)`. El tipo del primer
parámetro acepta cualquier objeto con `lng` y `lat`, así sirve para nuestro
`Coordinates` y para un `LngLat` de Mapbox sin convertir.

**Reutiliza el formato de `number`.** `formatNumber` es la función que el pipe
`number` usa por dentro, exportada por `@angular/common`. Recibe el valor, la
configuración regional (`LOCALE_ID`, inyectada como en cualquier clase) y la
misma cadena de dígitos (`'1.4-4'`). Así el pipe propio muestra los decimales
exactamente igual que `number`, con el separador que corresponda al idioma.

**Puro por defecto.** Un pipe puro se vuelve a ejecutar sólo cuando cambia la
**referencia** del valor de entrada o un argumento. En la lista de `markers`,
una fila cuyo marcador no cambió no vuelve a formatear nada en cada render;
cuando el servicio reemplaza un marcador por una copia con otra posición
(Módulo MP13), la referencia cambia y el pipe corre otra vez. Es la razón por
la que los datos inmutables y los pipes puros se llevan bien.

**`null` y `undefined` devuelven cadena vacía.** La plantilla puede pasar un
valor que todavía no existe; el pipe no rompe y no muestra «null, null». Es
la misma cortesía que tiene `number` con un valor vacío.

**Pipe o función.** El mismo formato podría ser un método del componente,
`format(punto)`, llamado desde la plantilla. La diferencia es que un método se
ejecuta en cada ciclo de detección de cambios, y un pipe puro sólo cuando la
entrada cambia. Para un formato en una lista, pipe.

### Errores comunes

- **Olvidar el pipe en `imports`.** Angular avisa: «no pipe found with name
  'lngLat'». Cada componente standalone declara lo que usa.
- **Formatear a mano con `toFixed(4)`.** Ignora el idioma: siempre punto
  decimal, aunque la app esté en `es-AR`. `formatNumber` respeta `LOCALE_ID`.
- **Marcar el pipe como `pure: false`** para que «se actualice». Corre en cada
  render; con datos inmutables no hace falta.
- **Dejar el formato duplicado** en una plantilla y usar el pipe en la otra.
  Cuando cambian los decimales, una de las dos queda distinta.

### Resumen

Un pipe es `@Pipe({ name })` más `transform(valor, ...args)`, y se usa como
`{{ valor | nombre: arg }}`. `formatNumber` de `@angular/common` da el mismo
formato que `number`, con el `LOCALE_ID` inyectado. Es puro por defecto, así
que se reejecuta sólo cuando cambia la referencia de entrada, y acepta `null` o
`undefined` devolviendo `''`. Un formato en un lugar: `fullscreen` y `markers`
comparten `lngLat`.

### Preguntas de entrevista

#### 1. ¿Cuándo conviene un pipe en vez de un método del componente llamado desde la plantilla?

**Respuesta:**

Cuando se trata de transformar un valor para mostrarlo y el valor cambia poco.
Un método se ejecuta en cada detección de cambios; un pipe puro, sólo cuando
cambia la referencia de la entrada o un argumento. En una lista con muchas
filas la diferencia se nota. Además, el pipe se reutiliza en cualquier
plantilla con `imports`.

#### 2. ¿Qué es un pipe puro y qué relación tiene con los datos inmutables?

**Respuesta:**

Un pipe puro (el valor por defecto) vuelve a correr sólo si cambia la
referencia de la entrada. Si el código muta un objeto por dentro, la
referencia es la misma y el pipe no se entera. Con datos inmutables, cada
cambio crea un objeto nuevo, la referencia cambia y el pipe se actualiza. Por
eso el servicio de marcadores reemplaza entradas en vez de modificarlas.

#### 3. ¿Cómo haces que un pipe propio formatee números igual que el pipe `number`?

**Respuesta:**

Usando `formatNumber` de `@angular/common`, la misma función que `number`
llama por dentro, con el `LOCALE_ID` inyectado y la misma cadena de dígitos
(`'1.4-4'`: mínimo un entero, exactamente cuatro decimales). Así los separadores
y los decimales coinciden en toda la app, y si cambia el idioma cambian en
los dos lados.

#### 4. ¿Por qué el pipe acepta `{ lng: number; lat: number }` y no `Coordinates`?

**Respuesta:**

Porque lo único que necesita son esos dos campos, y así sirve para cualquier
objeto que los tenga: nuestro `Coordinates`, el `LngLat` de Mapbox (que además
tiene métodos) o el resultado de `getCenter()`. Pedir el tipo mínimo necesario
hace al pipe más reutilizable y evita que `shared/` dependa de las interfaces
de `maps/`.

<!-- /study-guide:section:maps-mp17-lnglat-pipe -->

<!-- study-guide:section:maps-refactor-summary -->

## Resumen del refactor: cómo estaba y cómo quedó

**Un refactor se entiende mejor con el antes y el después uno al lado del
otro.** Los Módulos MP1 a MP8 construyen la app pieza por pieza, y en ese camino cada
página terminó creando su propio mapa y guardando su propio estado. Los
Módulos MP9 a MP17 ordenan eso sin cambiar lo que el usuario ve. Esta sección
junta los cambios en un solo lugar: qué había, qué hay y por qué, para poder
repetir el proceso en otro proyecto. Los detalles y los fragmentos completos
están en cada módulo.

### El mapa de los cambios

| Qué | Antes (MP1–MP8) | Después (MP9–MP17) | Por qué | Módulo |
|---|---|---|---|---|
| Crear el mapa | Tres copias (`fullscreen`, `markers`, `mini-map`): token, `viewChild`, `new Map`, listeners, controles, `remove()` | Un componente `app-map` lo hace una vez; las páginas lo enlazan | El mapa está atado a un `div` y a un ciclo de vida: eso es un componente. Una decisión, un lugar | MP10 |
| El token de Mapbox | `mapboxgl.accessToken = ...` en cada componente | Una vez, en `mapbox.utils.ts`, junto al `workerUrl` | Quien importa el mapa, importa el token | MP10 |
| El zoom | `signal` + `effect` + `zoomend` en cada página | `zoom = model()` en `app-map`; la página enlaza `[(zoom)]="zoomLevel"` | Un valor con dos dueños pide un enlace de dos vías, no dos copias del mismo par | MP10, MP11 |
| Lo propio de cada página | Mezclado con la creación del mapa | `mapReady` entrega el mapa crudo; la página pone su pin o su `click` | El componente no envuelve toda la API: una vía de escape mantiene el componente chico | MP11, MP12 |
| La lista de marcadores | En la página, con el objeto `mapboxgl.Marker` adentro; se perdía al navegar | `MarkersService` (raíz) con datos planos `{ id, color, lngLat }`; la página concilia pines por `id` con un `effect` | El servicio es la fuente de la verdad y los pines una proyección; los datos duran, el DOM no | MP13 |
| Actualizar una fila al arrastrar | `{ ...m }` para «tocar» la señal y releer `getLngLat()` | `markersService.move(id, lngLat)`; la fila lee `marker.lngLat` | La señal cambia porque los datos cambiaron, no por un truco | MP13 |
| Guardar entre visitas | Nada: recargar borraba todo | `persistedSignal(key, initial)`: lee `localStorage` al crearse, escribe con un `effect` | Una señal normal con dos añadidos; nadie que la usa sabe que hay `localStorage` | MP14 |
| La última vista | Siempre el centro y el zoom de la configuración | `zoomLevel` y `coordinates` persistidos por página; el centro guardado es el `[center]` inicial | `app-map` lee `center` una vez: un valor inicial alcanza | MP15 |
| Las clases de los badges | `badge-{{ nombre }}` + `@source inline(...)` en `tailwind.css`, dos listas a mano | `BADGE_CLASS: Record<ColorKey, string>` con las clases escritas; `[class]` en la plantilla | Tailwind lee texto; el tipo exige una clase por color y avisa al compilar | MP16 |
| Formato de coordenadas | Dos `number: '1.4-4'` por punto, en dos plantillas | Pipe `lngLat`, con `formatNumber` y `LOCALE_ID` | Un formato en un lugar; puro, se reejecuta sólo si cambia la entrada | MP17 |
| Textos y estilos sueltos | Textos en la plantilla, panel con SCSS y colores fijos, `div` del pin creado al importar | `FS_TEXTS`, clases del tema, `createPinElement()` | Lo que se busca, se encuentra en un lugar; el color sigue al tema; un `div` por marcador | MP9 |

### Antes y después, en código

**1. El mapa: de tres copias a un componente.** Antes, cada página empezaba
igual:

```ts
// fullscreen, markers y mini-map, cada uno con su copia
private readonly mapContainer = viewChild.required<ElementRef<HTMLDivElement>>('map')
private readonly destroyRef = inject(DestroyRef)
map = signal<mapboxgl.Map | null>(null)
zoomLevel = signal(FS_MAP_CONFIG.zoom)
zoomEffect = effect(() => { /* map.zoomTo(zoomLevel) */ })

ngAfterViewInit(): void {
  mapboxgl.accessToken = environment.mapboxKey
  const map = new mapboxgl.Map({ container, style, center, zoom })
  map.on('zoomend', ...); map.on('error', ...); map.on('moveend', ...)
  map.addControl(...) // x4
  this.map.set(map)
  this.destroyRef.onDestroy(() => map.remove())
}
```

Después, eso vive una sola vez en `app-map`, y la página es un binding:

```html
<app-map
  class="map-container"
  [center]="coordinates()"
  [pitch]="FS_MAP_CONFIG.pitch"
  [(zoom)]="zoomLevel"
  (centerChange)="coordinates.set($event)"
  (mapReady)="onMapReady($event)"
/>
```

Por qué un componente y no un servicio o una clase base: el mapa nace cuando
existe un `div` y muere cuando el `div` se va. Un componente tiene exactamente
esos dos momentos; un servicio raíz viviría más que la página, y una clase
base esconde el ciclo de vida.

**2. El zoom: de dos copias del mismo par a un `model()`.** Antes, cada página
tenía la señal, el `effect` que llamaba a `zoomTo` y el listener `zoomend`
que escribía la señal. Después, el par vive en `app-map` detrás de
`zoom = model(MAP_CONFIG.zoom)`, y la página sólo enlaza su señal con
`[(zoom)]="zoomLevel"` (sin paréntesis). La regla contra el bucle es la misma
de siempre: una señal con el mismo valor no notifica.

**3. Lo propio de cada página: `mapReady`.** `fullscreen` pone un pin y hace
`flyTo` al resetear; `markers` escucha `click`. En vez de un input o un
método por cada caso, `app-map` emite el mapa crudo una vez, en `load`:

```ts
onMapReady(map: mapboxgl.Map) {
  map.on('click', (event) => this.markersService.add(event.lngLat, ColorizationUtils.colorFromList()))
  this.map.set(map)
}
```

**4. Los marcadores: del DOM en la página a datos en un servicio.** Antes:

```ts
// en la página; se perdía al cambiar de ruta
export interface Marker { id: string; color: string; mapboxMarker: mapboxgl.Marker }
markers = signal<Marker[]>([])
addMarker(position, color) { /* new mapboxgl.Marker(...).addTo(map); markers.update(...) */ }
```

Después, el servicio guarda datos y la página dibuja:

```ts
// MarkersService (raíz)
export interface Marker { id: string; color: string; lngLat: Coordinates }
readonly markers = persistedSignal<Marker[]>('markers', [...])
add(lngLat, color) / move(id, lngLat) / remove(id) / removeAll()
```

```ts
// la página: pines por id, conciliados por un effect
private readonly pins = new Map<string, mapboxgl.Marker>()
private readonly syncPins = effect(() => {
  // quita los pines cuyo id ya no está, mueve los que siguen, crea los que faltan
})
```

Por qué: un pin es un elemento del DOM atado a un mapa que se destruye con la
página; los datos planos sobreviven, se serializan y se prueban sin navegador.
El efecto compara y arregla; por eso sirve igual para «agregaron uno» que para
«volví a la página con un mapa nuevo».

**5. Persistencia: una función, no un servicio de storage.**

```ts
export function persistedSignal<T>(key: string, initial: T): WritableSignal<T> {
  const state = signal<T>(readStored(fullKey, initial)) // lee una vez
  effect(() => localStorage.setItem(fullKey, JSON.stringify(state()))) // escribe en cada cambio
  return state
}
```

Se usa igual que `signal()`. Hay que llamarla en un contexto de inyección
(inicializador de campo), como `inject()`. JSON solamente, `try/catch` en los
dos lados, prefijo con versión (`maps-app.v1.`). Se persiste lo que es dato y
es del usuario (marcadores, última vista); no los objetos de Mapbox, el índice
de color ni las constantes.

**6. Las clases de los badges: de dos listas a una fuente tipada.** Antes,
`badge-{{ nombre }}` en la plantilla y `@source inline("badge-{...}")` en
`tailwind.css`, que había que mantener a mano. Después:

```ts
export const BADGE_CLASS: Record<ColorKey, string> = { primary: 'badge-primary', /* ... */ }
```

```html
<span class="badge badge-sm" [class]="ColorizationUtils.badgeClassByName(marker.color)"></span>
```

Tailwind encuentra las clases escritas en el `.ts`; `Record<ColorKey, ...>`
hace que un color nuevo sin clase no compile.

**7. El formato: de dos `number` a un pipe.** `{{ punto | lngLat }}` en las
dos páginas, con `formatNumber` y `LOCALE_ID` para que se vea igual que
`number`. Puro por defecto: en una lista, sólo las filas que cambian se
vuelven a formatear.

### Qué quedó donde

| Carpeta | Contenido |
|---|---|
| `maps/components/map/` | `app-map`: el mapa de Mapbox como componente |
| `maps/components/mini-map/` | Vista previa de un lugar: `app-map` sin interacción y un pin |
| `maps/pages/fullscreen-map-page/` | Panel de zoom y coordenadas, pin fijo, reset |
| `maps/pages/markers-page/` | Pines conciliados con el servicio, panel con la lista |
| `maps/pages/houses-page/` | Tarjetas con un mini mapa cada una |
| `maps/services/markers.service.ts` | Los marcadores como datos, persistidos |
| `maps/utils/` | `mapbox.utils.ts` (build CSP, worker, token) y `marker.utils.ts` (el `div` del pin) |
| `shared/utils/` | `persisted-signal.ts`, `colorization.utils.ts` |
| `shared/pipes/` | `lng-lat.pipe.ts` |
| `shared/constants/` | `COLOR_LIST`, `ColorKey`, `BADGE_CLASS`, `STORAGE_KEY_PREFIX` |

### Cómo repetirlo en otro proyecto

El orden importa: cada paso deja la app funcionando y el siguiente se apoya en
él.

1. **Limpiar primero.** Textos a constantes, estilos a clases del tema, nada
   que toque el DOM al importar un módulo, nada que nadie lea. Sin cambio de
   comportamiento, para que el refactor de verdad empiece sobre terreno parejo
   (MP9).
2. **Envolver la librería en un componente.** Inputs que se leen una vez para
   lo que no cambia, un `model()` para lo que va en dos direcciones, un
   `output` que entregue el objeto crudo cuando esté listo. Migrar primero el
   consumidor más simple (MP10).
3. **Migrar las páginas de a una**, cada una con su commit, y verificar en el
   navegador lo que esa página hacía antes (MP11, MP12).
4. **Sacar el estado que tiene que sobrevivir a un servicio raíz**, como datos
   planos; dejar en la página lo que es DOM, y conciliarlos con un `effect`
   por `id` (MP13).
5. **Persistir con una función que devuelva una señal**, con versión en la
   clave y `try/catch`; decidir qué se guarda y qué no (MP14, MP15).
6. **Cerrar las listas duplicadas con un tipo** (`Record<Clave, ...>`) y los
   formatos duplicados con un pipe (MP16, MP17).

Y una regla para todo el camino: lo que se explica en un módulo sigue siendo
cierto después del refactor; sólo cambió de lugar. Por eso los módulos
anteriores llevan una nota «Versión antes del refactor» (y los del refactor,
«Versión de este módulo» cuando un paso posterior los retocó) en vez de
reescribirse.

<!-- /study-guide:section:maps-refactor-summary -->

<!-- study-guide:section:maps-deployment -->

## Despliegue de la app: qué tiene de diferente

**Maps App se publica como las otras apps, salvo en cuatro puntos: dos
nacen del token público y dos, de la librería de Mapbox.** La receta general es la misma de las otras partes: **Coolify** (el panel con el
que el autor compila y publica cada app en su dominio; ya apareció en el
[Módulo MP1](#módulo-mp1-la-clave-de-mapbox-y-el-script-set-envs)), un
`Dockerfile` en dos etapas (Node compila, Nginx sirve), Nginx con el fallback de
SPA (cualquier ruta devuelve `index.html`) y el DNS en **Cloudflare** (el
servicio que resuelve el dominio y hace de proxy delante del servidor). Está
explicada paso a paso en el
[Módulo A5 de la Parte 2 (Angular)](02-bases#módulo-a5-desplegar-en-coolify) y
en la página [CI/CD y despliegue](ci-cd-y-despliegue). Si usas otro hosting, lo
que sigue vale igual: lo que importa es cuándo entra el token y cómo se sirve
el worker de Mapbox. Esta sección junta sólo lo que cambia en Maps App y por
qué. La app está publicada en
[angular-maps.reskyon.com](https://angular-maps.reskyon.com/fullscreen).

### Cuatro diferencias

| Qué | En las otras apps | En Maps App | Por qué |
|---|---|---|---|
| La clave | Secreta; un proxy (Nginx) la agrega y nunca llega al navegador | Un token **público** (`pk.`) que viaja en el JavaScript | Mapbox GL JS corre en el navegador y pide las teselas directo; no hay cómo esconderlo. Se protege restringiéndolo, no ocultándolo ([Módulo MP1](#módulo-mp1-la-clave-de-mapbox-y-el-script-set-envs)) |
| Cuándo entra la variable | En ejecución (`nginx.conf.template` la lee al arrancar) | En el **build**: `MAPBOX_KEY` con *Available at Buildtime* en Coolify, `ARG` en el `Dockerfile`, `prebuild` genera `src/environments/` | El token queda escrito en el bundle; cambiarlo exige redesplegar, no reiniciar |
| Un archivo sin hash | Todo lo que sirve Nginx lleva hash y cache larga | `mapbox-gl-csp-worker.js` se copia tal cual a la raíz y Nginx lo sirve con `no-cache` | El build CSP de Mapbox carga su worker por URL fija; con cache larga, un visitante podría correr un worker viejo con un Mapbox nuevo ([Módulo MP2](#módulo-mp2-el-mapa-en-pantalla)) |
| El tamaño | Un bundle inicial chico | Las tres páginas cargan con `loadComponent` | Mapbox pesa ~1,9 MB; dentro del bundle inicial `ng build` falla por el presupuesto |

Y un detalle de Coolify: *Ports Exposes* (el puerto del contenedor al que
Coolify manda el tráfico del dominio) tiene que ser `80`, el puerto de Nginx.
Con el 3000 por defecto el sitio responde 502 aunque el contenedor esté sano.

### La configuración para que el mapa se vea

Cada pieza responde a un fallo concreto que apareció al publicar.

**1. El token llega al build.** En Coolify, *Environment Variables* →
`MAPBOX_KEY`, con *Available at Buildtime* marcado. El `Dockerfile` lo recibe:

```dockerfile
# The build generates src/environments/ from this variable (see scripts/set-envs.mjs).
ARG MAPBOX_KEY
ENV MAPBOX_KEY=$MAPBOX_KEY
RUN npm run build
```

`prebuild` corre `scripts/set-envs.mjs`, que escribe `src/environments/` (que
no va en git) con el valor. Sin la variable, `npm run build` falla y Coolify
deja publicada la versión anterior: el error se ve en el log del despliegue,
no en el sitio.

**2. Mapbox con el build CSP y su worker.** El build normal de Mapbox crea su
*web worker* a partir del texto de sus propias funciones, y el minificador de
producción rompe ese texto: el mapa funciona con `ng serve` y falla publicado
con `ReferenceError: $ is not defined`. La solución tiene tres partes:

```ts
// src/app/maps/utils/mapbox.utils.ts: the only place that imports Mapbox
import mapboxgl from 'mapbox-gl/dist/mapbox-gl-csp.js'

mapboxgl.workerUrl = '/mapbox-gl-csp-worker.js'
mapboxgl.accessToken = environment.mapboxKey
```

```json
// angular.json: the worker file goes to the site root as it is, and the CSP build is CommonJS
"allowedCommonJsDependencies": ["mapbox-gl/dist/mapbox-gl-csp.js"],
"assets": [
  { "glob": "mapbox-gl-csp-worker.js", "input": "node_modules/mapbox-gl/dist" }
]
```

```nginx
# nginx.conf: the worker keeps the same name in every version (no hash): always revalidate it
location = /mapbox-gl-csp-worker.js {
    add_header Cache-Control "no-cache";
    try_files $uri =404;
}
```

**3. El CSS de la librería** (`node_modules/mapbox-gl/dist/mapbox-gl.css`) en
los `styles` de `angular.json`, antes de Tailwind. Sin él, los controles y los
pines se ven rotos.

**4. Rutas perezosas.** `loadComponent` en `app.routes.ts` y `export default
class` en cada página. Así Mapbox sólo se descarga al entrar en una página con
mapa y el bundle inicial pasa el presupuesto.

### Cómo proteger la URL

El token `pk.` es público por diseño: cualquiera que abra la consola del
navegador lo ve. Lo que lo protege es la **restricción por URL** en la cuenta
de Mapbox (*Tokens* → el token → *URL restrictions*): Mapbox sólo responde a
peticiones cuyo encabezado `Referer` empiece por una de las URL de la lista;
a las demás les devuelve `403`. Este token admite dos:

- `http://localhost:4200` para desarrollo;
- `https://angular-maps.reskyon.com` para el sitio publicado.

Dos consecuencias prácticas. Si el servidor de desarrollo corre en otro
puerto, o se abre la app desde otra IP, el mapa carga en gris y la consola
muestra `403` en las teselas: no es un error del código, es la restricción
haciendo su trabajo. Y si se cambia el dominio del sitio, hay que agregarlo en
Mapbox antes del despliegue.

Además de la URL conviene limitar los **permisos** (*scopes*) del token a los
de lectura que usa la app (`styles:read`, `fonts:read`, `styles:tiles`) y
mirar de vez en cuando el uso en el panel de Mapbox: el plan gratuito tiene un
tope mensual de cargas de mapa, y un token filtrado se nota ahí antes que en
cualquier otro lado.

Qué **no** sirve como protección: el proxy de las otras apps (Mapbox necesita
el token en el navegador), poner el token en una variable de entorno (termina
igual en el bundle) ni ofuscarlo (se ve en la pestaña *Network*).

### Documentación de Mapbox

- [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/guides/): la guía de la
  librería; la referencia de la API está en *API Reference*.
- [Access tokens](https://docs.mapbox.com/help/getting-started/access-tokens/):
  qué es un token público, cómo crearlo y qué permisos lleva.
- [URL restrictions](https://docs.mapbox.com/accounts/guides/tokens/#url-restrictions):
  cómo restringir un token a uno o varios dominios.
- [CSP y el build `mapbox-gl-csp`](https://docs.mapbox.com/mapbox-gl-js/guides/browsers-and-testing/#csp-directives):
  por qué existe el build con worker externo y cómo cargarlo.
- [Pricing y límites del plan gratuito](https://www.mapbox.com/pricing): las
  cargas de mapa que incluye y qué cuenta como una carga.

### Errores comunes

- **Marcar `MAPBOX_KEY` sin *Available at Buildtime*.** El build no la ve,
  `set-envs` falla y queda la versión anterior publicada.
- **Importar `mapbox-gl` directo en un componente.** Funciona en desarrollo y
  rompe en producción (`$ is not defined`). Siempre desde `mapbox.utils.ts`.
- **Dar cache larga al worker.** Un Mapbox nuevo con un worker viejo falla de
  formas raras; el `location =` de Nginx lo deja en `no-cache`.
- **Probar la app desde una URL que no está en el token** y pensar que el
  código está roto: el `403` en las teselas es la restricción.
- **Cambiar el token y sólo reiniciar el contenedor.** Está en el bundle:
  hay que redesplegar.

<!-- /study-guide:section:maps-deployment -->
