# Parte 2: Angular

Esta página es una parte de la [guía de estudio](study-guide); allí están el
mapa general y la ruta recomendada. La Parte 1, sobre TypeScript, está en
[01-typescript-intro](01-typescript-intro). Cuando exista el proyecto de Angular en el
repositorio, esta página tomará el nombre de su carpeta.

Desde aquí la guía sigue el curso de Angular. Los ejemplos están escritos y
compilados con **Angular 22**, la versión actual. Las diapositivas del curso
muestran Angular 20: donde algo cambió, la guía lo dice.

---

<!-- study-guide:section:angular-overview -->
## Qué es Angular

Angular es un framework *opinionado*: ya decidió por ti cómo se enruta, cómo
se hacen los formularios, cómo se pide información a una API y cómo se
organiza el código. Eso promueve orden y legibilidad, porque dos proyectos de
Angular se parecen mucho entre sí.

Con los años se volvió más flexible. Antes todo componente tenía que
declararse dentro de un módulo (`NgModule`); hoy los componentes son
*standalone*: cada uno declara lo que necesita y los módulos son opcionales.

### Decoradores

Un **decorador** es una etiqueta que empieza con `@` y se pone encima de una
clase (o de una propiedad) para decirle a Angular qué es y cómo usarla. La
clase sola es TypeScript normal; el decorador es lo que la convierte en
componente, servicio o directiva.

```ts
@Component({
  selector: 'app-hero',
  template: `<h1>{{ name }}</h1>`
})
export class Hero {
  name = 'Geralt'
}
```

Sin `@Component`, `Hero` es una clase cualquiera. Con él, Angular sabe que es
una pieza de pantalla, con qué etiqueta HTML se usa (`<app-hero>`) y qué
dibuja.

| Decorador             | Qué le dice a Angular                                        |
| --------------------- | ------------------------------------------------------------ |
| `@Component`          | Es una pieza de pantalla, con su template                    |
| `@Directive`          | Agrega comportamiento a un elemento que ya existe            |
| `@Pipe`               | Transforma un valor para mostrarlo (`{{ price \| currency }}`) |
| `@Injectable`         | Es un servicio: Angular puede crearlo y entregarlo a quien lo pida |
| `@Input` / `@Output`  | Datos que entran al componente / eventos que salen           |

Por qué ayudan a leer el código: abres un archivo y, con sólo ver el
decorador, ya sabes qué papel cumple esa clase.

Por dentro, un decorador es una función que recibe la clase y le adjunta
información (*metadata*). Angular lee esa información al compilar.

Ojo: en el Angular actual varios decoradores de propiedad tienen un reemplazo
en forma de función (`input()` y `output()` en lugar de `@Input` y `@Output`).
Los de clase (`@Component`, `@Injectable`, `@Directive`, `@Pipe`) se siguen
usando igual.

<!-- /study-guide:section:angular-overview -->

---

<!-- study-guide:section:angular-myths -->
## Mitos sobre Angular

Antes de empezar conviene despejar algunas ideas que se repiten mucho y que no
son ciertas, o que ya dejaron de serlo.

### Mito 1: «Angular es mejor (o peor) que React, Vue, Svelte o Solid»

**Realidad:** no, son herramientas distintas. Angular es un framework
*opinionado*: ya trae resuelto el enrutado, los formularios y las peticiones
HTTP, y te dice cómo organizar el código. React es una librería, y Vue, Svelte
y Solid son frameworks más livianos: dan más libertad, pero dejan más
decisiones en manos del equipo. Ninguno es mejor en general; depende de lo que
necesite tu proyecto.

Ojo: la herramienta no garantiza el orden. La estructura de carpetas y la
disciplina dependen del equipo, y también hay proyectos de Angular
desordenados.

### Mito 2: «Hay que volver a aprender Angular cada 6 meses»

**Realidad:** no. Angular publica una versión mayor cada seis meses, pero la
mayoría de los cambios no son disruptivos. Y cuando lo son, no hay que
aprender de nuevo todo el framework: lo que ya sabes sigue sirviendo. Además,
`ng update` hace buena parte de la migración por ti, la documentación oficial
es muy buena y la comunidad es grande, así que ponerse al día cuesta poco.

### Mito 3: «Las aplicaciones de Angular son muy pesadas»

**Realidad:** cada versión reduce el *bundle* (lo que el navegador tiene que
descargar). Hoy el peso depende sobre todo de ti y de las buenas prácticas
que apliques.

**Para que pese menos:**

- ***Lazy loading* de rutas.** Cada pantalla se descarga sólo cuando alguien
  la visita, en lugar de bajar todo al entrar:
  `{ path: 'heroes', loadComponent: () => import('./heroes/heroes').then(m => m.Heroes) }`.
