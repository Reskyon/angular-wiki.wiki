# Angular: preguntas y respuestas de entrevista

Cuarenta preguntas de entrevista técnica sobre Angular, ordenadas en cuatro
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

## Nivel 1: Principiante

### Componentes y plantillas

#### ¿Qué es un componente de Angular?

**Respuesta:**

Un componente es una pieza de la interfaz que combina una clase TypeScript, una plantilla y, cuando hacen falta, estilos. La clase guarda los datos y el comportamiento. La plantilla describe qué se muestra y cómo se responde a las acciones del usuario. Por ejemplo, una tarjeta de producto recibe un producto y muestra su nombre, su precio y un botón para agregarlo al carrito.

#### ¿Cómo funcionan por dentro decoradores como `@Component`?

**Respuesta:**

`@Component` le indica a Angular que una clase representa un componente y le aporta metadatos como el selector, la plantilla y sus dependencias de plantilla. Con la compilación AOT, Angular analiza esos metadatos durante el build y convierte la plantilla en instrucciones que el runtime usa para crear y actualizar la vista. Por ejemplo, el selector `app-product-card` permite referirse al componente mediante `<app-product-card />` en otra plantilla que lo haya importado. [Compilación AOT en Angular](https://angular.dev/tools/cli/aot-compiler)

#### ¿Para qué sirve el decorador `@NgModule`?

**Respuesta:**

`@NgModule` agrupa piezas de Angular en aplicaciones y bibliotecas que usan módulos. `declarations` reúne componentes, directivas y pipes declarables del módulo. `imports` incorpora dependencias, `exports` indica qué piezas se ofrecen a quienes lo importan y `providers` registra dependencias inyectables. Por ejemplo, un módulo puede exportar su componente de tarjeta para que otro módulo lo use. En una aplicación standalone, el componente declara sus dependencias de plantilla en sus propios `imports`. [Guía de NgModules](https://angular.dev/guide/ngmodules/overview)

#### ¿Cómo funciona el enlace de datos en Angular?

**Respuesta:**

El enlace de datos conecta la clase con la plantilla. La interpolación `{{ name }}` muestra texto y `[disabled]="isSaving"` asigna un valor a una propiedad del elemento. El enlace de eventos `(click)="save()"` llama a un método cuando ocurre el evento. El enlace bidireccional, como `[(ngModel)]="name"` con `FormsModule`, combina ambas direcciones para que el campo muestre el valor y las ediciones actualicen la propiedad.

#### ¿Cómo pasas datos de un componente padre a uno hijo?

**Respuesta:**

El hijo declara una entrada y el padre le asigna un valor con un enlace de propiedad. Por ejemplo, el hijo declara `product = input.required<Product>()` y el padre escribe `<app-product-card [product]="selectedProduct" />`. En la plantilla del hijo, `{{ product().name }}` muestra el nombre. Si el hijo necesita avisar que seleccionaron el producto, puede emitir un evento con una salida declarada mediante `output()`.

#### ¿Para qué sirven `*ngIf` y `*ngFor`?

**Respuesta:**

`*ngIf` crea o retira una vista según una condición. `*ngFor` repite una vista para cada elemento de una colección. En versiones que incluyen estas directivas, puedes encontrar `*ngIf="isLoggedIn"` para mostrar el menú de una sesión iniciada y `*ngFor="let product of products"` para pintar un catálogo. En Angular moderno se usan los bloques `@if` y `@for`. Con `track product.id` en el bucle, Angular puede reutilizar los elementos correspondientes aunque la lista se recargue. [Control de flujo en plantillas](https://angular.dev/guide/templates/control-flow)

### Rutas y formularios

#### ¿Cómo defines una ruta en Angular?

**Respuesta:**

Una ruta vincula un segmento de la URL con el componente que se debe mostrar. En una aplicación standalone, puedes registrar `provideRouter([{ path: 'products', component: ProductsPage }])` en los proveedores de la aplicación. Al abrir `/products`, el router muestra `ProductsPage` en el `<router-outlet />` correspondiente. Para un detalle con identificador, puedes usar `path: 'products/:id'`.

#### ¿Cuál es la diferencia entre los formularios dirigidos por plantilla y los reactivos?

**Respuesta:**

En un formulario dirigido por plantilla, declaras los campos y sus reglas principalmente en el HTML con directivas como `ngModel` y `required`. En uno reactivo, creas controles y grupos en TypeScript con `FormControl` o `FormGroup`, y los conectas a la plantilla. Un campo sencillo de búsqueda puede resolverse con `ngModel`. Si un formulario agrega campos según las respuestas del usuario o valida relaciones entre varios campos, el modelo reactivo facilita escribir y probar esas reglas.

## Nivel 2: Intermedio

### Ciclo de vida y dependencias

#### ¿Cómo es el ciclo de vida de una aplicación Angular?

**Respuesta:**

Angular arranca la aplicación, configura sus proveedores y crea el componente raíz. Desde allí crea y actualiza las vistas según las condiciones de las plantillas y la navegación. Cada componente tiene su propio ciclo de vida. Si hay entradas enlazadas que cambian al crearlo, `ngOnChanges` se ejecuta antes de `ngOnInit`. `ngAfterViewInit` ocurre cuando se ha inicializado su vista y `ngOnDestroy` cuando Angular destruye la instancia. Por ejemplo, al salir de una ruta se suele destruir su componente, salvo que una estrategia de reutilización lo conserve.

#### ¿Por qué es importante la inyección de dependencias en Angular?

**Respuesta:**

La inyección de dependencias permite que una clase pida lo que necesita y que Angular resuelva qué instancia entregarle. Un componente puede declarar `private readonly products = inject(ProductsService)`. El inyector localiza un proveedor de ese servicio y crea o reutiliza la instancia del alcance correspondiente. En una prueba puedes sustituir el proveedor por un doble que devuelva datos controlados.

#### ¿Cuándo conviene usar un servicio y cuándo un componente?

**Respuesta:**

Un componente se ocupa de mostrar una vista y responder a las acciones de esa vista. Un servicio es un buen lugar para lógica sin interfaz propia, como consultar una API, compartir estado o coordinar operaciones de un dominio. Por ejemplo, la pantalla de pedidos decide cómo presentar un error y `OrdersService` centraliza la consulta de pedidos que también utiliza el panel de cuenta.

#### ¿Cómo compartes datos entre componentes que no tienen una relación directa?

**Respuesta:**

Ambos componentes pueden inyectar un servicio compartido que expone el estado mediante una señal de solo lectura o un Observable. Una lista y una barra lateral, por ejemplo, pueden leer el producto seleccionado y llamar a métodos del servicio para cambiarlo. Registra el servicio en el ancestro común más cercano o en la raíz si varios dominios comparten el dato. Si cada componente lo declara en sus propios `providers`, cada uno recibe una instancia independiente.

### Plantillas y validación

#### ¿Qué diferencia hay entre un pipe y una directiva?

**Respuesta:**

Un pipe transforma un valor para usar el resultado en una expresión de plantilla, como `{{ total | currency }}`. Una directiva se aplica a un elemento o una plantilla y modifica su comportamiento o la forma en que se crean sus vistas. Por ejemplo, una directiva `appHighlight` puede resaltar un campo que recibe el foco, mientras un pipe puede formatear la fecha que aparece a su lado.

#### ¿Cómo organizas la validación de formularios de manera eficiente?

**Respuesta:**

Coloca cada regla en el nivel al que pertenece. Usa validadores de campo para condiciones como el formato del correo y un validador de grupo para comprobar que dos contraseñas coincidan. Muestra los errores tras tocar el campo o intentar enviar el formulario. Para comprobar en el servidor si un correo está disponible, un validador asíncrono con `updateOn: 'blur'` reduce las consultas mientras se escribe. Durante ese chequeo el control puede estar en estado `pending`. El servidor debe validar también los datos al recibir el envío.

### Navegación y HTTP

#### ¿Cómo maneja el router la carga diferida?

**Respuesta:**

El router puede resolver un `import()` dinámico al necesitar una ruta. Usa `loadComponent` para traer un componente standalone y `loadChildren` para traer rutas hijas o un módulo de rutas. Por ejemplo, una pantalla de administración puede quedar en un chunk separado del JavaScript inicial. Si configuras precarga, el router puede descargar ciertas rutas en segundo plano después de la navegación inicial.

#### ¿Qué son los guards y para qué se usan?

**Respuesta:**

Son funciones que participan en las decisiones de navegación. Un `CanActivateFn` puede dejar entrar a una pantalla o devolver un `UrlTree` para redirigir al inicio de sesión. `CanDeactivateFn` puede pedir confirmación al salir de un formulario con cambios. Si `CanMatchFn` devuelve `false`, el router puede intentar otra ruta compatible. La autorización de datos y operaciones se aplica también en el servidor. [Guía de guards](https://angular.dev/guide/routing/route-guards)

#### ¿Cómo usas interceptores en peticiones HTTP?

**Respuesta:**

Un interceptor añade comportamiento común a las peticiones que pasan por `HttpClient`. Registra interceptores funcionales con `provideHttpClient(withInterceptors([authInterceptor]))`. Según el orden configurado, cada interceptor recibe la petición y llama a `next`. Para agregar un encabezado de autorización a las peticiones de tu API, usa `request.clone({ setHeaders: { Authorization: token } })` con el valor de encabezado ya formado. También puedes observar las respuestas o sus errores antes de devolver el flujo. [Guía de interceptores](https://angular.dev/guide/http/interceptors)

#### ¿En qué se diferencian una Promise y un Observable?

**Respuesta:**

Una Promise se resuelve o se rechaza una sola vez. El trabajo asociado, como una llamada a `fetch()`, normalmente empieza al iniciarlo. Un Observable puede emitir cero, uno o varios valores y después completar, fallar o seguir abierto. Un Observable frío, como el que devuelve `HttpClient.get()`, inicia su trabajo con cada suscripción. Cancelar esa suscripción puede abortar la petición pendiente. Para cancelar un `fetch()` se usa el mecanismo de la operación, como `AbortController`.

## Nivel 3: Avanzado

### Compilación y rendimiento

#### ¿Cómo cambia el build de Angular entre desarrollo y producción?

**Respuesta:**

La configuración de desarrollo busca recompilaciones rápidas y código fácil de depurar. Suele habilitar mapas de código fuente y reducir optimizaciones. La configuración de producción suele minificar JavaScript y CSS y eliminar código sin uso. También puede aplicar hashes en nombres de archivos para facilitar el manejo de caché. Revisa `angular.json` para saber qué opciones usa el proyecto con `ng build --configuration production`. AOT es una opción independiente y puede estar activa en ambas configuraciones. [Configuración del workspace](https://angular.dev/reference/configs/workspace-config)

#### ¿Cómo reduces el tamaño del bundle en una aplicación empresarial?

**Respuesta:**

Mide primero el JavaScript inicial y los chunks de las rutas más usadas. Con un builder compatible, genera estadísticas con `ng build --configuration production --stats-json` para encontrar dependencias pesadas o duplicadas. Carga pantallas completas por ruta y difiere partes costosas de una pantalla con `@defer` cuando su contenido pueda esperar. Revisa importaciones que arrastren paquetes completos y añade presupuestos de tamaño en CI. Partir el código redistribuye la descarga. Si una biblioteca es pesada incluso cuando se carga más tarde, evalúa qué parte necesitas o si conviene sustituirla. [Build y presupuestos de tamaño](https://angular.dev/tools/cli/build) · [Vistas diferibles](https://angular.dev/guide/templates/defer)

#### ¿Cómo optimizas el rendimiento general de una aplicación Angular?

**Respuesta:**

Mide el flujo concreto en condiciones parecidas a las del usuario. Un inicio lento puede venir de la imagen principal, del servidor o del JavaScript inicial. Una tabla lenta al desplazarse puede tener demasiados nodos en el DOM, cálculos repetidos en la plantilla o eventos procesados a demasiada frecuencia. Usa el panel de rendimiento del navegador y Angular DevTools para localizar el costo. Si el problema es una tabla con miles de nodos, virtualiza las filas visibles y usa una identidad estable. Vuelve a medir la interacción bajo las mismas condiciones para comprobar el efecto.

#### ¿Cómo influye Zone.js en la detección de cambios de Angular?

**Respuesta:**

En una aplicación configurada con zonas, Zone.js instrumenta APIs asíncronas como temporizadores y eventos. Angular usa las notificaciones de `NgZone` para decidir cuándo sincronizar vistas. Por eso un temporizador frecuente puede provocar comprobaciones aunque el estado visible siga igual. La modalidad zoneless, predeterminada desde Angular 21, se apoya en notificaciones como la actualización de una señal leída en una plantilla o una llamada a `markForCheck()`. Zone.js interviene en la programación de la comprobación. La estrategia de cada componente influye en qué vistas se revisan. [Detección de cambios sin Zone.js](https://angular.dev/guide/zoneless)

#### ¿Cuándo conviene usar `ChangeDetectionStrategy.OnPush`?

**Respuesta:**

`OnPush` permite omitir subárboles que Angular puede considerar actualizados. Encaja cuando la vista recibe nuevas referencias a través de entradas, lee señales o consume Observables mediante `AsyncPipe`. Los eventos manejados dentro del subárbol y las marcas explícitas con `markForCheck()` también pueden provocar una revisión. Si el padre cambia `product.price` sobre el mismo objeto, ese cambio por sí solo puede quedar sin pintar. Pasar un nuevo objeto hace visible el cambio en la entrada. `OnPush` es la estrategia predeterminada desde Angular 22. En código anterior es común encontrarla declarada en el decorador. [Cómo Angular omite subárboles](https://angular.dev/best-practices/skipping-subtrees)

### RxJS y estado basado en flujos

#### ¿Cuándo elegirías un `Subject` y cuándo un `BehaviorSubject`?

**Respuesta:**

Un `Subject` difunde a sus suscriptores activos lo que recibe mediante `next()`. Es útil para eventos como solicitar una recarga. Un `BehaviorSubject` requiere un valor inicial y entrega el valor actual en cuanto un nuevo consumidor se suscribe mientras el flujo sigue activo. Sirve para representar un filtro que ambos paneles deben conocer cuando se montan. Expón al exterior un Observable de solo lectura y concentra las llamadas a `next()` donde se aplican las reglas del estado. [Subjects en RxJS](https://rxjs.dev/guide/subject)

#### ¿Qué problema resuelve `AsyncPipe`?

**Respuesta:**

`AsyncPipe` suscribe la plantilla a un Observable o lee el resultado de una Promise. Entrega el último valor disponible, marca la vista para comprobación cuando cambia y libera la suscripción anterior si cambia la referencia o se destruye la vista. Por ejemplo, `@if (products$ | async; as products)` permite reutilizar el valor dentro del bloque. Evita aplicar el pipe varias veces sobre el mismo Observable frío si cada suscripción puede disparar una petición. Modela la carga, el vacío y el error como estados explícitos de la vista cuando el usuario necesite distinguirlos. [API de AsyncPipe](https://angular.dev/api/common/AsyncPipe)

#### ¿Cómo manejas transformaciones complejas y cambios de estado en flujos de datos?

**Respuesta:**

Elige los operadores según cómo debe cambiar el dato y qué debe ocurrir si llega un evento nuevo mientras hay trabajo pendiente. Usa `map` para transformar emisiones y `scan` para acumular estado sin mutar el valor anterior. Para el trabajo asíncrono, `switchMap` reemplaza la operación anterior, `concatMap` procesa en orden, `mergeMap` permite concurrencia y `exhaustMap` ignora nuevos intentos mientras hay uno activo. Por ejemplo, en un buscador, `debounceTime`, `distinctUntilChanged` y `switchMap` evitan que una respuesta vieja sustituya los resultados recientes. Captura el error dentro de la petición si quieres que el flujo de búsquedas siga activo.

### Estilos y errores

#### ¿Qué diferencia hay entre las estrategias de `ViewEncapsulation`?

**Respuesta:**

Con `Emulated`, Angular agrega atributos a los elementos y reescribe selectores para acotar los estilos del componente. Los estilos globales aún pueden afectarlo. Con `ShadowDom`, el navegador crea un árbol aislado que cambia el alcance del CSS y la manera de integrar temas. Las propiedades personalizadas de CSS pueden heredarse a través del host. `ExperimentalIsolatedShadowDom` también crea un árbol nativo y evita que Angular incorpore estilos globales dentro de él. Su API es experimental. Con `None`, las reglas del componente tienen alcance global. Usa `Emulated` para el aislamiento habitual, `ShadowDom` cuando necesites una frontera nativa y `None` cuando el alcance global sea deliberado y puedas controlar posibles colisiones. [Estilos de componentes](https://angular.dev/guide/components/styling)

#### ¿Cómo gestiona Angular los errores globales?

**Respuesta:**

Angular envía a `ErrorHandler` los errores no manejados que captura en trabajo que él ejecuta, por ejemplo durante ciertos pasos del ciclo de vida. Puedes registrar una implementación propia para reportarlos y añadir contexto útil. Los errores recuperables se resuelven cerca del origen. Por ejemplo, la pantalla de pedidos puede capturar un fallo de red y mostrar un botón de reintento, mientras el manejador global registra un error inesperado al renderizar. Los errores del navegador fuera de las llamadas gestionadas por Angular requieren la captura correspondiente, como `provideBrowserGlobalErrorListeners()` si está configurado. [Errores no manejados en Angular](https://angular.dev/best-practices/error-handling)

## Nivel 4: Experto

### Arquitectura, compilación e inyección

#### ¿Cómo diseñarías una aplicación Angular con microfrontends?

**Respuesta:**

Empieza por fronteras de negocio que puedan tener equipos y despliegues independientes, como catálogo y facturación. Una aplicación contenedora puede componerlos por ruta y encargarse de navegación, sesión y pantallas de error. Define contratos versionados para la integración y decide qué dependencias compartir. Compartir Angular reduce duplicación si los despliegues mantienen versiones compatibles. Ejecutar aplicaciones aisladas facilita evolucionarlas por separado a cambio de más peso e integración. La federación de módulos es una opción si encaja con el builder. Prueba fallos de carga y compatibilidad de contratos entre despliegues. Si el objetivo es solo organizar el código, las rutas lazy de una aplicación modular pueden ofrecer la separación necesaria con una sola entrega.

#### ¿Cómo influyen los componentes standalone en la arquitectura?

**Respuesta:**

Los componentes standalone declaran directamente las dependencias de su plantilla. La aplicación puede arrancar con `bootstrapApplication`, configurar proveedores globales al arrancar y declarar proveedores específicos en rutas. Esto facilita organizar el código por funcionalidades y cargar sus páginas con `loadComponent` o sus rutas con `loadChildren`. La frontera de carga sigue dependiendo de dónde pongas el `import()` dinámico. Un import estático desde la raíz puede traer la funcionalidad al bundle inicial. Durante una migración, un componente standalone puede importar un NgModule existente para reutilizar lo que exporta.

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

#### ¿Qué cambió con el compilador Ivy?

**Respuesta:**

Ivy reemplazó a View Engine como motor de compilación y renderizado predeterminado en Angular 9. El compilador convierte cada plantilla en instrucciones que crean y actualizan la vista. Las definiciones generadas quedan asociadas a sus clases, lo que favorece la compilación local y permite al empaquetador descartar piezas sin uso cuando el grafo de dependencias lo permite. Para distribuir una biblioteca, la compilación parcial genera una representación intermedia que el linker completa al compilar la aplicación consumidora. Las instrucciones de compilación completa son privadas y requieren compatibilidad estrecha con el runtime. [Formato de paquetes Angular](https://angular.dev/tools/libraries/angular-package-format) · [Compilación Ivy de bibliotecas](https://v19.angular.dev/tools/libraries/creating-libraries)

### Vistas y detección de cambios

#### ¿En qué se distinguen las directivas estructurales y las de atributo?

**Respuesta:**

Una directiva estructural crea o elimina vistas incrustadas. La sintaxis `*appUnless="isSaving"` hace que Angular convierta el elemento en contenido de un `ng-template`. La directiva puede recibir su `TemplateRef` y usar `ViewContainerRef` para controlar cuándo se instancia. Una directiva de atributo actúa sobre el host existente, como `appHighlight` al cambiar una clase según el foco. La sintaxis abreviada admite una directiva estructural por elemento. Si necesitas combinar dos, agrega un nivel con `ng-container`. Bloques integrados como `@if` tienen su propia sintaxis y forman parte del lenguaje de plantillas. [Directivas estructurales](https://angular.dev/guide/directives/structural-directives)

#### ¿Cómo controlarías la detección de cambios para conjuntos de datos masivos?

**Respuesta:**

Primero reduce el trabajo por actualización. Virtualiza las filas, usa claves estables, aplica paginación cuando corresponda y calcula datos derivados fuera del recorrido de cada fila. Si las actualizaciones llegan a gran frecuencia, agrúpalas a un ritmo que la vista pueda mostrar sin atascar el navegador. En una vista aislada con un costo medido, puedes usar `ChangeDetectorRef.detach()` y ejecutar `detectChanges()` localmente después de cada lote. Una vista separada queda fuera de las revisiones normales aunque se marque como pendiente. La solución debe incluir cuándo volver a adjuntarla y cómo liberar el temporizador o la suscripción. Este control manual también afecta la rapidez con que aparecen cambios de selección, carga o error. [API de ChangeDetectorRef](https://angular.dev/api/core/ChangeDetectorRef)

#### ¿Qué papel tienen las zonas en el rendimiento de una aplicación?

**Respuesta:**

En un proyecto basado en Zone.js, bucles de animación, eventos de puntero o callbacks de terceros pueden generar sincronizaciones repetidas. Si el perfil muestra ese costo, inicializa ese trabajo con `NgZone.runOutsideAngular()` y vuelve al contexto de Angular cuando haya un resultado que mostrar. Por ejemplo, procesa el arrastre fuera de la zona y publica la posición final al soltar. Con zoneless, revisa la frecuencia de las notificaciones que sí programan una actualización, como escribir en una señal que lee una plantilla. Al migrar, verifica integraciones que antes dependían de Zone.js y prueba que los cambios asíncronos sigan reflejándose. También mide costos de diseño y pintura del navegador si el perfil los señala. [Zone pollution](https://angular.dev/best-practices/zone-pollution) · [Zoneless](https://angular.dev/guide/zoneless)

### Renderizado en servidor

#### ¿Cómo implementas SSR en Angular y cuándo conviene usarlo?

**Respuesta:**

En un proyecto existente, `ng add @angular/ssr` incorpora la configuración de servidor. Define el modo por ruta en la configuración de rutas del servidor. Usa `RenderMode.Server` para generar HTML por petición cuando el contenido debe estar actualizado al entrar, `RenderMode.Prerender` para páginas conocidas durante el build y `RenderMode.Client` para pantallas que pueden renderizarse en el navegador. Activa o conserva la hidratación con `provideClientHydration()` para reutilizar el HTML inicial y conectarlo con Angular en el cliente.

Asegura que servidor y cliente construyan el mismo DOM inicial. Mueve el acceso a `window` y a librerías exclusivas del navegador a código que se ejecute allí, por ejemplo en `afterNextRender`. Prueba una entrada directa a la ruta, la hidratación y la navegación posterior. SSR por petición suma carga y latencia de servidor. Si la respuesta contiene datos del usuario, configura la caché para evitar compartir ese HTML entre sesiones. [Renderizado híbrido](https://angular.dev/guide/ssr) · [Hidratación](https://angular.dev/guide/hydration)

### Estado, suscripciones y pruebas

#### ¿Cómo evitas fugas de memoria con suscripciones de RxJS?

**Respuesta:**

Haz coincidir la vida de la suscripción con la de su consumidor. Usa `AsyncPipe` en plantillas y `takeUntilDestroyed()` para suscripciones imperativas. Si llamas al operador fuera de un contexto de inyección, pásale el `DestroyRef`. Colócalo después de operadores como `switchMap` si también quieres cancelar la suscripción interna al destruir el componente. Una petición HTTP normal termina por sí sola, pero cancelar una petición pendiente puede ahorrar trabajo y evitar efectos tardíos.

Revisa también el productor. Un socket abierto por un servicio de raíz puede sobrevivir a todos sus componentes, y una caché puede retener valores aunque ya no se vean. Si usas `shareReplay` con un origen que sigue emitiendo, evalúa `refCount: true` para desconectarlo cuando se vaya el último suscriptor. Verifica el cierre con un flujo que registre su limpieza o con un perfil de memoria tras entrar y salir varias veces de la pantalla. [takeUntilDestroyed](https://angular.dev/api/core/rxjs-interop/takeUntilDestroyed)

#### ¿Cómo pruebas componentes con dependencias asíncronas complejas?

**Respuesta:**

Controla el momento de cada emisión o respuesta. Registra en `TestBed` un doble del servicio que exponga un `Subject` y, desde la prueba, emite un resultado de éxito o error. Comprueba qué ve el usuario antes y después de la emisión. Si hay una petición HTTP real dentro de lo que quieres probar, usa `HttpTestingController` para verificarla y entregar una respuesta con `flush()`. Espera a que la vista se estabilice con `fixture.whenStable()` cuando la actualización sea programada.

Para temporizadores, usa el reloj falso de tu entorno de pruebas. Para secuencias de operadores, usa `TestScheduler` en una prueba del flujo. En una búsqueda, puedes simular dos términos seguidos y comprobar que solo se muestran los resultados del último, además de cubrir el error y la destrucción de la vista. Las esperas de tiempo fijo vuelven estas pruebas sensibles a la velocidad del entorno. [Escenarios de prueba de componentes](https://angular.dev/guide/testing/components-scenarios) · [Pruebas de HTTP](https://angular.dev/guide/http/testing)

#### ¿Cómo gestionas el estado con herramientas de Angular y RxJS?

**Respuesta:**

Usa señales para el estado síncrono y `computed()` para valores derivados. Conserva el estado local en el componente y, si varios consumidores lo comparten, muévelo a un servicio con el alcance adecuado. El servicio puede guardar una señal privada, exponer `asReadonly()` y ofrecer operaciones como `addProduct()`. Actualiza colecciones con nuevas referencias. La señal de solo lectura limita quién puede llamar a `set()` o `update()`, pero los objetos que contiene siguen siendo mutables.

Usa RxJS cuando importen la concurrencia, la cancelación o la composición de eventos. Un carrito puede tener una señal con sus productos y un total calculado, mientras la búsqueda de productos usa `switchMap` para reemplazar peticiones pendientes. Conserva una sola fuente de verdad por dato y decide qué se comparte, qué se persiste y qué se deriva. Si el flujo de edición exige deshacer acciones o rastrear transiciones, define esas transiciones de forma explícita y comprueba cómo se recupera el estado tras un error. [Señales de Angular](https://angular.dev/guide/signals) · [Interoperabilidad con RxJS](https://angular.dev/ecosystem/rxjs-interop)
