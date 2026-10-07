# Parte 2: Angular

Esta página es una parte de la [guía de estudio](study-guide); allí están el
mapa general y la ruta recomendada. La Parte 1, sobre TypeScript, está en
[01-typescript-intro](01-typescript-intro). Proyecto: `02-bases/`.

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

| Decorador            | Qué le dice a Angular                                              |
| -------------------- | ------------------------------------------------------------------ |
| `@Component`         | Es una pieza de pantalla, con su template                          |
| `@Directive`         | Agrega comportamiento a un elemento que ya existe                  |
| `@Pipe`              | Transforma un valor para mostrarlo (`{{ price \| currency }}`)     |
| `@Injectable`        | Es un servicio: Angular puede crearlo y entregarlo a quien lo pida |
| `@Input` / `@Output` | Datos que entran al componente / eventos que salen                 |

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

---

<!-- study-guide:section:angular-a2-ng-new -->
## Módulo A2: Crear un proyecto con `ng new`

Proyecto: `02-bases/`, generado con Angular CLI 22.

### El problema que resuelve

Un proyecto Angular necesita muchas piezas configuradas: el compilador, el
servidor para desarrollar, las pruebas, las rutas, el formato del código. Armar
todo a mano llevaría horas, y cada persona lo haría distinto. El comando
`ng new` lo genera en un minuto, con una configuración que ya es la
recomendada.

### Antes de empezar

- **Node.js**: Angular 22 pide Node `22.22.3` o superior de la rama 22,
  `24.15.0` o superior de la 24, o la 26 en adelante.
- **El CLI** (*Command Line Interface*, la herramienta de línea de comandos de
  Angular) se instala una vez en tu máquina:

  ```bash
  npm install -g @angular/cli
  ```

- **Dentro de un proyecto, `ng` usa la versión del proyecto.** Si tienes el CLI
  22.0.0 instalado en general, pero el proyecto trae el 22.2.2 en su
  `node_modules`, al ejecutar `ng` dentro del proyecto se usa el 22.2.2. Así
  cada proyecto se queda con su versión.

### El comando

```bash
ng new bases
```

Crea una carpeta llamada `bases` con el proyecto adentro.

- El nombre `bases` es el **nombre del proyecto**: aparece en `package.json` y
  en `angular.json`.
- La carpeta se puede llamar distinto con `--directory`:
  `ng new bases --directory 02-bases`. En este repositorio la carpeta lleva
  número (`02-bases`) para quedar ordenada junto a `01-typescript-intro`, y el
  proyecto se llama `bases`.
- Se ejecuta desde la raíz del repositorio, para que la carpeta nueva quede al
  lado de las otras.

**Para ver qué haría sin crear nada**, agrega `--dry-run`. Muestra la lista de
archivos y no escribe ninguno. Es útil para probar opciones.

### El flujo: qué pasa al ejecutarlo

```text
ng new bases
  │
  ├─ 1. Preguntas          (las que no pasaste como opciones)
  ├─ 2. Crea los archivos  (verás una línea CREATE por cada uno)
  ├─ 3. Instala paquetes   (npm install)
  └─ 4. Git                (sólo si la carpeta no está ya dentro de un repo)
```

1. **Preguntas.** Si ya diste una respuesta con una opción
   (`--style=css`), esa pregunta no se hace.
2. **Archivos.** El CLI escribe la estructura del proyecto (la tienes más
   abajo).
3. **Instalación.** Ejecuta `npm install` y crea `node_modules/` y
   `package-lock.json`. Se evita con `--skip-install`.
4. **Git.** Si la carpeta **no** está dentro de un repositorio, ejecuta
   `git init` y hace un primer commit. Si **ya** está dentro de uno, como
   `02-bases` dentro de `angular-ufh`, avisa que ya hay control de versiones y
   no hace nada. Por eso aquí no quedó un repositorio anidado. Se evita siempre
   con `--skip-git`.

### Las preguntas y qué elegimos

| Pregunta                                       | Opciones                                                                           | Elegimos                           |
| ---------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------- |
| Nombre del proyecto                            | El que quieras                                                                     | `bases`                            |
| Sistema de estilos                             | CSS, Tailwind CSS, Sass (SCSS), Sass (indentado), Less                             | CSS                                |
| Renderizado en servidor (SSR) y estático (SSG) | Sí o no                                                                            | No: SPA                            |
| Herramientas de IA (se pueden marcar varias)   | Ninguna, Agents.md, Claude, Cursor, Gemini, GitHub Copilot, JetBrains AI, Windsurf | Agents.md, Claude y GitHub Copilot |

