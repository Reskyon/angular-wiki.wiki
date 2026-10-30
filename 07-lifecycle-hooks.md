# Parte 7: Lifecycle Hooks

Una aplicación pequeña para ver **cuándo** hace Angular cada cosa con un
componente: cuándo lo crea, cuándo lo revisa y cuándo lo destruye. Esos
momentos se llaman **hooks del ciclo de vida** (*lifecycle hooks*): métodos que
Angular llama por ti y donde puedes enganchar tu código. Es una aplicación
Angular 22 creada con `ng new`, con Tailwind CSS y daisyUI, igual que la
[Parte 5: Pipes App](05-pipes-app). Tiene tres páginas (`Home`, `About` y
`Contact`) y un navbar para pasar de una a otra. La página de inicio muestra una
tabla con cada hook y su descripción, y además escribe en la consola del
navegador una línea de color por cada uno cuando se ejecuta.

**Proyecto:** `07-lifecycle-hooks/`. **Sitio publicado:**
[angular-lifecycle.reskyon.com](https://angular-lifecycle.reskyon.com/). Ábrelo
con la consola del navegador a la vista. Para correrlo en local usa `npm start`
dentro de la carpeta (`http://localhost:4200/`).

Esta página va creciendo: cada módulo nuevo se agrega al final. Por ahora cubre
el orden de los hooks, de los `effect` y de los callbacks de render.

**Qué vas a aprender:**

- **El orden de los hooks.** Qué se ejecuta primero, qué se ejecuta una sola vez
  y qué se repite en cada revisión
  ([Módulo LH1](#módulo-lh1-el-orden-de-los-hooks-del-ciclo-de-vida)).

Cada módulo sigue el mismo orden: el problema que resuelve, el código del
repositorio, cómo funciona por dentro, errores comunes y preguntas de
entrevista con su respuesta.

Esta página es una parte de la [guía de estudio](study-guide); allí están el
mapa general y la ruta recomendada. Conviene haber visto antes la
[Parte 6: Reactive Forms App](06-reactive-forms-app).

---

<!-- study-guide:section:lifecycle-lh1-hook-order -->

## Módulo LH1: El orden de los hooks del ciclo de vida

### El problema

Cuando abres una página, Angular crea el componente, le pasa datos, dibuja su
plantilla y la revisa una y otra vez mientras algo cambia. Si no sabes en qué
momento ocurre cada paso, acabas pidiendo una cosa antes de que exista: leer un
dato que todavía no llegó, o tocar un elemento que aún no está en pantalla.

Los hooks son los puntos de ese recorrido donde Angular te avisa. Cada uno es
un método con un nombre fijo que escribes en la clase del componente.

### El código del repositorio

Los textos viven en un solo lugar,
[`home.constants.ts`](https://github.com/Reskyon/angular-ufh/blob/main/07-lifecycle-hooks/src/app/home/constants/home.constants.ts),
y de ahí salen tanto la tabla de la página como las líneas de la consola:

```ts
export const NG_LIFECYCLE_HOOKS = {
  ngOnInit: "Runs once, after Angular sets the component's inputs",
  ngOnChanges: 'Runs every time an input property changes (and once before ngOnInit)',
  ngDoCheck: 'Runs on every change detection pass',
  // ... un texto por cada hook, de ngAfterContentInit a onCleanup
}
```

Para escribir en la consola con color,
[`log.utils.ts`](https://github.com/Reskyon/angular-ufh/blob/main/07-lifecycle-hooks/src/app/shared/utils/log.utils.ts)
tiene una clase pequeña:

```ts
export class ConsoleLogger {
  static format = (name: string, message: string = '', color: string = '#bada55') => {
    console.log(`%s %c%s`, name, `color: ${color}; font-weight: bold;`, message)
  }
}
```

El nombre sale como texto normal y el mensaje en color (verde por defecto). El
color va al final para poder omitirlo.

[`home-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/07-lifecycle-hooks/src/app/home/pages/home-page/home-page.component.ts)
implementa los hooks y cada uno llama a `ConsoleLogger.format` con su nombre y
su texto (aquí se omiten los comentarios que lleva cada método):

```ts
export class HomePageComponent
  implements
    OnInit,
    OnChanges,
    DoCheck,
    AfterContentInit,
    AfterContentChecked,
    AfterViewInit,
    AfterViewChecked,
    OnDestroy
{
  hooks = Object.entries(NG_LIFECYCLE_HOOKS)

  constructor() {
    ConsoleLogger.format('Constructor', 'Constructor called')
  }

  basicEffect = effect((onCleanup) => {
    ConsoleLogger.format('effect', NG_LIFECYCLE_HOOKS.effect)
    onCleanup(() => {
      ConsoleLogger.format('onCleanup', NG_LIFECYCLE_HOOKS.onCleanup)
    })
  })

  ngOnInit() {
    ConsoleLogger.format('ngOnInit', NG_LIFECYCLE_HOOKS.ngOnInit)
  }
  // ... ngOnChanges, ngDoCheck, ngAfterContentInit, ngAfterContentChecked,
  //     ngAfterViewInit y ngAfterViewChecked, igual que ngOnInit

  afterNextRenderEffect = afterNextRender(() => {
    ConsoleLogger.format('afterNextRender', NG_LIFECYCLE_HOOKS.afterNextRender)
  })

  afterEveryRenderEffect = afterEveryRender(() => {
    ConsoleLogger.format('afterEveryRender', NG_LIFECYCLE_HOOKS.afterEveryRender)
  })

  ngOnDestroy() {
    ConsoleLogger.format('ngOnDestroy', NG_LIFECYCLE_HOOKS.ngOnDestroy)
  }
}
```

La plantilla recorre `hooks` con `@for` y dibuja una fila por cada par
nombre y descripción, así que la tabla y la consola nunca se contradicen.

`implements` no hace falta para que Angular llame al método (lo busca por su
nombre), pero así el compilador avisa si falta o si lo escribes mal.
`effect`, `afterNextRender` y `afterEveryRender` no son interfaces: son
funciones que registran un callback y se llaman al crear el componente.

### El orden

Abre la página de inicio y mira la consola. Verás solo los nombres, en este
orden (a cada uno lo acompaña su frase):

```text
Constructor
ngOnInit
ngDoCheck
effect
ngAfterContentInit
ngAfterContentChecked
ngAfterViewInit
ngAfterViewChecked
afterNextRender
afterEveryRender
```

Después, cada vez que algo cambia en la página, se repiten `ngDoCheck`,
`ngAfterContentChecked`, `ngAfterViewChecked` y `afterEveryRender`. Si no
cambia nada, no se repiten (la app no usa `zone.js`, así que Angular no revisa
por su cuenta). `onCleanup` y `ngOnDestroy` aparecen al salir de la página, y
`onCleanup` también antes de que el `effect` vuelva a ejecutarse.

`ngOnChanges` no aparece. Lo explica la tabla de abajo.

| Hook                    | Cuándo se ejecuta                                          | Cuántas veces |
| ----------------------- | ---------------------------------------------------------- | ------------- |
| `constructor`           | Angular crea la instancia, antes que cualquier hook        | Una           |
| `ngOnChanges`           | Cambia un `input()`; también justo antes de `ngOnInit`     | Cada cambio   |
| `ngOnInit`              | Ya están asignados los inputs                              | Una           |
| `ngDoCheck`             | En cada revisión de cambios                                | Muchas        |
| `effect`                | Al empezar y cada vez que cambia una señal que lee; ocurre durante la detección de cambios | Una y cada cambio |
| `ngAfterContentInit`    | Quedó inicializado el contenido proyectado (`<ng-content>`) | Una          |
| `ngAfterContentChecked` | Tras cada revisión del contenido proyectado                | Muchas        |
| `ngAfterViewInit`       | Quedaron inicializados la vista del componente y sus hijos | Una           |
| `ngAfterViewChecked`    | Tras cada revisión de la vista                             | Muchas        |
| `afterNextRender`       | La próxima vez que la página se dibuja en el DOM           | Una           |
| `afterEveryRender`      | Cada vez que la página se dibuja en el DOM                 | Muchas        |
| `onCleanup`             | Antes de que el `effect` se repita y cuando se destruye    | Cada limpieza |
| `ngOnDestroy`           | Justo antes de que Angular destruya el componente          | Una           |

### Cómo funciona por dentro

Piensa en un restaurante. El **constructor** es abrir la mesa; **`ngOnInit`**
es cuando el mesero ya tiene tu pedido y puede empezar a trabajar;
**`ngDoCheck`** es el mesero pasando a ver si cambió algo en tu mesa. Los hooks
`After…` son «ya se sirvieron los platos». La comparación se queda corta en
algo: el mesero pasa cuando él quiere, y Angular revisa la página cada vez que
algo puede haber cambiado, sin que tú lo pidas.

Tres ideas que conviene tener claras:

1. **El constructor no es un hook.** Es de TypeScript, no de Angular. Corre
   primero y todavía no hay inputs asignados; por eso el trabajo que depende de
   ellos va en `ngOnInit`.
2. **`ngOnChanges` necesita un input.** Se ejecuta cuando cambia una propiedad
   que el componente padre le pasa. `HomePageComponent` no tiene ningún
   `input()`, así que ese hook nunca se ejecuta aquí. Para verlo hay que darle
   un input al componente y cambiar su valor desde el padre.
3. **Salir de la página destruye el componente.** Si vas a `About` y vuelves a
   `Home`, Angular crea una instancia nueva: el constructor y `ngOnInit` corren
   otra vez desde cero. Antes de destruirla corre `ngOnDestroy`, que sirve para
   limpiar (cancelar suscripciones, quitar listeners).
4. **`effect` y `onCleanup` van juntos.** El `effect` se ejecuta cuando cambia
   una señal que lee. Lo que registres con `onCleanup` se ejecuta justo antes
   de la siguiente ejecución, así que sirve para cancelar lo que la anterior
   dejó pendiente (un `setTimeout`, por ejemplo).
5. **`afterNextRender` y `afterEveryRender` esperan al DOM.** Corren cuando la
   página ya está dibujada, por eso son el lugar para medir un elemento. La
   primera corre una vez; la segunda, en cada render, así que debe ser ligera.

### Errores comunes

- **Hacer en el constructor lo que debe ir en `ngOnInit`.** Pedir datos o leer
  inputs en el constructor falla, porque aún no están asignados.
- **Escribir trabajo pesado en `ngDoCheck`, `ngAfterContentChecked` o
  `ngAfterViewChecked`.** Corren en cada revisión; un cálculo largo ahí vuelve
  lenta toda la página.
- **Esperar `ngOnChanges` sin tener inputs.** No se ejecuta, y no es un error.
- **Medir el DOM en `ngOnInit` o en un `effect`.** Todavía no está dibujado;
  para eso están `afterNextRender` y `afterEveryRender`.
- **Olvidar el `implements`.** Si escribes `ngOnInt` en vez de `ngOnInit`,
  Angular nunca lo llama y nada avisa; con `implements OnInit` el compilador
  sí avisa.

### Resumen

- Orden de arranque: constructor, `ngOnInit`, `ngDoCheck`, `effect`,
  `ngAfterContentInit`, `ngAfterContentChecked`, `ngAfterViewInit`,
  `ngAfterViewChecked`, `afterNextRender`, `afterEveryRender`.
- `ngOnChanges` solo corre si el componente tiene inputs, y lo hace antes de
  `ngOnInit`.
- Los `…Init` corren una vez; los `…Check` y `ngDoCheck`, en cada revisión.
- Para limpiar: `ngOnDestroy` al destruir el componente y `onCleanup` en cada
  ejecución de un `effect`.

### Preguntas de entrevista

#### 1. ¿Qué diferencia hay entre el constructor y `ngOnInit`?

**Respuesta:**

El constructor lo llama JavaScript al crear la instancia y sirve para dejar
la clase lista; `ngOnInit` lo llama Angular una vez que los inputs ya tienen
valor. Todo lo que dependa de un input, de una petición inicial o de la
plantilla va en `ngOnInit`, nunca en el constructor.

#### 2. ¿Por qué `ngOnChanges` no se ejecuta en `HomePageComponent`?

**Respuesta:**

Porque ese hook solo se dispara cuando cambia un input recibido del padre, y
este componente no tiene ninguno. Si se le agrega un `input()` y el padre cambia
su valor, `ngOnChanges` se ejecuta, y lo hace también una vez justo antes de
`ngOnInit`.

#### 3. ¿Qué hooks se repiten y por qué hay que tener cuidado con ellos?

**Respuesta:**

`ngDoCheck`, `ngAfterContentChecked` y `ngAfterViewChecked` corren en cada
revisión de cambios. Si el código que pones ahí es lento o modifica el estado,
retrasa toda la pantalla; deben ser muy livianos.

#### 4. ¿Qué pasa con el componente al ir a otra ruta y volver?

**Respuesta:**

El router destruye el componente al salir de la ruta y crea uno nuevo al volver.
Se repiten el constructor y toda la cadena de hooks desde el principio, y el
estado que estaba en la instancia anterior se pierde.

#### 5. ¿Para qué sirve declarar `implements OnInit` si Angular llama al método igual?

**Respuesta:**

Angular busca el método por su nombre, así que funciona sin la interfaz. La
interfaz sirve para que el compilador revise que el método existe y está bien
escrito; sin ella, un error de tipeo hace que el hook simplemente no se llame.

#### 6. ¿Cuál es la diferencia entre `afterNextRender` y `afterEveryRender`?

**Respuesta:**

`afterNextRender` corre una sola vez, la próxima vez que la página se dibuja;
`afterEveryRender` corre después de cada dibujo. Las dos esperan a que el DOM
esté listo, así que sirven para medirlo o tocarlo, y la segunda debe ser muy
ligera porque se repite.

#### 7. ¿Para qué sirve `onCleanup` dentro de un `effect`?

**Respuesta:**

Para registrar una limpieza que Angular ejecuta antes de volver a correr el
`effect` y cuando el `effect` se destruye. Es el equivalente a `ngOnDestroy`
pero por ejecución: cancela el `setTimeout` o la petición que la ejecución
anterior dejó pendiente.

Para ampliar: [ciclo de vida de un componente](https://angular.dev/guide/components/lifecycle).

<!-- /study-guide:section:lifecycle-lh1-hook-order -->
