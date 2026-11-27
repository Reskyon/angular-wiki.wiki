# Parte 9: Teslo Shop

**Una tienda es la aplicación más completa del curso, y esta parte la
construye desde la primera ruta.** Es una tienda en línea de ropa, hecha paso
a paso, y empieza por el **frente de la tienda** (*store front*): la portada
con la lista de productos, un navbar
que se adapta al celular, las rutas por género (hombre, mujer, niños) y el
servicio que pide los productos a una API. La tienda sigue en construcción: lo
que se explica aquí es lo que ya está hecho, y cada módulo nuevo se agrega al
final de esta página.

Esta es la novena parte de una guía que sigue un curso de Angular. El código
está en `angular-ufh`, un repositorio de estudio con una carpeta numerada por
parte (`01-typescript-intro`, `02-bases`… `09-teslo-shop`), cada una un
proyecto independiente; esta parte es la carpeta `09-teslo-shop/`. Es una
aplicación Angular 22 creada con `ng new` (el comando que arma un proyecto
nuevo, explicado pregunta por pregunta en el
[Módulo A2 de la Parte 2 (Angular)](02-bases#módulo-a2-crear-un-proyecto-con-ng-new)),
sin `zone.js` (*zoneless*). El aspecto lo dan Tailwind CSS (clases de utilidad
para los estilos) y daisyUI (componentes ya diseñados sobre Tailwind), con el
tema `cyberpunk`; cómo se instalan está en el
[Módulo C1 de la Parte 4 (Country App)](04-country-app#módulo-c1-instalar-tailwind-css-y-daisyui).

**Proyecto:** `09-teslo-shop/`. **Sitio publicado:**
[angular-teslo.reskyon.com](https://angular-teslo.reskyon.com/), en
construcción: el frente de la tienda carga, pero la portada queda sin
productos, porque la API de la que salen todavía no está en internet. Para
verla con productos, clona el repositorio y usa `npm install` y `npm start`
dentro de la carpeta (`http://localhost:4200/`), con la API corriendo en tu
máquina (`http://localhost:3000/api`): la portada dibuja una tarjeta por
producto.

**Para seguirlo en tu propio proyecto.** Nada de esta parte depende del
repositorio: en cualquier proyecto de Angular 22 con Tailwind y daisyUI puedes
copiar las rutas, el navbar y el servicio. Las rutas cortas de los imports
(`@products/...`, `@auth/...`) son alias de `tsconfig.json`: un alias es un
atajo para no escribir `../../../` en cada import. Si no los tienes, usa la ruta
relativa.

Esta página va creciendo: cada módulo nuevo se agrega al final. Por ahora
cubre la estructura de rutas con un *layout* compartido, el navbar adaptable,
las fuentes y la animación propias de Tailwind, el servicio de productos y
las tarjetas que muestran lo que responde la API, con dos pipes propios,
la página de un producto, que lee su slug de la ruta, y el carrusel con sus
fotos.

**Qué vas a aprender:**

- [Módulo T1](#módulo-t1-rutas-con-un-layout-compartido-y-carga-perezosa): **Rutas
  con un layout compartido.** Cómo todas las páginas de la tienda comparten el
  navbar sin repetirlo, qué es una ruta hija, cómo se cargan por pedido las
  rutas y las páginas, y para qué sirve la ruta comodín.
- [Módulo T2](#módulo-t2-un-navbar-que-se-adapta-al-celular): **Un navbar que
  se adapta al celular.** Un menú que es horizontal en pantallas grandes y
  plegable en las chicas, con un `input()` para elegir desde qué tamaño cambia,
  por qué Tailwind no ve las clases armadas al ejecutar y cómo una plantilla
  reutilizable (`ng-template`) evita escribir los enlaces dos veces.
- [Módulo T3](#módulo-t3-fuentes-y-animación-propias-en-tailwind): **Fuentes y
  animación propias.** Cómo cargar una tipografía local con `@font-face`, cómo
  decirle a Tailwind que la use en toda la página y cómo crear una clase nueva
  (`animate-fade-in`) con `@theme`.
- [Módulo T4](#módulo-t4-los-tipos-de-la-api-y-el-servicio-de-productos): **Los
  tipos de la API y el servicio de productos.** Cómo describir con interfaces lo
  que responde la API, por qué hace falta `provideHttpClient()` y cómo la
  portada pide los productos con `rxResource`.
- [Módulo T5](#módulo-t5-las-tarjetas-de-producto-con-datos-de-la-api): **Las
  tarjetas con datos de la API.** Cómo guardar la dirección de la API en los
  archivos de entorno, mandar opciones en la URL, sacar la lista del recurso
  con `computed()` y `hasValue()`, dibujar una tarjeta por producto con `@for` e
  `input.required()` y mostrar una imagen de reserva.
- [Módulo T6](#módulo-t6-pipes-propios-para-la-imagen-y-el-texto): **Pipes
  propios.** Cómo crear un pipe que arma la URL de la imagen y otro que recorta
  la descripción sin dejar palabras a medias, qué significa que un pipe sea
  puro y cómo se prueba.
- [Módulo T7](#módulo-t7-el-slug-de-la-ruta-como-un-input): **El slug de la
  ruta como un input.** Cómo la página de producto lee su parámetro, primero
  con `ActivatedRoute` y después con `withComponentInputBinding()`, y por qué
  la señal se lee en `params` y no en `stream` (con una planilla de Excel como
  ejemplo).
- [Módulo T8](#módulo-t8-un-carrusel-de-imágenes-con-swiper): **Un carrusel
  con Swiper.** Cómo usar una librería de JavaScript que no es de Angular:
  dónde van sus estilos, `viewChild` para darle el elemento, `afterNextRender`
  para arrancarla, `DestroyRef` para limpiarla y por qué `inject()` no funciona
  dentro de un callback.

Cada módulo sigue el mismo orden: el problema que resuelve, el código del
repositorio, cómo funciona por dentro, errores comunes y preguntas de
entrevista con su respuesta.

Esta página es una parte de la [guía de estudio](study-guide); allí están el
mapa general y la ruta recomendada. Conviene haber visto antes la
[Parte 8: Maps App](08-maps-app) (sigue el orden del curso) y, sobre todo, lo
que esta parte da por sabido: las rutas con carga perezosa, en el
[Módulo G2 de la Parte 3 (Gifs App)](03-gifs-app#módulo-g2-rutas-con-carga-perezosa),
y `rxResource`, en el
[Módulo C19 de la Parte 4 (Country App)](04-country-app#módulo-c19-anatomía-de-un-rxresource).

---

<!-- study-guide:section:teslo-t1-routes-and-layout -->

## Módulo T1: Rutas con un layout compartido y carga perezosa

**El navbar de una tienda se escribe una vez, aunque aparezca en todas las
páginas.** Este módulo arma las rutas con un layout que lo dibuja y deja un
hueco para la página hija, y carga cada página sólo cuando alguien la visita.

### El problema

En una tienda, el navbar aparece en todas las páginas: la portada, la lista de
mujeres, la ficha de un producto. Si lo pegas en cada página, tienes el mismo
código tres veces y, el día que cambias un enlace, lo cambias tres veces.

La solución es una **ruta con hijos** (*child routes*). Una página «madre», el
*layout*, dibuja lo que se repite (el navbar) y deja un hueco donde Angular
pone la página hija que corresponde a la dirección. Entras a `/gender/men` y
en el hueco aparece la página de género; entras a `/` y aparece la portada. El
navbar nunca se redibuja.

### El código del repositorio

La ruta raíz del proyecto no declara páginas: delega todo a un archivo de rutas
propio de la tienda
([`app.routes.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/app.routes.ts)):

```ts
export const routes: Routes = [
  {
    path: '',
    loadChildren: () => import('./store-front/store-front.routes'),
  },
]
```

Las rutas de la tienda viven en
[`store-front.routes.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/store-front/store-front.routes.ts):

```ts
export const storeFrontRoutes: Routes = [
  {
    path: '',
    loadComponent: () => import('./layouts/store-front-layout/store-front-layout.component'),
    children: [
      {
        path: '',
        title: 'Home',
        loadComponent: () => import('./pages/home-page/home-page.component'),
      },
      {
        path: 'gender/:gender',
        title: 'Gender',
        loadComponent: () => import('./pages/gender-page/gender-page.component'),
      },
      {
        path: 'product/:idSlug',
        title: 'Product',
        loadComponent: () => import('./pages/product-page/product-page.component'),
      },
      {
        path: '**',
        loadComponent: () => import('./pages/not-found-page/not-found-page.component'),
      },
    ],
  },
  {
    path: '**',
    redirectTo: '',
  },
]

export default storeFrontRoutes
```

Y el layout
([`store-front-layout.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/store-front/layouts/store-front-layout/store-front-layout.component.html))
es el navbar más el hueco para la página hija:

```html
<store-front-navbar />

<section class="container mx-auto mt-5 px-5">
  <router-outlet />
</section>
```

Por ahora la portada ya pide los productos a la API (se explica en el
[Módulo T4](#módulo-t4-los-tipos-de-la-api-y-el-servicio-de-productos)) y
dibuja una tarjeta por producto (en el
[Módulo T5](#módulo-t5-las-tarjetas-de-producto-con-datos-de-la-api)), y la
página de producto pide el suyo por el slug de la ruta (en el
[Módulo T7](#módulo-t7-el-slug-de-la-ruta-como-un-input)); las páginas de
género y de «no encontrado» existen como esqueleto (`gender-page works!`) y
se llenan en los módulos siguientes.

### Cómo funciona por dentro

```
URL              ruta que coincide                   qué se dibuja
/                layout  >  ''                       navbar + portada
/gender/men      layout  >  gender/:gender           navbar + página de género
/product/camisa  layout  >  product/:idSlug          navbar + página de producto
/cualquier-cosa  layout  >  **                       navbar + «no encontrado»
```

Tres ideas hacen que esto funcione:

- **`loadChildren` y `loadComponent` cargan por pedido.** `import(...)` dentro
  de una función le dice a Angular: «descarga este archivo sólo cuando alguien
  entre a esta ruta». El navegador baja menos al abrir la tienda. `loadChildren`
  carga un archivo de *rutas* completo; `loadComponent` carga *un componente*.
- **`export default` hace que el `import()` sea corto.** `loadChildren` espera
  el valor por defecto del archivo; por eso `store-front.routes.ts` termina con
  `export default storeFrontRoutes` y `app.routes.ts` no necesita escribir
  `.then(m => m.storeFrontRoutes)`. Lo mismo vale para las páginas, que son
  `export default class`. El layout y las páginas se cargan por ruta, y por eso
  son los únicos componentes del proyecto con `export default`.
- **Los dos puntos de `:gender` son un parámetro.** `gender/:gender` coincide
  con `/gender/men`, `/gender/women` o `/gender/lo-que-sea`, y guarda esa
  última parte con el nombre `gender`. En otro módulo la página lo leerá.

La ruta `'**'` es el **comodín** (*wildcard*): coincide con cualquier dirección
que no encajó antes, así que va siempre al final. Aquí hay dos. La de adentro
muestra la página de «no encontrado» **dentro** del layout, con el navbar a la
vista. La de afuera es una red de seguridad que manda a la portada cualquier
cosa que ni siquiera entre al layout.

`title` en una ruta cambia el título de la pestaña del navegador al entrar.

### Errores comunes

- **Poner el comodín antes que las rutas concretas.** Angular recorre las rutas
  en orden y se queda con la primera que coincide; un `'**'` al principio se
  traga todo y las demás nunca se usan.
- **Olvidar el `<router-outlet />` en el layout.** Sin el hueco, Angular no
  tiene dónde dibujar la página hija y sólo ves el navbar.
- **Quitar el `export default` y dejar el `import()` corto.** `loadChildren`
  recibe un objeto sin rutas y la navegación falla. O se deja el `default`, o
  se escribe `.then(m => m.storeFrontRoutes)`.
- **Importar el layout o una página con `import { ... }` en vez de por ruta.**
  Pierdes la carga perezosa: el archivo viaja con el paquete inicial.

### Resumen

- Un layout con `<router-outlet />` reparte lo común (el navbar) entre muchas
  páginas.
- `children` define qué página va en el hueco según la dirección.
- `loadChildren` y `loadComponent` descargan el código sólo cuando se visita la
  ruta.
- `export default` deja el `import()` corto; el comodín `'**'` va al final.

### Preguntas de entrevista

#### 1. ¿Para qué sirve un layout con rutas hijas y qué ventaja tiene sobre repetir el navbar en cada página?

**Respuesta:**

Sirve para dibujar una sola vez lo que se repite y cambiar sólo el contenido
que está dentro. El layout declara un `<router-outlet />` y Angular pone ahí la
ruta hija que coincide. Además de no duplicar código, el navbar no se destruye
ni se vuelve a crear al navegar, así que conserva su estado (por ejemplo, un
texto escrito en el buscador).

#### 2. ¿Qué diferencia hay entre `loadChildren` y `loadComponent`?

**Respuesta:**

`loadChildren` descarga un archivo de rutas entero (un grupo de rutas con sus
propias hijas) y `loadComponent` descarga un solo componente. Los dos usan
`import()` para que el código se baje sólo cuando alguien visita esa ruta.

#### 3. ¿Por qué `app.routes.ts` puede escribir `import('./store-front/store-front.routes')` sin `.then(...)`?

**Respuesta:**

Porque `loadChildren` toma el valor `default` del módulo cargado, y el archivo
de rutas termina con `export default storeFrontRoutes`. Sin el `default`
habría que indicar cuál export usar con `.then(m => m.storeFrontRoutes)`.

#### 4. ¿Por qué hay dos rutas `'**'` en `store-front.routes.ts`?

**Respuesta:**

La de adentro (hija del layout) muestra la página de «no encontrado» con el
navbar a la vista. La de afuera atrapa lo que no entró al layout y redirige a
la portada. Ambas van al final de su lista porque Angular usa la primera ruta
que coincide.

<!-- /study-guide:section:teslo-t1-routes-and-layout -->

<!-- study-guide:section:teslo-t2-responsive-navbar -->

## Módulo T2: Un navbar que se adapta al celular

**Un mismo menú tiene que caber en un celular y en un monitor, sin escribir
los enlaces dos veces.** Este módulo lo resuelve con los prefijos de tamaño
de Tailwind, un `input()` para el punto de corte y una plantilla reutilizable.

### El problema

En una pantalla grande, los enlaces (Men, Women, Kids) van en fila dentro de la
barra. En un celular no caben: hace falta un botón de «hamburguesa» que
despliegue el menú hacia abajo. Son dos menús distintos con **los mismos
enlaces**, y además la pantalla a partir de la cual se cambia de uno a otro
(el *breakpoint*) debería poder elegirse sin tocar el componente por dentro.

Hay tres problemas pequeños en uno:

1. Cómo mostrar un menú u otro según el tamaño de la pantalla.
2. Cómo no escribir la lista de enlaces dos veces.
3. Cómo hacer que Tailwind genere clases cuyo nombre se arma al ejecutar.

### El código del repositorio

Los datos del menú son una constante
([`store-front.constants.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/store-front/constants/store-front.constants.ts))
con su tipo en
[`store-front.interfaces.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/store-front/interfaces/store-front.interfaces.ts):

```ts
export type Breakpoint = 'sm' | 'md' | 'lg' | 'xl' | '2xl'

export interface NavLink {
  label: string
  path: string
}

export const NAV_LINKS: readonly NavLink[] = [
  { label: 'Men', path: '/gender/men' },
  { label: 'Women', path: '/gender/women' },
  { label: 'Kids', path: '/gender/kid' },
]
```

El componente
([`store-front-navbar.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/store-front/components/store-front-navbar/store-front-navbar.component.ts)):

```ts
@Component({
  selector: 'store-front-navbar',
  imports: [RouterLink, RouterLinkActive, NgTemplateOutlet],
  templateUrl: './store-front-navbar.component.html',
})
export class StoreFrontNavbarComponent {
  // Screen size where the navbar switches from the mobile menu to the desktop one
  breakpoint = input<Breakpoint>('lg')
  // Links shown in both menus; the list never changes, so it is not a signal
  readonly navLinks = NAV_LINKS
}
```

La plantilla
([`store-front-navbar.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/store-front/components/store-front-navbar/store-front-navbar.component.html)),
resumida a lo que importa:

```html
<div class="max-{{ breakpoint() }}:collapse bg-base-200 shadow-sm w-full rounded-md">
  <input id="navbar-1-toggle" class="peer hidden" type="checkbox" />
  ...
  <div class="collapse-title navbar container mx-auto">
    <div class="navbar-start">
      <label for="navbar-1-toggle" class="btn btn-ghost {{ breakpoint() }}:hidden">...</label>
      <a class="btn btn-ghost text-xl font-stretch-50%" routerLink="/">...</a>
    </div>
    <div class="navbar-center hidden {{ breakpoint() }}:flex">
      <ul class="menu menu-horizontal px-1">
        <ng-container [ngTemplateOutlet]="links" />
      </ul>
    </div>
    ...
  </div>

  <div class="collapse-content container mx-auto {{ breakpoint() }}:hidden z-1">
    <ul class="menu">
      <ng-container [ngTemplateOutlet]="links" />
    </ul>
  </div>
</div>

<ng-template #links>
  @for (link of navLinks; track link.path) {
    <li>
      <a class="btn" [routerLink]="link.path" routerLinkActive="btn-soft">{{ link.label }}</a>
    </li>
  }
</ng-template>
```

Y en
[`tailwind.css`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/tailwind.css),
la lista de clases que Tailwind debe generar:

```css
@source inline("{sm,md,lg,xl,2xl}:{hidden,flex,w-auto}");
@source inline("max-{sm,md,lg,xl,2xl}:{collapse,peer-checked:block}");
```

### Cómo funciona por dentro

**Un menú u otro según la pantalla.** Tailwind tiene prefijos por tamaño:
`lg:flex` significa «`flex` sólo cuando la pantalla mide `lg` o más» y
`max-lg:collapse` significa «`collapse` sólo cuando mide menos que `lg`». El
menú horizontal lleva `hidden lg:flex` (oculto, salvo en pantallas grandes) y
el desplegable lleva `lg:hidden` (oculto en pantallas grandes). Ninguno de los
dos usa JavaScript: el navegador decide con CSS.

**El botón que despliega.** El truco es un `<input type="checkbox">` oculto. El
botón de hamburguesa es un `<label for="navbar-1-toggle">`: al tocarlo, marca
o desmarca el checkbox. Con el checkbox marcado, daisyUI abre el bloque
`collapse-content`. No hay ninguna señal ni evento de Angular: es HTML y CSS.

**El tamaño como `input()`.** `breakpoint = input<Breakpoint>('lg')` deja que
quien use el componente elija desde qué tamaño se pasa al menú de escritorio:
`<store-front-navbar breakpoint="md" />`. Sin nada, vale `'lg'`. El tipo
`Breakpoint` impide escribir un tamaño que no existe.

**Los enlaces, una sola vez.** Un `<ng-template #links>` es un trozo de
plantilla guardado con un nombre, que no se dibuja solo. Con
`<ng-container [ngTemplateOutlet]="links" />` lo dibujas donde quieras, y aquí
se dibuja dos veces: en el menú horizontal y en el desplegable. Si mañana hay
un cuarto enlace, se agrega a `NAV_LINKS` y aparece en los dos.
`routerLinkActive="btn-soft"` le agrega esa clase al enlace de la página en la
que estás.

**`navLinks` no es una señal** porque la lista nunca cambia; una señal sólo
tiene sentido para datos que cambian.

**Por qué existe `@source inline`.** Tailwind no ejecuta tu código: lee los
archivos como texto y genera sólo las clases que encuentra escritas enteras.
En la plantilla aparece `{{ breakpoint() }}:flex`, y como Tailwind no sabe qué
valdrá `breakpoint()`, no ve ninguna clase `lg:flex` y no la genera. `@source
inline(...)` le dice «genera estas clases aunque no las veas»: la llave `{...}`
expande todas las combinaciones. Quien agregue un tamaño nuevo al tipo
`Breakpoint` tiene que agregarlo también ahí.

### Errores comunes

- **Armar una clase de Tailwind con una variable y no listarla.** El menú
  parece no reaccionar al tamaño de la pantalla porque la clase nunca se generó.
  O se escribe la clase entera en el código o se lista con `@source inline`.
- **Repetir los enlaces en los dos menús.** Se desincronizan la primera vez que
  se cambia uno y se olvida el otro.
- **Dos menús con el mismo `id` de checkbox.** El `label for` abre el primero
  que encuentra. Si el navbar se usa dos veces en la misma página, cada copia
  necesita un `id` distinto.
- **Usar una señal para una lista fija.** Funciona, pero complica sin ganar
  nada.

### Resumen

- Los prefijos `lg:` y `max-lg:` de Tailwind cambian el diseño sin JavaScript.
- Un checkbox oculto y un `label` abren el menú desplegable.
- `input()` con un tipo cerrado (`Breakpoint`) permite elegir el tamaño de
  cambio.
- `ng-template` con `ngTemplateOutlet` evita escribir los enlaces dos veces.
- Las clases armadas al ejecutar hay que listarlas con `@source inline`.

### Preguntas de entrevista

#### 1. ¿Por qué Tailwind no genera una clase como `{{ breakpoint() }}:flex`?

**Respuesta:**

Porque Tailwind lee los archivos como texto, sin ejecutarlos, y sólo genera las
clases que encuentra escritas completas. Una clase armada con una variable no
existe como texto hasta que el navegador la calcula, demasiado tarde. La
salida es listar las combinaciones posibles con `@source inline(...)` o escribir
las clases enteras.

#### 2. ¿Qué es un `ng-template` y qué hace `ngTemplateOutlet`?

**Respuesta:**

Un `ng-template` es un fragmento de plantilla guardado con un nombre que no se
dibuja por sí solo. `ngTemplateOutlet` lo dibuja en el lugar donde lo pongas, y
se puede usar varias veces. Aquí evita escribir los enlaces del menú en el
bloque de escritorio y en el del celular.

#### 3. ¿Cómo se despliega el menú del celular si no hay ningún evento de Angular?

**Respuesta:**

Con un checkbox oculto. El botón es un `<label for="...">` apuntando a ese
checkbox, así que tocarlo lo marca o desmarca. daisyUI muestra el contenido
desplegable cuando el checkbox está marcado, todo con CSS.

#### 4. ¿Por qué `breakpoint` es un `input()` y `navLinks` es una propiedad normal?

**Respuesta:**

`breakpoint` lo decide quien usa el componente y puede cambiar, así que es un
input de señal. `navLinks` es una lista fija que sale de una constante: no
cambia, nadie la pasa desde fuera y no necesita avisar a la plantilla, por eso
una señal sobraría.

<!-- /study-guide:section:teslo-t2-responsive-navbar -->

<!-- study-guide:section:teslo-t3-fonts-and-animation -->

## Módulo T3: Fuentes y animación propias en Tailwind

**Tailwind trae cientos de utilidades, pero no tu fuente ni tu animación.**
Este módulo se las enseña una sola vez, con `@font-face` y `@theme`, y desde
ahí se usan como cualquier otra clase.

### El problema

Quieres que toda la tienda se vea con una tipografía de marca (Montserrat) y
que las tarjetas aparezcan con un desvanecido suave en vez de saltar a la
pantalla. Tailwind trae muchas utilidades, pero no tu fuente ni tu animación:
hay que enseñárselas una vez, y después se usan como cualquier clase.

### El código del repositorio

Todo está en
[`tailwind.css`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/tailwind.css):

```css
@font-face {
  font-family: 'Montserrat';
  src: url('/fonts/montserrat-medium.ttf') format('truetype');
  font-weight: 500;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'Montserrat Alternates';
  src: url('/fonts/montserrat-alternates-medium.ttf') format('truetype');
  font-weight: 500;
  font-style: normal;
  font-display: swap;
}

@theme {
  --font-sans: 'Montserrat Alternates', sans-serif;
  --font-montserrat: 'Montserrat', sans-serif;

  --animate-fade-in: fade-in 0.3s ease-in-out;

  @keyframes fade-in {
    from {
      opacity: 0;
    }
    to {
      opacity: 1;
    }
  }
}
```

Los archivos `.ttf` están en la carpeta `public/fonts/`. La tarjeta de producto
usa la animación con una clase
([`product-card.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/components/product-card/product-card.component.html)):

```html
<div class="card bg-base-100 shadow-sm animate-fade-in">
```

### Cómo funciona por dentro

- **`@font-face`** le dice al navegador: «existe una fuente llamada
  `Montserrat`, y su archivo está en esta dirección». Hace falta un bloque por
  cada peso (`font-weight`) que uses. `font-display: swap` muestra el texto con
  una fuente del sistema mientras la tuya descarga, para que la página no quede
  en blanco.
- **`@theme`** es la lista de «ajustes de diseño» de Tailwind. Una variable que
  empieza con `--font-` crea una clase de fuente, una que empieza con
  `--animate-` crea una clase de animación. `--font-sans` es especial: es la
  fuente que Tailwind aplica a **toda la página** por defecto, así que
  cambiarla cambia la tipografía de todo sin tocar ningún componente.
  `--font-montserrat` crea la clase `font-montserrat` para usar Montserrat sólo
  donde la pidas.
- **`--animate-fade-in`** crea la clase `animate-fade-in`. Su valor es una
  animación de CSS normal (nombre, duración, curva), y `@keyframes` define los
  fotogramas: empieza invisible (`opacity: 0`) y termina visible
  (`opacity: 1`).
- Las rutas empiezan con `/` (`/fonts/...`) porque la carpeta `public/` se
  sirve desde la raíz del sitio.

### Errores comunes

- **Poner el archivo de la fuente fuera de `public/`.** El navegador pide
  `/fonts/...` y no lo encuentra; la página usa la fuente de reemplazo sin
  avisar.
- **Pedir un peso que no declaraste.** Con sólo el peso 500 declarado, el
  negrita (`font-bold`) lo inventa el navegador ensanchando las letras, y se ve
  distinto al peso real. Para negrita verdadera hay que declarar ese peso con su
  archivo.
- **Escribir `@keyframes` fuera de `@theme` y esperar la clase.** La animación
  existe, pero no hay `animate-*` que la use.

### Resumen

- `@font-face` registra la fuente; `@theme` la convierte en clases de Tailwind.
- `--font-sans` cambia la fuente de toda la página.
- `--animate-nombre` más `@keyframes` crea la clase `animate-nombre`.

### Preguntas de entrevista

#### 1. ¿Cómo se cambia la tipografía de toda la aplicación con Tailwind?

**Respuesta:**

Se declara la fuente con `@font-face` y se asigna a `--font-sans` dentro de
`@theme`. Tailwind aplica esa variable al `body`, así que todos los textos que
no pidan otra fuente la heredan.

#### 2. ¿Para qué sirve `font-display: swap`?

**Respuesta:**

Para que el texto se vea de inmediato con una fuente del sistema mientras la
tuya se descarga, y se cambie por la tuya cuando llega. Sin eso, algunos
navegadores esconden el texto hasta que la fuente está lista.

#### 3. ¿Cómo se crea una clase de animación propia en Tailwind?

**Respuesta:**

Dentro de `@theme` se define una variable `--animate-nombre` con la animación
(por ejemplo `fade-in 0.3s ease-in-out`) y se escribe el `@keyframes` con ese
nombre. Tailwind genera la clase `animate-nombre` y se usa como cualquier otra.

<!-- /study-guide:section:teslo-t3-fonts-and-animation -->

<!-- study-guide:section:teslo-t4-api-types-and-service -->

## Módulo T4: Los tipos de la API y el servicio de productos

**La lista de productos vive en otra máquina, y traerla bien pide tres
piezas.** Este módulo describe la respuesta de la API con interfaces,
concentra la petición en un servicio y la lee desde la portada con
`rxResource`.

### El problema

La lista de productos no está en la aplicación: la tiene una API que corre
aparte. Para usarla, Angular necesita tres cosas: saber **qué forma tiene** lo
que responde la API (para que el editor avise si escribes `product.titel`),
un lugar único que **haga la petición** y un componente que **pida** los datos
sin dejar la página bloqueada mientras llegan.

### El código del repositorio

Los tipos de la respuesta
([`product.interface.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/interfaces/product.interface.ts)):

```ts
import { User } from '@auth/interfaces/auth.interface'

export interface ProductResponse {
  count: number
  pages: number
  products: ProductElement[]
}

export interface ProductElement {
  id: string
  title: string
  price: number
  description: string
  slug: string
  stock: number
  sizes: Size[]
  gender: Gender
  tags: string[]
  images: string[]
  user: User
}

export enum Gender {
  Kid = 'kid',
  Men = 'men',
  Unisex = 'unisex',
  Women = 'women',
}

export enum Size {
  L = 'L',
  M = 'M',
  S = 'S',
  XL = 'XL',
  XS = 'XS',
  XXL = 'XXL',
}
```

(El archivo también define un `enum Tag`, con las etiquetas `hats`, `hoodie`,
`jacket`, `shirt` y `sweatshirt`.) `User` viene de
[`auth.interface.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/auth/interfaces/auth.interface.ts):
`id`, `email`, `fullName`, `isActive` y `roles`.

El servicio
([`product.service.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/services/product.service.ts)),
en su **primera versión** (el
[Módulo T5](#módulo-t5-las-tarjetas-de-producto-con-datos-de-la-api) le agrega
la dirección desde el entorno y las opciones de paginación):

```ts
@Injectable({
  providedIn: 'root',
})
export class ProductService {
  private http = inject(HttpClient)

  getProducts(): Observable<ProductResponse> {
    return this.http
      .get<ProductResponse>('http://localhost:3000/api/products')
      .pipe(tap((response) => console.log(response)))
  }
}
```

La configuración
([`app.config.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/app.config.ts)):

```ts
export const appConfig: ApplicationConfig = {
  providers: [provideBrowserGlobalErrorListeners(), provideRouter(routes), provideHttpClient()],
}
```

Y la portada
([`home-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/store-front/pages/home-page/home-page.component.ts)),
también en su primera versión:

```ts
export default class HomePageComponent {
  private productService = inject(ProductService)

  productsResource = rxResource({
    params: () => ({}),
    stream: () => this.productService.getProducts(),
  })
}
```

### Cómo funciona por dentro

- **Las interfaces no existen en el navegador.** TypeScript las borra al
  compilar; sólo sirven mientras escribes, para que el editor conozca los
  campos. `ProductResponse` es la respuesta completa (una página de resultados
  con su cuenta) y `ProductElement` es un producto. Los `enum` (`Gender`,
  `Size`, `Tag`) limitan un campo a un conjunto fijo de valores: un producto es
  de `men`, `women`, `kid` o `unisex`, nada más.
- **`get<ProductResponse>(...)` es una promesa al compilador, no una
  comprobación.** Angular no revisa que la API devuelva esa forma; sólo le dice
  a TypeScript que la trate así. Si la API cambia, el error aparece al
  ejecutar, no al compilar.
- **`provideHttpClient()` es obligatorio.** Sin él, `inject(HttpClient)` falla
  porque nadie lo proporcionó. Es lo primero que se olvida al crear un
  proyecto, y por eso el comentario del archivo lo recuerda.
- **`inject()` en vez del constructor** es la forma actual de pedir una
  dependencia. `providedIn: 'root'` hace del servicio un único objeto para toda
  la app.
- **`tap` mira sin cambiar.** Ejecuta una función con cada valor que pasa (aquí
  un `console.log` para ver la respuesta) y deja el valor igual. Es una
  herramienta para depurar mientras se construye.
- **`rxResource` pide los datos y los expone como señales.** `stream` devuelve
  el `Observable` del servicio y el recurso ofrece `value()`, `isLoading()` y
  `error()` para la plantilla. `params: () => ({})` es un objeto vacío: no
  depende de ninguna señal, así que pide los datos una sola vez al crear el
  componente. Cómo se piden con un parámetro que cambia, y todo lo que ofrece
  el recurso, está en el
  [Módulo C19 de la Parte 4 (Country App)](04-country-app#módulo-c19-anatomía-de-un-rxresource).

### Errores comunes

- **Olvidar `provideHttpClient()` en `app.config.ts`.** La app arranca con un
  error de «no provider» para `HttpClient`.
- **Dejar la dirección de la API escrita en el servicio.** Sirve en tu máquina,
  pero en otro entorno la dirección es otra. Lo habitual es guardarla en los
  archivos `environment*.ts` y leerla de ahí, que es lo que hace el
  Módulo T5.
- **Creer que la interfaz valida la respuesta.** Sólo describe lo que esperas;
  una API que cambia un campo rompe la pantalla sin aviso del compilador.
- **Dejar el `tap` con `console.log` al terminar.** Es útil para ver la
  respuesta la primera vez; después se quita.

### Resumen

- Las interfaces y los `enum` describen la respuesta de la API para el editor.
- El servicio concentra la petición; la portada la pide con `rxResource`.
- `provideHttpClient()` va en `app.config.ts`, siempre.
- `tap` sirve para mirar la respuesta mientras se construye.

### Preguntas de entrevista

#### 1. ¿Para qué sirven las interfaces de la respuesta si TypeScript las borra al compilar?

**Respuesta:**

Sirven mientras desarrollas: el editor completa los campos, avisa si escribes
uno que no existe y obliga a tratar los casos que el tipo permite. En el
navegador no existen y no validan nada; si la API devuelve otra forma, el
error aparece al ejecutar.

#### 2. ¿Qué pasa si falta `provideHttpClient()`?

**Respuesta:**

Angular no sabe crear `HttpClient`, y `inject(HttpClient)` en el servicio falla
con un error de proveedor que no se encuentra. Se corrige agregándolo a los
`providers` de `app.config.ts`.

#### 3. ¿Qué hace `tap` en un `Observable` y por qué no cambia el resultado?

**Respuesta:**

`tap` ejecuta un efecto por cada valor que pasa por el flujo (por ejemplo,
escribir en la consola) y devuelve el mismo valor sin tocarlo. Por eso se usa
para depurar sin alterar lo que recibe quien se suscribe.

#### 4. ¿Por qué la portada usa `rxResource` en vez de suscribirse al `Observable`?

**Respuesta:**

`rxResource` convierte el resultado en señales (`value`, `isLoading`, `error`)
que la plantilla lee directamente, y se encarga de cancelar la petición
anterior y de limpiar la suscripción cuando el componente se destruye. Con
`subscribe` a mano habría que guardar el resultado, manejar la carga y
acordarse de cancelar.

<!-- /study-guide:section:teslo-t4-api-types-and-service -->

<!-- study-guide:section:teslo-t5-product-cards -->

## Módulo T5: Las tarjetas de producto con datos de la API

**La portada deja de mostrar una tarjeta inventada y dibuja una por cada
producto que responde la API.** Para eso, la dirección de la API pasa a los
archivos de entorno, el servicio recibe opciones de paginación, la portada
saca la lista del recurso con un `computed()` y la tarjeta recibe su producto
con un `input()`.

### El problema

Hasta el [Módulo T4](#módulo-t4-los-tipos-de-la-api-y-el-servicio-de-productos)
los productos llegaban, pero sólo se veían en la consola. Faltaban cuatro
cosas. La dirección de la API estaba escrita dentro del servicio. La petición
no decía cuántos productos traer. La portada no sacaba la lista del recurso. Y
la tarjeta no sabía qué producto mostrar. Hay además un caso que aparece
apenas se usan datos reales: un producto **sin imágenes**.

### El código del repositorio

La dirección de la API, en los archivos de entorno
([`environment.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/environments/environment.ts)
y `environment.development.ts`, por ahora iguales):

```ts
export const environment = {
  production: true,
  baseUrl: 'http://localhost:3000/api',
}
```

Las opciones de la petición
([`api.interface.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/interfaces/api.interface.ts)):

```ts
export interface Options {
  limit?: number
  offset?: number
  gender?: string
}
```

El servicio, sin los comentarios
([`product.service.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/services/product.service.ts)):

```ts
export class ProductService {
  private http = inject(HttpClient)
  private baseUrl = environment.baseUrl

  getProducts(options: Options): Observable<ProductResponse> {
    const { limit = 9, offset = 0, gender = '' } = options
    return (
      this.http
        .get<ProductResponse>(`${this.baseUrl}/products`, { params: { limit, offset, gender } })
        .pipe(tap((response) => console.log(response)))
    )
  }
}
```

La portada
([`home-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/store-front/pages/home-page/home-page.component.ts)
y su plantilla):

```ts
export default class HomePageComponent {
  private productService = inject(ProductService)
  private fetchProductOptions = {
    limit: 9,
    offset: 0,
    gender: '',
  }
  products = computed(() =>
    this.productsResource.hasValue() ? this.productsResource.value().products : [],
  )

  productsResource: ResourceRef<ProductResponse | undefined> = rxResource({
    params: () => this.fetchProductOptions,
    stream: ({ params: fetchProductOptions }) =>
      this.productService.getProducts(fetchProductOptions),
  })
}
```

```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3 mt-5">
  @for (product of products(); track product.id) {
    <product-card [product]="product" />
  }
</div>
```

La tarjeta
([`product-card.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/components/product-card/product-card.component.ts)
y su plantilla), en su **primera versión**. El
[Módulo T6](#módulo-t6-pipes-propios-para-la-imagen-y-el-texto) pasa la
imagen y el recorte del texto a dos pipes, y corrige el enlace:

```ts
export class ProductCardComponent {
  private baseUrl = environment.baseUrl
  private baseImageUrl = `${this.baseUrl}/files/product`
  product: InputSignal<ProductElement> = input.required<ProductElement>()
  imageUrl: Signal<string> = computed(() => {
    const image = this.product().images?.[0]
    return image ? `${this.baseImageUrl}/${image}` : 'images/placeholder.svg'
  })
}
```

```html
<figure>
  <img [src]="imageUrl()" [alt]="product().title" />
</figure>
<div class="card-body">
  <h2 class="card-title text-primary">
    {{ product().title }}
    <div class="badge badge-secondary">NEW</div>
  </h2>
  <p>
    {{ product().description }}
  </p>
  <div class="card-actions justify-end">
    <a class="btn btn-soft btn-accent" [routerLink]="['/products', product().slug]">View More</a>
  </div>
</div>
```

La imagen de reserva es un SVG propio, `public/images/placeholder.svg`: un
cuadro gris con un dibujo de foto y el texto «No image».

> **Pendiente (API en internet).** `environment.ts`, el de producción, todavía
> apunta a `http://localhost:3000/api`. En el sitio publicado esa dirección es
> la máquina de quien visita, donde no hay ninguna API, así que la petición
> falla y la portada queda sin tarjetas. Se resuelve cuando la API esté
> publicada y el entorno de producción apunte a ella.

### Cómo funciona por dentro

- **Los archivos de entorno se cambian solos al compilar.** El código importa
  siempre `@environments/environment`. Con `ng serve` (configuración de
  desarrollo), `angular.json` reemplaza ese archivo por
  `environment.development.ts` (*fileReplacements*); con `ng build`, queda el de
  producción. Así cada entorno tiene su dirección sin tocar el código.
- **`params` arma la parte de la URL que va después del `?`** (*query
  string*). `{ limit, offset, gender }` se convierte en
  `/products?limit=9&offset=0&gender=`. `HttpClient` acepta números y textos,
  así que no hace falta pasarlos a texto a mano. Los valores por defecto de la
  desestructuración (`limit = 9`) se usan cuando quien llama no manda esa
  opción: la petición siempre lleva los tres parámetros, a la vista en la
  pestaña de red.
- **`params` en `rxResource` decide cuándo se repite la petición.** Aquí
  devuelve un objeto normal, no una señal, así que el recurso pide los
  productos una sola vez, igual que en el Módulo T4. Si fuera una señal (por
  ejemplo, la página actual), cada cambio dispararía una petición nueva.
  `stream` recibe ese objeto como `params` y lo pasa al servicio.
- **`hasValue()` pregunta antes de leer.** Mientras la petición está en camino
  no hay valor, y si falla, leer `value()` lanza un error. `hasValue()` dice si
  ya hay un valor que se puede leer; por eso `products` devuelve la lista o un
  arreglo vacío, y la plantilla siempre tiene algo que recorrer. Al ser un
  `computed()`, se recalcula solo cuando el recurso cambia.
- **`@for` necesita `track`.** `track product.id` le dice a Angular cómo
  reconocer cada producto entre una lista y la siguiente, para mover o
  reutilizar la tarjeta en vez de dibujarla de nuevo. Sin `track`, la plantilla
  no compila.
- **`input.required()` obliga al padre a pasar el producto.** Si la portada
  escribe `<product-card />` sin `[product]`, el error aparece al compilar, no
  al ejecutar. Dentro de la tarjeta, `product()` se lee como cualquier señal.
- **La imagen de reserva vive en `public/`.** Lo que está en `public/` se
  copia tal cual a la raíz del sitio, así que `images/placeholder.svg` se
  encuentra desde cualquier ruta gracias a `<base href="/">` de `index.html`.
  Las imágenes reales las sirve la API en `/api/files/product/<nombre>`.

### Errores comunes

- **Importar `environment.development` directamente.** Funciona en tu máquina,
  pero el build de producción también usaría la dirección de desarrollo,
  porque el reemplazo de `angular.json` sólo actúa sobre
  `environment.ts`. Se importa siempre `@environments/environment`.
- **Leer `value()` sin preguntar antes.** Mientras carga es `undefined`, y si
  la petición falló, leerlo lanza un error. `hasValue()` cubre los dos casos.
- **Armar la URL de la imagen en la plantilla sin pensar en el caso vacío.**
  Un producto sin imágenes termina pidiendo `.../files/product/undefined`. Un
  `computed()` con imagen de reserva lo resuelve en un solo lugar.
- **Dejar `localhost` en el entorno de producción.** En internet,
  `localhost` es la computadora de quien visita, no tu servidor.
- **Un enlace que no coincide con la ruta.** La primera versión enlazaba a
  `/products/<slug>`, pero la ruta es `product/:idSlug`. No hay error al
  compilar: el router no encuentra la ruta y cae en el comodín, así que «View
  More» lleva a la página de «no encontrado». Hay que copiar el camino de
  `store-front.routes.ts`, no escribirlo de memoria.

### Resumen

- La dirección de la API va en `environment*.ts` y se importa siempre desde
  `environment`.
- `params` de `HttpClient` arma la *query string* a partir de un objeto.
- `computed()` con `hasValue()` saca la lista del recurso sin romperse mientras
  carga o si falla.
- `@for` con `track` dibuja una tarjeta por producto, y la tarjeta lo recibe con
  `input.required()`.
- Un `computed()` en la tarjeta elige entre la imagen real y la de reserva (el
  Módulo T6 lo cambia por un pipe).

### Preguntas de entrevista

#### 1. ¿Cómo sabe Angular qué archivo de entorno usar?

**Respuesta:**

Por la configuración de compilación. En `angular.json`, la configuración de
desarrollo tiene un `fileReplacements` que cambia `environment.ts` por
`environment.development.ts`. El código importa siempre `environment`, y el
compilador pone el archivo que corresponde. Por eso importar el de desarrollo
directamente es un error: se salta el reemplazo.

#### 2. ¿Para qué sirve `track` en `@for`?

**Respuesta:**

Le da a Angular una forma de reconocer cada elemento entre una versión de la
lista y la siguiente. Con un identificador estable, como `product.id`, Angular
mueve o reutiliza los elementos que ya existen en lugar de borrarlos y
crearlos de nuevo, lo que es más rápido y conserva su estado.

#### 3. ¿Por qué la portada usa `hasValue()` antes de leer `value()`?

**Respuesta:**

Porque el recurso no siempre tiene valor: mientras carga es `undefined`, y si
la petición falla, leer `value()` lanza un error. `hasValue()` devuelve `true`
sólo cuando hay un valor que se puede leer, y además le dice a TypeScript que
dentro de esa rama `value()` no es `undefined`.

#### 4. ¿Qué diferencia hay entre `input()` e `input.required()`?

**Respuesta:**

`input()` es opcional: si el padre no lo pasa, vale `undefined` o el valor por
defecto que le des. `input.required()` exige que el padre lo pase, y si falta,
el error aparece al compilar. Para una tarjeta que no tiene sentido sin su
producto, `required` es lo correcto.

<!-- /study-guide:section:teslo-t5-product-cards -->

<!-- study-guide:section:teslo-t6-custom-pipes -->

## Módulo T6: Pipes propios para la imagen y el texto

**La tarjeta deja de calcular cosas y sólo muestra: la URL de la imagen y el
recorte de la descripción pasan a dos pipes propios.** El módulo parte de la
versión que la tarjeta tenía antes, la que el componente todavía conserva
comentada, y muestra paso a paso cómo se mejora.

### El problema

En el [Módulo T5](#módulo-t5-las-tarjetas-de-producto-con-datos-de-la-api) la
tarjeta armaba ella misma la URL de la imagen. El componente todavía guarda
esa versión, comentada a propósito, para que se vea de dónde se partió
([`product-card.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/components/product-card/product-card.component.ts)):

```ts
export class ProductCardComponent {
  // private baseUrl = environment.baseUrl
  // private baseImageUrl = `${this.baseUrl}/files/product`
  product: InputSignal<ProductElement> = input.required<ProductElement>()
  // imageUrl: Signal<string> = computed(() => {
  //   const image = this.product().images[0]
  //   return image ? `${this.baseImageUrl}/${image}` : ''
  // })

  // To simplify the component, the image URL computation is delegated to the productImage pipe in the template.
}
```

Ese `computed()` funcionaba: tomaba la primera imagen, le ponía delante la
dirección de la API y, si no había imagen, devolvía un texto vacío. El
problema es dónde vive. La lógica queda encerrada en la tarjeta, y la página de
detalle del producto, que también muestra imágenes, tendría que copiarla. Y la
tarjeta, que sólo debería mostrar un producto, termina sabiendo cómo están
organizados los archivos en el servidor.

Con la descripción pasaba algo parecido. Para que todas las tarjetas tengan un
texto corto, lo primero que se prueba es el pipe `slice` de Angular
(`description | slice: 0 : 100`). Pero `slice` corta por posición de
carácter: deja palabras a medias («algo» en vez de «algodón») y no avisa que
el texto sigue.

### El código del repositorio

La salida es la misma para los dos casos: sacar la transformación del
componente y ponerla en un **pipe propio**. Un pipe es una función que se usa
en la plantilla con `|`, como `date` o `currency`. Se escribe una vez y sirve
en cualquier componente.

Empecemos por la imagen. El `computed()` de antes pasa casi entero a un pipe
([`product-image.pipe.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/pipes/product-image.pipe.ts)):

```ts
import { Pipe, type PipeTransform } from '@angular/core'

import { environment } from '@environments/environment'
const baseUrl = environment.baseUrl

@Pipe({
  name: 'productImage',
})
export class ProductImagePipe implements PipeTransform {
  transform(images: string | string[] | null | undefined, ...args: unknown[]): string {
    const image = Array.isArray(images) ? images[0] : images
    return image ? `${baseUrl}/files/product/${image}` : 'images/placeholder.svg'
  }
}
```

Si lo comparas con el `computed()`, la idea es la misma: la primera imagen
con la dirección delante. Cambian dos cosas. El pipe acepta un nombre suelto
**o** una lista, y `Array.isArray` decide cuál recibió; así sirve en la
tarjeta, que le pasa `images`, y en una galería que le pase una sola imagen. Y
el caso sin imagen ya no devuelve un texto vacío para que otro lo resuelva:
devuelve directamente el placeholder de `public/images/`. El tipo acepta
también `null` y `undefined`, para que una plantilla pueda pasarle un dato que
todavía no llegó (`product()?.images`) y reciba el placeholder en vez de un
error de tipos.

Para la descripción hace falta un pipe que corte en una palabra entera. Como
no depende de los productos, va en `shared/`
([`truncate-words.pipe.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/shared/pipes/truncate-words.pipe.ts)):

```ts
// Cuts the text at the last whole word before the limit and adds an ellipsis
@Pipe({ name: 'truncateWords' })
export class TruncateWordsPipe implements PipeTransform {
  transform(value: string | null | undefined, limit = 100, ellipsis = '…'): string {
    if (!value || value.length <= limit) return value ?? ''

    // If the character right after the limit is a space, the last word is already whole.
    // Otherwise cut at the last space; a single word longer than the limit has no space
    // (lastIndexOf returns -1), so it is cut at the limit
    const lastSpace = value.lastIndexOf(' ', limit)
    const cut =
      value[limit] === ' '
        ? value.slice(0, limit)
        : value.slice(0, lastSpace > 0 ? lastSpace : limit)

    // Removes trailing characters that are not letters or numbers (",", ".", "-", "(", spaces…)
    // so they do not clash with the ellipsis: "cotton, …" becomes "cotton…"
    // \p{L} = any letter (accents and ñ included), \p{N} = any digit; the "u" flag enables them
    return cut.replace(/[^\p{L}\p{N}]+$/u, '') + ellipsis
  }
}
```

La lectura va en tres pasos. Si el texto entra en el límite, se devuelve tal
cual. Si no, `lastIndexOf(' ', limit)` busca hacia atrás el último espacio
antes del límite y se corta ahí; si justo después del límite hay un espacio, la
última palabra ya está entera y se corta en el límite. Por último, la
expresión `[^\p{L}\p{N}]+$` borra lo que quede al final y no sea letra ni
número, para que no aparezca «algodón,…».

Con los dos pipes, la tarjeta ya no calcula nada. El componente los declara en
`imports: [RouterLink, TruncateWordsPipe, ProductImagePipe]`, y la plantilla
sólo dice qué mostrar
([`product-card.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/components/product-card/product-card.component.html)):

```html
<!-- Product card component with custom animation for fade-in effect -->
<!-- Using PRODUCT_TRUNCATE_LENGTH constant for description truncation -->
<div class="card bg-base-100 shadow-sm animate-fade-in">
  <!-- Adding loading="lazy" to the product image for better performance, especially for pages with many images, this helps to defer loading off-screen images until they are needed -->
  <figure>
    <img [src]="product().images | productImage" [alt]="product().title" loading="lazy" />
  </figure>
  <div class="card-body">
    <h2 class="card-title text-primary">
      <a [routerLink]="['/product', product().slug]">{{ product().title }}</a>
      <div class="badge badge-secondary">NEW</div>
    </h2>
    <p>{{ product().description | truncateWords: PRODUCT_TRUNCATE_LENGTH }}</p>
    <div class="card-actions justify-end">
      <a class="btn btn-soft btn-accent" [routerLink]="['/product', product().slug]">View More</a>
    </div>
  </div>
</div>
```

El límite del recorte no está escrito en la plantilla: es la constante
`PRODUCT_TRUNCATE_LENGTH` (50) de
[`product.constants.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/constants/product.constants.ts).
La plantilla sólo ve lo que pertenece a la clase, no los imports del archivo,
así que el componente la expone como propiedad
(`protected readonly PRODUCT_TRUNCATE_LENGTH = PRODUCT_TRUNCATE_LENGTH`).
`loading="lazy"` se explica en el
[Módulo T8](#módulo-t8-un-carrusel-de-imágenes-con-swiper), más adelante.

Antes, la imagen era `[src]="imageUrl()"` y había que ir al componente para
saber de dónde salía. Ahora `product().images | productImage` se lee de
izquierda a derecha: las imágenes del producto, pasadas por el pipe que arma
la URL.

Un beneficio extra de sacar la lógica a un pipe es que se prueba sola, sin
montar la tarjeta. Basta con crear la clase y llamar a `transform`
([`product-image.pipe.spec.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/pipes/product-image.pipe.spec.ts),
fragmento; se corre con `ng test`):

```ts
describe('ProductImagePipe', () => {
  const pipe = new ProductImagePipe()
  const imageUrl = `${environment.baseUrl}/files/product/shirt.jpg`

  it('builds the URL from a single image name', () => {
    expect(pipe.transform('shirt.jpg')).toBe(imageUrl)
  })

  it('uses the first image of a list', () => {
    expect(pipe.transform(['shirt.jpg', 'back.jpg'])).toBe(imageUrl)
  })

  it('returns the placeholder when the list is empty', () => {
    expect(pipe.transform([])).toBe('images/placeholder.svg')
  })
})
```

### Cómo funciona por dentro

Un pipe es una clase con un método `transform`. Lo que va a la izquierda del
`|` es el primer argumento, y lo que va después de cada `:` son los
siguientes. Así, `description | truncateWords: 100` es lo mismo que llamar a
`transform(description, 100)`; `ellipsis` no se pasa, y toma su valor por
defecto.

Los pipes son **puros** por defecto: Angular sólo vuelve a llamar a
`transform` cuando cambia lo que recibe. Si es un objeto o un arreglo, lo que
tiene que cambiar es la referencia, no el contenido. En la práctica se
comporta como el `computed()` que reemplazó: no recalcula si nada cambió. La
diferencia es que el `computed()` pertenecía a un componente y el pipe se
puede usar en cualquiera.

Como los componentes, un pipe es *standalone*: no se registra en un módulo,
sino en el `imports` de cada componente que lo usa.

### Errores comunes

- **Olvidar el pipe en `imports`.** La plantilla no compila: Angular no conoce
  ese nombre.
- **Comparar `-1` con `||`.** `lastIndexOf` devuelve `-1` cuando no encuentra
  nada, y `-1` no es un valor falso (entre los números, sólo `0` lo es). Con
  `value.lastIndexOf(' ', limit) || limit`, una palabra sin espacios termina
  cortada en `slice(0, -1)`: casi entera, sin la última letra. Hay que
  preguntar `lastSpace > 0`.
- **Devolver `unknown` desde `transform`.** Es lo que trae la plantilla del
  generador. Con `unknown`, quien usa el pipe pierde el tipo; se declara el tipo
  real (`string`).
- **Recortar por caracteres en una tarjeta cuando lo que importa es la
  altura.** Si el objetivo es que todas las tarjetas midan lo mismo, la clase
  `line-clamp-3` de Tailwind corta por líneas visibles y deja el texto completo
  en la página para los lectores de pantalla. El pipe sirve cuando hace falta
  un máximo de caracteres.

### Resumen

- Un pipe propio es una clase con `@Pipe` y un método `transform`; se usa con
  `|` y recibe parámetros con `:`.
- Es puro: sólo recalcula cuando cambia lo que recibe.
- `productImage` arma la URL de la imagen o devuelve el placeholder.
- `truncateWords` corta en la última palabra entera y limpia la puntuación
  final antes de `…`.
- Se prueba sin montar componentes, llamando a `transform`.

### Preguntas de entrevista

#### 1. ¿Qué es un pipe puro y qué ventaja tiene?

**Respuesta:**

Es un pipe que Angular sólo vuelve a ejecutar cuando cambia su entrada. Todos
los pipes propios lo son, salvo que se declare `pure: false`. La ventaja es el
rendimiento: si la descripción no cambió, el recorte no se recalcula en cada
detección de cambios. La contracara es que no ve cambios internos de un objeto
o un arreglo: si agregas un elemento a la misma lista, el pipe no se entera.

#### 2. ¿Cuándo conviene un pipe y cuándo un `computed()` en el componente?

**Respuesta:**

Un pipe conviene cuando la transformación es de presentación y se va a usar
en varias plantillas, como formatear una fecha o armar la URL de una imagen.
Un `computed()` conviene cuando el valor depende del estado de ese componente
o se usa en su lógica, no sólo en la plantilla.

#### 3. ¿Por qué el `slice` de Angular no sirve para recortar una descripción?

**Respuesta:**

Porque corta por posición de carácter, sin mirar las palabras: puede dejar
«algo» en vez de «algodón» y no agrega puntos suspensivos. Un pipe propio
puede buscar el último espacio antes del límite, limpiar la puntuación final
y agregar `…`.

#### 4. ¿Cómo se prueba un pipe?

**Respuesta:**

Como una función: se crea la clase con `new` y se llama a `transform` con
distintas entradas, comparando el resultado. No hace falta `TestBed` mientras
el pipe no use `inject()`. Conviene probar los bordes: texto vacío, una lista
vacía, una sola palabra más larga que el límite.

<!-- /study-guide:section:teslo-t6-custom-pipes -->

<!-- study-guide:section:teslo-t7-route-param-input -->

## Módulo T7: El slug de la ruta como un input

**La página de un producto tiene que saber qué producto mostrar, y la
respuesta está en la dirección: `/product/mens_chill_crew_neck_sweatshirt`.**
Este módulo cuenta cómo se lee ese pedazo de la ruta, primero con
`ActivatedRoute`, como se hacía antes, y después con un `input()` que el
router llena solo.

### El problema

Desde el [Módulo T6](#módulo-t6-pipes-propios-para-la-imagen-y-el-texto), la
tarjeta enlaza a `/product/<slug>`. El *slug* es el nombre del producto
escrito para una URL: minúsculas, sin espacios ni tildes. La ruta lo recibe
como un parámetro, `product/:idSlug` en `store-front.routes.ts`, y la página
tiene que sacarlo de ahí para pedirle ese producto a la API.

### El código del repositorio

La primera versión de la página leía el parámetro como se hizo siempre en
Angular: inyectando `ActivatedRoute`, el objeto que describe la ruta activa, y
tomando su `snapshot`:

```ts
export default class ProductPageComponent {
  private productService = inject(ProductService)
  private route = inject(ActivatedRoute)

  slug = this.route.snapshot.paramMap.get('slug') ?? ''

  productResource = rxResource({
    params: () => ({ slug: this.slug }),
    stream: ({ params: { slug } }) => this.productService.getProductBySlug(slug),
  })
}
```

Esta versión tenía dos problemas. El primero es un error de nombres: la ruta
llama al parámetro `idSlug`, y el código pedía `slug`. `get('slug')` devolvía
`null`, el `?? ''` lo convertía en texto vacío y la API recibía un pedido sin
producto. El segundo es más sutil. `snapshot` es una **foto** de la ruta
tomada al crear el componente. Si se navega de un producto a otro sin salir
de la página (desde unos «productos relacionados», por ejemplo), Angular
reutiliza el componente y la foto se queda con el slug viejo.

La versión actual le pide al router que entregue el parámetro como un
`input()`. Se activa una sola vez, en
[`app.config.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/app.config.ts):

```ts
//withComponentInputBinding allows Angular to automatically bind component inputs from route parameters to avoid manually extracting them in the component code using activated route snapshots, less boilerplate and cleaner code. We just need to declare the inputs in the component and Angular will handle the rest.
export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes, withComponentInputBinding()),
    provideHttpClient(),
  ],
}
```

Con eso, la página ya no necesita `ActivatedRoute`: declara un `input()` con el
mismo nombre que el parámetro de la ruta
([`product-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/store-front/pages/product-page/product-page.component.ts),
versión de esta etapa; el Módulo T8 le suma el carrusel, la espera y el botón
para volver):

```ts
export default class ProductPageComponent {
  private productService = inject(ProductService)

  idSlug: InputSignal<string> = input.required<string>()

  product = computed(() => (this.productResource.hasValue() ? this.productResource.value() : null))

  productResource = rxResource({
    params: () => ({ slug: this.idSlug() }),
    stream: ({ params: { slug } }) => this.productService.getProductBySlug(slug),
  })
}
```

Como `idSlug` es una señal, el problema de la foto desaparece: cuando cambia
el parámetro, cambia la señal, y el recurso vuelve a pedir el producto. En
esta etapa la plantilla mostraba el título, la descripción y la primera foto
(el [Módulo T8](#módulo-t8-un-carrusel-de-imágenes-con-swiper) las pone
todas en un carrusel), y el servicio suma un método para pedir un producto por su slug
([`product.service.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/products/services/product.service.ts)):

```ts
getProductBySlug(slug: string): Observable<ProductElement> {
  console.log(slug)
  return (
    this.http
      // Get method to fetch a single product by its slug
      // First argument is the URL with the slug, second argument is optional and can contain query parameters if needed
      .get<ProductElement>(`${this.baseUrl}/products/${slug}`)
      .pipe(tap((response) => console.log(response)))
  )
}
```

### Cómo funciona por dentro

`withComponentInputBinding()` hace que el router, al activar una ruta, busque
en el componente un `input()` con el nombre de cada parámetro y le pase su
valor. La ruta dice `:idSlug`, así que llena el input `idSlug`. El nombre es lo
único que los une: si no coinciden, el input nunca recibe nada. También
funciona con los parámetros de la consulta (`?page=2`) y con los datos fijos de
la ruta (`data`).

Que `idSlug` sea una señal sólo sirve si el recurso **la vigila**, y eso
depende de dónde se lea. `rxResource` vigila las señales que se leen dentro de
`params`; lo que pasa dentro de `stream` no lo observa. Una planilla de Excel
lo muestra bien. Si en la celda A1 está el slug y en B1 escribes
`=BUSCARPRODUCTO(A1)`, Excel sabe que B1 depende de A1: cambias A1 y B1 se
recalcula sola. Si en cambio B1 dice `=BUSCARPRODUCTO("camiseta-negra")`, con
el valor copiado a mano, la primera vez el resultado es el mismo, pero B1 ya
no sabe que A1 existe. En el código:

| Excel                                 | `rxResource`                               |
| ------------------------------------- | ------------------------------------------ |
| La celda A1                           | La señal `idSlug()`, el slug de la ruta    |
| La celda B1                           | El producto que muestra la página          |
| Las referencias de la fórmula (`A1`)  | Lo que se lee dentro de `params`           |
| La función `BUSCARPRODUCTO`           | `stream`, que hace la petición             |

Por eso el slug se lee en `params` y `stream` sólo usa lo que recibe:

```ts
// Tracked: when idSlug changes, the resource asks again
params: () => ({ slug: this.idSlug() }),
stream: ({ params: { slug } }) => this.productService.getProductBySlug(slug),
```

Si se leyera dentro de `stream` (`params: () => ({})` y
`stream: () => this.productService.getProductBySlug(this.idSlug())`), la
primera petición saldría bien, pero un cambio de slug no dispararía otra: es
la fórmula con el valor copiado.

### Errores comunes

- **Que el nombre del input no coincida con el de la ruta.** `idSlug` en la
  ruta y `slug` en el componente no se conectan, y no hay error al compilar.
  Pasa igual con `paramMap.get(...)`.
- **Olvidar `withComponentInputBinding()`.** Sin él, el router no llena ningún
  input. Con `input.required()`, leerlo da un error porque nunca recibió valor.
- **Leer la señal dentro de `stream`.** Funciona la primera vez y deja de
  reaccionar después.
- **Confiar en `snapshot` cuando la página puede reutilizarse.** La foto no se
  actualiza si se navega a otro producto sin salir del componente.

### Resumen

- `withComponentInputBinding()` en `provideRouter` entrega los parámetros de la
  ruta como `input()`.
- El input se llama igual que el parámetro (`:idSlug` → `idSlug`).
- La señal se lee en `params` para que el recurso repita la petición cuando
  cambia.
- `ActivatedRoute` con `snapshot` sigue funcionando, pero no reacciona a los
  cambios.

### Preguntas de entrevista

#### 1. ¿Qué hace `withComponentInputBinding()`?

**Respuesta:**

Hace que el router pase los parámetros de la ruta, los de la consulta y los
datos de la ruta a los `input()` del componente que tengan el mismo nombre. Así
el componente no necesita inyectar `ActivatedRoute` y recibe el valor como una
señal.

#### 2. ¿Qué diferencia hay entre `route.snapshot.paramMap` y un input enlazado a la ruta?

**Respuesta:**

`snapshot` es una foto tomada al crear el componente: si el parámetro cambia y
Angular reutiliza el componente, la foto queda vieja. El input es una señal
que el router actualiza en cada navegación, así que lo que dependa de ella
(un `computed()`, un recurso) se recalcula solo.

#### 3. ¿Por qué el slug se lee en `params` y no en `stream`?

**Respuesta:**

Porque `rxResource` sólo vigila las señales que se leen en `params`. Si cambia
alguna, vuelve a llamar a `stream` con el valor nuevo. Lo que se lee dentro de
`stream` no queda registrado, así que un cambio no dispara otra petición.

<!-- /study-guide:section:teslo-t7-route-param-input -->

<!-- study-guide:section:teslo-t8-swiper-carousel -->

## Módulo T8: Un carrusel de imágenes con Swiper

**Cada producto de la API trae varias fotos, y la página del producto
mostraba sólo la primera.** Este módulo las pone en un carrusel con
[Swiper](https://swiperjs.com/), una librería de JavaScript para deslizar
imágenes, y cuenta cómo se usa una librería que no es de Angular sin pelearse
con Angular: cuándo arrancarla, de dónde sacar el elemento HTML que necesita y
cómo limpiarla al salir.

### El problema

Desde el [Módulo T7](#módulo-t7-el-slug-de-la-ruta-como-un-input), la página
del producto sabe qué producto pedir. Lo que le falta es mostrarlo bien: una
remera tiene foto de frente y de espalda, y la plantilla usaba
`product()?.images | productImage`, que se queda con la primera.

La primera idea es el carrusel de daisyUI, que ya está instalado. Funciona
sólo con CSS: las fotos van en fila y se desliza con el dedo. Pero las flechas
son enlaces a anclas (`#slide2`), que cambian la dirección de la página, no
tiene puntos de paginación ni vuelve al principio después de la última foto.
Swiper resuelve todo eso, con un costo: es JavaScript puro, no un componente
de Angular, y necesita un elemento HTML real sobre el que trabajar.

### El código del repositorio

Swiper se instala con `npm i swiper`. Hay dos formas de usarlo en Angular.
**Swiper Element** son etiquetas propias (`<swiper-container>`) y es lo que
propone su documentación; el detalle es que obliga a declarar
`CUSTOM_ELEMENTS_SCHEMA`, que apaga la revisión de las etiquetas desconocidas en
esa plantilla, y un error de tipeo pasa en silencio. El repositorio usa la otra:
el **núcleo** (`new Swiper(...)`) encerrado en un componente propio. Así queda
tipado y el resto de la aplicación no sabe que Swiper existe.

Los estilos van primero. Angular no deja importar un `.css` desde un archivo
TypeScript, así que se agregan al arreglo `styles` de
[`angular.json`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/angular.json):
el CSS base y uno por cada módulo que se use.

```json
"styles": [
  "node_modules/swiper/swiper.css",
  "node_modules/swiper/modules/navigation.css",
  "node_modules/swiper/modules/pagination.css",
  "src/tailwind.css",
  "src/styles.scss"
]
```

El componente es genérico y vive en `shared/`
([`carousel.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/shared/components/carousel/carousel.component.ts)).
Los comentarios son parte de la explicación:

```ts
import {
  afterNextRender,
  Component,
  DestroyRef,
  ElementRef,
  inject,
  input,
  viewChild,
} from '@angular/core'
// Swiper core instead of Swiper Element (<swiper-container>): Swiper Element needs CUSTOM_ELEMENTS_SCHEMA, which turns off Angular's template checks for unknown tags, so a typo would fail silently. With the core we keep types and only import the modules we use.
import Swiper from 'swiper'
// Swiper core comes naked on purpose: navigation arrows, pagination dots and the rest are modules we import and register one by one, so the bundle only carries what we use.
import { Navigation, Pagination } from 'swiper/modules'

import { ProductImagePipe } from '../../../products/pipes/product-image.pipe'

// Swiper styles are not imported here: they live in the "styles" array of angular.json (swiper.css plus one file per module), because Angular does not support importing CSS from a TS file like other bundlers do. Without them the slides stack one under the other.
@Component({
  selector: 'carousel',
  imports: [ProductImagePipe],
  templateUrl: './carousel.component.html',
})
export class CarouselComponent {
  images = input.required<string[]>()
  // Swiper is not an Angular component, it is a plain JS library that needs a real HTML element to work on. viewChild gives us that element from the #swiperDiv reference in the template.
  swiperDiv = viewChild.required<ElementRef<HTMLDivElement>>('swiperDiv')
  // Like the receipt you keep before leaving the store: inject() only works while Angular is creating the component (constructor or field), so we grab DestroyRef here and use it later inside the callback.
  private destroyRef = inject(DestroyRef)

  constructor() {
    // Swiper needs the real DOM, so it starts after the first render. In the constructor the template does not exist yet, and afterNextRender runs only in the browser, never on the server.
    afterNextRender(() => {
      const swiper = new Swiper(this.swiperDiv().nativeElement, {
        modules: [Navigation, Pagination],
        loop: true,
        // The classes must match the divs in the template, Swiper looks for them inside the container
        pagination: { el: '.swiper-pagination', clickable: true },
        navigation: { nextEl: '.swiper-button-next', prevEl: '.swiper-button-prev' },
      })
      // Clean up after ourselves: Swiper adds its own listeners (window resize, touch and mouse drag), and if we leave the page without destroying it they keep living in memory.
      this.destroyRef.onDestroy(() => swiper.destroy())
    })
  }

  // Swiper reads the slides only once, when it starts. If images changed after that, we would need swiper.update(). The product page avoids it by rendering the carousel only when the product has arrived (@if).
}
```

La plantilla tiene la forma que Swiper espera: un contenedor `.swiper`, adentro
un `.swiper-wrapper` y una `.swiper-slide` por foto, y los `div` vacíos donde
Swiper dibuja los puntos y las flechas
([`carousel.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/shared/components/carousel/carousel.component.html)):

```html
<div #swiperDiv class="swiper">
  <div class="swiper-wrapper">
    @for (image of images(); track image; let i = $index) {
      <div class="swiper-slide">
        <img
          [src]="image | productImage"
          loading="lazy"
          [alt]="'Foto ' + (i + 1)"
          class="w-full aspect-square object-cover"
        />
      </div>
    }
  </div>
  <div class="swiper-pagination"></div>
  <div class="swiper-button-prev"></div>
  <div class="swiper-button-next"></div>
</div>
```

`loading="lazy"` le dice al navegador que no descargue una foto hasta que
esté por aparecer en pantalla; la tarjeta de la portada usa lo mismo. Y
`aspect-square object-cover` hace que todas las fotos ocupen un cuadrado,
recortando lo que sobra en vez de deformarlas.

La página del producto
([`product-page.component.html`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/store-front/pages/product-page/product-page.component.html))
muestra un indicador mientras llega la respuesta y dibuja el carrusel sólo
cuando el producto ya está:

```html
@if (isLoading()) {
  <div class="flex justify-center items-center h-screen">
    <span class="loading loading-spinner loading-lg"></span>
  </div>
}
<!-- The carousel is drawn only when the product has arrived, so Swiper starts with the images already in the DOM. One @if with "as" is enough: inside it, product is never null and we do not need ?. -->
@if (product(); as product) {
  <carousel [images]="productImages()" />
  <h2 class="text-2xl font-bold text-primary my-5">{{ product.title }}</h2>
  <p>{{ product.description }}</p>
}

<button (click)="navigateBack()" class="btn btn-outline btn-accent mt-4">Go Back</button>
```

Del lado del componente
([`product-page.component.ts`](https://github.com/Reskyon/angular-ufh/blob/main/09-teslo-shop/src/app/store-front/pages/product-page/product-page.component.ts),
fragmento), aparecen tres piezas nuevas junto al recurso del Módulo T7:

```ts
productImages = computed(() => this.product()?.images ?? [])

// A really cool feature of rxResource is that it provides an easy way to track loading state
// without having to manually manage it. This is especially useful for showing
// loading indicators in the UI.
isLoading = computed(() => this.productResource.isLoading())

// Same as the browser back button. If the user opened this URL directly (a shared link), there is no previous page in the app and it leaves the site
navigateBack() {
  window.history.back()
}
```

`isLoading()` viene gratis con `rxResource`: vale `true` mientras la petición
está en camino, sin que haga falta una señal propia que prender y apagar.

### Cómo funciona por dentro

Angular y Swiper se reparten el trabajo. Angular dibuja el HTML (el
contenedor y una diapositiva por foto, con el `@for`) y Swiper, después, toma
ese HTML y le agrega el movimiento: arrastrar, las flechas, los puntos. Por eso
el orden importa, y hay tres piezas que lo garantizan.

La primera es `viewChild`. El `#swiperDiv` de la plantilla es una referencia a
un elemento, y `viewChild.required('swiperDiv')` la convierte en una señal que
devuelve ese elemento. Es lo que se le pasa a `new Swiper(...)`.

La segunda es `afterNextRender`. En el constructor la plantilla todavía no
existe: si se creara Swiper ahí, no encontraría el contenedor. `afterNextRender`
guarda la función y la ejecuta una sola vez, cuando Angular terminó de dibujar
el componente en la página. Además, sólo corre en el navegador, nunca en el
servidor, donde no hay página que deslizar.

La tercera es la limpieza. Swiper agrega sus propios oyentes de eventos (el
cambio de tamaño de la ventana, el arrastre con el dedo o el mouse), y Angular
no sabe que existen. Si se sale de la página sin destruirlo, quedan vivos en
memoria. `DestroyRef.onDestroy` registra una función que Angular llama al
destruir el componente, y ahí va `swiper.destroy()`.

Hay un detalle con `inject()`: sólo funciona mientras Angular está creando el
componente, en el constructor o al declarar una propiedad. La función de
`afterNextRender` corre después, así que un `inject(DestroyRef)` dentro de
ella falla. Es como el ticket de la tienda: hay que pedirlo antes de salir,
porque después ya no hay a quién pedírselo. Por eso `destroyRef` se declara
como propiedad y el callback sólo lo usa.

Por último, Swiper lee las diapositivas una sola vez, al arrancar. Si después
cambiaran las fotos, habría que avisarle con `swiper.update()`. La página lo
evita con el `@if`: el carrusel no existe hasta que el producto llega, así que
Swiper arranca con las fotos ya puestas.

### Errores comunes

- **Olvidar el CSS.** Sin `swiper.css`, las fotos quedan una debajo de la otra
  y las flechas no aparecen. Después de tocar `styles` en `angular.json` hay
  que reiniciar `ng serve`.
- **Llamar a `inject()` dentro de `afterNextRender`.** Angular avisa que
  `inject()` se usó fuera de su contexto. Se inyecta en una propiedad y se usa
  adentro.
- **Crear Swiper en el constructor.** El contenedor todavía no existe.
- **Cambiar las clases de la plantilla.** Swiper busca `.swiper-wrapper`,
  `.swiper-slide` y las clases que se le pasan en `pagination` y `navigation`;
  si no coinciden, no hay error, pero tampoco puntos ni flechas.
- **Un producto con una sola foto y `loop: true`.** No hay con qué dar la
  vuelta: Swiper avisa en la consola que faltan diapositivas para el modo
  circular.

### Resumen

- Swiper se usa desde su núcleo (`new Swiper`) dentro de un componente propio;
  Swiper Element obliga a `CUSTOM_ELEMENTS_SCHEMA`.
- Los estilos van en `styles` de `angular.json`, uno por módulo.
- `viewChild` da el elemento, `afterNextRender` espera a que exista y
  `DestroyRef` limpia al salir.
- `inject()` se llama al crear el componente, nunca dentro de un callback.
- Con `@if`, el carrusel se dibuja cuando el producto ya llegó, y `isLoading()`
  de `rxResource` muestra la espera.

### Preguntas de entrevista

#### 1. ¿Cómo se integra una librería de JavaScript que manipula el DOM en un componente de Angular?

**Respuesta:**

Se le da un elemento de la plantilla con `viewChild`, se la inicia en
`afterNextRender` (cuando ese elemento ya está en la página) y se la destruye
con `DestroyRef.onDestroy`. Conviene encerrarla en un componente propio, para
que el resto de la aplicación use una etiqueta de Angular y no la librería.

#### 2. ¿Por qué `inject()` falla dentro de `afterNextRender` y funciona en una propiedad?

**Respuesta:**

Porque `inject()` necesita saber qué componente se está creando, y eso sólo se
sabe mientras Angular lo construye: en el constructor y al inicializar las
propiedades. El callback de `afterNextRender` corre más tarde. Se inyecta antes
y se guarda en una propiedad; si hace falta inyectar más tarde, existe
`runInInjectionContext`.

#### 3. ¿Qué diferencia hay entre `afterNextRender` y hacer el trabajo en el constructor?

**Respuesta:**

En el constructor la plantilla todavía no está en la página, así que no hay
elementos que tocar. `afterNextRender` ejecuta la función una vez, después del
siguiente dibujo, y sólo en el navegador. Es el reemplazo de `ngAfterViewInit`
para el trabajo con el DOM.

#### 4. ¿Qué gana el componente con `CUSTOM_ELEMENTS_SCHEMA` y qué pierde?

**Respuesta:**

Gana poder usar etiquetas que Angular no conoce, como las de un *web
component* (`<swiper-container>`). Pierde la revisión de esas etiquetas: un
nombre mal escrito o una propiedad inexistente ya no da error al compilar.

<!-- /study-guide:section:teslo-t8-swiper-carousel -->