**Sistema de estilos.** Define el tipo de archivo de estilos de cada
componente: `app.css` con CSS, `app.scss` con Sass. CSS es lo más simple y no
necesita herramientas extra. Sass y Less agregan variables y anidación;
Tailwind es otra forma de trabajar, con clases ya hechas. Se puede cambiar
después, pero a mano.

**SSR/SSG.** Contestar **no** deja una SPA, la forma por defecto (ver Módulo
A1). Contestar **sí** agrega cuatro archivos (`main.server.ts`, `server.ts`,
`app.config.server.ts` y `app.routes.server.ts`), paquetes de servidor en
`package.json` y cambios en `angular.json`. Si empiezas sin SSR y lo necesitas
más tarde, se agrega con `ng add @angular/ssr`.

**Herramientas de IA.** Cada asistente lee un archivo con instrucciones del
proyecto. Angular genera ese archivo con su lista de buenas prácticas, así el
asistente escribe Angular moderno y no el de hace cinco años:

| Elección       | Archivo que se crea               |
| -------------- | --------------------------------- |
| Agents.md      | `AGENTS.md`                       |
| Claude         | `.claude/CLAUDE.md`               |
| GitHub Copilot | `.github/copilot-instructions.md` |

Los tres archivos tienen **el mismo texto**: componentes *standalone*, *signals*
para el estado, `input()` y `output()` en lugar de decoradores, `@if` y `@for`
en lugar de `*ngIf` y `*ngFor`, `inject()` para los servicios. Son copias:
si editas una, las otras no cambian. Si no usas asistentes de IA, elige
"Ninguna".

Aparte, el CLI siempre crea `.vscode/mcp.json`, aunque elijas "Ninguna": es la
configuración del servidor MCP de Angular, que le da a los asistentes
compatibles herramientas del CLI.

**Lo que no pregunta, pero decide por ti.** En Angular 22 estas opciones ya
vienen resueltas y se cambian con una opción del comando:

| Qué decide                         | Valor por defecto | Cómo cambiarlo                        |
| ---------------------------------- | ----------------- | ------------------------------------- |
| Rutas                              | Activadas         | `--routing=false`                     |
| Detección de cambios sin `zone.js` | Sí (*zoneless*)   | `--zoneless=false`                    |
| Componentes sin módulos            | Sí (*standalone*) | —                                     |
| Herramienta de pruebas             | Vitest            | `--test-runner=karma`                 |
| Revisión estricta de tipos         | Activada          | `--strict=false`                      |
| Prefijo de las etiquetas           | `app`             | `--prefix=otro`                       |
| Plantilla y estilos en el `.ts`    | Archivos aparte   | `--inline-template`, `--inline-style` |

Las preguntas pueden cambiar entre versiones. Las opciones disponibles en la
tuya se ven con `ng new --help`.

**Todo en una sola línea.** Con opciones, el comando no pregunta nada y se
puede repetir igual en otra máquina:

```bash
ng new bases --directory 02-bases --style=css --ssr=false \
  --ai-config=agents --ai-config=claude --ai-config=copilot
```

### La estructura que queda

Una vista rápida; cada pieza se explica a fondo en los módulos siguientes.

```text
02-bases/
├── .angular/                  caché del compilador (se regenera, no se sube a git)
├── .claude/CLAUDE.md          instrucciones para Claude
├── .github/copilot-instructions.md   instrucciones para GitHub Copilot
├── .vscode/                   extensión recomendada, depuración, tareas y MCP
├── public/                    archivos que se copian tal cual (favicon.ico)
├── src/
│   ├── app/
│   │   ├── app.ts             componente raíz: la clase
│   │   ├── app.html           su plantilla
│   │   ├── app.css            sus estilos (vacío al principio)
│   │   ├── app.spec.ts        su prueba
│   │   ├── app.config.ts      configuración global de la aplicación
│   │   └── app.routes.ts      las rutas (vacías al principio)
│   ├── index.html             la única página HTML
│   ├── main.ts                el punto de entrada
│   └── styles.css             estilos globales
├── .editorconfig              reglas de formato para el editor
├── .prettierrc                reglas de formato para Prettier
├── .gitignore
├── AGENTS.md                  instrucciones para asistentes de IA
├── angular.json               cómo construir, servir y probar
├── package.json               paquetes y comandos
├── package-lock.json          versiones exactas instaladas
├── tsconfig.json              reglas de TypeScript comunes
├── tsconfig.app.json          reglas para el código de la aplicación
├── tsconfig.spec.json         reglas para las pruebas
└── README.md
```

