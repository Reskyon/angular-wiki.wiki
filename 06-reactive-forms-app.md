# Parte 6: Reactive Forms App

Una aplicación pequeña para aprender **formularios reactivos** (*reactive
forms*): la forma de Angular de construir un formulario **en el código del
componente**, donde cada campo es un objeto que sabe su valor, si es válido y
si el usuario ya lo tocó. La plantilla solo se conecta a ese objeto. Es una
aplicación Angular 22 creada con `ng new`, standalone y *zoneless*, igual que
las partes anteriores, pero aquí el aspecto lo da **Bootstrap**, no Tailwind CSS
ni daisyUI. Viene después de la [Parte 5: Pipes App](05-pipes-app) porque usa
el pipe `json` para mirar el estado del formulario
([Módulo PP6](05-pipes-app#módulo-pp6-pipes-poco-comunes-i18nselect-i18nplural-slice-json-y-keyvalue)).

**Proyecto:** `06-reactive-forms-app/`. **Sitio publicado:**
[angular-forms.reskyon.com](https://angular-forms.reskyon.com/reactive/basic).
Ábrelo mientras lees. Para correrlo en local usa `npm start` dentro de la
carpeta (`http://localhost:4200/reactive/basic`).

Esta página va creciendo: cada módulo nuevo se agrega al final. Por ahora cubre
solo la pantalla **Basic** (`/reactive/basic`); las páginas `dynamic`,
`switches`, `auth` y `country` existen en las rutas pero todavía son
esqueletos.

**Qué vas a aprender:**

- **La base de la pantalla.** Instalar Bootstrap, usar su grid y marcar la
  página activa en un menú lateral
  ([Módulo RF1](#módulo-rf1-bootstrap-y-el-menú-lateral)).
- **Crear el formulario.** Armar un formulario con `FormGroup` y `FormControl`
  y conectarlo a la plantilla con `[formGroup]` y `formControlName`
  ([Módulo RF2](#módulo-rf2-formgroup-y-formcontrol)), y escribir menos con
  `FormBuilder` y `Validators`
  ([Módulo RF3](#módulo-rf3-formbuilder-y-validadores)).
- **Leer el estado.** Mostrar `valid`, `pristine`, `touched`, `value` y
  `errors`, y entender por qué pasar un `FormControl` completo al pipe `json`
  falla ([Módulo RF4](#módulo-rf4-el-estado-del-formulario)).
- **Mostrar errores y sus límites.** Sacar la lógica de los mensajes de la
  plantilla con la clase `FormUtils`
  ([Módulo RF5](#módulo-rf5-mensajes-de-error-con-formutils)),
  y ver por qué este enfoque se complica cuando el formulario crece
  ([Módulo RF6](#módulo-rf6-cuando-el-formulario-crece)).

Cada módulo sigue el mismo orden: el problema que resuelve, el código del
repositorio, cómo funciona por dentro, errores comunes y preguntas de
entrevista con su respuesta.

Esta página es una parte de la [guía de estudio](study-guide); allí están el
mapa general y la ruta recomendada. Conviene haber visto antes la
[Parte 5: Pipes App](05-pipes-app).

---

<!-- study-guide:section:reactive-forms-rf1-bootstrap-side-menu -->

## Módulo RF1: Bootstrap y el menú lateral

### El problema que resuelve

Quieres que el formulario se vea ordenado (etiqueta a la izquierda, campo a la
derecha) sin escribir CSS. Bootstrap trae eso ya hecho: una **cuadrícula**
(*grid*) de 12 columnas y clases para formularios, botones y listas. Además
necesitas un menú que marque en qué página estás.

### Instalar Bootstrap

```bash
npm install bootstrap
```

En `src/styles.scss` se importa **todo** Bootstrap con una línea:

```scss
@use 'bootstrap/scss/bootstrap';
```

`@use` es la forma moderna de Sass para cargar otro archivo. Eso incluye el
*reboot* (un reinicio de estilos del navegador: márgenes de `h1`, `box-sizing`,
tipografía), las clases de formularios (`form-control`), botones (`btn`) y
listas (`list-group`).

Si solo quisieras la cuadrícula, la línea sería
`@use 'bootstrap/scss/bootstrap-grid'`. Eso da `container`, `row`, `col-*`,
los espacios (`mt-5`, `mb-3`) y algunas clases de `flex`, pero no los estilos
de formulario ni de botón. En este proyecto se usa todo, porque la pantalla
necesita formularios y botones.

Bootstrap también tiene JavaScript (modales, menús desplegables). Aquí no se
instala: solo se usan sus estilos.

### La cuadrícula en `app.html`

```html
<div class="row mt-5">
  <div class="col">
    <h1>Reactive Forms App</h1>
    <router-outlet />
  </div>
  <div class="col-12 col-sm-4">
    <app-side-menu></app-side-menu>
  </div>
</div>
```

- `row` es una fila; sus hijos `col*` se reparten el ancho.
- `col` ocupa el espacio que sobra. `col-12 col-sm-4` ocupa las 12 columnas
  (todo el ancho) en un celular y 4 de 12 desde la pantalla `sm` (576 px).
- `mt-5` es un margen superior grande.

### Un error que se ve y no avisa

Una versión anterior de ese archivo envolvía todo en
`<div class="containter">` (con una `t` de más). Angular no se queja, porque
una clase desconocida es solo texto. El resultado en pantalla:

- la página aparecía pegada al borde izquierdo, con las letras cortadas;
- aparecía una barra de scroll horizontal.

La causa: `.row` tiene márgenes negativos a los lados y `.container` es quien
los compensa con su relleno (*padding*). Sin `.container` correcto, la fila se
sale de la pantalla. Se arregla escribiendo `container` bien. Cuando algo de
Bootstrap «no hace nada», revisa primero el nombre de la clase.

### El menú lateral

`SideMenuComponent` crea su lista a partir de las rutas, para no escribir cada
enlace a mano:

```ts
reactiveMenu: MenuItem[] = reactiveMenuItems
  // Exclude wildcard routes and map to MenuItem format. This will prevent invalid routes from appearing in the side menu, such as 'undefined'.
  .filter((item: Route) => item.path !== '**')
  .map((item: Route) => ({
    route: `reactive/${item.path}`,
    title: `${item.title}`,
  }))
```

`reactiveMenuItems` son los `children` de `reactive.routes.ts` (el archivo
`shared/constants/side-menu.constants.ts` los saca de ahí). Se filtra la ruta
comodín `'**'` porque no tiene `title` y el menú mostraría el texto
`undefined`. Cada elemento de `.map` es un `Route` de `@angular/router`, donde
`path` y `title` son opcionales; por eso la plantilla de texto
`` `${item.title}` `` compila aunque falte el título.

La plantilla `side-menu.component.html` marca la página activa:

```html
<div class="list-group">
  @for (item of reactiveMenu; track item.title) {
    <a
      class="list-group-item list-group-item-action"
      [routerLink]="item.route"
      routerLinkActive="active"
      >{{ item.title }}</a
    >
  }
</div>
```

`routerLinkActive="active"` agrega la clase `active` al elemento cuando su
ruta coincide con la URL actual. La clase se agrega siempre; que **se vea
pintada** depende del CSS. En Bootstrap, `.active` solo tiene estilo sobre
`.list-group-item`. Antes el enlace era un `<a>` suelto dentro de un
`<li class="list-group-item">`: Angular ponía `active` en el `<a>`, y esa clase
no hacía nada visible. Poniendo `list-group-item` en el propio `<a>`, el
enlace se pinta de azul cuando está activo.

### Errores comunes

- **Escribir mal `container`** (`containter`): la fila se desborda y aparece
  scroll horizontal.
- **Poner `routerLinkActive` en un elemento sin estilo para `.active`:** la
  clase se agrega pero no se ve nada.
- **Mezclar Bootstrap con Tailwind o daisyUI** en el mismo `styles`: ambos
  definen clases como `.btn`, `.card` y `.container`, y chocan. En este
  proyecto `angular.json` solo carga `styles.scss`.

### Preguntas de entrevista

#### 1. ¿Para qué sirve `routerLinkActive` y por qué a veces «no funciona»?

**Respuesta:**

Agrega una clase CSS al elemento cuando su `routerLink` coincide con la URL
actual. Casi siempre «no funciona» porque la clase sí se agrega, pero el CSS no
tiene ninguna regla para ella en ese elemento. Se comprueba en las
herramientas del navegador: si aparece `active` en el `<a>`, el problema es de
estilos, no de Angular.

#### 2. ¿Qué diferencia hay entre `@use 'bootstrap/scss/bootstrap'` y `@use 'bootstrap/scss/bootstrap-grid'`?

**Respuesta:**

La primera carga todo Bootstrap: reboot, componentes y utilidades. La segunda
solo la cuadrícula (`container`, `row`, `col-*`) y unas pocas utilidades de
espacio y `flex`. Si solo necesitas ordenar la página en columnas, la segunda
pesa mucho menos.

#### 3. ¿Por qué `.row` necesita estar dentro de un `.container`?

**Respuesta:**

`.row` usa márgenes negativos para compensar el relleno de sus columnas.
`.container` aporta el relleno que los absorbe. Sin él, la fila se extiende
más allá del ancho de la pantalla y aparece scroll horizontal.

#### 4. ¿Por qué se filtra la ruta `'**'` al armar el menú?

**Respuesta:**

Porque esa ruta solo redirige (`redirectTo: 'basic'`) y no tiene `title`. Si
entrara al menú, mostraría un enlace con el texto `undefined`, porque
`item.title` es opcional en el tipo `Route`.

<!-- /study-guide:section:reactive-forms-rf1-bootstrap-side-menu -->

<!-- study-guide:section:reactive-forms-rf2-formgroup-formcontrol -->

## Módulo RF2: `FormGroup` y `FormControl`

### El problema que resuelve

Tienes un formulario con tres campos: producto, precio y existencias. Quieres
saber en cualquier momento qué escribió el usuario, si los datos son válidos y
si ya tocó un campo, **sin** ir leyendo cada `<input>` del DOM. En los
formularios reactivos, el componente guarda un objeto por campo y la plantilla
solo lo enlaza.

### Las dos piezas

- `FormControl` es **un campo**: guarda su valor y su estado.
- `FormGroup` es **un grupo de campos**: reúne varios controles y calcula el
  estado del conjunto (por ejemplo, «el formulario es válido solo si todos los
  campos lo son»).

```ts
import { FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms'

myForm = new FormGroup({
  name: new FormControl(''),
  price: new FormControl(0),
  inStorage: new FormControl(0),
})
```

En el repositorio esta forma está comentada, porque el proyecto pasó a
`FormBuilder` ([Módulo RF3](#módulo-rf3-formbuilder-y-validadores)). Se deja
como referencia de «la forma tradicional».

### Los parámetros de `FormGroup`

`new FormGroup(controls, validatorOrOpts, asyncValidator)`:

1. `controls`: un objeto cuyas claves son los nombres de los campos y cuyos
   valores son los `FormControl`. Es el único obligatorio.
2. `validatorOrOpts`: validadores síncronos para **todo el grupo** (por ejemplo,
   «la contraseña y su repetición deben coincidir»), o un objeto de opciones
   con `validators`, `asyncValidators` y `updateOn`.
3. `asyncValidator`: validadores asíncronos del grupo, como una consulta al
   servidor.

La mayoría de las veces solo se usa el primero; los validadores van en cada
campo.

### El valor inicial y el tipo

`new FormControl('')` da el campo un punto de partida: el texto vacío. Con un
valor inicial, TypeScript deduce el tipo solo: `new FormControl('')` es
`FormControl<string | null>`. El `null` está ahí porque `reset()` puede dejar
el campo en `null`. Sin valor inicial, `new FormControl()` es
`FormControl<any>` y se pierde la ayuda del compilador.

### Conectarlo a la plantilla

```ts
imports: [JsonPipe, ReactiveFormsModule],
```

`ReactiveFormsModule` trae las directivas que hacen falta. Sin importarlo,
`[formGroup]` da error de «propiedad desconocida». En la plantilla:

```html
<form autocomplete="off" [formGroup]="myForm">
  <input
    type="text"
    class="form-control"
    placeholder="Product name"
    formControlName="name"
  />
```

- `[formGroup]="myForm"` le dice al `<form>` qué grupo manda.
- `formControlName="name"` enlaza ese `<input>` con el control que tenga la
  clave `name` **dentro** de ese grupo (aquí, `myForm.controls['name']`).
  Angular mantiene sincronizados el texto del input y el valor del control, en
  los dos sentidos.

`formControlName` recibe un texto, no una referencia. Si escribes
`formControlName="nme"`, TypeScript no avisa: falla al ejecutar, porque no
existe ese control.

### Errores comunes

- **No importar `ReactiveFormsModule`:** `[formGroup]` y `formControlName` no
  se reconocen.
- **Escribir mal el nombre en `formControlName`:** error solo al ejecutar.
- **Esperar que el `<input>` tenga el valor inicial por sí mismo:** el valor
  inicial va en el `FormControl`, no en el HTML.

### Preguntas de entrevista

#### 1. ¿Qué diferencia hay entre `FormControl` y `FormGroup`?

**Respuesta:**

`FormControl` representa un solo campo (valor, estado y validadores).
`FormGroup` reúne varios controles y calcula el estado del conjunto: es válido
solo si todos sus controles lo son, y su `value` es un objeto con el valor de
cada uno.

#### 2. ¿Qué hace `formControlName` y qué necesita para funcionar?

**Respuesta:**

Enlaza un `<input>` con el control que tiene esa clave dentro del `[formGroup]`
más cercano. Necesita que el componente importe `ReactiveFormsModule` y que el
`<input>` esté dentro de un elemento con `[formGroup]`.

#### 3. ¿Por qué `new FormControl('')` es de tipo `string | null` y no solo `string`?

**Respuesta:**

Porque `reset()` sin argumentos deja el valor en `null`. Angular marca el tipo
como nullable para no prometer algo falso. Si no quieres el `null`, se usa
`new FormControl('', { nonNullable: true })`.

#### 4. ¿Cuándo usarías los parámetros 2 y 3 de `FormGroup`?

**Respuesta:**

Cuando la regla depende de **varios campos a la vez**, como comprobar que dos
contraseñas coinciden. Una regla de un solo campo va en el `FormControl`.
El tercer parámetro se usa para reglas asíncronas del grupo, como validar una
combinación de campos contra el servidor.

<!-- /study-guide:section:reactive-forms-rf2-formgroup-formcontrol -->

<!-- study-guide:section:reactive-forms-rf3-formbuilder-validators -->

## Módulo RF3: `FormBuilder` y validadores

### El problema que resuelve

Con `new FormGroup({ name: new FormControl('') })` repites `new FormControl`
en cada campo y, al agregar validadores, la línea se vuelve larga. `FormBuilder`
es un servicio que crea los mismos objetos con menos texto.

### El código

```ts
fb = inject(FormBuilder)

myForm: FormGroup = this.fb.group({
  name: ['', [Validators.required, Validators.minLength(3)]],
  price: [0, [Validators.required, Validators.min(10)]],
  inStorage: [0, [Validators.required, Validators.min(0)]],
})
```

- `inject(FormBuilder)` pide el servicio, igual que en los módulos anteriores.
- `fb.group({...})` recibe un objeto: la clave es el nombre del campo y el
  valor es un **array** con la forma `[valor inicial, validadores síncronos,
  validadores asíncronos]`. El segundo y el tercer elemento son opcionales, y
  cada uno puede ser un validador o un array de validadores.
- Sigue haciendo falta `ReactiveFormsModule` en el componente: el
  `FormBuilder` crea los objetos, pero las directivas `[formGroup]` y
  `formControlName` vienen de ese módulo.

### Los validadores usados

Un **validador** (*validator*) es una función que mira el valor y devuelve
`null` si está bien, o un objeto que describe el error.

| Validador                 | Falla cuando…                          | Objeto de error                        |
| ------------------------- | -------------------------------------- | -------------------------------------- |
| `Validators.required`     | el valor es `null`, `''` o `undefined` | `{ required: true }`                   |
| `Validators.minLength(3)` | el texto tiene menos de 3 letras       | `{ requiredLength: 3, actualLength }`  |
| `Validators.min(10)`      | el número es menor que 10              | `{ min: 10, actual }`                  |

Dos detalles que sorprenden:

- `required` **no** falla con el número `0`: para Angular, `0` es un valor.
  Por eso `inStorage` empieza en `0` y es válido, mientras que `price` empieza
  en `0` y falla por `min(10)`.
- `minLength` **no** se queja de un campo vacío: eso le toca a `required`.
  Así, `name` tiene un solo error a la vez: `required` si está vacío,
  `minlength` si tiene 1 o 2 letras.

### La anotación `FormGroup` y el tipado

`myForm: FormGroup` ensancha el tipo. Sin la anotación, `fb.group` deduce un
formulario **tipado**: `myForm.controls.name` existe y
`myForm.controls['nme']` no compila. Con la anotación, el tipo pasa a
`FormGroup<any>`: se puede leer un control con un texto cualquiera
(`controls[fieldName]`, que usan los métodos del
[Módulo RF5](#módulo-rf5-mensajes-de-error-con-formutils)),
pero TypeScript ya no revisa que el nombre exista. Es un intercambio:
flexibilidad a cambio de seguridad.

### Errores comunes

- **Poner un validador asíncrono en la segunda posición:** el segundo elemento
  es solo para los síncronos (`Validators.required`, `minLength`...). Los
  asíncronos van en el **tercero**.
- **Esperar que `required` rechace el `0`:** no lo hace.
- **Olvidar `ReactiveFormsModule`** porque ya se usa `FormBuilder`.

### Preguntas de entrevista

#### 1. ¿Qué ventaja tiene `FormBuilder` sobre `new FormGroup`?

**Respuesta:**

Escribes menos: cada campo es un array `[valor, validadores]` en lugar de
`new FormControl(valor, validadores)`. El resultado es el mismo
(`FormGroup` y `FormControl` por dentro). No cambia lo que hace el formulario,
solo cómo se escribe.

#### 2. ¿Qué significa cada posición del array de un campo?

**Respuesta:**

`[valor inicial, validadores síncronos, validadores asíncronos]`. Los dos
últimos son opcionales y cada uno acepta un validador o un array de
validadores.

#### 3. ¿Qué pasa si anotas `myForm: FormGroup` en vez de dejar que TypeScript deduzca el tipo?

**Respuesta:**

Se pierde el tipado de los campos. Con la anotación, `controls['cualquierCosa']`
compila aunque no exista, y falla al ejecutar. Sin ella, el compilador conoce
los nombres (`name`, `price`, `inStorage`) y avisa de los errores de escritura.

#### 4. ¿`Validators.required` rechaza el número `0`?

**Respuesta:**

No. Solo considera vacíos a `null`, `undefined`, el texto `''` y un array sin
elementos. Si `0` no debe ser válido, hay que sumar `Validators.min(1)`.

<!-- /study-guide:section:reactive-forms-rf3-formbuilder-validators -->

<!-- study-guide:section:reactive-forms-rf4-form-state -->

## Módulo RF4: El estado del formulario

### El problema que resuelve

Mientras desarrollas quieres **ver** qué piensa Angular de tu formulario: si es
válido, si el usuario ya lo tocó, qué valor tiene. En la parte de abajo de
`basic-page.component.html` hay un panel de depuración que lo muestra con el
pipe `json` ([Módulo PP6](05-pipes-app#módulo-pp6-pipes-poco-comunes-i18nselect-i18nplural-slice-json-y-keyvalue)).

### El código

```html
<span>Valid</span>
<pre>{{ myForm.valid | json }}</pre>

<span>Pristine</span>
<pre>{{ myForm.pristine | json }}</pre>

<span>Touched</span>
<pre>{{ myForm.touched | json }}</pre>

<span>Value</span>
<pre>{{ myForm.value | json }}</pre>
```

| Propiedad  | Pregunta que responde                                                  |
| ---------- | ---------------------------------------------------------------------- |
| `valid`    | ¿Todos los validadores pasan?                                          |
| `pristine` | ¿El usuario **no** ha cambiado ningún valor? (lo contrario es `dirty`) |
| `touched`  | ¿Algún campo perdió el foco alguna vez? (lo contrario es `untouched`)  |
| `value`    | Un objeto con el valor de cada campo                                   |
| `errors`   | Los errores del control, o `null` si no hay                            |

`pristine` y `touched` no son lo mismo: cambiar el texto de un campo lo hace
`dirty`, pero solo pasa a `touched` cuando sales de él.

### Los errores de cada campo

```html
<!-- myForm.errors is null: the group has no validators of its own; each field validator reports on its own control -->
<span>Name Field Errors</span>
<pre>{{ myForm.controls['name'].errors | json }}</pre>
```

`myForm.errors` es `null` porque el grupo no tiene validadores propios. Los
errores se leen en el control de cada campo. Con el nombre `'ab'`, por ejemplo,
se ve `{ "minlength": { "requiredLength": 3, "actualLength": 2 } }`.

### El error del JSON circular

La versión de aprendizaje intentó mostrar un control entero:

```html
<pre>{{ myForm.controls['price'] | json }}</pre>
```

Y el navegador respondió: `Converting circular structure to JSON`. El pipe
`json` usa `JSON.stringify`, que no sabe convertir un objeto que se contiene a
sí mismo. Un `FormControl` guarda una referencia a su **padre** (`parent`, el
`FormGroup`), y el `FormGroup` guarda a sus controles: control → padre →
control. Es un círculo.

`myForm.value` no falla porque es un objeto plano con solo los valores, sin
referencias al padre. La solución es pedir una propiedad concreta del control:

```html
<pre>{{ myForm.controls['price'].value | json }}</pre>
```

Las mismas propiedades sirven para cualquier control: `.value`, `.valid`,
`.errors`, `.touched`.

### Errores comunes

- **Pasar un `FormControl` o un `FormGroup` completo a `json`:** referencia
  circular. Usa una propiedad.
- **Confundir `pristine` con `untouched`:** uno mira si cambió el valor; el
  otro, si el campo perdió el foco.
- **Esperar que `myForm.errors` traiga los errores de los campos:** solo trae
  los del propio grupo.

### Preguntas de entrevista

#### 1. ¿Por qué `{{ myForm.value | json }}` funciona y `{{ myForm.controls['price'] | json }}` no?

**Respuesta:**

`value` es un objeto plano con los valores. Un `FormControl` completo tiene una
referencia a su `parent` (el grupo), y el grupo tiene sus controles: es una
estructura circular, y `JSON.stringify` no puede convertirla.

#### 2. ¿Qué diferencia hay entre `touched` y `dirty`?

**Respuesta:**

`dirty` significa que el usuario **cambió el valor** del campo. `touched`
significa que el campo **perdió el foco** al menos una vez. Se puede estar
`touched` sin `dirty` (entras y sales sin escribir) y `dirty` sin `touched`
(escribes y todavía no sales).

#### 3. ¿Por qué `myForm.errors` es `null` aunque un campo sea inválido?

**Respuesta:**

Porque `errors` de un grupo solo contiene los errores de los validadores del
**propio grupo**. Los errores de cada campo viven en su control:
`myForm.controls['name'].errors`. Lo que sí propaga el grupo es el estado:
`myForm.valid` es `false` si algún control falla.

<!-- /study-guide:section:reactive-forms-rf4-form-state -->

<!-- study-guide:section:reactive-forms-rf5-error-messages -->

## Módulo RF5: Mensajes de error con `FormUtils`

### El problema que resuelve

Quieres mostrar «Este campo es obligatorio» solo cuando hay un error **y** el
usuario ya tocó el campo (si no, el formulario nace lleno de mensajes rojos).
Si pones esa condición directo en la plantilla, se repite en cada campo.

### La primera versión (queda comentada)

```html
@if (myForm.controls?.['name'].errors?.['required'] && myForm.controls['name'].touched) {
  <span class="form-text text-danger"> The name is required </span>
}
@if (myForm.controls?.['name'].errors?.['minlength'] && myForm.controls['name'].touched) {
  <span class="form-text text-danger">
    Must be {{ myForm.controls?.['name'].errors?.['minlength']?.requiredLength }} letters
    long
  </span>
}
```

Funciona, pero no es buena práctica: la condición se repite por cada error y
por cada campo, y la plantilla se llena de lógica. Con tres campos y dos
validadores cada uno serían unos seis bloques como estos.

### La versión actual: una clase compartida

La lógica salió del componente a `src/app/shared/utils/form-utils.ts`, una
clase `FormUtils` con métodos estáticos (no guarda estado, así que no hace falta
crear instancias). Cada página la guarda en una propiedad
(`formUtils = FormUtils`) para poder llamarla desde la plantilla:

```ts
export class FormUtils {
  static hasControlError(control: AbstractControl | null | undefined): boolean {
    return !!control?.errors && control.touched
  }

  static hasFieldError(form: FormGroup, field: string): boolean {
    return FormUtils.hasControlError(form.controls[field])
  }

  static hasFieldErrorInArray(formArray: FormArray, index: number): boolean {
    return FormUtils.hasControlError(formArray.controls[index])
  }

  static getFieldError(form: FormGroup, fieldName: string): string | null {
    return FormUtils.getControlError(form.controls[fieldName])
  }

  static getFieldErrorInArray(formArray: FormArray, index: number): string | null {
    return FormUtils.getControlError(formArray.controls[index])
  }

  static getControlError(control: AbstractControl | null | undefined): string | null {
    if (!control?.errors) return null
    const errors = control.errors

    // Return the message of the first known error. Unknown keys are skipped.
    for (const key of Object.keys(errors)) {
      switch (key as ControlValidationError) {
        case 'required':
          return FORM_REQUIRED_ERROR
        case 'minlength':
          return FORM_MIN_LENGTH_ERROR(errors['minlength'].requiredLength)
        case 'min':
          return FORM_MIN_VALUE_ERROR(errors['min'].min)
      }
    }
    return null
  }
}
```

Y la plantilla queda igual para los tres campos:

```html
@if (formUtils.hasFieldError(myForm, 'name')) {
  <span class="form-text text-danger">{{ formUtils.getFieldError(myForm, 'name') }}</span>
}
```

- `hasFieldError` responde «¿hay que mostrar un error?»: hay errores **y** el
  campo fue tocado. El `!!` convierte el objeto de errores (o `null`) en
  `true` o `false`.
- `getFieldError` traduce la clave del error a un texto. Recorre las claves de
  `errors`, devuelve el mensaje de la primera que conoce y, si ninguna
  coincide, `null`. Los datos del mensaje (`requiredLength`, `min`) salen del
  propio objeto de error.
- Los textos viven aparte, en `shared/constants/form.constants.ts`
  (`FORM_REQUIRED_ERROR`, `FORM_MIN_LENGTH_ERROR`, `FORM_MIN_VALUE_ERROR`), y
  los nombres de los errores que se conocen están en el tipo
  `ControlValidationError`.

Los métodos reciben el nombre del campo como `string` (no como `'name' |
'price' | …`) porque `myForm` está anotado como `FormGroup`
([Módulo RF3](#módulo-rf3-formbuilder-y-validadores)).

### Un campo suelto y un elemento de un array son lo mismo

Un campo del formulario y un elemento de un `FormArray` (por ejemplo, la lista
de juegos favoritos de la página `dynamic`) son los dos un `AbstractControl`:
tienen `errors` y `touched`. La regla «hay errores **y** fue tocado» es
idéntica, así que vive en un solo sitio, `hasControlError`, y el mensaje en
`getControlError`. Los otros métodos solo **buscan** el control (por nombre o
por posición) y se lo pasan:

```html
@for (game of favoriteGames.controls; track $index; let i = $index) {
  <input class="form-control" [formControlName]="i" />
  @if (formUtils.hasFieldErrorInArray(favoriteGames, i)) {
    <span class="form-text text-danger">
      {{ formUtils.getFieldErrorInArray(favoriteGames, i) }}
    </span>
  }
}
```

Si el control no existe (un nombre mal escrito, o una posición que
desapareció al borrar un elemento), `hasControlError` devuelve `false` y
`getControlError` devuelve `null` en vez de romper la página.

### El nombre cuenta

Esos métodos se llamaron antes `isValidField` e `isValidFieldinArray`, pero
devolvían `true` justo cuando el campo era **inválido**: `@if
(isValidField('name'))` se leía al revés. Con `hasFieldError` el `@if` dice lo
que pasa: «si el campo tiene un error, muéstralo».

### Por qué no un mensaje fijo

Una versión aún más simple sería `errors && touched` con un texto fijo como
«Must be 3 letters long». Falla en un caso: si el campo está vacío, el error
real es `required`, pero el mensaje diría «3 letras». Por eso hay que mirar
**qué** validador falló, no solo que falló.

### Cómo se llegó aquí

Las dos funciones nacieron dentro del componente `basic`. Al llegar la página
`dynamic`, que necesitaba lo mismo, copiarlas habría duplicado la lógica, así
que pasaron a `shared/utils/`. Después se vio que la versión para un campo y la
de un elemento de array hacían lo mismo sobre un control, y se quedó un solo
par de métodos (`hasControlError` y `getControlError`) con envoltorios por
nombre.

### Errores comunes

- **Mostrar el error sin mirar `touched`:** el formulario nace con mensajes
  rojos.
- **Un mensaje fijo para un validador que no es el que falló.**
- **Llamar a un método con lógica pesada desde la plantilla:** se ejecuta en
  cada comprobación de cambios. Aquí es barato (lee unas propiedades), pero
  conviene tenerlo presente.

### Preguntas de entrevista

#### 1. ¿Por qué se comprueba `touched` además de `errors`?

**Respuesta:**

Porque el formulario empieza vacío e inválido. Sin `touched`, el usuario vería
todos los errores antes de escribir nada. Con `touched`, el error aparece
cuando el usuario sale del campo.

#### 2. ¿Por qué los mensajes viven en el componente y no en la plantilla?

**Respuesta:**

La plantilla debería describir **qué se muestra**, no calcular **cuándo** y
**con qué texto**. Mover la lógica a métodos evita repetirla en cada campo,
permite cambiar un mensaje en un solo sitio y deja la plantilla casi igual
para todos los campos.

#### 3. ¿Por qué hay un método para un campo y otro para un elemento de array, si hacen lo mismo?

**Respuesta:**

Los dos trabajan sobre un `AbstractControl`, así que la regla vive en un único
método que recibe el control (`hasControlError`). Los otros solo encuentran el
control, por nombre en un `FormGroup` o por posición en un `FormArray`, y se
lo pasan. Si la regla cambia, se cambia en un sitio, y la plantilla sigue
llamando por nombre sin saber cómo se resuelve.

#### 4. ¿Qué hace `getFieldError` si un campo tiene dos errores a la vez?

**Respuesta:**

Devuelve solo el mensaje del primero que reconoce, según el orden de las
claves de `errors`. Si necesitas mostrar todos, habría que acumularlos en un
array en vez de hacer `return` dentro del bucle.

#### 5. ¿Cómo se construye el texto «Minimum length is 3»?

**Respuesta:**

El validador `minLength(3)` devuelve `{ minlength: { requiredLength: 3,
actualLength: n } }`. El método lee `errors['minlength'].requiredLength` y lo
inserta en el mensaje, así el número no está repetido a mano.

<!-- /study-guide:section:reactive-forms-rf5-error-messages -->

<!-- study-guide:section:reactive-forms-rf6-form-complexity -->

## Módulo RF6: Cuando el formulario crece

### El problema que resuelve

El formulario de este proyecto tiene tres campos y ya ocupa bastante código.
Este módulo no agrega nada nuevo al proyecto: explica **hasta dónde llega
este enfoque** y qué se hace cuando se queda corto. Sirve para responder
bien la pregunta de entrevista «¿qué problemas tienen los formularios
reactivos?».

### Dónde se complica

- **Se lee mal.** Cada campo es un array con valor y validadores. Con grupos
  dentro de grupos (por ejemplo, una dirección con calle, ciudad y código
  postal dentro de un `FormGroup` propio) la indentación crece y el formulario
  se pierde entre llaves y corchetes.
- **La plantilla y la clase deben coincidir a mano.** Cada
  `formControlName="price"` es un texto. Si lo escribes mal o renombras el
  campo en la clase, TypeScript no avisa: falla al ejecutar. En formularios
  anidados el acceso se alarga:
  `myForm.controls.address.controls.street.value`.
- **Los niveles multiplican el trabajo.** Cada grupo anidado necesita su
  `formGroupName` en la plantilla, su acceso a los errores y sus validadores.
  Un `FormArray` dentro de un `FormGroup` dentro de otro es difícil de seguir.
- **La clase se llena de mezcla.** Estructura, valores iniciales, validadores
  y mensajes terminan en el mismo bloque, y cuesta ver qué valida cada campo.
- **Se repite mucho.** Los mismos validadores y mensajes aparecen en varios
  campos y varias páginas. Por eso `hasFieldError` y `getFieldError` ya
  salieron del componente a la clase compartida `FormUtils`
  ([Módulo RF5](#módulo-rf5-mensajes-de-error-con-formutils)).

### Lo que lo alivia

- **`FormBuilder`** (`fb.group({...})`), que ya se usa, para escribir menos.
- **Partir el formulario en subcomponentes,** uno por grupo anidado, para que
  cada archivo sea corto.
- **Sacar validadores y mensajes de error a funciones compartidas,** en vez de
  repetirlos en cada componente.
- **Dejar el tipado activo.** Quitar la anotación `FormGroup` de `myForm`
  ([Módulo RF3](#módulo-rf3-formbuilder-y-validadores)) hace que el compilador
  detecte nombres mal escritos en el código.

### Lo que todavía falta

El botón **Guardar** de `basic` llama a `formUtils.onSave(myForm)` con
`(ngSubmit)`: si el formulario es inválido marca todos los campos como tocados
(para que salgan los errores) y, si es válido, lo vacía con `reset()`. Los
datos todavía no se envían a ningún sitio. Ese paso llega después, junto con
las páginas `dynamic` y `switches`.

### Errores comunes

- **Meter todo el formulario en un solo componente gigante.** Parte por grupos.
- **Copiar y pegar los mensajes de error** en cada página.
- **Anidar grupos sin necesidad:** un grupo anidado es útil cuando representa
  algo real (una dirección), no para «ordenar» tres campos.

### Preguntas de entrevista

#### 1. ¿Qué problemas tiene un formulario reactivo grande?

**Respuesta:**

Que el código crece en vertical: estructura, validadores, mensajes y acceso a
los controles viven juntos. Los nombres de los campos son textos que el
compilador no comprueba (`formControlName`), los grupos anidados exigen
`formGroupName` en la plantilla y acceso encadenado en el código, y la lógica
de errores suele repetirse en cada página.

#### 2. ¿Cómo lo mantendrías legible?

**Respuesta:**

Con `FormBuilder` para escribir menos, un subcomponente por grupo anidado,
validadores y mensajes en funciones compartidas, y el tipado del formulario
activo para que el compilador revise los nombres de los campos.

#### 3. ¿Cuándo tiene sentido un `FormGroup` anidado?

**Respuesta:**

Cuando los campos forman una unidad con significado propio y se validan o se
envían juntos, como una dirección. Si el grupo solo existe para ordenar la
vista, añade niveles de acceso y de plantilla sin dar nada a cambio.

<!-- /study-guide:section:reactive-forms-rf6-form-complexity -->
