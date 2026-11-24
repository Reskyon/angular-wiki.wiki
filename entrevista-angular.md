# Angular: preguntas y respuestas de entrevista

**Una entrevista de Angular repite las mismas preguntas en cada nivel, y lo
que cambia es cuánto «por qué» se espera en la respuesta.** Esta página reúne
cuarenta preguntas de entrevista técnica sobre Angular, ordenadas en cuatro
niveles de experiencia: principiante, intermedio, avanzado y experto. Un mismo
tema vuelve en varios niveles con más profundidad. Por ejemplo, la detección de
cambios aparece como enlace de datos en el nivel 1, como Zone.js y `OnPush` en
el nivel 3 y como control manual para datos masivos en el nivel 4.

Las respuestas siguen el Angular actual: componentes standalone, señales
(*signals*), los bloques `@if` y `@for` y aplicaciones sin Zone.js
(*zoneless*). Cuando la pregunta usa una forma anterior, como `*ngIf` o
`NgModule`, la respuesta la explica y dice qué la reemplaza, porque todavía
aparece en proyectos existentes.

> Regla de lectura: intenta responder cada pregunta en voz alta antes de leer
> la respuesta. Después vuelve a explicarla con tus palabras y con un ejemplo
> que puedas defender en una entrevista.

**Qué vas a encontrar:**