- **`@defer` en el template.** Lo mismo, pero para un pedazo de pantalla: un
  gráfico pesado se descarga recién cuando aparece en el área visible.
- **Cuidar las dependencias.** Cada librería que instalas viaja al navegador.
  Importa sólo lo que usas y desconfía de las librerías enormes para tareas
  pequeñas.
- **Componentes compartidos.** Un botón o una tarjeta se escriben una vez y
  se reutilizan; copiar y pegar el mismo código en diez pantallas lo descarga
  diez veces.
- ***Budgets*.** En `angular.json` se define un tamaño máximo; si el build lo
  supera, avisa o falla. Así el peso no crece sin que nadie lo note.

**Para que no se vuelva lenta con el uso** (no cambia el peso, sí la
experiencia):

- **Cerrar las suscripciones.** Una suscripción abierta sigue trabajando
  aunque el componente ya no esté en pantalla, y la memoria nunca se libera.
  Se evita con el pipe `async` en el template o con `takeUntilDestroyed()`.
- **Respetar el ciclo de vida.** Lo que el componente abre (un temporizador,
  un *listener*) lo cierra al destruirse (`ngOnDestroy` o `DestroyRef`).
- **Signals u `OnPush`.** Angular revisa sólo los componentes cuyos datos
  cambiaron, en lugar de revisar todos.
- **`track` en `@for`.** Al cambiar una lista, Angular reutiliza los elementos
  que ya estaban en pantalla en lugar de dibujarlos de nuevo.

### Mito 4: «Angular no es SEO friendly»

**Realidad:** sí lo es. Angular puede armar la página en el servidor (SSR) o
dejarla armada de antemano al compilar (*prerender*). En los dos casos Google
recibe HTML con el contenido ya puesto, no una página vacía que depende de
JavaScript. Después, en el navegador, Angular «hidrata» esa página: la vuelve
interactiva sin dibujarla otra vez.

**De dónde viene el mito.** Una aplicación clásica de Angular se dibuja en el
navegador (CSR: *client-side rendering*, «renderizado del lado del cliente»). El servidor manda un HTML casi
vacío, apenas `<app-root></app-root>` y los scripts, y el contenido aparece
recién cuando el JavaScript se descarga y corre. Un robot que lee ese HTML sin
ejecutar JavaScript no ve nada. Google sí ejecuta JavaScript, pero lo hace más
tarde y con límites; las vistas previas de redes sociales y apps de mensajería
directamente no lo ejecutan.

**Las tres formas de dibujar la página:**

```text
CSR         servidor manda HTML vacío ------> el navegador baja el JS -> el JS dibuja la página
SSR         servidor dibuja en cada visita -> manda HTML completo ----> hidratación
Prerender   se dibuja una vez al compilar --> se guarda como .html ---> hidratación
```

- **SSR** (*server-side rendering*, «renderizado del lado del servidor»): sirve cuando el contenido cambia seguido
  o depende de quién visita (una tienda, un perfil público).
- **Prerender** (también llamado SSG): sirve cuando el contenido casi no
  cambia (un blog, una página de presentación). Es lo más rápido, porque el
  HTML ya está hecho.
- **CSR**: alcanza para pantallas detrás de un login, donde el SEO no importa.

**Qué es la hidratación.** El HTML que llega del servidor se ve, pero todavía
no responde: los botones no hacen nada. Hidratar es el momento en que Angular,
ya en el navegador, reconoce ese HTML que está en pantalla y le conecta los
eventos y el estado. No lo borra ni lo dibuja otra vez; antes de la versión 16
sí lo hacía, y la página parpadeaba.

**Un beneficio extra.** Como el contenido llega ya dibujado, la página se ve
antes. Google también mide esa velocidad para posicionar.

Ojo: hay que activarlo (`ng new --ssr` al crear el proyecto, o
`ng add @angular/ssr` después). Sin eso, la aplicación se dibuja sólo en el
navegador y el HTML inicial llega casi vacío.

### Mito 5: «Angular no soporta Redux»

**Realidad:** sí lo soporta. Redux es una forma de guardar todo el estado de
la aplicación en un solo lugar, y en Angular se usa con librerías como NgRx o
NGXS. Además, hoy Angular trae Signals, una opción nativa y más simple para
manejar estado, que alcanza para muchas aplicaciones.

### Mito 6: «En Angular sólo puedo usar TypeScript»

**Realidad:** también puedes usar librerías y código JavaScript, porque al
final TypeScript se convierte en JavaScript para correr en el navegador.

- Si una librería JavaScript no trae tipos, se instalan aparte con
  `@types/nombre-libreria`. Hoy la mayoría ya los incluye.
- Puedes escribir archivos `.js` propios activando `allowJs` en
  `tsconfig.json`.