**Cómo arranca la aplicación:**

```text
Navegador pide la página
   └─ index.html            tiene la etiqueta <app-root></app-root> vacía
        └─ main.ts          bootstrapApplication(App, appConfig)
             └─ App         el componente con selector 'app-root'
                            dibuja su plantilla dentro de <app-root>
```

- `main.ts` es muy corto: le dice a Angular "arranca con este componente y
  esta configuración".
- `app.config.ts` guarda los *proveedores* globales (servicios y funciones que
  se activan para toda la aplicación). Ahora tiene dos: el manejo de errores
  del navegador y las rutas.
- `app.routes.ts` es una lista de rutas vacía: la aplicación todavía tiene una
  sola pantalla.
- `app.html` viene con una página de bienvenida larga (unas 340 líneas de
  estilos y dibujos). Su propio comentario dice que se puede borrar completa.
  Ojo: `app.spec.ts` busca el texto `Hello, bases` en esa plantilla. Si la
  reemplazas, actualiza también la prueba.

**Los comandos** (a diferencia del proyecto 01, que usa Vite, aquí todo pasa
por el CLI de Angular):

| Comando                        | Qué hace                                                                   |
| ------------------------------ | -------------------------------------------------------------------------- |
| `npm start` (`ng serve`)       | Servidor de desarrollo en `http://localhost:4200/`, con recarga automática |
| `ng build`                     | Genera la versión final en `dist/bases/`                                   |
| `ng test`                      | Ejecuta las pruebas con Vitest                                             |
| `ng generate component nombre` | Crea un componente con sus archivos                                        |