- [Fundamentos de front end por nivel](#fundamentos-de-front-end-por-nivel):
  el mapa de lo que se espera en cada etapa, de *junior* a *staff*, con o sin
  Angular. HTML, CSS, JavaScript, navegador, rendimiento, accesibilidad,
  arquitectura, pruebas, redes, motor y liderazgo.
- [Nivel 1: Principiante](#nivel-1-principiante): qué es cada pieza.
  Componentes, decoradores, `NgModule`, enlace de datos, entradas, `@if` y
  `@for`, rutas y los dos tipos de formulario.
- [Nivel 2: Intermedio](#nivel-2-intermedio): por qué y cuándo usar cada
  herramienta. Ciclo de vida, inyección de dependencias, servicios, pipes y
  directivas, validación, carga diferida, guards, interceptores, Promise y
  Observable.
- [Nivel 3: Avanzado](#nivel-3-avanzado): cómo funciona por dentro. Build de
  desarrollo y producción, tamaño del bundle, rendimiento, Zone.js, `OnPush`,
  `Subject`, `AsyncPipe`, operadores de RxJS, encapsulación de estilos y
  errores globales.
- [Nivel 4: Experto](#nivel-4-experto): arquitectura y compromisos.
  Microfrontends, standalone, `InjectionToken`, inyección jerárquica, Ivy,
  directivas estructurales, datos masivos, zonas, SSR, fugas de memoria,
  pruebas asíncronas y estado.

**Dónde se practica.** Las partes del curso construyen casi todos estos temas
en un proyecto real: las señales y los servicios en la
[Parte 2 (Angular)](02-bases), las rutas perezosas en la
[Parte 3 (GIFs App)](03-gifs-app), `rxResource` y la caché en la
[Parte 4 (Country App)](04-country-app), los pipes y `AsyncPipe` en la
[Parte 5 (Pipes App)](05-pipes-app), la validación en la
[Parte 6 (Reactive Forms App)](06-reactive-forms-app) y el ciclo de vida en la
[Parte 7 (Lifecycle Hooks)](07-lifecycle-hooks). Cada página de parte cierra
sus módulos con preguntas de entrevista sobre ese proyecto; esta página reúne
las preguntas generales que se repiten en cualquier entrevista de Angular.

**Cómo crece esta página.** Cuando una parte nueva del curso trae un tema que
falta aquí, su pregunta entra en el nivel y el tema que le corresponden. Las
preguntas no llevan número, así que agregar una no cambia los enlaces a las
demás.

## Fundamentos de front end por nivel

**Los frameworks cambian cada pocos años; lo que se pregunta en una
entrevista de front end, no.** Antes de las cuarenta preguntas de Angular
conviene tener el mapa completo: qué se espera que domine quien hace front
end en cada etapa de su carrera, con o sin Angular. Esta sección sigue el
gráfico «Every Front End Fundamental: Junior to Staff» de GreatFrontEnd
([greatfrontend.com](https://www.greatfrontend.com/)), que ordena los
fundamentos en cuatro niveles, y explica cada bloque con palabras sencillas y
con el lugar del curso donde se practica. Los cuatro niveles se corresponden
con los de esta página: *junior* con el nivel 1, *mid-level* con el 2,
*senior* con el 3 y *staff* con el 4.

La idea de fondo es la misma que la de las preguntas: un mismo tema vuelve en
cada nivel con más profundidad. JavaScript aparece en *junior* como variables
y promesas, y en *mid-level* como el bucle de eventos (*event loop*) que
explica en qué orden se resuelven esas promesas. La accesibilidad aparece en
*junior* como un `alt` en cada imagen y en *senior* como pruebas con un lector
de pantalla. Si un bloque te resulta desconocido, esa es la señal de qué
estudiar para pasar al siguiente nivel.

### Junior: la base

**Quien empieza demuestra que sabe construir una página correcta con las tres
piezas del navegador, y que maneja las herramientas básicas del oficio.** En
este nivel nadie espera arquitectura. Se espera que lo que entregas funcione,
se vea bien en cualquier pantalla y lo pueda usar cualquier persona.

**HTML: elementos semánticos, formularios y accesibilidad.** Un `<div>` con un
`onclick` y un `<button>` se ven iguales, pero sólo el segundo se activa con
el teclado, lo anuncia un lector de pantalla y lo entiende un buscador. Eso es
la semántica: elegir la etiqueta que dice qué es cada cosa (`<nav>`, `<main>`,
`<article>`, `<button>`, `<label>`). Los formularios son donde más se nota.
Un `<label>` unido a su `<input>` con `for` e `id` hace que al tocar el texto
se enfoque el campo y que el lector de pantalla diga qué se está rellenando.
La accesibilidad básica se resume en tres hábitos: texto alternativo (`alt`)
en cada imagen que aporta información, una etiqueta (`label`) en cada control
de formulario y atributos ARIA (*Accessible Rich Internet Applications*) sólo
cuando el HTML nativo no alcanza, por ejemplo `aria-expanded` en un botón que
abre un menú. La regla de este repositorio es que cada aplicación pase la
auditoría de AXE y cumpla WCAG AA; las plantillas de las partes 3 a 9 están
escritas con esas etiquetas.

**CSS: modelo de caja, especificidad, flexbox, grid y diseño adaptable.** Casi
todos los «¿por qué no se ve como quiero?» de los primeros meses tienen una
de estas causas. El modelo de caja (*box model*) dice que el ancho de un
elemento es su contenido más el relleno (`padding`) más el borde, salvo que
uses `box-sizing: border-box`, que es lo que hacen todos los *resets*
modernos. La especificidad explica por qué una regla no se aplica aunque esté
escrita después: un `#id` pesa más que una `.clase`, y una `.clase` más que
una etiqueta; `!important` rompe ese orden y por eso se evita. Flexbox ordena
elementos en una dirección (una barra de navegación, una fila de tarjetas) y
grid en dos (una página entera, una galería). El diseño adaptable
(*responsive design*) empieza por el celular y agrega reglas con `@media`
para pantallas más grandes. En las partes 4 a 9 del curso, Tailwind escribe
estas mismas propiedades como clases de utilidad; saber qué hace cada una por
debajo es lo que permite depurar cuando una clase no da el resultado
esperado. El
[Módulo PP5 de la Parte 5 (Pipes App)](05-pipes-app#módulo-pp5-que-se-vea-bien-en-el-celular-responsive-con-tailwind-y-daisyui)
y el
[Módulo T2 de la Parte 9 (Teslo Shop)](09-teslo-shop#módulo-t2-un-navbar-que-se-adapta-al-celular)
resuelven el caso típico: un navbar y unas tarjetas que cambian de forma
según el ancho.

**JavaScript: variables, funciones, métodos de array, promesas y el DOM.** Es
el lenguaje con el que se hace todo lo demás, y en este nivel se pide
fluidez, no teoría. Variables con `const` y `let` (y saber por qué `var` ya
no se usa), funciones normales y flecha, y los métodos de array que
reemplazan casi todos los bucles: `map` transforma, `filter` descarta,
`find` busca uno y `reduce` acumula. Las promesas (*promises*) son la forma
de esperar algo que tarda, como una petición HTTP, y `async`/`await` las
escribe como si fueran código normal. El DOM (*Document Object Model*) es el
árbol de la página que JavaScript puede leer y cambiar: `querySelector`
encuentra un elemento, `addEventListener` reacciona a un clic. Angular
esconde el DOM detrás de las plantillas, pero cuando algo falla, lo que ves
en la consola es el DOM. La [Parte 1 (TypeScript)](01-typescript-intro) de
este curso da por sabido todo esto y agrega los tipos encima.

**Herramientas: Git, npm y las DevTools del navegador.** Son las tres
herramientas que se usan todos los días en cualquier equipo. Con Git se pide
saber confirmar cambios (*commit*), trabajar en una rama y abrir una
solicitud de cambios (*pull request*). Con npm, qué es `package.json`, qué
hace `npm install` y por qué el archivo `package-lock.json` va al
repositorio; la sección
[Configuración del proyecto de la Parte 1 (TypeScript)](01-typescript-intro#configuración-del-proyecto-packagejson-package-lockjson-y-tsconfigjson)
lo explica archivo por archivo. Las DevTools del navegador tienen tres
pestañas que resuelven la mayoría de los problemas: *Elements* para ver el
HTML y el CSS que realmente se aplicó, *Console* para los errores y los
`console.log`, y *Network* para ver cada petición, su estado y su respuesta.
En este curso, el resultado de la Parte 1 se mira en *Console*, y en la
Parte 3 *Network* es donde se comprueba que la clave de la API no viaja al
navegador.

**La forma Angular de cada bloque.** En este nivel Angular cambia poco: las
piezas son las mismas y el framework decide cómo se escriben.

- **HTML.** Las plantillas son HTML y las etiquetas semánticas, los `label` y
  los atributos ARIA van igual que en una página sin framework; Angular sólo
  agrega los bloques `@if` y `@for` y los enlaces `[propiedad]` y `(evento)`.
  Un formulario accesible se arma con `<label for>` más `formControlName` en el
  mismo `<input>`.
- **CSS.** Cada componente lleva sus estilos aislados (*view encapsulation*),
  así que una clase definida en uno no afecta a los demás. Las clases y estilos
  dinámicos van con `[class.activa]="estaActiva()"` y `[style.width.px]`, no
  con `ngClass` ni `ngStyle`. Flexbox, grid y `@media` se escriben igual; en
  este curso, con las clases de Tailwind.
- **JavaScript.** Se escribe TypeScript, y el DOM no se toca a mano: en vez de
  `querySelector` y `addEventListener` está la plantilla, con
  `(click)="guardar()"` y `viewChild()` cuando hace falta el elemento real. Los
  métodos de array se usan tal cual dentro de `computed()`. Las promesas siguen
  existiendo, pero las peticiones HTTP llegan como Observables de `HttpClient`
  o como señales de `rxResource`, como compara el
  [Módulo G7 de la Parte 3 (GIFs App)](03-gifs-app#módulo-g7-pedir-datos-a-una-api-fetch-axios-y-httpclient).
- **Herramientas.** Git y npm se usan igual. Angular suma su CLI (`ng new`,
  `ng serve`, `ng build`, `ng generate`) y la extensión Angular DevTools del
  navegador, que muestra el árbol de componentes, las señales de cada uno y el
  tiempo de cada detección de cambios.

### Mid-level: la profundidad

**En el nivel intermedio ya no se pregunta qué es cada cosa, sino cómo
funciona por dentro, porque eso es lo que permite depurar lo que no es
evidente.** Los mismos cuatro temas del nivel anterior vuelven, pero ahora
se pide explicar el mecanismo.

**JavaScript: bucle de eventos, cola de microtareas, herencia por prototipos,
`WeakMap`, generadores y `Proxy`.** JavaScript ejecuta una sola cosa a la vez,
y el bucle de eventos (*event loop*) es el mecanismo que decide qué sigue
cuando la pila queda vacía. Las promesas resueltas van a la cola de
microtareas (*microtask queue*), que se vacía entera antes de atender un
`setTimeout`; por eso un `then` siempre se ejecuta antes que un `setTimeout`
de cero milisegundos. La herencia por prototipos (*prototypal inheritance*)
es lo que hay debajo de `class`: cada objeto apunta a otro del que toma lo
que no tiene. `WeakMap` guarda datos asociados a un objeto sin impedir que
el recolector de basura lo libere, lo que sirve para cachés y datos privados.
Los generadores (`function*`) producen valores de a uno con `yield` y son la
base de muchos iteradores. `Proxy` intercepta lo que se hace con un objeto
(leer, escribir, borrar) y es lo que usan por dentro varias bibliotecas de
reactividad. En Angular, el bucle de eventos explica por qué Zone.js podía
detectar cambios después de cada tarea asíncrona y por qué las señales
(*signals*) ya no lo necesitan; la pregunta del
[nivel 3](#nivel-3-avanzado) sobre Zone.js lo desarrolla.

**CSS: algoritmos de maquetación, animaciones y propiedades personalizadas.**
Flexbox y grid dejan de ser recetas y pasan a ser algoritmos que puedes
predecir: cómo reparte el espacio sobrante `flex-grow`, qué hace `minmax()`
en una columna de grid, por qué un elemento con `min-width: auto` no se
encoge. Las animaciones con `transition` y `@keyframes` se piden con
criterio: animar `transform` y `opacity` no obliga al navegador a recalcular
la posición de todo lo demás, animar `width` o `top` sí. Las propiedades
personalizadas (*custom properties*, las variables `--color-primario`) se
heredan por el árbol y se cambian en tiempo de ejecución, lo que hace
posibles los temas de daisyUI que usan las partes 4 a 9. El
[Módulo T3 de la Parte 9 (Teslo Shop)](09-teslo-shop#módulo-t3-fuentes-y-animación-propias-en-tailwind)
define una animación propia con estas piezas.

**Navegador: la tubería de renderizado y las API de observación.** Entre el
HTML que llega y los píxeles que se ven hay una tubería (*rendering
pipeline*) con pasos fijos: el navegador construye el DOM con el HTML, el
CSSOM con el CSS, calcula la posición y el tamaño de cada caja (*layout*) y
pinta (*paint*). Saber esto explica por qué leer `offsetHeight` después de
cambiar un estilo obliga a recalcular el *layout* y por qué animar una
propiedad de pintura es más barato que una de posición. Las API de
observación evitan preguntar en bucle: `IntersectionObserver` avisa cuando un
elemento entra en pantalla (la base de la carga perezosa de imágenes y del
bloque `@defer (on viewport)` de Angular) y `ResizeObserver` avisa cuando un
elemento cambia de tamaño, sin escuchar el `resize` de toda la ventana.

**Arquitectura: patrones de componentes, manejo de estado y obtención de datos
con REST o GraphQL.** Aquí empieza lo que un framework ordena. Los patrones de
componentes separan los que presentan (reciben datos y emiten eventos) de los
que coordinan (llaman a servicios y guardan estado); en Angular son `input()`
y `output()` contra `inject()` de un servicio. El manejo de estado responde a
dónde vive cada dato: local en una señal del componente, compartido en un
servicio, o derivado con `computed()`. Obtener datos es elegir entre REST (un
recurso por URL, lo que usan todas las partes de este curso) y GraphQL (una
consulta que pide exactamente los campos que necesita). El
[Módulo C16 de la Parte 4 (Country App)](04-country-app#módulo-c16-un-caché-en-el-servicio-con-map)
muestra un caché en el servicio, que es manejo de estado aplicado a la
obtención de datos.

**La forma Angular de cada bloque.** Aquí Angular ya tiene una respuesta propia para
casi todo.

- **JavaScript.** El bucle de eventos es la base de la detección de cambios.
  Con Zone.js, Angular parcheaba `setTimeout`, las promesas y los eventos para
  revisar la pantalla después de cada tarea; con señales (*signals*), cada
  componente sabe qué leyó y se actualiza sólo cuando eso cambia, y por eso los
  proyectos de este curso nacen sin Zone.js (*zoneless*). Una señal no usa
  `Proxy`: es una función que anota quién la lee. La herencia por prototipos
  aparece en los componentes que extienden una clase base; `WeakMap`,
  generadores y `Proxy` no tienen equivalente en Angular, se usan como en
  cualquier JavaScript.
- **CSS.** Las animaciones de entrada y salida van con `animate.enter` y
  `animate.leave`, que aplican una clase con su `@keyframes` cuando un
  elemento aparece o desaparece. La animación `fade-in` del
  [Módulo T3 de la Parte 9 (Teslo Shop)](09-teslo-shop#módulo-t3-fuentes-y-animación-propias-en-tailwind)
  es un `@keyframes` definido en Tailwind que se aplica como clase, y serviría
  igual como valor de `animate.enter`. Los algoritmos de maquetación y las propiedades personalizadas son CSS puro;
  los temas de daisyUI que usa el curso son propiedades personalizadas.
- **Navegador.** `@defer (on viewport)` usa `IntersectionObserver` para cargar
  un bloque cuando entra en pantalla; `NgOptimizedImage` fija el `loading` y la
  prioridad de cada imagen; y `afterNextRender` es el lugar para medir o tocar
  el DOM una vez pintado, que es lo que pide una biblioteca como Mapbox en la
  Parte 8. `ResizeObserver` no tiene envoltorio: se usa directo, dentro de
  `afterNextRender` o en una directiva.
- **Arquitectura.** Es el bloque donde Angular más decide: componentes
  standalone que reciben con `input()` y avisan con `output()`, servicios con
  `inject()` y `providedIn: 'root'`, estado local en señales y derivado con
  `computed()`, y datos de REST con `HttpClient` o `rxResource`, cuya anatomía
  explica el
  [Módulo C19 de la Parte 4 (Country App)](04-country-app#módulo-c19-anatomía-de-un-rxresource).
  GraphQL no viene incluido: se usa con una biblioteca aparte, como Apollo
  Angular.

### Senior: pensar en sistemas

**Una persona senior responde por el sistema entero, no por la pantalla que
tiene delante, y por eso sus temas son los que cruzan toda la aplicación.**
Rendimiento, accesibilidad, arquitectura y pruebas no se agregan al final:
se diseñan.

**Rendimiento: Core Web Vitals, división del código, carga perezosa y
estrategias de caché.** Las Core Web Vitals son las tres medidas que Google
usa para decir si una página se siente rápida: LCP (cuánto tarda en verse lo
principal), INP (cuánto tarda en responder a una interacción) y CLS (cuánto
salta el contenido mientras carga). La división del código (*code splitting*)
y la carga perezosa (*lazy loading*) reducen lo que se descarga al entrar:
en Angular, una ruta con `loadComponent` sólo baja su código cuando se
visita, como enseña el
[Módulo G2 de la Parte 3 (GIFs App)](03-gifs-app#módulo-g2-rutas-con-carga-perezosa).
Las estrategias de caché deciden qué se guarda y por cuánto tiempo, en el
navegador (cabeceras HTTP, `localStorage`), en memoria (un `Map` en el
servicio) o en un *service worker*. Las preguntas del
[nivel 3](#nivel-3-avanzado) sobre el tamaño del bundle y el rendimiento son
la versión Angular de este bloque.

**Accesibilidad: cumplimiento de WCAG 2.2, manejo del foco y pruebas con
lector de pantalla.** WCAG (*Web Content Accessibility Guidelines*) es la
norma que fija qué tiene que cumplir una página; la versión 2.2 agrega, entre
otras cosas, que el foco sea siempre visible y que los objetivos táctiles
tengan un tamaño mínimo. El manejo del foco es lo que separa un modal
accesible de uno que no lo es: al abrirse, el foco entra; mientras está
abierto, no sale; al cerrarse, vuelve al botón que lo abrió. Probar con un
lector de pantalla (NVDA en Windows, VoiceOver en macOS) es lo único que
confirma que el orden de lectura y los anuncios tienen sentido, porque las
auditorías automáticas como AXE sólo detectan una parte de los problemas.

**Arquitectura: sistemas de diseño, monorepos, federación de módulos y
microfrontends.** Un sistema de diseño es un conjunto de componentes, colores
y espaciados compartidos por varias aplicaciones, con su propia versión y su
propia documentación. Un monorepo guarda varias aplicaciones y bibliotecas en
un solo repositorio para que compartan código sin publicarlo; este
repositorio es un caso mínimo, con un proyecto por carpeta numerada y sin
código compartido entre ellos. La federación de módulos (*module federation*)
permite que una aplicación cargue en tiempo de ejecución un componente que
compiló otra, y es la técnica habitual para los microfrontends: dividir una
aplicación grande en partes que distintos equipos despliegan por separado.
La pregunta del [nivel 4](#nivel-4-experto) sobre microfrontends discute
cuándo conviene y cuándo es más costo que beneficio.

**Pruebas: unitarias, de integración, de extremo a extremo, de regresión
visual y una infraestructura que escale.** Cada tipo de prueba responde a una
pregunta distinta. La unitaria pregunta si una función o un componente aislado
hace lo suyo; la de integración, si varias piezas juntas lo hacen; la de
extremo a extremo (*end-to-end*, E2E), si un usuario real puede completar el
flujo en un navegador; la de regresión visual, si la pantalla sigue viéndose
igual que ayer, comparando capturas. Lo senior no es escribir cada prueba,
sino diseñar la pirámide (muchas unitarias, menos de integración, pocas E2E)
y la infraestructura que las corre en cada *pull request* sin que tarden
media hora. Los proyectos de este curso nacen con Vitest configurado por
`ng new`; la pregunta del [nivel 4](#nivel-4-experto) sobre pruebas con
dependencias asíncronas cubre la parte difícil.

**La forma Angular de cada bloque.** Angular trae herramientas para los cuatro
bloques, aunque en pruebas y arquitectura se apoya en el ecosistema.

- **Rendimiento.** La división del código va en las rutas (`loadComponent` y
  `loadChildren`) y dentro de una página con `@defer`; `NgOptimizedImage`
  mejora el LCP; la detección `OnPush` o sin zonas mejora el INP; y los
  presupuestos de tamaño del bundle en `angular.json` hacen fallar el build
  cuando se pasan, que es la razón por la que la Parte 8 carga Mapbox con
  `loadComponent`. La caché en el navegador se agrega con
  `@angular/service-worker` (`ng add @angular/pwa`), que genera el *service
  worker* a partir de `ngsw-config.json`.
- **Accesibilidad.** El paquete `@angular/cdk/a11y` cubre lo que el HTML solo
  no resuelve: `cdkTrapFocus` encierra el foco en un modal, `FocusMonitor`
  distingue el foco de teclado del de ratón y `LiveAnnouncer` habla por el
  lector de pantalla. El título de cada ruta, que el lector anuncia al navegar,
  se centraliza con `TitleStrategy`, como hace el
  [Módulo MP4 de la Parte 8 (Maps App)](08-maps-app#módulo-mp4-el-título-de-la-página-con-titlestrategy).
  Las pruebas con lector de pantalla no las hace ninguna herramienta: se hacen
  a mano.
- **Arquitectura.** Un *workspace* de Angular CLI guarda varias aplicaciones
  y bibliotecas (`ng generate library`), y Nx lo extiende para monorepos
  grandes. Un sistema de diseño se construye sobre Angular Material y el CDK,
  o sobre componentes propios publicados como biblioteca. Los microfrontends
  van con federación de módulos (`@angular-architects/native-federation`) o
  con Angular Elements, que empaqueta un componente como elemento HTML
  estándar.
- **Pruebas.** Los proyectos nuevos corren Vitest con `ng test`; `TestBed`
  monta un componente con sus dependencias reemplazadas, y los *harnesses*
  del CDK permiten probar un componente por lo que hace, no por su HTML. Las
  pruebas de extremo a extremo y de regresión visual van con una herramienta
  aparte, como Playwright.

### Staff: dominar la plataforma

**En el nivel más alto se pide entender la plataforma hasta el fondo: el motor
que ejecuta el JavaScript, la red que trae los archivos y las herramientas que
los construyen, y además hacer que el equipo entero trabaje mejor.** Son los
temas que casi nunca aparecen en el código del día a día y que explican los
problemas que nadie más sabe resolver.

**Internos del motor: niveles de V8, clases ocultas, recolección de basura y
desoptimización.** V8, el motor de Chrome y Node, no ejecuta el código de una
sola manera. Empieza interpretándolo y, cuando una función se repite mucho,
la compila a código de máquina con suposiciones sobre sus tipos (son los
niveles, *tiers*, del motor). Las clases ocultas (*hidden classes*) son la
forma en que V8 agrupa objetos con la misma forma para acceder rápido a sus
propiedades; crear objetos con las propiedades siempre en el mismo orden
mantiene esa forma. La recolección de basura (*garbage collection*) libera
los objetos que ya nadie referencia, y entender cuándo corre explica las
pausas en una animación. La desoptimización (*deoptimization*) ocurre cuando
una suposición falla, por ejemplo cuando una función que siempre recibía
números recibe un texto, y el motor vuelve al código lento. Nada de esto se
ve en Angular, pero es lo que hay detrás de una lista de diez mil filas que
de pronto se vuelve lenta.

**Redes: HTTP/2, HTTP/3, el apretón de manos de TLS, CDN, service workers y
caché.** HTTP/2 permite varias peticiones a la vez por una sola conexión, lo
que hizo innecesario juntar todos los archivos en uno; HTTP/3 cambia la base
(QUIC sobre UDP) para que una conexión móvil con pérdidas no bloquee todo.
El apretón de manos de TLS (*TLS handshake*) es el intercambio con el que el
navegador y el servidor acuerdan cómo cifrar; cada uno cuesta tiempo, y por
eso importa reutilizar conexiones. Una CDN (*Content Delivery Network*)
guarda copias de los archivos cerca de cada usuario. En este curso, cada
aplicación se sirve detrás de Cloudflare, que hace de CDN y de capa de
seguridad delante del servidor; el
[Módulo P3 de la página de CI/CD](ci-cd-y-despliegue#módulo-p3-cómo-se-configura-todo-en-coolify)
muestra la configuración. Un *service worker* es un script que se queda
entre la página y la red, y permite responder desde una caché propia incluso
sin conexión; la caché HTTP, con cabeceras como `Cache-Control`, decide qué
puede guardar el navegador sin volver a preguntar.

**Temas transversales: herramientas de construcción, seguridad e
internacionalización.** Las herramientas de construcción (*build tooling*)
transforman el código antes de servirlo. A este nivel se pide entender cómo:
el código se convierte en un árbol de sintaxis (*AST*, *Abstract Syntax
Tree*), los plugins lo recorren y lo cambian, y de ahí sale el bundle. Es lo
que hace el compilador de Angular con las plantillas y lo que hace Vite con
los módulos. La seguridad tiene tres siglas que hay que poder explicar: XSS
(*cross-site scripting*) es colar un script en la página a través de datos
que no se limpiaron, y Angular lo evita escapando todo lo que interpola;
CSP (*Content Security Policy*) es una cabecera que dice de dónde se puede
cargar código, y es la razón por la que la Parte 8 importa Mapbox desde una
compilación compatible con CSP; CORS (*Cross-Origin Resource Sharing*) es
la regla por la que el navegador bloquea una petición a otro dominio salvo
que ese dominio la permita, y es uno de los motivos de los proxies del
[Módulo P5 de la página de CI/CD](ci-cd-y-despliegue#módulo-p5-proteger-las-claves-env-variables-y-proxy).
La internacionalización (*i18n*) se diseña desde el principio: dónde viven
los textos, cómo se cargan los datos de cada idioma y cómo se formatean
fechas y monedas; la [Parte 5 (Pipes App)](05-pipes-app) registra el idioma
`es-AR` y muestra cómo cambian los pipes con él.

**Liderazgo: liderazgo técnico, diseño de API, cultura y mentoría.** El último
bloque no es código. El liderazgo técnico es decidir, y explicar, qué se
construye y cómo, cuando hay varias opciones razonables. El diseño de API es
pensar en quien va a usar lo que haces, sea un componente compartido, una
biblioteca o un servicio HTTP: nombres claros, pocos parámetros, errores
predecibles. La cultura son las prácticas que el equipo mantiene sin que
nadie lo vigile: revisiones de código útiles, pruebas que se escriben,
documentación que se lee. Y la mentoría es lo que convierte a un junior en
un mid-level más rápido de lo que esta página sola puede hacerlo. Un
*staff engineer* se mide por cuánto mejora el trabajo de los demás, no sólo
por el suyo.

**La forma Angular de cada bloque.** De este nivel, Angular sólo toca una parte, y
conviene saber cuál.

- **Internos del motor.** No aplica: Angular no se ocupa de V8. Su única
  decisión al respecto es de diseño: el compilador (Ivy) convierte cada
  plantilla en instrucciones simples que crean y actualizan nodos del DOM, y
  las señales son funciones normales, lo que deja a V8 optimizarlas sin
  trucos.
- **Redes.** El protocolo y la CDN no los decide el framework, sino el
  servidor (en este curso, Nginx y Cloudflare). Angular aporta
  `provideHttpClient(withFetch())` para usar `fetch`, `TransferState` para no
  repetir en el navegador una petición que ya hizo el renderizado en servidor,
  y las estrategias `freshness` y `performance` de `ngsw-config.json` para la
  caché del *service worker*.
- **Temas transversales.** Es donde más aporta. Las herramientas de
  construcción son `@angular/build` (esbuild y Vite por debajo) y los
  *schematics*, que recorren y modifican el código del proyecto como un AST y
  son lo que ejecuta `ng generate` y `ng update`. En seguridad, Angular escapa
  todo lo que interpola, así que el XSS exige saltarse la protección a
  propósito con `bypassSecurityTrustHtml`; para CSP ofrece el atributo
  `ngCspNonce`, que pasa el *nonce* a los estilos que inyecta; y CORS lo
  resuelve el proxy de desarrollo (`proxy.conf`) y el servidor en producción,
  como en los proxies de este curso. La internacionalización va con
  `@angular/localize`: textos marcados con `i18n` en la plantilla y con
  `$localize` en el código, una compilación por idioma y los datos de cada
  *locale* registrados con `registerLocaleData`, que es lo que hace la Parte 5
  con `es-AR`.
- **Liderazgo.** No aplica: ningún framework lo resuelve. Angular lo facilita
  con una guía de estilo oficial, una versión mayor cada seis meses y
  migraciones automáticas en `ng update`, que permiten que un equipo adopte
  los cambios sin reescribir a mano.

## Nivel 1: Principiante

**En este nivel se pregunta qué es cada pieza, y la respuesta buena la nombra
y dice para qué sirve.** Componentes, decoradores, enlace de datos, entradas,
los bloques `@if` y `@for`, rutas y los dos tipos de formulario.

### Componentes y plantillas

#### ¿Qué es un componente de Angular?

**Respuesta:**

Un componente es una pieza de la interfaz que combina una clase TypeScript, una plantilla y, cuando hacen falta, estilos. La clase guarda los datos y el comportamiento. La plantilla describe qué se muestra y cómo se responde a las acciones del usuario. Por ejemplo, una tarjeta de producto recibe un producto y muestra su nombre, su precio y un botón para agregarlo al carrito.

```ts
@Component({
  selector: 'app-product-card',
  template: `
    <h3>{{ product().name }}</h3>
    <p>{{ product().price | currency }}</p>
    <button (click)="added.emit(product())">Add to cart</button>
  `,
  imports: [CurrencyPipe],
})
export class ProductCard {
  readonly product = input.required<Product>();
  readonly added = output<Product>();
}
```

#### ¿Cómo funcionan por dentro decoradores como `@Component`?

**Respuesta:**

`@Component` le indica a Angular que una clase representa un componente y le aporta metadatos como el selector, la plantilla y sus dependencias de plantilla. Con la compilación AOT, Angular analiza esos metadatos durante el build y convierte la plantilla en instrucciones que el runtime usa para crear y actualizar la vista. Por ejemplo, el selector `app-product-card` permite referirse al componente mediante `<app-product-card />` en otra plantilla que lo haya importado. [Compilación AOT en Angular](https://angular.dev/tools/cli/aot-compiler)

```ts
// What you write: metadata attached to the class
@Component({ selector: 'app-hello', template: '<h1>Hello {{ name }}</h1>' })
export class Hello {
  name = 'Ana';
}

// Simplified idea of what the AOT compiler generates at build time
class Hello {
  static ɵcmp = defineComponent({
    selectors: [['app-hello']],
    template: (flags, ctx) => {
      if (flags & Create) { /* create <h1> and its text node */ }
      if (flags & Update) { /* write ctx.name into the text node */ }
    },
  });
}
```

#### ¿Para qué sirve el decorador `@NgModule`?

**Respuesta:**

`@NgModule` agrupa piezas de Angular en aplicaciones y bibliotecas que usan módulos. `declarations` reúne componentes, directivas y pipes declarables del módulo. `imports` incorpora dependencias, `exports` indica qué piezas se ofrecen a quienes lo importan y `providers` registra dependencias inyectables. Por ejemplo, un módulo puede exportar su componente de tarjeta para que otro módulo lo use. En una aplicación standalone, el componente declara sus dependencias de plantilla en sus propios `imports`. [Guía de NgModules](https://angular.dev/guide/ngmodules/overview)

```ts
// With modules
@NgModule({
  declarations: [ProductCardComponent],
  imports: [CommonModule],
  exports: [ProductCardComponent],
})
export class ProductsModule {}

// Standalone: the component lists its own template dependencies
@Component({
  selector: 'app-product-card',
  imports: [CurrencyPipe, RouterLink],
  template: `...`,
})
export class ProductCard {}
```

#### ¿Cómo funciona el enlace de datos en Angular?

**Respuesta:**

El enlace de datos conecta la clase con la plantilla. La interpolación `{{ name }}` muestra texto y `[disabled]="isSaving"` asigna un valor a una propiedad del elemento. El enlace de eventos `(click)="save()"` llama a un método cuando ocurre el evento. El enlace bidireccional, como `[(ngModel)]="name"` con `FormsModule`, combina ambas direcciones para que el campo muestre el valor y las ediciones actualicen la propiedad.

```html
<h2>{{ title }}</h2>                          <!-- class → view, text -->
<button [disabled]="isSaving">Save</button>   <!-- class → view, property -->
<button (click)="save()">Save</button>        <!-- view → class, event -->
<input [(ngModel)]="name" />                  <!-- both directions -->

<!-- [(ngModel)] is shorthand for: -->
<input [ngModel]="name" (ngModelChange)="name = $event" />
```

#### ¿Cómo pasas datos de un componente padre a uno hijo?

**Respuesta:**

El hijo declara una entrada y el padre le asigna un valor con un enlace de propiedad. Por ejemplo, el hijo declara `product = input.required<Product>()` y el padre escribe `<app-product-card [product]="selectedProduct" />`. En la plantilla del hijo, `{{ product().name }}` muestra el nombre. Si el hijo necesita avisar que seleccionaron el producto, puede emitir un evento con una salida declarada mediante `output()`.

```ts
// Child
@Component({
  selector: 'app-product-card',
  template: `
    <h3>{{ product().name }}</h3>
    <button (click)="selected.emit(product().id)">Choose</button>
  `,
})
export class ProductCard {
  readonly product = input.required<Product>();
  readonly selected = output<number>();
}
```

```html
<!-- Parent template -->
<app-product-card [product]="selectedProduct" (selected)="onSelect($event)" />
```

#### ¿Para qué sirven `*ngIf` y `*ngFor`?

**Respuesta:**

`*ngIf` crea o retira una vista según una condición. `*ngFor` repite una vista para cada elemento de una colección. En versiones que incluyen estas directivas, puedes encontrar `*ngIf="isLoggedIn"` para mostrar el menú de una sesión iniciada y `*ngFor="let product of products"` para pintar un catálogo. En Angular moderno se usan los bloques `@if` y `@for`. Con `track product.id` en el bucle, Angular puede reutilizar los elementos correspondientes aunque la lista se recargue. [Control de flujo en plantillas](https://angular.dev/guide/templates/control-flow)

```html
<!-- Legacy directives (need NgIf and NgFor, or CommonModule) -->
<nav *ngIf="isLoggedIn">…</nav>
<li *ngFor="let product of products; trackBy: trackById">{{ product.name }}</li>

<!-- Built-in control flow -->
@if (isLoggedIn) {
  <nav>…</nav>
}
@for (product of products; track product.id) {
  <li>{{ product.name }}</li>
} @empty {
  <li>No products yet</li>
}
```

### Rutas y formularios

#### ¿Cómo defines una ruta en Angular?

**Respuesta:**

Una ruta vincula un segmento de la URL con el componente que se debe mostrar. En una aplicación standalone, puedes registrar `provideRouter([{ path: 'products', component: ProductsPage }])` en los proveedores de la aplicación. Al abrir `/products`, el router muestra `ProductsPage` en el `<router-outlet />` correspondiente. Para un detalle con identificador, puedes usar `path: 'products/:id'`.

```ts
// app.routes.ts
export const routes: Routes = [
  { path: 'products', component: ProductsPage },
  { path: 'products/:id', component: ProductDetailPage },
  { path: '', redirectTo: 'products', pathMatch: 'full' },
  { path: '**', component: NotFoundPage },   // keep the wildcard last
];

// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes, withComponentInputBinding())],
};

// With withComponentInputBinding(), :id arrives as an input
export class ProductDetailPage {
  readonly id = input.required<string>();
}
```

#### ¿Cuál es la diferencia entre los formularios dirigidos por plantilla y los reactivos?

**Respuesta:**

En un formulario dirigido por plantilla, declaras los campos y sus reglas principalmente en el HTML con directivas como `ngModel` y `required`. En uno reactivo, creas controles y grupos en TypeScript con `FormControl` o `FormGroup`, y los conectas a la plantilla. Un campo sencillo de búsqueda puede resolverse con `ngModel`. Si un formulario agrega campos según las respuestas del usuario o valida relaciones entre varios campos, el modelo reactivo facilita escribir y probar esas reglas.

```html
<!-- Template-driven: the model lives in the HTML -->
<input name="search" [(ngModel)]="search" required minlength="2" />
```

```ts
// Reactive: the model lives in TypeScript
export class SignUp {
  private readonly fb = inject(NonNullableFormBuilder);

  readonly form = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });
}
```

```html
<form [formGroup]="form">
  <input formControlName="email" />
  <input type="password" formControlName="password" />
</form>
```

## Nivel 2: Intermedio

**Aquí ya no alcanza con saber qué es cada cosa: se pregunta cuándo usarla y
cuándo no.** Ciclo de vida, inyección de dependencias, servicios, pipes y
directivas, validación, carga diferida, guards, interceptores, y Promise frente
a Observable.

### Ciclo de vida y dependencias

#### ¿Cómo es el ciclo de vida de una aplicación Angular?

**Respuesta:**

Angular arranca la aplicación, configura sus proveedores y crea el componente raíz. Desde allí crea y actualiza las vistas según las condiciones de las plantillas y la navegación. Cada componente tiene su propio ciclo de vida. Si hay entradas enlazadas que cambian al crearlo, `ngOnChanges` se ejecuta antes de `ngOnInit`. `ngAfterViewInit` ocurre cuando se ha inicializado su vista y `ngOnDestroy` cuando Angular destruye la instancia. Por ejemplo, al salir de una ruta se suele destruir su componente, salvo que una estrategia de reutilización lo conserve.

```ts
// main.ts: the application starts here
bootstrapApplication(App, appConfig);

// Each component has its own lifecycle
export class OrderDetail implements OnChanges, OnInit, AfterViewInit, OnDestroy {
  readonly orderId = input.required<number>();

  ngOnChanges(changes: SimpleChanges) { console.log('input changed', changes); }
  ngOnInit() { console.log('first inputs are ready'); }
  ngAfterViewInit() { console.log('view and children are rendered'); }
  ngOnDestroy() { console.log('clean up before the instance goes away'); }
}
```

#### ¿Por qué es importante la inyección de dependencias en Angular?

**Respuesta:**

La inyección de dependencias permite que una clase pida lo que necesita y que Angular resuelva qué instancia entregarle. Un componente puede declarar `private readonly products = inject(ProductsService)`. El inyector localiza un proveedor de ese servicio y crea o reutiliza la instancia del alcance correspondiente. En una prueba puedes sustituir el proveedor por un doble que devuelva datos controlados.

```ts
@Injectable({ providedIn: 'root' })
export class ProductsService {
  private readonly http = inject(HttpClient);
  getAll() {
    return this.http.get<Product[]>('/api/products');
  }
}

export class ProductsPage {
  private readonly products = inject(ProductsService);
}

// In a test, the same component receives a fake
TestBed.configureTestingModule({
  providers: [{ provide: ProductsService, useValue: { getAll: () => of([]) } }],
});
```

#### ¿Cuándo conviene usar un servicio y cuándo un componente?

**Respuesta:**

Un componente se ocupa de mostrar una vista y responder a las acciones de esa vista. Un servicio es un buen lugar para lógica sin interfaz propia, como consultar una API, compartir estado o coordinar operaciones de un dominio. Por ejemplo, la pantalla de pedidos decide cómo presentar un error y `OrdersService` centraliza la consulta de pedidos que también utiliza el panel de cuenta.

```ts
// Service: no view, reusable by any screen
@Injectable({ providedIn: 'root' })
export class OrdersService {
  private readonly http = inject(HttpClient);
  getRecent() {
    return this.http.get<Order[]>('/api/orders?limit=10');
  }
}

// Component: decides how to show the data and the error
@Component({
  selector: 'app-orders-page',
  template: `
    @if (orders.error()) {
      <p>Could not load your orders.</p>
    } @else {
      @for (order of orders.value(); track order.id) {
        <app-order-row [order]="order" />
      }
    }
  `,
})
export class OrdersPage {
  private readonly service = inject(OrdersService);
  readonly orders = rxResource({ stream: () => this.service.getRecent() });
}
```

#### ¿Cómo compartes datos entre componentes que no tienen una relación directa?

**Respuesta:**

Ambos componentes pueden inyectar un servicio compartido que expone el estado mediante una señal de solo lectura o un Observable. Una lista y una barra lateral, por ejemplo, pueden leer el producto seleccionado y llamar a métodos del servicio para cambiarlo. Registra el servicio en el ancestro común más cercano o en la raíz si varios dominios comparten el dato. Si cada componente lo declara en sus propios `providers`, cada uno recibe una instancia independiente.

```ts
@Injectable({ providedIn: 'root' })
export class SelectionStore {
  private readonly _selected = signal<Product | null>(null);
  readonly selected = this._selected.asReadonly();

  select(product: Product) {
    this._selected.set(product);
  }
}

// Product list
export class ProductList {
  private readonly store = inject(SelectionStore);
  choose(product: Product) {
    this.store.select(product);
  }
}

// Sidebar: {{ selected()?.name }} updates by itself
export class Sidebar {
  readonly selected = inject(SelectionStore).selected;
}
```

### Plantillas y validación

#### ¿Qué diferencia hay entre un pipe y una directiva?

**Respuesta:**

Un pipe transforma un valor para usar el resultado en una expresión de plantilla, como `{{ total | currency }}`. Una directiva se aplica a un elemento o una plantilla y modifica su comportamiento o la forma en que se crean sus vistas. Por ejemplo, una directiva `appHighlight` puede resaltar un campo que recibe el foco, mientras un pipe puede formatear la fecha que aparece a su lado.

```ts
// Pipe: value in, value out
@Pipe({ name: 'initials' })
export class InitialsPipe implements PipeTransform {
  transform(fullName: string): string {
    return fullName.split(' ').map(word => word[0]).join('');
  }
}
// {{ 'Ana Pérez' | initials }} → "AP"

// Directive: changes the element where it is placed
@Directive({
  selector: '[appHighlight]',
  host: {
    '(focus)': 'active.set(true)',
    '(blur)': 'active.set(false)',
    '[class.highlighted]': 'active()',
  },
})
export class Highlight {
  readonly active = signal(false);
}
// <input appHighlight />
```

#### ¿Cómo organizas la validación de formularios de manera eficiente?

**Respuesta:**

Coloca cada regla en el nivel al que pertenece. Usa validadores de campo para condiciones como el formato del correo y un validador de grupo para comprobar que dos contraseñas coincidan. Muestra los errores tras tocar el campo o intentar enviar el formulario. Para comprobar en el servidor si un correo está disponible, un validador asíncrono con `updateOn: 'blur'` reduce las consultas mientras se escribe. Durante ese chequeo el control puede estar en estado `pending`. El servidor debe validar también los datos al recibir el envío.

```ts
const passwordsMatch: ValidatorFn = group => {
  const { password, confirm } = group.value;
  return password === confirm ? null : { passwordsMismatch: true };
};

export class SignUp {
  private readonly fb = inject(NonNullableFormBuilder);
  private readonly users = inject(UsersService);

  readonly form = this.fb.group(
    {
      email: this.fb.control('', {
        validators: [Validators.required, Validators.email],
        asyncValidators: [control => this.users.checkEmailTaken(control.value)],
        updateOn: 'blur',   // ask the server once, when the field loses focus
      }),
      password: ['', [Validators.required, Validators.minLength(8)]],
      confirm: [''],
    },
    { validators: passwordsMatch },
  );
}
```

```html
@if (form.controls.email.touched && form.controls.email.hasError('email')) {
  <small>Enter a valid email address.</small>
}
@if (form.hasError('passwordsMismatch')) {
  <small>Passwords do not match.</small>
}
```

### Navegación y HTTP

#### ¿Cómo maneja el router la carga diferida?

**Respuesta:**

El router puede resolver un `import()` dinámico al necesitar una ruta. Usa `loadComponent` para traer un componente standalone y `loadChildren` para traer rutas hijas o un módulo de rutas. Por ejemplo, una pantalla de administración puede quedar en un chunk separado del JavaScript inicial. Si configuras precarga, el router puede descargar ciertas rutas en segundo plano después de la navegación inicial.

```ts
export const routes: Routes = [
  { path: '', component: HomePage },
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.routes').then(m => m.ADMIN_ROUTES),
  },
  {
    path: 'about',
    loadComponent: () => import('./about/about-page').then(m => m.AboutPage),
  },
];

// Optional: download lazy routes in the background after the first navigation
provideRouter(routes, withPreloading(PreloadAllModules));
```

#### ¿Qué son los guards y para qué se usan?

**Respuesta:**

Son funciones que participan en las decisiones de navegación. Un `CanActivateFn` puede dejar entrar a una pantalla o devolver un `UrlTree` para redirigir al inicio de sesión. `CanDeactivateFn` puede pedir confirmación al salir de un formulario con cambios. Si `CanMatchFn` devuelve `false`, el router puede intentar otra ruta compatible. La autorización de datos y operaciones se aplica también en el servidor. [Guía de guards](https://angular.dev/guide/routing/route-guards)

```ts
export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isLoggedIn() ? true : router.createUrlTree(['/login']);
};

export const unsavedChangesGuard: CanDeactivateFn<EditProductPage> = page =>
  !page.form.dirty || confirm('Discard your changes?');

export const routes: Routes = [
  {
    path: 'products/:id/edit',
    component: EditProductPage,
    canActivate: [authGuard],
    canDeactivate: [unsavedChangesGuard],
  },
];
```

#### ¿Cómo usas interceptores en peticiones HTTP?

**Respuesta:**

Un interceptor añade comportamiento común a las peticiones que pasan por `HttpClient`. Registra interceptores funcionales con `provideHttpClient(withInterceptors([authInterceptor]))`. Según el orden configurado, cada interceptor recibe la petición y llama a `next`. Para agregar un encabezado de autorización a las peticiones de tu API, usa `request.clone({ setHeaders: { Authorization: token } })` con el valor de encabezado ya formado. También puedes observar las respuestas o sus errores antes de devolver el flujo. [Guía de interceptores](https://angular.dev/guide/http/interceptors)

```ts
export const authInterceptor: HttpInterceptorFn = (request, next) => {
  const auth = inject(AuthService);
  const router = inject(Router);   // inject here, never inside the callback

  const authorized = auth.isLoggedIn() && request.url.startsWith('/api')
    ? request.clone({ setHeaders: { Authorization: auth.authorizationHeader() } })
    : request;

  return next(authorized).pipe(
    catchError((error: HttpErrorResponse) => {
      if (error.status === 401) router.navigate(['/login']);
      return throwError(() => error);
    }),
  );
};

// app.config.ts
provideHttpClient(withInterceptors([authInterceptor]));
```

#### ¿En qué se diferencian una Promise y un Observable?

**Respuesta:**

Una Promise se resuelve o se rechaza una sola vez. El trabajo asociado, como una llamada a `fetch()`, normalmente empieza al iniciarlo. Un Observable puede emitir cero, uno o varios valores y después completar, fallar o seguir abierto. Un Observable frío, como el que devuelve `HttpClient.get()`, inicia su trabajo con cada suscripción. Cancelar esa suscripción puede abortar la petición pendiente. Para cancelar un `fetch()` se usa el mecanismo de la operación, como `AbortController`.

```ts
// Promise: starts at once, settles once
const controller = new AbortController();
const user = fetch('/api/user', { signal: controller.signal }).then(r => r.json());
controller.abort();   // cancelling needs a separate mechanism

// Observable: nothing happens until subscribe; it can emit many values
const user$ = this.http.get<User>('/api/user');
const subscription = user$.subscribe(value => console.log(value));
subscription.unsubscribe();   // cancels the pending HTTP request

// Converting between them
const asPromise = firstValueFrom(user$);
const asObservable = from(fetch('/api/user'));
```

## Nivel 3: Avanzado

**Las preguntas de este nivel buscan a quien entiende cómo funciona Angular por
dentro, no sólo cómo se usa.** El build de desarrollo y el de producción, el
tamaño del bundle, Zone.js y `OnPush`, `Subject`, `AsyncPipe`, los operadores
de RxJS, la encapsulación de estilos y los errores globales.

### Compilación y rendimiento

#### ¿Cómo cambia el build de Angular entre desarrollo y producción?

**Respuesta:**

La configuración de desarrollo busca recompilaciones rápidas y código fácil de depurar. Suele habilitar mapas de código fuente y reducir optimizaciones. La configuración de producción suele minificar JavaScript y CSS y eliminar código sin uso. También puede aplicar hashes en nombres de archivos para facilitar el manejo de caché. Revisa `angular.json` para saber qué opciones usa el proyecto con `ng build --configuration production`. AOT es una opción independiente y puede estar activa en ambas configuraciones. [Configuración del workspace](https://angular.dev/reference/configs/workspace-config)

```json
"configurations": {
  "production": {
    "optimization": true,
    "outputHashing": "all",
    "sourceMap": false,
    "budgets": [{ "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" }]
  },
  "development": {
    "optimization": false,
    "extractLicenses": false,
    "sourceMap": true
  }
},
"defaultConfiguration": "production"
```

```bash
ng serve                               # development configuration
ng build                               # production, the default for build
ng build --configuration development   # readable output for debugging
```

#### ¿Cómo reduces el tamaño del bundle en una aplicación empresarial?

**Respuesta:**

Mide primero el JavaScript inicial y los chunks de las rutas más usadas. Con un builder compatible, genera estadísticas con `ng build --configuration production --stats-json` para encontrar dependencias pesadas o duplicadas. Carga pantallas completas por ruta y difiere partes costosas de una pantalla con `@defer` cuando su contenido pueda esperar. Revisa importaciones que arrastren paquetes completos y añade presupuestos de tamaño en CI. Partir el código redistribuye la descarga. Si una biblioteca es pesada incluso cuando se carga más tarde, evalúa qué parte necesitas o si conviene sustituirla. [Build y presupuestos de tamaño](https://angular.dev/tools/cli/build) · [Vistas diferibles](https://angular.dev/guide/templates/defer)

```bash
ng build --configuration production --stats-json
npx esbuild-visualizer --metadata dist/my-app/stats.json   # or any stats viewer
```

```ts
// ❌ Pulls the whole library into the bundle
import _ from 'lodash';
// ✅ Only the function that is used
import debounce from 'lodash-es/debounce';
```

```html
<!-- The chart code downloads only when the block reaches the viewport -->
@defer (on viewport) {
  <app-sales-chart [data]="sales()" />
} @placeholder {
  <div class="chart-skeleton"></div>
}
```

#### ¿Cómo optimizas el rendimiento general de una aplicación Angular?

**Respuesta:**

Mide el flujo concreto en condiciones parecidas a las del usuario. Un inicio lento puede venir de la imagen principal, del servidor o del JavaScript inicial. Una tabla lenta al desplazarse puede tener demasiados nodos en el DOM, cálculos repetidos en la plantilla o eventos procesados a demasiada frecuencia. Usa el panel de rendimiento del navegador y Angular DevTools para localizar el costo. Si el problema es una tabla con miles de nodos, virtualiza las filas visibles y usa una identidad estable. Vuelve a medir la interacción bajo las mismas condiciones para comprobar el efecto.

```html
<!-- Main image: right size and high priority for LCP -->
<img ngSrc="hero.webp" width="1200" height="600" priority />

<!-- Long table: only the visible rows exist in the DOM -->
<cdk-virtual-scroll-viewport itemSize="48" class="table-viewport">
  <div *cdkVirtualFor="let row of rows; trackBy: trackById" class="row">
    {{ row.name }} · {{ row.total | currency }}
  </div>
</cdk-virtual-scroll-viewport>
```

```ts
// A derived value computed once per change, not on every check
readonly total = computed(() => this.rows().reduce((sum, row) => sum + row.total, 0));
```

#### ¿Cómo influye Zone.js en la detección de cambios de Angular?

**Respuesta:**

En una aplicación configurada con zonas, Zone.js instrumenta APIs asíncronas como temporizadores y eventos. Angular usa las notificaciones de `NgZone` para decidir cuándo sincronizar vistas. Por eso un temporizador frecuente puede provocar comprobaciones aunque el estado visible siga igual. La modalidad zoneless, predeterminada desde Angular 21, se apoya en notificaciones como la actualización de una señal leída en una plantilla o una llamada a `markForCheck()`. Zone.js interviene en la programación de la comprobación. La estrategia de cada componente influye en qué vistas se revisan. [Detección de cambios sin Zone.js](https://angular.dev/guide/zoneless)

```ts
// With Zone.js: the timer callback triggers a check by itself
export class Clock {
  time = new Date();
  constructor() {
    setInterval(() => (this.time = new Date()), 1000);
  }
}

// Zoneless: the signal write is what schedules the update
export class ZonelessClock {
  readonly time = signal(new Date());
  constructor() {
    setInterval(() => this.time.set(new Date()), 1000);
  }
}

// app.config.ts in an app that still uses zones
provideZoneChangeDetection({ eventCoalescing: true });
```

#### ¿Cuándo conviene usar `ChangeDetectionStrategy.OnPush`?

**Respuesta:**

`OnPush` permite omitir subárboles que Angular puede considerar actualizados. Encaja cuando la vista recibe nuevas referencias a través de entradas, lee señales o consume Observables mediante `AsyncPipe`. Los eventos manejados dentro del subárbol y las marcas explícitas con `markForCheck()` también pueden provocar una revisión. Si el padre cambia `product.price` sobre el mismo objeto, ese cambio por sí solo puede quedar sin pintar. Pasar un nuevo objeto hace visible el cambio en la entrada. Desde Angular 22, `OnPush` es la estrategia predeterminada: un componente sin `changeDetection` ya la usa. La estrategia que revisa el componente en cada pasada se llamaba `Default` y ahora se llama `Eager`; el nombre `Default` quedó obsoleto. En código anterior a la versión 22 es común ver `OnPush` declarada en el decorador, y en un proyecto actualizado pueden aparecer componentes con `Eager` explícito para conservar el comportamiento anterior. No hay que confundirlo con zoneless: sin Zone.js cambia **cuándo** se programa una revisión (al escribir una señal, con un evento de la plantilla o con `markForCheck()`), y la estrategia decide **qué componentes** se revisan en esa pasada. Una aplicación zoneless con un componente `Eager` sigue revisándolo en cada pasada. [ChangeDetectionStrategy](https://angular.dev/api/core/ChangeDetectionStrategy) [Cómo Angular omite subárboles](https://angular.dev/best-practices/skipping-subtrees)

```ts
@Component({
  selector: 'app-price-tag',
  // OnPush is the default since Angular 22; earlier versions declare it
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `{{ product().name }}: {{ product().price | currency }}`,
  imports: [CurrencyPipe],
})
export class PriceTag {
  readonly product = input.required<Product>();
}

// In the parent
this.product.price = 10;                        // ❌ same reference: not repainted
this.product = { ...this.product, price: 10 };  // ✅ new reference: repainted

// Opting out in Angular 22 (the old Default strategy, renamed)
changeDetection: ChangeDetectionStrategy.Eager
```

### RxJS y estado basado en flujos

#### ¿Cuándo elegirías un `Subject` y cuándo un `BehaviorSubject`?

**Respuesta:**

Un `Subject` difunde a sus suscriptores activos lo que recibe mediante `next()`. Es útil para eventos como solicitar una recarga. Un `BehaviorSubject` requiere un valor inicial y entrega el valor actual en cuanto un nuevo consumidor se suscribe mientras el flujo sigue activo. Sirve para representar un filtro que ambos paneles deben conocer cuando se montan. Expón al exterior un Observable de solo lectura y concentra las llamadas a `next()` donde se aplican las reglas del estado. [Subjects en RxJS](https://rxjs.dev/guide/subject)

```ts
@Injectable({ providedIn: 'root' })
export class CatalogStore {
  // Event: only current listeners care
  private readonly reloadRequests = new Subject<void>();
  readonly reload$ = this.reloadRequests.asObservable();

  // State: a panel that mounts later needs the current value
  private readonly filter = new BehaviorSubject<string>('all');
  readonly filter$ = this.filter.asObservable();

  requestReload() {
    this.reloadRequests.next();
  }

  setFilter(value: string) {
    if (value !== this.filter.value) this.filter.next(value);
  }
}
```

#### ¿Qué problema resuelve `AsyncPipe`?

**Respuesta:**

`AsyncPipe` suscribe la plantilla a un Observable o lee el resultado de una Promise. Entrega el último valor disponible, marca la vista para comprobación cuando cambia y libera la suscripción anterior si cambia la referencia o se destruye la vista. Por ejemplo, `@if (products$ | async; as products)` permite reutilizar el valor dentro del bloque. Evita aplicar el pipe varias veces sobre el mismo Observable frío si cada suscripción puede disparar una petición. Modela la carga, el vacío y el error como estados explícitos de la vista cuando el usuario necesite distinguirlos. [API de AsyncPipe](https://angular.dev/api/common/AsyncPipe)

```ts
export class ProductsPage {
  readonly products$ = inject(ProductsService).getAll();
}
```

```html
<!-- One subscription; it ends when the view is destroyed -->
@if (products$ | async; as products) {
  @for (product of products; track product.id) {
    <app-product-card [product]="product" />
  } @empty {
    <p>No products found.</p>
  }
} @else {
  <p>Loading…</p>
}

<!-- ❌ Two pipes on a cold HTTP Observable: two requests -->
<p>{{ (products$ | async)?.length }} products</p>
<ul>@for (p of products$ | async; track p.id) { <li>{{ p.name }}</li> }</ul>
```

#### ¿Cómo manejas transformaciones complejas y cambios de estado en flujos de datos?

**Respuesta:**

Elige los operadores según cómo debe cambiar el dato y qué debe ocurrir si llega un evento nuevo mientras hay trabajo pendiente. Usa `map` para transformar emisiones y `scan` para acumular estado sin mutar el valor anterior. Para el trabajo asíncrono, `switchMap` reemplaza la operación anterior, `concatMap` procesa en orden, `mergeMap` permite concurrencia y `exhaustMap` ignora nuevos intentos mientras hay uno activo. Por ejemplo, en un buscador, `debounceTime`, `distinctUntilChanged` y `switchMap` evitan que una respuesta vieja sustituya los resultados recientes. Captura el error dentro de la petición si quieres que el flujo de búsquedas siga activo.

```ts
readonly results$ = this.searchControl.valueChanges.pipe(
  map(text => text.trim()),
  filter(text => text.length >= 2),
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(text =>
    this.api.search(text).pipe(
      catchError(() => of([])),   // inside: one failed search does not end the stream
    ),
  ),
);

// scan: state accumulated from actions, without mutating the previous value
readonly cart$ = this.actions$.pipe(
  scan((items, action) =>
    action.type === 'add'
      ? [...items, action.product]
      : items.filter(item => item.id !== action.id),
  [] as Product[]),
);

// exhaustMap: ignore clicks on "Pay" while a payment is in progress
readonly payment$ = this.payClicks$.pipe(exhaustMap(() => this.api.pay(this.cartId)));
```

### Estilos y errores

#### ¿Qué diferencia hay entre las estrategias de `ViewEncapsulation`?

**Respuesta:**

Con `Emulated`, Angular agrega atributos a los elementos y reescribe selectores para acotar los estilos del componente. Los estilos globales aún pueden afectarlo. Con `ShadowDom`, el navegador crea un árbol aislado que cambia el alcance del CSS y la manera de integrar temas. Las propiedades personalizadas de CSS pueden heredarse a través del host. `ExperimentalIsolatedShadowDom` también crea un árbol nativo y evita que Angular incorpore estilos globales dentro de él. Su API es experimental. Con `None`, las reglas del componente tienen alcance global. Usa `Emulated` para el aislamiento habitual, `ShadowDom` cuando necesites una frontera nativa y `None` cuando el alcance global sea deliberado y puedas controlar posibles colisiones. [Estilos de componentes](https://angular.dev/guide/components/styling)

```ts
@Component({
  selector: 'app-article',
  // Markdown rendered with [innerHTML] gets no _ngcontent attributes,
  // so Emulated styles never reach it
  encapsulation: ViewEncapsulation.None,
  template: `<div class="article-body" [innerHTML]="html()"></div>`,
  styles: `
    /* Global on purpose: scope every rule under the component's own class */
    .article-body p { line-height: 1.6; }
    .article-body code { font-family: monospace; }
  `,
})
export class Article {
  readonly html = input.required<string>();
}
```

#### ¿Cómo gestiona Angular los errores globales?

**Respuesta:**

Angular envía a `ErrorHandler` los errores no manejados que captura en trabajo que él ejecuta, por ejemplo durante ciertos pasos del ciclo de vida. Puedes registrar una implementación propia para reportarlos y añadir contexto útil. Los errores recuperables se resuelven cerca del origen. Por ejemplo, la pantalla de pedidos puede capturar un fallo de red y mostrar un botón de reintento, mientras el manejador global registra un error inesperado al renderizar. Los errores del navegador fuera de las llamadas gestionadas por Angular requieren la captura correspondiente, como `provideBrowserGlobalErrorListeners()` si está configurado. [Errores no manejados en Angular](https://angular.dev/best-practices/error-handling)

```ts
@Injectable()
export class ReportingErrorHandler implements ErrorHandler {
  private readonly reporter = inject(ErrorReporter);

  handleError(error: unknown) {
    this.reporter.send(error, { url: location.href });
    console.error(error);
  }
}

// app.config.ts
providers: [
  { provide: ErrorHandler, useClass: ReportingErrorHandler },
  provideBrowserGlobalErrorListeners(),
];

// Recoverable error, handled close to its source
readonly orders$ = this.service.getRecent().pipe(
  catchError(() => {
    this.loadFailed.set(true);   // the page shows a retry button
    return of([]);
  }),
);
```

## Nivel 4: Experto

**A este nivel ninguna respuesta es correcta sin un compromiso: cada decisión
tiene un costo, y se espera que lo nombres.** Microfrontends, standalone,
`InjectionToken`, inyección jerárquica, Ivy, directivas estructurales, datos
masivos, zonas, SSR, fugas de memoria, pruebas asíncronas y estado.

### Arquitectura, compilación e inyección

#### ¿Cómo diseñarías una aplicación Angular con microfrontends?

**Respuesta:**

Empieza por fronteras de negocio que puedan tener equipos y despliegues independientes, como catálogo y facturación. Una aplicación contenedora puede componerlos por ruta y encargarse de navegación, sesión y pantallas de error. Define contratos versionados para la integración y decide qué dependencias compartir. Compartir Angular reduce duplicación si los despliegues mantienen versiones compatibles. Ejecutar aplicaciones aisladas facilita evolucionarlas por separado a cambio de más peso e integración. La federación de módulos es una opción si encaja con el builder. Prueba fallos de carga y compatibilidad de contratos entre despliegues. Si el objetivo es solo organizar el código, las rutas lazy de una aplicación modular pueden ofrecer la separación necesaria con una sola entrega.

```ts
// Shell: each business area is a remote loaded by route
// (Native Federation, @angular-architects/native-federation)
export const routes: Routes = [
  {
    path: 'catalog',
    loadChildren: () =>
      loadRemoteModule('catalog', './routes').then(m => m.CATALOG_ROUTES),
  },
  {
    path: 'billing',
    loadChildren: () =>
      loadRemoteModule('billing', './routes').then(m => m.BILLING_ROUTES),
  },
];
```

```json
{
  "catalog": "https://catalog.example.com/remoteEntry.json",
  "billing": "https://billing.example.com/remoteEntry.json"
}
```

#### ¿Cómo influyen los componentes standalone en la arquitectura?

**Respuesta:**

Los componentes standalone declaran directamente las dependencias de su plantilla. La aplicación puede arrancar con `bootstrapApplication`, configurar proveedores globales al arrancar y declarar proveedores específicos en rutas. Esto facilita organizar el código por funcionalidades y cargar sus páginas con `loadComponent` o sus rutas con `loadChildren`. La frontera de carga sigue dependiendo de dónde pongas el `import()` dinámico. Un import estático desde la raíz puede traer la funcionalidad al bundle inicial. Durante una migración, un componente standalone puede importar un NgModule existente para reutilizar lo que exporta.

```ts
// main.ts: no root module
bootstrapApplication(App, {
  providers: [provideRouter(routes), provideHttpClient()],
});

// Providers scoped to a feature through its route
export const routes: Routes = [
  {
    path: 'orders',
    providers: [OrdersStore],   // shared by the orders pages only
    loadChildren: () => import('./orders/orders.routes').then(m => m.ORDERS_ROUTES),
  },
];

// During a migration, a standalone component can import an existing NgModule
@Component({
  selector: 'app-report',
  imports: [LegacyChartsModule],
  template: `<legacy-chart [data]="data()" />`,
})
export class Report {
  readonly data = input.required<number[]>();
}
```

#### ¿Para qué sirve un `InjectionToken`?

**Respuesta:**

Un `InjectionToken<T>` identifica una dependencia que Angular necesita resolver en ejecución. Sirve para valores como una configuración o para contratos de TypeScript que desaparecen al compilar. El tipo verifica lo que recibe el consumidor y el objeto token aporta la identidad. Dos tokens creados con la misma descripción siguen siendo diferentes.

```ts
import { Component, inject, InjectionToken } from '@angular/core';

const API_BASE_URL = new InjectionToken<string>('API_BASE_URL');

@Component({
  selector: 'app-api-status',
  providers: [{ provide: API_BASE_URL, useValue: '/api' }],
  template: '<p>{{ baseUrl }}</p>',
})
export class ApiStatus {
  protected readonly baseUrl = inject(API_BASE_URL);
}
```

Un entorno de pruebas puede proporcionar otro valor para la misma constante. Con `multi: true`, varios proveedores del mismo inyector aportan elementos a una colección, por ejemplo para un conjunto de validadores.

#### ¿Cómo funciona la inyección jerárquica en aplicaciones con módulos complejos?

**Respuesta:**

Angular busca primero en los inyectores asociados a elementos y sus ancestros. Después busca en el entorno de inyección correspondiente. Los componentes pueden tener proveedores locales, las rutas pueden crear un `EnvironmentInjector` y las aplicaciones con NgModules tienen también la jerarquía de `ModuleInjector`. El proveedor aplicable más cercano determina la instancia. Un servicio de edición registrado en una ruta puede compartir un borrador entre sus pantallas hijas. Si un componente vuelve a proveerlo, obtiene otra instancia para ese subárbol. En aplicaciones con NgModules, los módulos cargados de forma diferida pueden tener un inyector hijo. Revisa también modificadores como `self`, `skipSelf` y `optional` si la resolución cambia al mover un componente. [Inyección jerárquica](https://angular.dev/guide/di/hierarchical-dependency-injection)

```ts
// One draft shared by every screen of the editing route
export const routes: Routes = [
  {
    path: 'products/:id/edit',
    providers: [DraftService],
    children: [
      { path: 'details', component: DetailsStep },
      { path: 'pricing', component: PricingStep },
    ],
  },
];

// This preview gets its own instance for its subtree
@Component({
  selector: 'app-preview',
  providers: [DraftService],
  template: `...`,
})
export class Preview {
  private readonly draft = inject(DraftService);
  private readonly parentDraft = inject(DraftService, { skipSelf: true });
  private readonly logger = inject(Logger, { optional: true });   // null if missing
}
```

#### ¿Qué cambió con el compilador Ivy?

**Respuesta:**

Ivy reemplazó a View Engine como motor de compilación y renderizado predeterminado en Angular 9. El compilador convierte cada plantilla en instrucciones que crean y actualizan la vista. Las definiciones generadas quedan asociadas a sus clases, lo que favorece la compilación local y permite al empaquetador descartar piezas sin uso cuando el grafo de dependencias lo permite. Para distribuir una biblioteca, la compilación parcial genera una representación intermedia que el linker completa al compilar la aplicación consumidora. Las instrucciones de compilación completa son privadas y requieren compatibilidad estrecha con el runtime. [Formato de paquetes Angular](https://angular.dev/tools/libraries/angular-package-format) · [Compilación Ivy de bibliotecas](https://v19.angular.dev/tools/libraries/creating-libraries)

```ts
// Ivy: any component can be created on its own, with no module around it
export class Dashboard {
  private readonly container = inject(ViewContainerRef);

  async showChart() {
    const { SalesChart } = await import('./sales-chart');
    this.container.createComponent(SalesChart);
  }
}

// View Engine needed the component registered in a module first:
// @NgModule({ declarations: [SalesChart], entryComponents: [SalesChart] })
```

### Vistas y detección de cambios

#### ¿En qué se distinguen las directivas estructurales y las de atributo?

**Respuesta:**

Una directiva estructural crea o elimina vistas incrustadas. La sintaxis `*appUnless="isSaving"` hace que Angular convierta el elemento en contenido de un `ng-template`. La directiva puede recibir su `TemplateRef` y usar `ViewContainerRef` para controlar cuándo se instancia. Una directiva de atributo actúa sobre el host existente, como `appHighlight` al cambiar una clase según el foco. La sintaxis abreviada admite una directiva estructural por elemento. Si necesitas combinar dos, agrega un nivel con `ng-container`. Bloques integrados como `@if` tienen su propia sintaxis y forman parte del lenguaje de plantillas. [Directivas estructurales](https://angular.dev/guide/directives/structural-directives)

```ts
// Structural: creates or removes an embedded view
@Directive({ selector: '[appUnless]' })
export class Unless {
  private readonly template = inject(TemplateRef<unknown>);
  private readonly container = inject(ViewContainerRef);
  readonly appUnless = input.required<boolean>();

  constructor() {
    effect(() => {
      this.container.clear();
      if (!this.appUnless()) this.container.createEmbeddedView(this.template);
    });
  }
}
```

```html
<!-- Shorthand -->
<p *appUnless="isSaving">All changes saved</p>

<!-- What Angular turns it into -->
<ng-template [appUnless]="isSaving"><p>All changes saved</p></ng-template>

<!-- Two structural directives: one per element, so add a level -->
<ng-container *ngIf="products">
  <li *ngFor="let product of products">{{ product.name }}</li>
</ng-container>
```

#### ¿Cómo controlarías la detección de cambios para conjuntos de datos masivos?

**Respuesta:**

Primero reduce el trabajo por actualización. Virtualiza las filas, usa claves estables, aplica paginación cuando corresponda y calcula datos derivados fuera del recorrido de cada fila. Si las actualizaciones llegan a gran frecuencia, agrúpalas a un ritmo que la vista pueda mostrar sin atascar el navegador. En una vista aislada con un costo medido, puedes usar `ChangeDetectorRef.detach()` y ejecutar `detectChanges()` localmente después de cada lote. Una vista separada queda fuera de las revisiones normales aunque se marque como pendiente. La solución debe incluir cuándo volver a adjuntarla y cómo liberar el temporizador o la suscripción. Este control manual también afecta la rapidez con que aparecen cambios de selección, carga o error. [API de ChangeDetectorRef](https://angular.dev/api/core/ChangeDetectorRef)

```ts
@Component({
  selector: 'app-live-prices',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `...`,
})
export class LivePrices {
  private readonly cdr = inject(ChangeDetectorRef);
  private readonly prices = inject(PriceFeed);
  rows: PriceRow[] = [];

  constructor() {
    this.cdr.detach();   // out of the normal checks: measured cost only
    this.prices.updates$
      .pipe(bufferTime(250), filter(batch => batch.length > 0), takeUntilDestroyed())
      .subscribe(batch => {
        this.rows = applyBatch(this.rows, batch);
        this.cdr.detectChanges();   // at most four repaints per second
      });
    inject(DestroyRef).onDestroy(() => this.cdr.reattach());
  }
}
```

#### ¿Qué papel tienen las zonas en el rendimiento de una aplicación?

**Respuesta:**

En un proyecto basado en Zone.js, bucles de animación, eventos de puntero o callbacks de terceros pueden generar sincronizaciones repetidas. Si el perfil muestra ese costo, inicializa ese trabajo con `NgZone.runOutsideAngular()` y vuelve al contexto de Angular cuando haya un resultado que mostrar. Por ejemplo, procesa el arrastre fuera de la zona y publica la posición final al soltar. Con zoneless, revisa la frecuencia de las notificaciones que sí programan una actualización, como escribir en una señal que lee una plantilla. Al migrar, verifica integraciones que antes dependían de Zone.js y prueba que los cambios asíncronos sigan reflejándose. También mide costos de diseño y pintura del navegador si el perfil los señala. [Zone pollution](https://angular.dev/best-practices/zone-pollution) · [Zoneless](https://angular.dev/guide/zoneless)

```ts
export class DragHandle {
  private readonly zone = inject(NgZone);
  private readonly element = inject(ElementRef<HTMLElement>);
  readonly position = signal({ x: 0, y: 0 });

  constructor() {
    afterNextRender(() => {
      this.zone.runOutsideAngular(() => {
        // pointermove fires many times per second: no check for each one
        this.element.nativeElement.addEventListener('pointermove', this.move);
        this.element.nativeElement.addEventListener('pointerup', this.drop);
      });
    });
  }

  private readonly move = (event: PointerEvent) => {
    this.element.nativeElement.style.translate = `${event.x}px ${event.y}px`;
  };

  private readonly drop = (event: PointerEvent) => {
    this.zone.run(() => this.position.set({ x: event.x, y: event.y }));   // one update
  };
}
```

### Renderizado en servidor

#### ¿Cómo implementas SSR en Angular y cuándo conviene usarlo?

**Respuesta:**

En un proyecto existente, `ng add @angular/ssr` incorpora la configuración de servidor. Define el modo por ruta en la configuración de rutas del servidor. Usa `RenderMode.Server` para generar HTML por petición cuando el contenido debe estar actualizado al entrar, `RenderMode.Prerender` para páginas conocidas durante el build y `RenderMode.Client` para pantallas que pueden renderizarse en el navegador. Activa o conserva la hidratación con `provideClientHydration()` para reutilizar el HTML inicial y conectarlo con Angular en el cliente.

```bash
ng add @angular/ssr
```

```ts
// app.routes.server.ts
export const serverRoutes: ServerRoute[] = [
  { path: '', renderMode: RenderMode.Prerender },             // HTML at build time
  { path: 'products/:id', renderMode: RenderMode.Server },    // HTML per request
  { path: 'account/**', renderMode: RenderMode.Client },      // browser only
];

// app.config.ts
provideClientHydration(withEventReplay());

// Browser-only code
export class MapView {
  constructor() {
    afterNextRender(() => {
      const width = window.innerWidth;   // window does not exist on the server
      initMap(width);
    });
  }
}
```

Asegura que servidor y cliente construyan el mismo DOM inicial. Mueve el acceso a `window` y a librerías exclusivas del navegador a código que se ejecute allí, por ejemplo en `afterNextRender`. Prueba una entrada directa a la ruta, la hidratación y la navegación posterior. SSR por petición suma carga y latencia de servidor. Si la respuesta contiene datos del usuario, configura la caché para evitar compartir ese HTML entre sesiones. [Renderizado híbrido](https://angular.dev/guide/ssr) · [Hidratación](https://angular.dev/guide/hydration)

### Estado, suscripciones y pruebas

#### ¿Cómo evitas fugas de memoria con suscripciones de RxJS?

**Respuesta:**

Haz coincidir la vida de la suscripción con la de su consumidor. Usa `AsyncPipe` en plantillas y `takeUntilDestroyed()` para suscripciones imperativas. Si llamas al operador fuera de un contexto de inyección, pásale el `DestroyRef`. Colócalo después de operadores como `switchMap` si también quieres cancelar la suscripción interna al destruir el componente. Una petición HTTP normal termina por sí sola, pero cancelar una petición pendiente puede ahorrar trabajo y evitar efectos tardíos.

```ts
export class SearchPage {
  private readonly destroyRef = inject(DestroyRef);
  private readonly api = inject(SearchApi);
  readonly results = signal<Product[]>([]);
  readonly query = new FormControl('', { nonNullable: true });

  constructor() {
    // In the constructor: injection context available
    this.query.valueChanges
      .pipe(
        debounceTime(300),
        switchMap(text => this.api.search(text)),
        takeUntilDestroyed(),   // last, so it also ends the inner request
      )
      .subscribe(results => this.results.set(results));
  }

  ngOnInit() {
    // Outside the injection context: pass the DestroyRef
    interval(30_000).pipe(takeUntilDestroyed(this.destroyRef)).subscribe(() => this.refresh());
  }
}

// A shared source that disconnects when the last subscriber leaves
readonly prices$ = this.socket.prices$.pipe(shareReplay({ bufferSize: 1, refCount: true }));
```

Revisa también el productor. Un socket abierto por un servicio de raíz puede sobrevivir a todos sus componentes, y una caché puede retener valores aunque ya no se vean. Si usas `shareReplay` con un origen que sigue emitiendo, evalúa `refCount: true` para desconectarlo cuando se vaya el último suscriptor. Verifica el cierre con un flujo que registre su limpieza o con un perfil de memoria tras entrar y salir varias veces de la pantalla. [takeUntilDestroyed](https://angular.dev/api/core/rxjs-interop/takeUntilDestroyed)

#### ¿Cómo pruebas componentes con dependencias asíncronas complejas?

**Respuesta:**

Controla el momento de cada emisión o respuesta. Registra en `TestBed` un doble del servicio que exponga un `Subject` y, desde la prueba, emite un resultado de éxito o error. Comprueba qué ve el usuario antes y después de la emisión. Si hay una petición HTTP real dentro de lo que quieres probar, usa `HttpTestingController` para verificarla y entregar una respuesta con `flush()`. Espera a que la vista se estabilice con `fixture.whenStable()` cuando la actualización sea programada.

```ts
describe('OrdersPage', () => {
  const orders$ = new Subject<Order[]>();

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [OrdersPage],
      providers: [{ provide: OrdersService, useValue: { getRecent: () => orders$ } }],
    });
  });

  it('shows a loader, then the orders', async () => {
    const fixture = TestBed.createComponent(OrdersPage);
    fixture.detectChanges();
    expect(fixture.nativeElement.textContent).toContain('Loading');

    orders$.next([{ id: 1, total: 20 }]);
    await fixture.whenStable();
    expect(fixture.nativeElement.textContent).toContain('20');
  });

  it('shows an error message', async () => {
    const fixture = TestBed.createComponent(OrdersPage);
    fixture.detectChanges();
    orders$.error(new Error('network'));
    await fixture.whenStable();
    expect(fixture.nativeElement.textContent).toContain('Could not load');
  });
});
```

Para temporizadores, usa el reloj falso de tu entorno de pruebas. Para secuencias de operadores, usa `TestScheduler` en una prueba del flujo. En una búsqueda, puedes simular dos términos seguidos y comprobar que solo se muestran los resultados del último, además de cubrir el error y la destrucción de la vista. Las esperas de tiempo fijo vuelven estas pruebas sensibles a la velocidad del entorno. [Escenarios de prueba de componentes](https://angular.dev/guide/testing/components-scenarios) · [Pruebas de HTTP](https://angular.dev/guide/http/testing)

#### ¿Cómo gestionas el estado con herramientas de Angular y RxJS?

**Respuesta:**

Usa señales para el estado síncrono y `computed()` para valores derivados. Conserva el estado local en el componente y, si varios consumidores lo comparten, muévelo a un servicio con el alcance adecuado. El servicio puede guardar una señal privada, exponer `asReadonly()` y ofrecer operaciones como `addProduct()`. Actualiza colecciones con nuevas referencias. La señal de solo lectura limita quién puede llamar a `set()` o `update()`, pero los objetos que contiene siguen siendo mutables.

```ts
@Injectable({ providedIn: 'root' })
export class CartStore {
  private readonly _items = signal<CartItem[]>([]);
  readonly items = this._items.asReadonly();
  readonly total = computed(() =>
    this._items().reduce((sum, item) => sum + item.price * item.quantity, 0),
  );

  addProduct(product: Product) {
    this._items.update(items => [...items, { ...product, quantity: 1 }]);   // new array
  }

  remove(id: number) {
    this._items.update(items => items.filter(item => item.id !== id));
  }
}

// RxJS where concurrency matters, exposed to the template as a signal
export class ProductSearch {
  private readonly api = inject(ProductsApi);
  readonly term = signal('');
  readonly results = toSignal(
    toObservable(this.term).pipe(
      debounceTime(300),
      switchMap(term => this.api.search(term)),
    ),
    { initialValue: [] },
  );
}
```

Usa RxJS cuando importen la concurrencia, la cancelación o la composición de eventos. Un carrito puede tener una señal con sus productos y un total calculado, mientras la búsqueda de productos usa `switchMap` para reemplazar peticiones pendientes. Conserva una sola fuente de verdad por dato y decide qué se comparte, qué se persiste y qué se deriva. Si el flujo de edición exige deshacer acciones o rastrear transiciones, define esas transiciones de forma explícita y comprueba cómo se recupera el estado tras un error. [Señales de Angular](https://angular.dev/guide/signals) · [Interoperabilidad con RxJS](https://angular.dev/ecosystem/rxjs-interop)