Es posible, pero se recomienda TypeScript: sin tipos pierdes el aviso de
errores antes de ejecutar (ver la [Introducción de la Parte 1](01-typescript-intro#introducción-qué-es-typescript)).

### Resumen

Angular no es mejor ni peor que las demás opciones, no hay que reaprenderlo
cada seis meses, no es pesado por obligación, sí sirve para SEO, sí soporta
Redux y sí acepta JavaScript. Casi todos estos mitos vienen de versiones
antiguas del framework.

<!-- /study-guide:section:angular-myths -->

---

<!-- study-guide:section:angular-a1-building-blocks -->
## Módulo A1: Angular como framework y sus bloques fundamentales

Fuente: diapositivas del curso, sección 1 de Angular.

### El problema que resuelve

Con TypeScript solo ([Parte 1](01-typescript-intro)) puedes escribir lógica, pero una aplicación real
necesita mucho más: dibujar pantallas que se actualizan solas, cambiar de
página, pedir datos a un servidor, compartir información entre pantallas. Si
cada equipo arma eso a su manera, juntando librerías sueltas, cada proyecto
termina siendo distinto. Angular trae todas esas piezas y una forma acordada
de usarlas.

### Un framework: todo viene en la caja

Una **librería** es una herramienta que llamas cuando la necesitas (por
ejemplo, una para formatear fechas). Un **framework** es la estructura
completa de la casa: tú pones el contenido, pero él decide dónde va cada cosa
y cuándo se ejecuta.

Angular es un framework "con baterías incluidas":

| Necesidad        | Qué trae Angular                                 | Paquete           |
| ---------------- | ------------------------------------------------ | ----------------- |
| Reactividad      | *Signals*: valores que avisan cuando cambian     | `@angular/core`   |
| Gestor de estado | Servicios con *signals* (sin librería extra)     | `@angular/core`   |
| Enrutamiento     | Cambiar de página sin recargar el navegador      | `@angular/router` |
| Peticiones HTTP  | `HttpClient` para hablar con un servidor         | `@angular/common` |
| Directivas       | Cambiar el comportamiento de elementos HTML      | `@angular/core`   |
| Formularios      | Validación y manejo de formularios               | `@angular/forms`  |
| Herramientas     | Crear, ejecutar, probar y actualizar el proyecto | `@angular/cli`    |

Comparación: React es una librería para dibujar la interfaz; para rutas,
estado o formularios eliges otras librerías. Angular ya trae una opción
oficial para cada cosa. Ni uno ni otro es mejor en general: ver *Mitos sobre
Angular*.

### Multiplataforma

Con el mismo conocimiento puedes llegar a varias plataformas:

**Web: tres formas de entregar la página.**

| Sigla | Nombre                                               | Quién arma el HTML           | Cuándo conviene                                   |
| ----- | ---------------------------------------------------- | ---------------------------- | ------------------------------------------------- |
| SPA   | Aplicación de una sola página (*Single Page App*)    | El navegador, con JavaScript | Paneles internos, apps detrás de un login         |
| SSR   | Renderizado en el servidor (*Server-Side Rendering*) | El servidor, en cada visita  | Páginas públicas que deben aparecer en buscadores |
| SSG   | Generación estática (*Static Site Generation*)       | El build, una sola vez       | Contenido que casi no cambia: blog, documentación |

- **SPA**: el servidor envía un HTML casi vacío y el JavaScript dibuja todo.
  Es la opción por defecto de `ng new`.
- **SSR**: el usuario recibe la página ya armada, así que ve contenido antes.
  Después Angular "despierta" esa página para que responda a clics
  (*hidratación*).
- **SSG** (en Angular se llama *prerender*): el HTML se genera al hacer el
  build y se sirve como un archivo fijo, muy rápido.

Se pueden combinar: cada ruta elige su forma (ver *Rutas*).

**Móvil y escritorio:**

| Plataforma | Herramienta  | Cómo funciona                                                      |
| ---------- | ------------ | ------------------------------------------------------------------ |
| Móvil      | Ionic        | Tu app web corre dentro de una app nativa, con componentes móviles |
| Móvil      | NativeScript | Usa los controles nativos del teléfono en lugar de HTML            |
| Escritorio | Electron     | Empaqueta tu app web con un navegador propio, como VS Code         |

### Versiones: una mayor cada seis meses

Angular publica una **versión mayor** (20, 21, 22…) más o menos cada seis
meses:

| Versión | Publicada      |
| ------- | -------------- |
| 20      | mayo de 2025   |
| 21      | noviembre 2025 |
| 22      | junio de 2026  |

- Todos los paquetes `@angular/*` llevan **el mismo número**. Por eso la
  diapositiva marca todo con 20.0.0: router, HTTP, formularios y núcleo
  avanzan juntos.
- El número tiene tres partes: `22.2.1` = mayor (puede romper cosas), menor
  (agrega cosas sin romper), parche (corrige errores).
- Cada versión mayor recibe soporte unos **18 meses**: seis de desarrollo
  activo y doce de soporte a largo plazo (LTS).
- Lo viejo no desaparece de golpe: primero se marca como **obsoleto**
  (*deprecated*) y se elimina varias versiones después. Por ejemplo, `*ngIf`
  quedó obsoleto en la 20 y en la 22 todavía existe.
- Para actualizar: `ng update @angular/core @angular/cli`, de **una versión
  mayor por vez**, siguiendo la guía oficial (`angular.dev/update-guide`).

Qué cambió entre la versión de las diapositivas (20) y la actual (22), visto
en un proyecto nuevo de `ng new`:

- Ya no usa `zone.js` para detectar cambios: se apoya en los *signals*.
- Los archivos no llevan sufijo: `app.ts` en lugar de `app.component.ts`.
- Las pruebas usan Vitest en lugar de Karma.

### Los seis bloques fundamentales

```text
┌─────────────┬──────────┐
│ Componentes │  Rutas   │   lo que ves y cómo navegas
├─────────────┼──────────┤
│ Directivas  │ Servicios│   comportamiento y lógica compartida
├─────────────┼──────────┤
│ Módulos     │  Pipes   │   organización y formato de datos
└─────────────┴──────────┘
```

### Componentes

Un **componente** es una pieza de la pantalla. Tiene tres partes:

| Parte               | Qué es                                     | Obligatoria |
| ------------------- | ------------------------------------------ | ----------- |
| Lógica (TS)         | La clase: datos y métodos                  | Sí          |
| Plantilla (HTML)    | Lo que se dibuja                           | Sí          |
| Estilos (CSS, SCSS) | Cómo se ve; sólo afectan a este componente | No          |

```ts
import { Component, input, output } from '@angular/core'
import { UpperCasePipe } from '@angular/common'
import type { Hero } from './hero'

@Component({
  selector: 'app-hero-card',
  imports: [UpperCasePipe],
  template: `
    <article>
      <h3>{{ hero().name | uppercase }}</h3>
      <p>Poder: {{ hero().power }}</p>
      <button (click)="removed.emit(hero().id)">Eliminar</button>
    </article>
  `,
})
export class HeroCard {
  readonly hero = input.required<Hero>()
  readonly removed = output<number>()
}
```

- `@Component` le dice a Angular que la clase es una pieza de pantalla
  ([Módulo 10](01-typescript-intro#módulo-10-decoradores)).
- `selector: 'app-hero-card'` es la etiqueta con la que se usa:
  `<app-hero-card />`.
- `input.required<Hero>()`: el dato que **entra** desde el componente padre.
- `output<number>()`: el aviso que **sale** hacia el padre.
- La plantilla puede ir en el mismo archivo (`template`) o en uno aparte
  (`templateUrl: './hero-card.html'`), igual que los estilos.

**De lo micro a lo macro.** Una aplicación es un árbol de componentes. Los
pequeños se combinan en otros más grandes, hasta formar una página:

```text
App                          ← la aplicación entera
└── HeroesPage               ← una página (la elige la ruta)
    ├── SearchBox            ← una sección
    └── HeroList
        └── HeroCard (×N)    ← una tarjeta, repetida por cada héroe
            └── button       ← un elemento HTML
```

Es composición ([Módulo 8](01-typescript-intro#módulo-8-clases-public-y-private)): cada componente **tiene** otros adentro.

**Componentes inteligentes y presentacionales** (*smart* y *dumb*).

| Tipo                              | Qué hace                                                       | Ejemplo      |
| --------------------------------- | -------------------------------------------------------------- | ------------ |
| Inteligente (*smart*, contenedor) | Sabe de dónde salen los datos: usa servicios, decide qué hacer | `HeroesPage` |
| Presentacional (*dumb*)           | Sólo muestra lo que recibe y avisa lo que pasa                 | `HeroCard`   |

```ts
@Component({
  selector: 'app-heroes-page',
  imports: [HeroCard],
  template: `
    @for (hero of store.all(); track hero.id) {
      <app-hero-card [hero]="hero" (removed)="store.remove($event)" />
    }
  `,
})
export class HeroesPage {
  protected readonly store = inject(HeroStore)
}
```

`HeroCard` no sabe que existe `HeroStore`: recibe un héroe y avisa "me
pidieron eliminar el 2". `HeroesPage` decide qué hacer con ese aviso. Ventajas:
`HeroCard` se puede reutilizar en otra pantalla y probar sin servicios. La
regla práctica: pocas piezas inteligentes arriba (normalmente las páginas) y
muchas presentacionales abajo.

### Rutas

Las **rutas** relacionan una dirección (`/heroes`) con un componente. Al
cambiar de ruta, Angular cambia la página **sin recargar** el navegador.

```ts
// app.routes.ts
export const routes: Routes = [
  { path: '', component: HomePage },
  {
    path: 'heroes',
    loadComponent: () => import('./heroes/heroes-page').then(m => m.HeroesPage),
    canActivate: [authGuard],
  },
  { path: '**', redirectTo: '' },
]
```

```html
<!-- app.html: aquí se dibuja la página de la ruta actual -->
<nav><a routerLink="/heroes">Héroes</a></nav>
<router-outlet />
```

Lo que dicen las diapositivas, en el Angular actual:

- **Separar lógica**: cada página es su propio componente, y con
  `loadComponent` su código se descarga **sólo cuando alguien entra** a esa
  ruta (carga bajo demanda, *lazy loading*). En el build se ve como un archivo
  aparte.
- **Control de acceso**: un *guard* decide si se puede entrar. Hoy es una
  función simple:

  ```ts
  export const authGuard: CanActivateFn = () => {
    const auth = inject(AuthService)
    const router = inject(Router)
    return auth.isLoggedIn() ? true : router.parseUrl('/login')
  }
  ```

  Ojo: un *guard* es comodidad para el usuario, no seguridad. El código
  llega al navegador igual; los datos se protegen en el servidor.
- **Estrategias de renderizado**: con SSR activo, cada ruta puede elegir si se
  arma en el servidor, se genera en el build o se arma en el navegador
  (`RenderMode.Server`, `RenderMode.Prerender`, `RenderMode.Client`, en el
  archivo `app.routes.server.ts`).

> **Legacy:** antes los *guards* eran clases que implementaban `CanActivate`,
> y la carga bajo demanda se hacía con módulos (`loadChildren` apuntando a un
> `NgModule`). Hoy se usan funciones y `loadComponent`.

### Directivas

Una **directiva** cambia el comportamiento o el aspecto de un elemento HTML.
Hay tres tipos:

| Tipo        | Qué hace                              | Hoy se usa                                   | Legacy                                     |
| ----------- | ------------------------------------- | -------------------------------------------- | ------------------------------------------ |
| Componente  | Una directiva con su propia plantilla | `@Component`                                 | —                                          |
| Atributo    | Cambia aspecto o comportamiento       | `[class.x]`, `[style.x]`, directivas propias | `ngClass`, `ngStyle` (siguen válidas)      |
| Estructural | Agrega o quita elementos de la página | *Control flow*: `@if`, `@for`, `@switch`     | `*ngIf`, `*ngFor`, `*ngSwitch` (obsoletas) |

**Control flow: lo nuevo.** Desde Angular 17 la plantilla tiene bloques
propios, sin importar nada:

```html
@if (store.total() === 0) {
  <p>No hay héroes.</p>
} @else {
  <p>Hay {{ store.total() }} héroes.</p>
}

@for (hero of store.all(); track hero.id) {
  <app-hero-card [hero]="hero" />
} @empty {
  <p>Lista vacía.</p>
}
```

- `track hero.id` es obligatorio: le dice a Angular cómo reconocer cada
  elemento para no redibujar toda la lista cuando algo cambia.
- `@empty` muestra algo cuando la lista está vacía.
- `@switch` elige entre varios casos, y `@defer` carga una parte de la página
  más tarde (por ejemplo, cuando aparece en pantalla).

> **Legacy:** `*ngIf`, `*ngFor` y `*ngSwitch` están marcadas como obsoletas
> desde Angular 20. Las vas a ver en proyectos existentes:
> `<li *ngFor="let hero of heroes">`. En código nuevo, usa `@if` y `@for`.
> Angular trae una migración automática: `ng generate @angular/core:control-flow`.

**Atributo: clases y estilos.** Para una sola clase o estilo, la forma
recomendada es el enlace directo:

```html
<small [class.strong]="hero.power > 90">…</small>
<div [style.width.px]="size">…</div>
```

`ngClass` y `ngStyle` siguen funcionando y no están obsoletas, pero rara vez
hacen falta.

**Directiva propia:**

```ts
@Directive({
  selector: '[appHighlight]',
  host: {
    '[style.backgroundColor]': 'color()',
  },
})
export class Highlight {
  readonly color = input('yellow', { alias: 'appHighlight' })
}
```

```html
<h2 appHighlight="lightyellow">Héroes</h2>
```

`host` conecta propiedades del elemento con la directiva. Antes se hacía con
los decoradores `@HostBinding` y `@HostListener` (legacy).

### Servicios

Un **servicio** es una clase que guarda lógica o datos que **varios
componentes** necesitan. Los componentes se ocupan de mostrar; los servicios,
de saber.

| Para qué                  | Ejemplo                                                  |
| ------------------------- | -------------------------------------------------------- |
| Gestión de datos          | Guardar la lista de héroes y modificarla                 |
| Reutilizar código         | Una sola función de formato usada en diez pantallas      |
| Inyección de dependencias | Angular crea el servicio y se lo entrega a quien lo pida |

**Inyección de dependencias**: el componente no hace `new HeroStore()`. Lo
pide con `inject(HeroStore)` y Angular se lo entrega. Con
`providedIn: 'root'` hay **una sola instancia** para toda la aplicación, así
que todos los componentes ven los mismos datos.

**Gestión de estado con un servicio y *signals*:**

```ts
@Injectable({ providedIn: 'root' })
export class HeroStore {
  private readonly heroes = signal<Hero[]>([
    { id: 1, name: 'Geralt', power: 90 },
    { id: 2, name: 'Ciri', power: 95 },
  ])

  readonly all = this.heroes.asReadonly()
  readonly total = computed(() => this.heroes().length)

  add(name: string) {
    this.heroes.update(list => [...list, { id: Date.now(), name, power: 50 }])
  }

  remove(id: number) {
    this.heroes.update(list => list.filter(hero => hero.id !== id))
  }
}
```

- El *signal* que se puede modificar es **privado**. Afuera sólo se expone una
  versión de lectura (`asReadonly()`).
- Los cambios pasan **sólo por métodos** (`add`, `remove`). Así hay un solo
  lugar donde mirar cuando algo cambia mal. Es encapsulación ([Módulo 8](01-typescript-intro#módulo-8-clases-public-y-private)).
- `computed` calcula valores derivados (el total) y se actualiza solo.
- `update` crea un array **nuevo** en vez de modificar el viejo. Angular
  detecta el cambio porque la referencia es distinta (ver *Pipes*).

Para casos simples alcanza con esto. Cuando el estado crece mucho, existen
librerías como NgRx (con su `SignalStore`), que siguen la misma idea con más
reglas.

**Fachada** (*facade*). Cuando una pantalla necesita hablar con varios
servicios, una fachada los reúne detrás de una sola clase:

```ts
@Injectable({ providedIn: 'root' })
export class HeroesFacade {
  private readonly store = inject(HeroStore)
  private readonly notifications = inject(Notifications)

  readonly heroes = this.store.all
  readonly total = this.store.total

  recruit(name: string) {
    this.store.add(name)
    this.notifications.show(`${name} se unió al grupo`)
  }
}
```

El componente sólo conoce `HeroesFacade` y sus acciones con nombre de negocio
(`recruit`). Si mañana los héroes vienen de un servidor, cambia la fachada y no
los componentes. Es como la recepción de un hotel: pides "una habitación" y no
necesitas hablar con limpieza, cocina y reservas por separado.

### Módulos

Un **`NgModule`** agrupaba piezas relacionadas (componentes, directivas,
pipes) y decía qué se podía usar fuera:

```ts
@NgModule({
  declarations: [OldList],
  imports: [CommonModule],
  exports: [OldList],
})
export class LegacyModule {}
```

Las diapositivas le dan tres funciones: organizar la aplicación, encapsular
dependencias y facilitar la carga bajo demanda. Hoy las tres se resuelven de
otra forma:

| Función                 | Con `NgModule` (legacy)          | Hoy, con *standalone*                                    |
| ----------------------- | -------------------------------- | -------------------------------------------------------- |
| Organizar               | Un módulo por funcionalidad      | Carpetas por funcionalidad                               |
| Encapsular dependencias | `imports` y `exports` del módulo | Cada componente declara sus `imports`                    |
| Carga bajo demanda      | `loadChildren` con un módulo     | `loadComponent` o `loadChildren` con un archivo de rutas |
| Arrancar la app         | `AppModule` y `bootstrapModule`  | `bootstrapApplication(App, appConfig)`                   |

**Componentes *standalone*.** Cada componente dice qué necesita en su propio
`imports`, sin un módulo intermedio. Es más fácil de leer: abres el archivo y
ves todas sus dependencias. Desde Angular 19, todo componente es *standalone*
por defecto; para usar el estilo antiguo hay que escribir
`standalone: false`.

> **Legacy:** vas a encontrar `NgModule` en proyectos existentes. Los
> componentes *standalone* pueden importar un `NgModule` y al revés, así que
> se migra de a poco. Angular trae una migración:
> `ng generate @angular/core:standalone`.

No confundas estos módulos con los **módulos de JavaScript** del [Módulo 7](01-typescript-intro#módulo-7-módulos-import-y-export)
(`import`/`export` entre archivos). Esos siguen siendo la base de todo; lo que
pasó de moda es `NgModule`.

### Pipes

Un **pipe** transforma un valor **sólo para mostrarlo**, sin cambiar el dato
original. Se escribe con `|` en la plantilla:

```html
{{ hero.name | uppercase }}            <!-- GERALT -->
{{ price | currency: 'EUR' }}          <!-- €1,500.00 -->
{{ today | date: 'dd/MM/yyyy' }}       <!-- 06/10/2026 -->
{{ ratio | percent }}                  <!-- 75% -->
```

Otros que vienen con Angular: `lowercase`, `titlecase`, `number`, `json`,
`slice`, `keyvalue` y `async`.

**Pipe propio:**

```ts
@Pipe({ name: 'powerLevel' })
export class PowerLevelPipe implements PipeTransform {
  transform(power: number): string {
    if (power >= 90) return 'Legendario'
    if (power >= 70) return 'Fuerte'
    return 'Normal'
  }
}
```

```html
{{ hero.power | powerLevel }}   <!-- Legendario -->
```

**Puros e impuros:**

| Tipo                   | Cuándo se vuelve a ejecutar              | Costo |
| ---------------------- | ---------------------------------------- | ----- |
| Puro (por defecto)     | Sólo si el valor de entrada cambia       | Bajo  |
| Impuro (`pure: false`) | En cada revisión de cambios de la página | Alto  |

Un pipe puro recuerda el último resultado: si recibe el mismo valor, no
recalcula. Eso es la "optimización de rendimiento" de la diapositiva.

La trampa: con un array u objeto, "cambiar" significa **ser otro array**. Si
haces `heroes.push(nuevo)`, es el mismo array con un elemento más, y un pipe
puro **no se entera**. Por eso los servicios usan
`update(list => [...list, nuevo])`: crea un array nuevo.

Un pipe impuro sí se entera de un `push`, pero se ejecuta muchísimas veces.

**Ordenar y filtrar.** La diapositiva lo menciona, pero hacerlo con pipes es
una mala costumbre: necesitarían ser impuros para ver cambios internos y se
ejecutarían todo el tiempo. Angular no trae pipes para filtrar u ordenar justo
por eso. Lo recomendado es un `computed`, que sólo recalcula cuando cambia la
lista:

```ts
protected readonly sorted = computed(() =>
  [...this.facade.heroes()].sort((a, b) => a.name.localeCompare(b.name)),
)
```

Usa pipes para **formatear** (fechas, monedas, textos) y `computed` para
**ordenar, filtrar o calcular**.

### Errores comunes

- Poner lógica de negocio en los componentes en vez de en servicios.
- Hacer que un componente presentacional inyecte servicios: deja de ser
  reutilizable.
- Escribir `*ngIf` o `*ngFor` en código nuevo. Usa `@if` y `@for`.
- Olvidar `track` en `@for`, o usar `track $index` cuando la lista cambia de
  orden: Angular redibuja de más.
- Exponer el *signal* modificable de un servicio: cualquier componente puede
  cambiar el estado sin pasar por los métodos.
- Modificar un array con `push` y esperar que un pipe puro o un `computed` se
  actualice.
- Confiar en un *guard* como seguridad: los datos se protegen en el servidor.
- Confundir `NgModule` con los módulos de JavaScript.

### Resumen

Angular es un framework: trae reactividad, rutas, HTTP, formularios y
herramientas, y saca una versión mayor cada seis meses con todos sus paquetes
en el mismo número. Se construye con seis bloques. Los **componentes** dibujan
la pantalla y se combinan de lo pequeño a lo grande; los inteligentes usan
servicios y los presentacionales sólo reciben y avisan. Las **rutas** cambian
de página, cargan código bajo demanda y controlan el acceso. Las
**directivas** cambian elementos; el *control flow* (`@if`, `@for`) reemplaza
a `*ngIf` y `*ngFor`. Los **servicios** guardan lógica y estado, con
*signals* y, si hace falta, una fachada. Los **`NgModule`** quedaron como
legacy frente a los componentes *standalone*. Los **pipes** formatean valores;
para ordenar o filtrar, mejor `computed`.

### Preguntas de entrevista (senior)

#### 1. ¿SPA, SSR o SSG? ¿Cómo decides?

**Respuesta:**

Según quién necesita ver la página y qué tan seguido cambia. Una app detrás de
un login (un panel de administración) no necesita aparecer en buscadores: SPA
es lo más simple. Páginas públicas con datos que cambian (un catálogo con
precios) se benefician de SSR: el usuario y los buscadores reciben contenido
de inmediato. Contenido que casi no cambia (documentación, una landing) va
mejor con SSG (*prerender*): se genera una vez y se sirve como archivo fijo,
sin costo de servidor por visita. En Angular no hay que elegir para toda la
app: cada ruta define su forma. El costo de SSR es operar un servidor y
cuidar el código que sólo funciona en el navegador (`window`, `localStorage`).

#### 2. ¿Por qué separar componentes inteligentes y presentacionales?

**Respuesta:**

Porque separa **qué se muestra** de **de dónde salen los datos**. Un
componente presentacional recibe datos por `input()` y avisa por `output()`:
se puede reutilizar en otra pantalla, probar pasándole datos de ejemplo, y
mostrar en un catálogo de componentes sin levantar servicios. El inteligente
concentra la conexión con servicios, así que cuando cambia la fuente de datos
se toca un solo lugar. No es una regla absoluta: un componente que sólo se usa
una vez y es pequeño puede inyectar un servicio sin problema. El riesgo
contrario es pasar datos por cinco niveles de `input()`; ahí conviene que un
componente intermedio inyecte el servicio.

#### 3. ¿Qué ganas al pasar de `*ngIf`/`*ngFor` a `@if`/`@for`?

**Respuesta:**

Varias cosas. No hay que importar nada: los bloques son parte de la plantilla.
`@for` exige `track`, así que nadie olvida decirle a Angular cómo reconocer
cada elemento, que era un problema de rendimiento frecuente con `*ngFor`.
Trae `@empty` y `@else` sin trucos con `ng-template`. Funciona mejor con los
tipos: dentro de `@if (hero(); as h)`, Angular sabe que `h` existe. Y
`*ngIf`, `*ngFor` y `*ngSwitch` están obsoletas desde la 20, así que el código
nuevo no debería usarlas. Para proyectos existentes hay una migración
automática.

#### 4. ¿Cuándo alcanza con un servicio con *signals* y cuándo usarías NgRx?

**Respuesta:**

Un servicio con un *signal* privado, métodos para modificarlo y `computed`
para lo derivado alcanza para la mayoría de las apps: es simple y no agrega
dependencias. Una librería como NgRx tiene sentido cuando el estado es grande
y lo tocan muchas partes, cuando el equipo necesita reglas estrictas sobre
cómo se modifica, o cuando hacen falta herramientas para ver la historia de
cambios. La señal de alarma es repetir el mismo patrón a mano en muchos
servicios. Antes de saltar a una librería, conviene ordenar lo que hay:
estado privado, cambios sólo por métodos y una fachada por funcionalidad.

#### 5. Un proyecto grande usa `NgModule`. ¿Lo migras a *standalone*?

**Respuesta:**

Sí, pero de a poco y sin frenar el trabajo. Los dos estilos conviven: un
componente *standalone* puede importar un `NgModule` y un `NgModule` puede
importar un componente *standalone*. Angular trae una migración
(`ng generate @angular/core:standalone`) que se ejecuta por partes:
convertir componentes, quitar módulos que ya no hacen falta y pasar el
arranque a `bootstrapApplication`. Conviene empezar por las piezas
compartidas (botones, tarjetas) y seguir por funcionalidad, con las pruebas
pasando en cada paso. Lo que se gana: dependencias visibles en cada
componente, menos archivos y carga bajo demanda más fina.

#### 6. Un pipe puro no se actualiza después de agregar un elemento a la lista. ¿Por qué y cómo lo resuelves?

**Respuesta:**

Porque un pipe puro sólo se vuelve a ejecutar si el valor de entrada es
**otro**. Con `heroes.push(nuevo)` el array es el mismo (la misma referencia),
así que para Angular no cambió nada. La solución correcta es no modificar el
array: crear uno nuevo (`[...heroes, nuevo]`, o `signal.update(...)` en un
servicio). Marcar el pipe como impuro "lo arregla", pero lo ejecuta en cada
revisión de cambios y puede volver lenta la pantalla. Si el pipe ordena o
filtra, lo mejor es reemplazarlo por un `computed`.

#### 7. ¿Cómo actualizas un proyecto de Angular 18 a la 22?

**Respuesta:**

De una versión mayor por vez: 18 → 19 → 20 → 21 → 22. Para cada salto se
consulta la guía oficial (`angular.dev/update-guide`), se ejecuta
`ng update @angular/core@19 @angular/cli@19` (y así con cada número), se
revisan los cambios que aplicaron las migraciones automáticas y se corren las
pruebas antes del siguiente salto. Las librerías de terceros también tienen
que soportar cada versión, así que conviene revisarlas antes de empezar. Saltar
varias versiones juntas mezcla todos los cambios y hace muy difícil saber qué
rompió qué.

<!-- /study-guide:section:angular-a1-building-blocks -->