Qué trae `package.json`: los paquetes `@angular/*` (el núcleo, las rutas, los
formularios), `rxjs` y `tslib` como dependencias; y como herramientas de
desarrollo, el CLI, el compilador, TypeScript, Vitest, `jsdom` (un navegador
simulado para las pruebas) y Prettier. **No hay `zone.js`**: la detección de
cambios se apoya en los *signals*. Qué es `package.json` y para qué sirve el
lockfile está en [Configuración del proyecto](01-typescript-intro#configuración-del-proyecto-packagejson-package-lockjson-y-tsconfigjson).

### `.editorconfig`: el mismo formato para todos

**El problema.** Dos personas editan el mismo archivo: una sangra con dos
espacios, la otra con tabuladores; una deja espacios al final de las líneas,
la otra no. En git eso aparece como cambios que no cambian nada. `.editorconfig`
es un archivo chico que le dice **al editor** cómo escribir, y funciona igual
en casi todos los editores.

```ini
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 2
insert_final_newline = true
trim_trailing_whitespace = true

[*.ts]
quote_type = single
ij_typescript_use_double_quotes = false

[*.md]
max_line_length = off
trim_trailing_whitespace = false
```

**Cómo se lee.** Los corchetes dicen **a qué archivos** se aplican las reglas
de abajo: `[*]` es todos, `[*.ts]` sólo los TypeScript, `[*.md]` sólo los
Markdown. Si dos bloques dicen cosas distintas, gana el que está más abajo.

| Regla                                         | Qué hace                                                                                                            |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `root = true`                                 | Es la regla de más arriba: el editor no busca otros `.editorconfig` en carpetas superiores                          |
| `charset = utf-8`                             | Guarda los archivos en UTF-8, para que las tildes y la ñ no se rompan                                               |
| `indent_style = space`                        | Sangra con espacios, no con tabuladores                                                                             |
| `indent_size = 2`                             | Cada nivel de sangría son dos espacios                                                                              |
| `insert_final_newline = true`                 | Termina cada archivo con una línea en blanco                                                                        |
| `trim_trailing_whitespace = true`             | Borra los espacios sobrantes al final de cada línea                                                                 |
| `quote_type = single` (en `.ts`)              | Prefiere comillas simples                                                                                           |
| `ij_typescript_use_double_quotes = false`     | Lo mismo, pero para los editores de JetBrains (WebStorm, IntelliJ): el prefijo `ij_` es de ellos                    |
| `max_line_length = off` (en `.md`)            | En Markdown no hay largo máximo de línea                                                                            |
| `trim_trailing_whitespace = false` (en `.md`) | En Markdown **no** borra espacios al final: dos espacios seguidos al final de una línea significan "salto de línea" |

La última regla es la razón por la que `.md` tiene su propio bloque: lo que en
código es basura, en Markdown puede tener significado.

**Quién la lee.** El editor, mientras escribes. Algunos la entienden solos
(los de JetBrains); otros necesitan una extensión: en VS Code es **EditorConfig
for VS Code** (`editorconfig.editorconfig`). Sin ella, el archivo está pero
nadie lo aplica. Ojo: `.vscode/extensions.json` de este proyecto sólo
recomienda la extensión de Angular, no esta.

**¿Y `.prettierrc`?** Es otra herramienta con una idea parecida. `.editorconfig`
guía al editor **mientras escribes**; Prettier **reescribe** el archivo con un
formato fijo cuando lo ejecutas (o al guardar, si el editor lo tiene
configurado). Este proyecto trae las dos y no se contradicen: las dos piden
comillas simples. `.prettierrc` agrega dos cosas: el largo de línea
(`printWidth: 100`) y que los `.html` se lean con el formato de Angular
(`parser: "angular"`), para que entienda `@if` y `@for`.

**Qué ganas.** Menos ruido en los commits y menos discusiones de estilo. Si
cambias una regla, hazlo en el archivo y avisa al equipo: el formato de todo el
proyecto cambia con ella.

### `angular.json`: el panel de control del CLI

`angular.json` le dice al CLI **cómo** construir, servir y probar el proyecto.
Cuando escribes `ng build`, el CLI abre este archivo y busca la receta.

```jsonc
{
  "$schema": "./node_modules/@angular/cli/lib/config/schema.json",
  "version": 1,
  "cli": { "packageManager": "npm" },
  "newProjectRoot": "projects",
  "projects": {
    "bases": {
      "projectType": "application",
      "root": "",
      "sourceRoot": "src",
      "prefix": "app",
      "architect": {
        "build": { "builder": "@angular/build:application", /* ... */ },
        "serve": { "builder": "@angular/build:dev-server",  /* ... */ },
        "test":  { "builder": "@angular/build:unit-test" }
      }
    }
  }
}
```

**Arriba del todo:**

- `$schema`: le da al editor la lista de opciones válidas, para autocompletar y
  avisar de errores de escritura.
- `cli.packageManager`: el gestor que usa el CLI (`npm`).
- `newProjectRoot`: dónde se crearían proyectos adicionales dentro de este
  mismo espacio de trabajo (`projects/`). Un `angular.json` puede describir
  **varios proyectos**; en este repositorio cada carpeta numerada es su propio
  espacio con un solo proyecto.

**Dentro de `projects.bases`:**

| Campo         | Valor         | Qué significa                                       |
| ------------- | ------------- | --------------------------------------------------- |
| `projectType` | `application` | Es una aplicación (la otra opción es una librería)  |
| `root`        | `""`          | El proyecto está en la raíz de la carpeta           |
| `sourceRoot`  | `src`         | Dónde está el código                                |
| `prefix`      | `app`         | Los selectores empiezan con `app-`, como `app-root` |

**`architect`: las tareas.** Cada tarea tiene un *builder*, que es el programa
que hace el trabajo. `angular.json` sólo le pasa las opciones.

| Tarea   | Comando    | Builder                      | Qué hace                          |
| ------- | ---------- | ---------------------------- | --------------------------------- |
| `build` | `ng build` | `@angular/build:application` | Compila y empaqueta la aplicación |
| `serve` | `ng serve` | `@angular/build:dev-server`  | Servidor de desarrollo            |
| `test`  | `ng test`  | `@angular/build:unit-test`   | Ejecuta las pruebas (Vitest)      |

**Opciones de `build`:**

| Opción     | Valor               | Qué hace                                                    |
| ---------- | ------------------- | ----------------------------------------------------------- |
| `browser`  | `src/main.ts`       | Por dónde empieza: el punto de entrada                      |
| `tsConfig` | `tsconfig.app.json` | Qué reglas de TypeScript usar                               |
| `assets`   | carpeta `public`    | Copia todo lo que hay en `public/` a la salida, sin tocarlo |
| `styles`   | `src/styles.css`    | Los estilos globales que se cargan en toda la aplicación    |

**Configuraciones: producción y desarrollo.** Las opciones de arriba sirven
para las dos; cada configuración agrega o cambia algunas.

| Configuración | Se usa con               | Qué hace                                                                         |
| ------------- | ------------------------ | -------------------------------------------------------------------------------- |
| `production`  | `ng build` (por defecto) | Código reducido y optimizado, nombres de archivo con huella, y límites de tamaño |
| `development` | `ng serve` (por defecto) | Sin optimizar, con mapas del código para depurar en el navegador                 |

Para construir sin optimizar: `ng build --configuration development`.

- **`outputHashing: all`**: agrega una huella al nombre de cada archivo
  (`main-GW7WULDQ.js`). Si el contenido cambia, la huella cambia, y el
  navegador descarga la versión nueva en lugar de usar una vieja guardada.
- **`budgets`** (presupuestos de tamaño): ponen un tope al peso de la
  aplicación. Con el proyecto recién creado, el código inicial pesa unos 216 kB
  (59 kB al transferirse). Los límites son:

  | Qué mide                      | Avisa desde | Falla desde |
  | ----------------------------- | ----------- | ----------- |
  | Código inicial (`initial`)    | 500 kB      | 1 MB        |
  | Estilos de un componente      | 4 kB        | 8 kB        |

  Pasar el primer límite muestra una **advertencia**. Pasar el segundo
  **hace fallar** `ng build`. Sirve para que la aplicación no engorde sin que
  nadie se dé cuenta.

Casi nunca editas `angular.json` a mano al principio: comandos como
`ng generate` y `ng add` lo modifican por ti. Lo que sí vas a tocar con el
tiempo: agregar estilos globales (`styles`), carpetas de archivos (`assets`) y
ajustar los presupuestos.

**Comparación con el proyecto 01.** `01-typescript-intro` no tiene
`angular.json`: Vite funciona con sus valores por defecto y los comandos
vienen de `scripts` en `package.json`. En Angular, `angular.json` cumple ese
papel y los comandos pasan por `ng`.

### Los `tsconfig`: tres archivos en lugar de uno

El proyecto 01 tiene un solo `tsconfig.json`. Aquí hay tres, y se relacionan
así:

```text
tsconfig.json              reglas comunes (la base)
   ├── tsconfig.app.json   código de la aplicación  → lo usa ng build y ng serve
   └── tsconfig.spec.json  pruebas                  → lo usa ng test
```

- **`tsconfig.json`** tiene las reglas que valen para todo. Por sí solo **no
  revisa ningún archivo**: dice `"files": []` y sólo apunta a los otros dos con
  `references`. Por eso un `npx tsc` en la raíz del proyecto no hace nada.
- **`tsconfig.app.json`** hereda de la base (`extends`) y agrega: revisar
  `src/**/*.ts`, **excluir** las pruebas (`*.spec.ts`) y `"types": []`, que
  significa "no cargues tipos globales de más".
- **`tsconfig.spec.json`** hereda de la base y agrega: revisar sólo las
  pruebas y cargar `vitest/globals`, que hace que `describe`, `it` y `expect`
  existan sin importarlos.

Separarlos tiene sentido: las pruebas necesitan palabras globales
(`describe`, `it`) que no deberían existir en el código de la aplicación, y el
código final no debe incluir las pruebas.

Para revisar los tipos sin construir: `npx tsc -p tsconfig.app.json --noEmit`.
La forma habitual es `ng build`, que además revisa las plantillas HTML (más
abajo).

**Las reglas de la base, en simple:**

| Opción                               | Qué hace                                                                                                  |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `noImplicitOverride`                 | Al sobrescribir un método del padre hay que escribir `override` (ver herencia en el Módulo 8)             |
| `noPropertyAccessFromIndexSignature` | Si un objeto es un diccionario (`Record<string, number>`), se lee con `d['x']` y no con `d.x`             |
| `noImplicitReturns`                  | Una función no puede devolver un valor en unos caminos y nada en otros                                    |
| `noFallthroughCasesInSwitch`         | Igual que en el proyecto 01                                                                               |
| `skipLibCheck`                       | Igual que en el proyecto 01                                                                               |
| `isolatedModules`                    | Cada archivo debe poder compilarse solo, porque la herramienta los compila uno por uno                    |
| `experimentalDecorators`             | Angular usa los decoradores clásicos (Módulo 10); aquí ya viene activado                                  |
| `importHelpers`                      | Las funciones auxiliares que TypeScript necesita se toman de `tslib` en lugar de copiarse en cada archivo |
| `target: ES2022`, `module: preserve` | Deja los `import` y `export` como están: el empaquetador se encarga de unirlos                            |

**`angularCompilerOptions`: sólo en Angular.** Son reglas para el compilador de
Angular, que entiende las plantillas HTML:

- `strictInjectionParameters`: error si Angular no sabe qué entregar en una
  inyección.
- `strictInputAccessModifiers`: error si desde una plantilla le pasas un dato a
  un `input` marcado como privado, protegido o de sólo lectura.
- `enableI18nLegacyMessageIdFormat: false`: para las traducciones (i18n) usa
  el formato nuevo de identificadores. No se toca.

Además hay una regla que **no está escrita pero está activa**:
`strictTemplates`. Con ella, Angular revisa los tipos **dentro de las
plantillas**: si escribes `{{ user().nme }}` en vez de `name`, `ng build` lo
marca como error. TypeScript solo no puede hacerlo: no sabe leer HTML.

**Qué cambia respecto al proyecto 01:**

| Tema                      | `01-typescript-intro` (Vite)                               | `02-bases` (Angular CLI)                                                        |
| ------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Archivos                  | Uno                                                        | Tres: base, aplicación y pruebas                                                |
| Quién compila             | Vite; `tsc` sólo revisa (`noEmit`)                         | El CLI de Angular, que además entiende las plantillas                           |
| Cómo se revisan los tipos | `npx tsc`                                                  | `ng build`                                                                      |
| `target`                  | `es2023`                                                   | `ES2022`                                                                        |
| `module`                  | `esnext` con `moduleResolution: bundler`                   | `preserve`                                                                      |
| `lib`                     | `ES2023` y `DOM`, escrito a mano                           | No se escribe: usa los valores por defecto                                      |
| `types`                   | `vite/client`                                              | `[]` en la aplicación, `vitest/globals` en las pruebas                          |
| Importar tipos            | `verbatimModuleSyntax`: `import type` es obligatorio       | No: `import { Hero } from './hero'` funciona                                    |
| Reglas extra              | `noUnusedLocals`, `noUnusedParameters`                     | `noImplicitOverride`, `noPropertyAccessFromIndexSignature`, `noImplicitReturns` |
| Decoradores               | `experimentalDecorators` agregado a mano para el Módulo 10 | Ya viene activado                                                               |
| Opciones de Angular       | No hay                                                     | `angularCompilerOptions` y `strictTemplates`                                    |

Qué significa en la práctica para los ejemplos: en `02-bases` no hace falta
`import type`, una variable sin usar no rompe el build, y hay que escribir
`override` al sobrescribir. Ninguno de los dos proyectos declara `strict`:
TypeScript 6.0 lo activa por defecto.

### Errores comunes

- Ejecutar `ng new` dentro de una carpeta que ya está en un repositorio y
  esperar que cree otro: no lo hace.
- Cambiar el nombre de la carpeta y creer que cambió el del proyecto: el nombre
  que usan los comandos está en `angular.json` (`bases`), no en la carpeta.
- Activar SSR "por si acaso": agrega un servidor y más archivos que mantener.
  Si hace falta después, se agrega con `ng add @angular/ssr`.
- Editar sólo uno de los tres archivos de instrucciones para IA y creer que
  los demás se actualizaron.
- Ejecutar `npx tsc` en la raíz y creer que se revisó todo: no revisa nada.
  Usa `ng build`.
- Borrar `app.html` y olvidar que `app.spec.ts` busca `Hello, bases`.
- Ignorar una advertencia de presupuesto hasta que se vuelve un error y
  rompe el build.

### Resumen

`ng new bases` pregunta, crea los archivos, instala los paquetes y, si no hay
repositorio, lo inicia. Aquí elegimos CSS, SPA y archivos de instrucciones
para Claude, GitHub Copilot y `AGENTS.md`; lo demás (rutas, sin `zone.js`,
Vitest, revisión estricta) viene resuelto. El proyecto arranca desde
`index.html` y `main.ts`, que levanta el componente `App`. `angular.json`
define las tareas (`build`, `serve`, `test`), qué herramienta ejecuta cada una
y sus configuraciones de producción y desarrollo, con límites de tamaño.
Los tres `tsconfig` separan las reglas comunes, las de la aplicación y las de
las pruebas, y se suman las reglas propias de Angular para revisar plantillas.

### Preguntas de entrevista (senior)

#### 1. ¿Qué hace `ng new` y qué decisiones tomas al crear un proyecto?

**Respuesta:**

Genera el espacio de trabajo y la aplicación inicial, instala los paquetes y,
si la carpeta no está en un repositorio, inicia git con un primer commit. Las
decisiones que pesan después son tres. **SSR o SPA**: SPA es más simple y
suficiente detrás de un login; SSR conviene para páginas públicas que deben
aparecer en buscadores, y se puede agregar después con `ng add @angular/ssr`.
**Estilos**: CSS plano o Sass; Tailwind si el equipo ya trabaja así. **Pruebas**:
Vitest es el valor por defecto actual; Karma sigue disponible. Para que la
creación se pueda repetir en otra máquina, o en un script, se pasan todas las
respuestas como opciones, y con `--dry-run` se revisa antes de escribir nada.

#### 2. ¿Qué es un *builder* y cómo se relaciona `angular.json` con `ng build`?

**Respuesta:**

`angular.json` no compila nada: describe tareas. Cada tarea (`build`, `serve`,
`test`) apunta a un *builder*, que es el programa que hace el trabajo
(`@angular/build:application` para construir), y le pasa opciones y
configuraciones. Al escribir `ng build`, el CLI busca la tarea `build` del
proyecto, mezcla las opciones base con las de la configuración elegida
(`production` por defecto) y llama al builder. Eso permite cambiar de
herramienta sin cambiar los comandos del equipo, y agregar tareas propias.
También por eso `ng serve` y `ng build` pueden usar la misma base con
configuraciones distintas.

#### 3. ¿Para qué sirven los *budgets* y qué pasa cuando se superan?

**Respuesta:**

Son límites de tamaño que el build revisa. Cada uno tiene dos umbrales: al
superar el de **advertencia**, `ng build` avisa; al superar el de **error**,
el build falla. Por defecto, el código inicial avisa a los 500 kB y falla a
1 MB, y los estilos de un componente, a los 4 kB y 8 kB. Su valor está en la
integración continua: una dependencia que sube el peso a escondidas rompe el
build en lugar de llegar a producción. Conviene ajustarlos a la realidad de la
aplicación (un límite que siempre se ignora no sirve), y recordar que el
presupuesto `initial` sólo mide el código que se descarga al abrir la página:
lo que se carga bajo demanda no cuenta ahí.

#### 4. ¿Por qué hay tres archivos `tsconfig` y qué pasa si ejecutas `tsc` a secas?

**Respuesta:**

Porque el código de la aplicación y el de las pruebas necesitan reglas
distintas. La base tiene lo común; `tsconfig.app.json` revisa `src/` sin las
pruebas y no carga tipos globales extra; `tsconfig.spec.json` revisa las
pruebas y agrega los globales de Vitest. Así `describe` o `it` no se pueden
usar por accidente en la aplicación, y el build no incluye pruebas. La base
declara `"files": []` con referencias, de modo que `tsc` en la raíz no revisa
nada y termina sin quejarse, lo que puede dar una falsa tranquilidad. Se usa
`ng build`, o `tsc -p tsconfig.app.json --noEmit`.

#### 5. ¿Qué revisa el compilador de Angular que TypeScript solo no revisa?

**Respuesta:**

Las plantillas. TypeScript sólo entiende archivos `.ts`; el HTML de un
componente es para él un texto. El compilador de Angular lee la plantilla y,
con `strictTemplates` (activo por defecto), revisa que las propiedades
existan, que los tipos de los `input()` coincidan con lo que se les pasa y que
los eventos reciban lo esperado. Un `{{ user().nme }}` falla al construir, no
cuando un usuario abre la pantalla. Además compila las plantillas por
adelantado, antes de entregar la aplicación, en lugar de hacerlo en el
navegador. Por eso en un proyecto Angular el chequeo de tipos de verdad es
`ng build`, no `tsc`.

<!-- /study-guide:section:angular-a2-ng-new -->
