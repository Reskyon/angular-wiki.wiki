# Guía de estudio

**Un curso de Angular se aprovecha más con un mapa en la mano: saber qué viene,
por qué viene en ese orden y dónde volver cuando algo no cierra.** Esta página
es ese mapa. Es el índice de la **Guía de Angular: de básico a intermedio**,
que se basa en los ejercicios del curso
[Angular: De cero a experto](https://www.udemy.com/course/angular-fernando-herrera/)
de Fernando Herrera en Udemy. La guía enseña TypeScript y Angular desde cero
siguiendo los proyectos de `angular-ufh`, el repositorio de estudio del curso,
una carpeta numerada por parte. No reemplaza la documentación oficial: explica
qué problema resuelve cada concepto, cómo funciona por dentro y cómo se ve en
el código del curso. Aquí encuentras qué hay, en qué orden conviene leerlo y
dónde está cada módulo.

> **Estado, 24 de noviembre de 2026.** Las nueve partes tienen su página. Las
> Partes 1 a 8 están completas; la Parte 9 (Teslo Shop) está en construcción y
> sus módulos se agregan al final de su página a medida que la tienda avanza.
>
> **Lo que viene:** los siguientes pasos de la tienda de la Parte 9.

> Regla de lectura: primero mira el ejemplo (la aplicación publicada o el
> código que muestra la página), después lee la teoría del módulo y al final
> intenta responder las preguntas de entrevista sin mirar la respuesta.

## Cómo usar esta guía

La guía está organizada igual que el curso: una aplicación por parte, un paso
de esa aplicación por módulo. Si entiendes esas dos palabras, sabes moverte
por toda la wiki.

**Partes y páginas.** Cada **parte** construye un proyecto de principio a fin:
la Parte 1 son ejemplos de TypeScript, la Parte 3 una galería de GIFs, la
Parte 8 un mapa, la Parte 9 una tienda. Cada parte tiene **su propia página**
en esta wiki, con el mismo nombre que la carpeta del proyecto en el repositorio
(`01-typescript-intro/` → [01-typescript-intro](01-typescript-intro)). Además
hay siete páginas que no son partes sino referencia: [CI/CD y
despliegue](ci-cd-y-despliegue), la [hoja de atajos](cheatsheet), el [formato
del código](formato-del-codigo), la [plantilla de un proyecto
nuevo](nuevo-proyecto), la clase de [microfrontends](microfrontends), que
explica cómo partir una aplicación grande entre varios equipos, la de
[MCP](mcp), que conecta un asistente de IA con Angular, y las
[preguntas y respuestas de entrevista](entrevista-angular), que repasan todo
el curso por nivel de experiencia.

**Módulos.** Cada página se divide en **módulos**, y cada módulo es un paso del
proyecto que se lee en orden: el problema que resuelve, el código del
repositorio, cómo funciona por dentro, errores comunes y preguntas de
entrevista. En la Parte 1 los módulos van numerados (Módulo 1, 2… 11) y cada
uno es un archivo de `src/topics/` con el mismo número. En las partes de
Angular, cada parte tiene su propia letra, para que un módulo se pueda citar
desde cualquier página sin confundirlo con otro. Esta tabla es para volver a
consultarla cuando una página cite un prefijo que no recuerdas:

| Prefijo | Página                                        | Ejemplo                                    |
| ------- | --------------------------------------------- | ------------------------------------------ |
| A       | Parte 2: Angular (`02-bases`)                 | A2: crear un proyecto con `ng new`         |
| G       | Parte 3: GIFs App (`03-gifs-app`)             | G15: la clave de Giphy detrás de un proxy  |
| C       | Parte 4: Country App (`04-country-app`)       | C12: pedir los datos con `resource`        |
| PP      | Parte 5: Pipes App (`05-pipes-app`)           | PP4: un pipe propio de zona horaria        |
| RF      | Parte 6: Reactive Forms App (`06-reactive-forms-app`) | RF7: listas dinámicas con `FormArray` |
| LH      | Parte 7: Lifecycle Hooks (`07-lifecycle-hooks`) | LH1: el orden de los hooks               |
| MP      | Parte 8: Maps App (`08-maps-app`)             | MP10: el mapa como componente              |
| T       | Parte 9: Teslo Shop (`09-teslo-shop`)         | T2: un navbar que se adapta al celular     |
| P       | CI/CD y despliegue (la plataforma)            | P5: proteger las claves de API             |
| MC      | MCP en Angular                                | MC5: instalar el servidor                  |

Cuando una página dice «el Módulo G15 de la Parte 3», es eso: la página
`03-gifs-app`, sección «Módulo G15». En la Parte 3 hay una excepción al orden
numérico, y es a propósito: el Módulo G8 (desplegar) va **al final de la
página, después del G15**. La razón es el orden en que conviene aprenderlo: la
clave de la API se cuenta primero tal como se escribió (G5), después protegida
con un proxy (G15) y recién entonces se publica la aplicación (G8), porque
publicar una app con la clave a la vista es el error que el G15 enseña a
evitar. Esta guía respeta ese orden.

**Preguntas de entrevista.** Cada módulo termina con preguntas de nivel senior,
cada una con su respuesta visible debajo. El ejercicio es responder antes de
leerla: si la respuesta te sorprende, ese módulo merece una segunda lectura.

**Cómo ejecutar los ejemplos.** No necesitas el repositorio para seguir la
guía. Cada página muestra el código completo de lo que explica, así que puedes
reproducirlo en tu propio proyecto de Angular: cómo crearlo está en el
[Módulo A2 de la Parte 2](02-bases#módulo-a2-crear-un-proyecto-con-ng-new) y
cómo dejarlo con las mismas herramientas que los del curso, en
[Plantilla de un proyecto nuevo](nuevo-proyecto). Las aplicaciones terminadas
de las Partes 2 a 8 están publicadas en internet (la tabla está en la
[portada](Home)): ábrelas mientras lees. Si tienes acceso al repositorio
`angular-ufh` (es privado), cada carpeta es un proyecto independiente que se
ejecuta desde dentro: `cd 03-gifs-app`, `npm install` y `npm start` (en la
Parte 1, `npm run dev`); el `README.md` de cada proyecto dice qué más necesita,
por ejemplo una clave de API en un archivo `.env`.

**Si algo no cierra.** El compilador es el mejor profesor: rómpelo a propósito
y mira qué error aparece. En la Parte 1 cambia el archivo del tópico y ejecuta
`npx tsc` (`tsc` es el compilador de TypeScript; la
[Introducción de la Parte 1](01-typescript-intro#introducción-qué-es-typescript)
explica qué es y qué hace); en los proyectos de Angular, cambia el componente y
ejecuta `ng build`. Si lo que ves en la documentación oficial o en un tutorial
no coincide con la página, ten en cuenta que los ejemplos usan **Angular 22**,
la versión actual, y que Angular cambió mucho en pocos años: la [hoja de
atajos](cheatsheet) muestra la forma actual y la antigua de cada cosa, una al
lado de la otra. Y si un módulo usa algo que todavía no entiendes, el módulo
que enlaza suele ser la pieza que falta.

## Páginas

Una fila por página, con lo que cubre en una línea, para decidir dónde entrar
cuando buscas un tema concreto.

| Página                                                   | Proyecto               | Qué cubre                                                                     |
| -------------------------------------------------------- | ---------------------- | ----------------------------------------------------------------------------- |
| [Parte 1: TypeScript sin framework](01-typescript-intro) | `01-typescript-intro/` | Qué es TypeScript, configuración del proyecto, los módulos 1 a 11 y el repaso de tipos de datos |
| [Parte 2: Angular](02-bases)                             | `02-bases/`            | Qué es Angular, mitos, framework y bloques, `ng new`, estructura de carpetas, temas puntuales, despliegue en Coolify y compilación AOT y JIT (A1 a A6) |
| [Parte 3: GIFs App](03-gifs-app)                         | `03-gifs-app/`         | Tailwind CSS, rutas perezosas, dashboard, signals, pedir datos a una API, historial de búsquedas, galería masonry, scroll infinito, depuración, la clave detrás de un proxy y el despliegue (G1 a G15, con G8 al final) |
| [Parte 4: Country App](04-country-app)                   | `04-country-app/`      | Tailwind CSS y daisyUI, rutas por funcionalidad, layout con rutas hijas, componentes compartidos, iconos SVG, menús y búsqueda, proxy, servicio tipado y búsqueda genérica con `rxResource`, pantalla de detalle, búsqueda en tiempo real, caché, botones de región, búsqueda en la URL y la anatomía de un `rxResource` (C1 a C19) |
| [Parte 5: Pipes App](05-pipes-app)                       | `05-pipes-app/`        | Pipes de texto (`lowercase`, `uppercase`, `titlecase`), título de la ruta, pipes de números (`number`, `currency`, `percent`) y pipes de fecha (`date`), un pipe propio de zona horaria, el diseño responsive, pipes poco comunes (`i18nSelect`, `i18nPlural`, `slice`, `json`, `keyvalue`), `AsyncPipe`, un componente compartido, un pipe propio con argumento, las constantes, pipes con `enum`, ordenación de arrays, filtrado y reset (PP1 a PP13) |
| [Parte 6: Reactive Forms App](06-reactive-forms-app)     | `06-reactive-forms-app/` | Bootstrap y su grid, un menú lateral con `routerLinkActive`, `FormGroup` y `FormControl`, `FormBuilder` y validadores, el estado del formulario (`valid`, `pristine`, `touched`), mensajes de error con la clase compartida `FormUtils`, los límites de este enfoque, listas dinámicas con `FormArray`, radios, switches y casillas, patrones y validadores propios (de un campo y de varios), validadores asíncronos y selectores anidados con datos de una API (RF1 a RF11) |
| [Parte 7: Lifecycle Hooks](07-lifecycle-hooks)           | `07-lifecycle-hooks/`  | Los hooks del ciclo de vida de un componente (`ngOnInit`, `ngOnChanges`, `ngDoCheck`, `ngAfterContentInit`, `ngAfterViewInit` y sus versiones `Checked`, `ngOnDestroy`), más `effect` con `onCleanup` y `afterNextRender`/`afterEveryRender`, con una tabla y logs de color (LH1), `ngOnChanges` con un input que cambia desde el padre (LH2) y la diferencia entre una propiedad normal y una señal sin `zone.js` (LH3) |
| [Parte 8: Maps App](08-maps-app)                         | `08-maps-app/`         | Mapas con Mapbox GL JS: la clave de Mapbox con `.env` y el script `set-envs` (MP1), el mapa en pantalla con un pin y los tropiezos del build de producción (MP2), un control de zoom con una señal, un `effect` y los eventos del mapa (MP3), el título de la página en el navbar con `TitleStrategy` (MP4), las coordenadas del centro, los controles nativos y el botón de volver (MP5), marcadores arrastrables con un pin propio (MP6), una lista de marcadores que se agregan con un clic, con volar y borrar (MP7), un mini mapa reutilizable con `input.required` para las tarjetas de casas (MP8), una limpieza previa al refactor (MP9), el mapa como componente reutilizable `app-map` (MP10), `fullscreen` enlazada a él con `[(zoom)]` y `mapReady` (MP11), `markers` con el clic colgado del mapa de `mapReady` (MP12), los marcadores en un servicio raíz con un `effect` que dibuja los pines (MP13), una señal persistida en `localStorage` (MP14), la última vista de cada mapa guardada (MP15), las clases de los badges en un objeto tipado en vez de un `@source` (MP16) y un pipe propio `lngLat` (MP17); al final, un resumen del refactor y qué tiene de diferente el despliegue |
| [Parte 9: Teslo Shop](09-teslo-shop)                     | `09-teslo-shop/`       | Una tienda en línea, en construcción: rutas con un layout compartido y carga perezosa (T1), un navbar que se adapta al celular con `input()`, `ng-template` y `@source inline` (T2), fuentes y una animación propias con `@font-face` y `@theme` (T3), los tipos de la API, el servicio de productos y `rxResource` (T4), y las tarjetas con datos de la API, con `environment`, `computed()` y `@for` (T5), pipes propios para la imagen y el texto (T6), el slug de la ruta como un `input()` con `withComponentInputBinding()` (T7), y un carrusel de fotos con Swiper, `viewChild` y `afterNextRender` (T8) |
| [CI/CD y despliegue](ci-cd-y-despliegue)                 | —                      | Cómo llega a internet cada app y esta wiki, cómo se guardan las claves de API sin subirlas a git, y un guion para contarlo en una entrevista (P1 a P6) |
| [Microfrontends en Angular](microfrontends) | — | Qué son, cuándo convienen y cuándo no, un *shell* y varios remotos, la federación de módulos por dentro, el paso a paso con Native Federation, lo que se gana y lo que se paga, y cómo decidir (MF1 a MF7) |
| [MCP en Angular](mcp) | — | Qué es MCP, para qué y por qué se usa, cómo funciona, el servidor oficial de Angular, instalación, ejemplos, comandos y buenas prácticas (MC1 a MC8) |
| [Angular: preguntas y respuestas de entrevista](entrevista-angular) | — | El mapa de fundamentos de front end por nivel (de *junior* a *staff*) y cuarenta preguntas generales de entrevista en cuatro niveles (principiante, intermedio, avanzado y experto), con su respuesta y ejemplos |
| [Hoja de atajos de Angular](cheatsheet)                  | —                      | Referencia rápida de sintaxis, con lo legacy y su forma actual                |
| [Formato del código](formato-del-codigo)                 | —                      | Comillas simples y sin punto y coma con Prettier, ESLint y formateo al guardar |
| [Plantilla de un proyecto nuevo](nuevo-proyecto)         | —                      | Receta para dejar un proyecto nuevo con las mismas herramientas que los del curso: formato, Tailwind y daisyUI, proxy, Docker y publicación, y cómo automatizarla |

## Mapa general

Todo el curso cabe en un árbol. Cada carpeta del repositorio aparece con su
página y sus módulos, en el orden en que se leen, así que esta vista sirve
para dos cosas: ver de un vistazo cuánto falta y encontrar el módulo exacto
que cubre un tema. Las tres páginas de referencia (hoja de atajos, formato
del código y plantilla de un proyecto nuevo) no tienen carpeta ni módulos y
no aparecen aquí.

```text
angular-ufh/
├── (sin carpeta)                Microfrontends en Angular          → página microfrontends
│                               Módulo MF1: qué es un microfrontend
│                               Módulo MF2: cuándo conviene y cuándo no
│                               Módulo MF3: la arquitectura, un shell y varios remotos
│                               Módulo MF4: la federación de módulos por dentro
│                               Módulo MF5: paso a paso en Angular
│                               Módulo MF6: lo que se gana y lo que se paga
│                               Módulo MF7: cómo decidir
├── (sin carpeta)                MCP en Angular                     → página mcp
│                               Módulo MC1: qué es MCP
│                               Módulo MC2: para qué y por qué se usa
│                               Módulo MC3: cómo funciona por dentro
│                               Módulo MC4: el MCP de Angular
│                               Módulo MC5: instalación
│                               Módulo MC6: uso y ejemplos
│                               Módulo MC7: comandos
│                               Módulo MC8: buenas prácticas
├── (sin carpeta)                CI/CD y despliegue                 → página ci-cd-y-despliegue
│                               Módulo P1: el panorama completo
│                               Módulo P2: de la edición de la wiki al sitio web
│                               Módulo P3: cómo se configura todo en Coolify
│                               Módulo P4: cómo contarlo en una entrevista o charla
│                               Módulo P5: proteger las claves: .env, variables y proxy
│                               Módulo P6: la Action Mirror wiki, línea por línea
├── 01-typescript-intro/        Parte 1: TypeScript sin framework  → página 01-typescript-intro
│   │                           Introducción: qué es TypeScript
│   │                           Configuración del proyecto: package.json, package-lock.json y tsconfig.json
│   └── src/topics/
│       ├── 01-basic-types.ts             Módulo 1: tipos básicos
│       ├── 02-object-interface.ts        Módulo 2: arrays e interfaces
│       ├── 03-functions.ts               Módulo 3: funciones
│       ├── 04-homework-types.ts          Módulo 4: tarea, interfaces anidadas
│       ├── 05-basic-destructuring.ts     Módulo 5: desestructuración
│       ├── 06-function-destructuring.ts  Módulo 6: parámetro objeto y tuplas
│       │                                 + Tipos de datos: primitivos, tuplas y enums
│       ├── 07-import-export-modules.ts   Módulo 7: módulos, import y export
│       ├── 08-classes.ts                 Módulo 8: clases
│       ├── 09-generics.ts                Módulo 9: genéricos
│       ├── 10-decorators.ts              Módulo 10: decoradores
│       └── 11-optional-chaining.ts       Módulo 11: encadenamiento opcional y la aserción de no nulo
├── 02-bases/                   Parte 2: Angular                   → página 02-bases
│                               Qué es Angular y mitos
│                               Módulo A1: Angular como framework y sus bloques fundamentales
│                               Módulo A2: crear un proyecto con ng new
│                               Módulo A3: estructura de carpetas por defecto
│                               Módulo A4: temas puntuales
│                               Módulo A5: desplegar en Coolify
│                               Módulo A6: compilación AOT y JIT
├── 03-gifs-app/                Parte 3: GIFs App                  → página 03-gifs-app
│                               Módulo G1: instalar Tailwind CSS en un proyecto con SCSS
│                               Módulo G2: rutas con carga perezosa
│                               Módulo G3: dashboard modular con componentes anidados
│                               Módulo G4: menú dinámico con @for y RouterLink
│                               Módulo G5: environments y path alias
│                               Módulo G6: lista de GIFs con input.required y signal
│                               Módulo G7: pedir datos a una API: fetch, Axios y HttpClient
│                               Módulo G9: del servicio a la pantalla con signals
│                               Módulo G10: buscar GIFs reutilizando el servicio
│                               Módulo G11: historial de búsquedas: menú, ruta y persistencia
│                               Módulo G12: galería masonry con una cuadrícula y grupos
│                               Módulo G13: scroll infinito con paginación por offset
│                               Módulo G14: depurar con VS Code
│                               Módulo G15: la clave de Giphy detrás de un proxy
│                               Módulo G8: desplegar en Coolify (va al final, a propósito)
├── 04-country-app/             Parte 4: Country App               → página 04-country-app
│                               Módulo C1: instalar Tailwind CSS y daisyUI
│                               Módulo C2: elegir y cambiar el tema de daisyUI
│                               Módulo C3: rutas por funcionalidad con loadChildren
│                               Módulo C4: un layout con rutas hijas
│                               Módulo C5: componentes compartidos y de funcionalidad
│                               Módulo C6: iconos SVG con data binding
│                               Módulo C7: un menú dirigido por datos
│                               Módulo C8: enlaces internos y externos en un menú
│                               Módulo C9: búsqueda y lista: componentes reutilizables que se hablan
│                               Módulo C10: la clave de REST Countries detrás de un proxy
│                               Módulo C11: un servicio tipado con mapper, carga y error
│                               Módulo C12: pedir los datos con resource
│                               Módulo C13: una búsqueda genérica con rxResource
│                               Módulo C14: una pantalla de detalle con parámetros de ruta
│                               Módulo C15: buscar mientras se escribe, con effect y un retardo
│                               Módulo C16: un caché en el servicio con Map
│                               Módulo C17: botones de región con @for y un tipo de unión
│                               Módulo C18: guardar la búsqueda en la URL con ActivatedRoute y Router
│                               Módulo C19: anatomía de un rxResource (referencia)
├── 05-pipes-app/               Parte 5: Pipes App                 → página 05-pipes-app
│                               Módulo PP1: pipes de texto y el título de la ruta
│                               Módulo PP2: pipes de números: number, currency y percent
│                               Módulo PP3: pipes de fecha: date
│                               Módulo PP4: un pipe propio: zona horaria con Intl
│                               Módulo PP5: que se vea bien en el celular: responsive con Tailwind y daisyUI
│                               Módulo PP6: pipes poco comunes: i18nSelect, i18nPlural, slice, json, keyvalue
│                               Módulo PP7: AsyncPipe: promesas y observables
│                               Módulo PP8: un componente compartido: el badge de documentación
│                               Módulo PP9: un pipe propio con argumento: toggleCase
│                               Módulo PP10: constantes: los datos fuera del componente
│                               Módulo PP11: pipes propios con enums: yesNo, colorMap y creatorMap
│                               Módulo PP12: ordenar héroes con sort y switch
│                               Módulo PP13: filtrar héroes y limpiar la búsqueda
├── 06-reactive-forms-app/      Parte 6: Reactive Forms App        → página 06-reactive-forms-app
│                               Módulo RF1: Bootstrap y el menú lateral
│                               Módulo RF2: FormGroup y FormControl
│                               Módulo RF3: FormBuilder y validadores
│                               Módulo RF4: el estado del formulario
│                               Módulo RF5: mensajes de error con FormUtils
│                               Módulo RF6: cuando el formulario crece
│                               Módulo RF7: listas dinámicas con FormArray
│                               Módulo RF8: radios, switches y casillas
│                               Módulo RF9: validación entre campos y patrones
│                               Módulo RF10: validadores asíncronos
│                               Módulo RF11: selectores anidados con datos del servidor
├── 07-lifecycle-hooks/         Parte 7: Lifecycle Hooks           → página 07-lifecycle-hooks
│                               Módulo LH1: el orden de los hooks del ciclo de vida
│                               Módulo LH2: ngOnChanges y los inputs
│                               Módulo LH3: propiedad normal y señal
├── 08-maps-app/                Parte 8: Maps App                  → página 08-maps-app
│                               Módulo MP1: la clave de Mapbox y el script set-envs
│                               Módulo MP2: el mapa en pantalla
│                               Módulo MP3: el zoom: una señal, un effect y los eventos del mapa
│                               Módulo MP4: el título de la página con TitleStrategy
│                               Módulo MP5: coordenadas, controles nativos y volver al inicio
│                               Módulo MP6: marcadores: arrastrar el pin y un pin propio
│                               Módulo MP7: una lista de marcadores: agregar con clic, volar, borrar
│                               Módulo MP8: casas: un mini mapa reutilizable con input
│                               Módulo MP9: limpieza antes del refactor
│                               Módulo MP10: el mapa como componente: app-map
│                               Módulo MP11: fullscreen sobre app-map: [(zoom)] y mapReady
│                               Módulo MP12: markers sobre app-map: mapReady como vía de escape
│                               Módulo MP13: MarkersService: los datos en un servicio, los pines como proyección
│                               Módulo MP14: persistedSignal: guardar en localStorage sin pensar en ello
│                               Módulo MP15: la última vista de cada mapa, guardada
│                               Módulo MP16: las clases de los badges con una sola fuente
│                               Módulo MP17: un pipe propio: lngLat
│                               Resumen del refactor: cómo estaba y cómo quedó (MP9–MP17)
│                               Despliegue de la app: qué tiene de diferente
└── 09-teslo-shop/              Parte 9: Teslo Shop                → página 09-teslo-shop
                                Módulo T1: rutas con un layout compartido y carga perezosa
                                Módulo T2: un navbar que se adapta al celular
                                Módulo T3: fuentes y animación propias en Tailwind
                                Módulo T4: los tipos de la API y el servicio de productos
                                Módulo T5: las tarjetas de producto con datos de la API
                                Módulo T6: pipes propios para la imagen y el texto
                                Módulo T7: el slug de la ruta como un input
                                Módulo T8: un carrusel de imágenes con Swiper
```

## Ruta recomendada

El orden en que conviene leer las partes y, dentro de cada una, sus módulos.
Cada tabla dice, por módulo, qué tienes que poder hacer al terminarlo: si al
cerrar un módulo no puedes hacer lo que dice la columna «Resultado esperado»,
vuelve a leerlo antes de seguir. La columna «Etapa» es el número o el prefijo
del módulo en su página.

**Parte 1: TypeScript** ([01-typescript-intro](01-typescript-intro))

| Etapa | Tema                                       | Resultado esperado                                     |
| ----- | ------------------------------------------ | ------------------------------------------------------ |
| 0     | Qué es TypeScript y cómo corre el proyecto | Saber qué hace `tsc` y qué hace Vite                   |
| 0+    | `package.json`, lockfile y `tsconfig.json` | Leer la configuración e instalar de forma reproducible |
| 1     | Tipos básicos, literales y uniones         | Leer y escribir anotaciones de tipo sin dudar          |
| 2     | Arrays tipados e interfaces                | Describir la forma de un objeto y entender los errores |
| 3     | Funciones y parámetros                     | Tipar parámetros y retornos, opcionales y por defecto  |
| 4     | Tarea: interfaces anidadas                 | Componer interfaces y nombrar tipos según convención   |
| 5     | Desestructuración de objetos y arrays      | Extraer, renombrar y anidar valores sin errores        |
| 6     | Parámetro objeto y tuplas de retorno       | Diseñar funciones con muchas entradas o salidas        |
| 6+    | Tipos de datos: primitivos, tuplas, enums  | Elegir entre array, tupla, enum, unión y diccionario   |
| 7     | Módulos, `import` y `export`               | Repartir código en archivos sin efectos inesperados    |
| 8     | Clases, `public` y `private`               | Crear objetos desde una clase y proteger su estado     |
| 9     | Genéricos                                  | Escribir código reutilizable sin perder los tipos      |
| 10    | Decoradores                                | Entender qué hace un `@` en una clase y en Angular     |
| 11    | Encadenamiento opcional y la aserción de no nulo | Leer datos que pueden faltar sin que el programa falle |

**Parte 2: Angular** ([02-bases](02-bases))

| Etapa | Tema                                       | Resultado esperado                                                |
| ----- | ------------------------------------------ | ----------------------------------------------------------------- |
| —     | Qué es Angular y mitos                     | Saber qué es un framework opinionado y qué mitos ya no son ciertos |
| A1    | Angular: framework y bloques fundamentales | Reconocer cada pieza de Angular y su forma actual                 |
| A2    | Crear un proyecto con `ng new`             | Crear un proyecto y entender `angular.json` y los `tsconfig`      |
| A3    | Estructura de carpetas por defecto         | Saber qué hay en cada carpeta, y estilos globales y de componente |
| A4    | Temas puntuales                            | Navegar, `@for`/`@if`, `input()`/`output()`, servicios y efectos  |
| A5    | Desplegar en Coolify                       | Publicar la SPA con Docker, Nginx, Coolify y Cloudflare           |
| A6    | Compilación AOT y JIT                      | Saber cuándo se compilan las plantillas y por qué hoy es AOT      |

**Parte 3: GIFs App** ([03-gifs-app](03-gifs-app))

El Módulo G8 va al final, después del G15: se publica la aplicación cuando la
clave de la API ya está protegida.

| Etapa | Tema                           | Resultado esperado                                |
| ----- | ------------------------------ | ------------------------------------------------- |
| G1    | Instalar Tailwind CSS con SCSS | Usar clases de Tailwind sin avisos de Sass        |
| G2    | Rutas con carga perezosa       | Cargar cada pantalla al visitarla y anidar rutas  |
| G3    | Dashboard modular              | Partir una plantilla grande en componentes        |
| G4    | Menú dinámico                  | Generar enlaces con `@for` y `RouterLink`         |
| G5    | Environments y path alias      | Valores por modo y rutas de import cortas         |
| G6    | Lista de GIFs                  | Pasar datos de padre a hijo con `input.required`  |
| G7    | `fetch`, Axios y `HttpClient`  | Saber por qué Angular usa `HttpClient`            |
| G9    | Del servicio a la pantalla     | Seguir un dato: servicio, signal, página y lista  |
| G10   | Buscar GIFs                    | Reutilizar el servicio y tipar los parámetros     |
| G11   | Historial de búsquedas         | Menú dinámico, ruta con parámetro y persistencia  |
| G12   | Galería masonry                | Armar columnas con un `computed` y `@for` anidados |
| G13   | Scroll infinito                | Paginar con offset y detectar el final del scroll |
| G14   | Depurar con VS Code            | Configurar launch.json y usar breakpoints         |
| G15   | La clave detrás de un proxy    | Mantener una clave de API fuera del navegador     |
| G8    | Desplegar en Coolify           | Publicar la app y pasar claves sin subirlas a git |

**Parte 4: Country App** ([04-country-app](04-country-app))

| Etapa | Tema                           | Resultado esperado                                |
| ----- | ------------------------------ | ------------------------------------------------- |
| C1    | Instalar Tailwind CSS y daisyUI | Usar clases de componentes como `btn` en Angular  |
| C2    | Temas de daisyUI                | Elegir un tema y cambiarlo mientras la app corre  |
| C3    | Rutas por funcionalidad         | Dividir las rutas con `loadChildren` y carga perezosa |
| C4    | Layout con rutas hijas          | Compartir un menú entre pantallas con `children` y `<router-outlet />` |
| C5    | Componentes compartidos         | Decidir qué va en `shared` y qué en la funcionalidad |
| C6    | Iconos SVG con data binding     | Enlazar atributos de un SVG con `[attr.nombre]`   |
| C7    | Menú dirigido por datos         | Pasar una lista repetida a interfaz, constantes y `@for` |
| C8    | Enlaces internos y externos     | Usar `routerLink` o `href` y compartir contenido con `NgTemplateOutlet` |
| C9    | Búsqueda y lista                | Comunicar padre e hijo con `input()` y `output()` |
| C10   | Clave detrás de un proxy        | Esconder la clave de una API con el proxy de desarrollo |
| C11   | Servicio tipado y mapper        | Tipar `HttpClient`, traducir la respuesta y manejar carga y error |
| C12   | Pedir los datos con `resource`  | Reemplazar `subscribe` y tres señales por `params`, `loader` y `value()` |
| C13   | Búsqueda genérica con `rxResource` | Reutilizar una búsqueda en varias pantallas y elegir entre `resource` y `rxResource` |
| C14   | Pantalla de detalle             | Leer un parámetro de ruta con `input()` y tratar la lista vacía como error |
| C15   | Buscar mientras se escribe      | Retrasar la búsqueda con `effect`, `setTimeout` y `onCleanup` |
| C16   | Caché con `Map`                 | Guardar respuestas en el servicio y no repetir peticiones |
| C17   | Botones de región               | Una lista cerrada con `@for`, un tipo de unión y el botón activo con `[class.x]` |
| C18   | Búsqueda en la URL              | Leer y escribir `?query=` con `ActivatedRoute` y `Router` para recargar y compartir |
| C19   | Anatomía de un `rxResource`     | Tener de referencia `params`, `stream`, `defaultValue`, las señales que devuelve, los seis estados y las buenas prácticas |

**Parte 5: Pipes App** ([05-pipes-app](05-pipes-app))

| Etapa | Tema                           | Resultado esperado                                |
| ----- | ------------------------------ | ------------------------------------------------- |
| PP1   | Pipes de texto y título de ruta | Usar `lowercase`, `uppercase` y `titlecase` y leer el título con `ActivatedRoute` |
| PP2   | Pipes de números                | Formatear con `number`, `currency` y `percent` y leer `'1.2-2'` |
| PP3   | Pipes de fecha                  | Dar formato a fechas con `date`: predefinidos, propios y zona horaria |
| PP4   | Un pipe propio de zona horaria  | Escribir un `@Pipe` con `transform` y usar `Intl` para la hora de varias ciudades |
| PP5   | Responsive en el celular        | Usar `md:` y `lg:` de Tailwind, apilar tarjetas y hacer un navbar con menú de hamburguesa |
| PP6   | Pipes poco comunes              | Elegir frases con `i18nSelect` e `i18nPlural` (el `#`), y usar `slice`, `json` y `keyvalue` |
| PP7   | `AsyncPipe`                     | Mostrar promesas y observables sin `subscribe()` y encenderlos y apagarlos con una señal |
| PP8   | Componente compartido           | Hacer un badge de documentación con `input()`, `computed()`, colores de Tailwind y `ng-content select` |
| PP9   | Pipe propio con argumento       | Crear `toggleCase` con `@Pipe`, un parámetro con valor por defecto y un tipo de unión |
| PP10  | Constantes                      | Sacar datos y direcciones a `app.constants.ts` y pasar a una señal lo que cambia |
| PP11  | Pipes propios con enums         | Traducir booleanos y `enum` con `yesNo`, `colorMap` y `creatorMap`, y encadenar pipes |
| PP12  | Ordenar héroes                  | Entender el comparador de `sort`, los empates, `localeCompare`, booleanos y enums |
| PP13  | Filtrar y limpiar               | Encadenar `heroFilter` y `heroSortBy`, entender las referencias y pasar `#searchInput` al reset |

**Parte 6: Reactive Forms App** ([06-reactive-forms-app](06-reactive-forms-app))

| Etapa | Tema                           | Resultado esperado                                |
| ----- | ------------------------------ | ------------------------------------------------- |
| RF1   | Bootstrap y menú lateral        | Instalar Bootstrap, usar `container`, `row` y `col`, y marcar la página activa con `routerLinkActive` |
| RF2   | `FormGroup` y `FormControl`     | Crear un formulario en el componente y enlazarlo con `[formGroup]` y `formControlName` |
| RF3   | `FormBuilder` y validadores     | Escribir los campos como arrays y usar `required`, `minLength` y `min` |
| RF4   | Estado del formulario           | Leer `valid`, `pristine`, `touched`, `value` y `errors`, y evitar el JSON circular |
| RF5   | Mensajes de error               | Mostrar el error solo al tocar el campo, con la clase `FormUtils` (`hasFieldError`, `getFieldError`) |
| RF6   | Cuando el formulario crece      | Explicar los límites de este enfoque y cómo mantenerlo legible |
| RF7   | Listas dinámicas con `FormArray` | Agregar y borrar campos con `FormArray`, `formArrayName` y `track` sobre el control |
| RF8   | Radios, switches y casillas     | Conectar radios y checkboxes, y exigir una casilla con `requiredTrue` |
| RF9   | Validación entre campos y patrones | Usar `Validators.pattern`, escribir un validador de grupo y uno de un solo campo, y mostrar su error |
| RF10  | Validadores asíncronos          | Preguntar a un servidor con un validador asíncrono y entender `PENDING` |
| RF11  | Selectores anidados             | Encadenar tres desplegables con `valueChanges` y `switchMap`, traducir la respuesta de la API y juntar varias peticiones con `combineLatest` |

**Parte 7: Lifecycle Hooks** ([07-lifecycle-hooks](07-lifecycle-hooks))

| Etapa | Tema                           | Resultado esperado                                |
| ----- | ------------------------------ | ------------------------------------------------- |
| LH1   | El orden de los hooks           | Explicar qué corre primero, qué corre una vez y qué se repite en cada revisión, dónde entran `effect`, `onCleanup` y los callbacks de render, y por qué `ngOnChanges` pide un input |
| LH2   | `ngOnChanges` y los inputs      | Leer un `SimpleChanges` (valor anterior, actual y `firstChange`), saber cuándo corre y por qué mutar un objeto no lo dispara |
| LH3   | Propiedad normal y señal        | Explicar por qué, sin `zone.js`, un campo cambiado en un `setTimeout` no se ve y una señal sí, y qué hooks se repiten |

**Parte 8: Maps App** ([08-maps-app](08-maps-app))

| Etapa | Tema                           | Resultado esperado                                |
| ----- | ------------------------------ | ------------------------------------------------- |
| MP1   | La clave de Mapbox              | Explicar por qué aquí no se usa un proxy, qué token usar (`pk.`), y cómo `set-envs`, `prestart` y `prebuild` generan `environments` sin subir el token a git |
| MP2   | El mapa en pantalla             | Cargar el CSS de Mapbox, crear el mapa en `ngAfterViewInit` con `viewChild`, poner un pin y liberar el mapa con `map.remove()` |
| MP3   | El zoom                         | Mantener de acuerdo al deslizador y al mapa con una señal, un `effect` y el evento `zoomend`, sin bucles |
| MP4   | El título con `TitleStrategy`   | Mostrar el título de la ruta en un navbar fuera del outlet y elegir entre `snapshot`, eventos del router y `TitleStrategy` |
| MP5   | Coordenadas, controles y volver | Guardar el centro con `moveend` y `getCenter()`, agregar los controles de Mapbox con `addControl` y volver al inicio con `flyTo` sin escribir las señales |
| MP6   | Marcadores                      | Hacer un pin arrastrable, escuchar `dragend` en el marcador (no en el mapa) y reemplazar la gota por un elemento propio con `element` |
| MP7   | Una lista de marcadores         | Agregar pines con un clic y guardarlos en una señal con un `id` de `uuid`, refrescar la fila al arrastrar, volar con `flyTo`, borrar del mapa y de la lista, y declarar en `@source inline(...)` las clases que Tailwind no ve |
| MP8   | Casas: un mini mapa reutilizable | Convertir el mapa en un componente con `input.required`, pasar `{ lng, lat }` directo a Mapbox, `interactive: false` para una vista previa, un mapa por tarjeta y sólo funciones puras en la plantilla |
| MP9   | Limpieza antes del refactor     | Textos en constantes, el panel con clases del tema en vez de SCSS con colores fijos, el elemento del pin creado por una función (uno por marcador) y quitar lo que nadie lee |
| MP10  | El mapa como componente         | `app-map` posee el mapa (crear en `ngAfterViewInit`, borrar en `onDestroy`), inputs que se leen una vez, `model()` para el zoom en dos direcciones y `output()` que entrega el mapa crudo en `load` |
| MP11  | `fullscreen` sobre `app-map`    | Enlazar una señal de la página con un `model()` del hijo con `[(zoom)]` (sin paréntesis), guardar el centro desde `(centerChange)` y usar el mapa de `mapReady` para el pin y `flyTo` |
| MP12  | `markers` sobre `app-map`       | Colgar un listener propio (`click`) del mapa que entrega `mapReady`, agregar el primer pin cuando el mapa cargó, `[(zoom)]` sin deslizador para respetar el zoom del usuario, y quitar lo que la plantilla no lee |
| MP13  | `MarkersService`                | Guardar los marcadores como datos planos en un servicio raíz (`@Service()`), mantener los pines de Mapbox en la página en un `Map` por `id`, y conciliarlos con un `effect` que quita, mueve y crea |
| MP14  | `persistedSignal`               | Una función que devuelve una señal que lee `localStorage` al crearse y lo escribe con un `effect`; contexto de inyección, `try/catch`, clave con versión, y qué datos no conviene guardar |
| MP15  | La última vista guardada        | `zoomLevel` y `coordinates` persistidos por página, el centro guardado como `[center]` inicial de `app-map` (que lo lee una vez) y `(centerChange)` para mantenerlo al día |
| MP16  | Clases de badge con una fuente  | `BADGE_CLASS: Record<ColorKey, string>` con las clases escritas enteras (Tailwind las ve, el compilador exige una por color), `[class]` que se suma a las fijas, y cuándo sí usar `@source inline` |
| MP17  | Un pipe propio: `lngLat`        | `@Pipe` + `transform(valor, decimales)`, `formatNumber` con `LOCALE_ID` para el mismo formato que `number`, puro por defecto (se reejecuta sólo si cambia la referencia) y `''` para `null` |
| —     | Resumen del refactor y despliegue | Contar cómo estaba y cómo quedó el código (MP9 a MP17) y qué tiene de diferente publicar esta app (la clave en el build, no en Nginx) |

**Parte 9: Teslo Shop** ([09-teslo-shop](09-teslo-shop))

| Etapa | Tema                           | Resultado esperado                                |
| ----- | ------------------------------ | ------------------------------------------------- |
| T1    | Rutas con un layout compartido | Repartir un navbar entre varias páginas con rutas hijas y `<router-outlet />`, cargar rutas y páginas por pedido con `loadChildren` y `loadComponent`, y poner el comodín `'**'` al final |
| T2    | Un navbar que se adapta        | Cambiar entre menú horizontal y desplegable con los prefijos `lg:` y `max-lg:`, elegir el tamaño con un `input()`, no repetir los enlaces con `ng-template` y listar con `@source inline` las clases armadas al ejecutar |
| T3    | Fuentes y animación propias    | Cargar una fuente con `@font-face`, aplicarla a toda la página con `--font-sans` en `@theme` y crear una clase `animate-fade-in` con `@keyframes` |
| T4    | Tipos de la API y servicio     | Describir la respuesta con interfaces y `enum`, pedirla con `HttpClient` desde un servicio, no olvidar `provideHttpClient()` y leerla con `rxResource` |
| T5    | Tarjetas con datos de la API   | Leer la dirección de la API de `environment`, mandar opciones con `params`, sacar la lista con `computed()` y `hasValue()`, dibujar una tarjeta por producto con `@for` e `input.required()` y usar una imagen de reserva |
| T6    | Pipes propios                  | Crear pipes con `@Pipe` y `transform`, armar la URL de la imagen, recortar texto en la última palabra entera, entender qué es un pipe puro y probarlo sin `TestBed` |
| T7    | El slug de la ruta como input  | Recibir un parámetro de la ruta en un `input()` con `withComponentInputBinding()` en vez de `ActivatedRoute`, y leer la señal en `params` para que el recurso repita la petición |
| T8    | Un carrusel con Swiper         | Usar una librería de JavaScript dentro de un componente: estilos en `angular.json`, el elemento con `viewChild`, arrancarla en `afterNextRender`, limpiarla con `DestroyRef` e inyectar fuera del callback |

**CI/CD y despliegue** ([ci-cd-y-despliegue](ci-cd-y-despliegue))

Esta página es transversal: no enseña Angular, sino cómo llega a internet lo
que escribes. Léela después del
[Módulo A5 de la Parte 2](02-bases#módulo-a5-desplegar-en-coolify), cuando ya
tengas una app publicada.

| Etapa | Tema                                 | Resultado esperado                                         |
| ----- | ------------------------------------ | ---------------------------------------------------------- |
| P1    | El panorama completo                 | Dibujar de memoria los repositorios y los dos flujos       |
| P2    | De la edición de la wiki al sitio    | Explicar la Action, `wiki-ref`, `prepare.py` y `--strict`  |
| P3    | Configuración en Coolify             | Reproducir el montaje: *Base directory*, Docker, dominios  |
| P4    | Contarlo en una entrevista o charla  | Explicarlo en 30 segundos, 2 minutos y con demostración    |
| P5    | Proteger las claves                  | Dejar una clave de API fuera de git y del navegador        |
| P6    | La Action `Mirror wiki`, línea por línea | Leer y modificar el workflow: disparadores, permisos, secretos y pasos |

**Microfrontends en Angular** ([microfrontends](microfrontends))

Una clase de arquitectura, sin carpeta en el repositorio: los ejemplos son
ilustrativos. Léela al final del curso, cuando ya sepas armar una aplicación
con rutas diferidas y componentes standalone.

| Etapa | Tema                                   | Resultado esperado                                           |
| ----- | -------------------------------------- | ------------------------------------------------------------ |
| MF1   | Qué es un microfrontend                | Distinguir un microfrontend de una ruta con carga diferida   |
| MF2   | Cuándo conviene y cuándo no            | Reconocer las señales que lo justifican y las que no         |
| MF3   | Un *shell* y varios remotos            | Repartir responsabilidades y elegir cómo se hablan las partes |
| MF4   | La federación de módulos por dentro    | Explicar el archivo de entrada, el manifiesto y las dependencias compartidas |
| MF5   | Paso a paso en Angular                 | Armar un *shell* y un remoto con Native Federation y desplegarlos por separado |
| MF6   | Lo que se gana y lo que se paga        | Nombrar los costos: versiones, pruebas, rendimiento y monitoreo |
| MF7   | Cómo decidir                           | Subir la escalera de monolito a microfrontends sólo cuando hace falta |

**MCP en Angular** ([mcp](mcp))

Sirve en cualquier momento, pero aprovecha más a quien ya puede revisar el
código que propone un asistente.

| Etapa | Tema                      | Resultado esperado                                     |
| ----- | ------------------------- | ------------------------------------------------------ |
| MC1   | Qué es MCP                | Explicarlo y distinguirlo de una API                   |
| MC2   | Para qué y por qué se usa | Saber cuándo ayuda y cuándo no hace falta              |
| MC3   | Cómo funciona por dentro  | Seguir un pedido entre anfitrión, cliente y servidor   |
| MC4   | El MCP de Angular         | Elegir entre sus nueve herramientas                    |
| MC5   | Instalación               | Conectarlo a Claude Code, Codex, VS Code o Cursor      |
| MC6   | Uso y ejemplos            | Pedir un cambio que se pueda comprobar                 |
| MC7   | Comandos                  | Agregar, revisar y limitar el servidor                 |
| MC8   | Buenas prácticas          | Usarlo con los permisos mínimos y revisar el resultado |
