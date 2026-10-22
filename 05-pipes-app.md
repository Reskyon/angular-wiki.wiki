# Parte 5: Pipes App

Una aplicación pequeña para aprender **pipes**: las piezas de Angular que
cambian cómo se **muestra** un valor en la plantilla (mayúsculas, números con
decimales, monedas, porcentajes) sin tocar el valor original. Es una aplicación
Angular 22 creada con `ng new`, con Tailwind CSS y daisyUI para el aspecto,
igual que la [Parte 4: Country App](04-country-app). Aquí no hay API ni
servicios: cada pantalla es una prueba de un grupo de pipes.

**Proyecto:** `05-pipes-app/`. **Sitio publicado:**
[angular-pipes.reskyon.com](https://angular-pipes.reskyon.com/basic). Ábrelo
mientras lees: cada módulo describe algo que se puede ver ahí. Para correrlo
en local usa `npm start` dentro de la carpeta (`http://localhost:4200/`).

Esta página va creciendo: cada módulo nuevo se agrega al final. Por ahora cubre
los pipes de texto y los de números.

**Qué vas a aprender:**

- **Pipes de texto.** Qué es un pipe, cómo usar `lowercase`, `uppercase` y
  `titlecase`, y cómo leer el título de la ruta con `ActivatedRoute`
  ([Módulo PP1](#módulo-pp1-pipes-de-texto-y-el-título-de-la-ruta)).
- **Pipes de números.** Formatear con `number`, `currency` y `percent`, y qué
  significa el texto `'1.2-2'`
  ([Módulo PP2](#módulo-pp2-pipes-de-números-number-currency-y-percent)).

Cada módulo sigue el mismo orden: el problema que resuelve, el código del
repositorio, cómo funciona por dentro, errores comunes y preguntas de
entrevista con su respuesta.

Esta página es una parte de la [guía de estudio](study-guide); allí están el
mapa general y la ruta recomendada. Conviene haber visto antes la
[Parte 4: Country App](04-country-app), de donde viene la configuración de
Tailwind CSS y daisyUI.

---

<!-- study-guide:section:pipes-pp1-pipes-de-texto -->

## Módulo PP1: Pipes de texto y el título de la ruta

### El problema que resuelve

Tienes el texto `'HomErO ThOMPsoN'` guardado en una señal. Quieres mostrarlo
como `Homero Thompson`, pero **sin cambiar el dato guardado**: otra parte del
programa puede necesitarlo tal cual. Si lo arreglas en la clase tendrías que
crear una segunda variable por cada forma de mostrarlo.

Un **pipe** (tubería) resuelve eso en la plantilla: toma un valor, lo
transforma y entrega el resultado para mostrar. El valor original queda
intacto.

### El código

El componente declara los datos y los pipes que usa en `imports`:

```ts
@Component({
  selector: 'app-basic-page',
  templateUrl: './basic-page.component.html',
  imports: [LowerCasePipe, UpperCasePipe, TitleCasePipe],
})
export default class BasicPageComponent {
  route = inject(ActivatedRoute)
  title = this.route.snapshot.title

  nameLower = signal('Homero')
  nameUpper = signal('HOMERO')
  nameTitle = signal('HomErO ThOMPsoN')
}
```

La plantilla pone el pipe después de `|`:

```html
<h1 class="text-2xl my-5">{{ title | uppercase }}</h1>

<div class="stat-value">{{ nameLower() | lowercase }}</div>
<div class="stat-value">{{ nameUpper() | uppercase }}</div>
<div class="stat-value">{{ nameTitle() | titlecase }}</div>
```

Resultado: `homero`, `HOMERO` y `Homero Thompson`. Debajo de cada uno la
pantalla muestra `Original: ...` para que veas que el dato no cambió.

### Cómo funciona por dentro

- Un pipe es una clase con un método `transform(valor)`. Angular lo llama cada
  vez que el valor cambia y pone el resultado en la pantalla.
- Los pipes de este módulo son **puros**: con el mismo valor devuelven siempre
  el mismo resultado, así que Angular sólo los vuelve a ejecutar cuando el
  valor cambia, no en cada revisión de la pantalla.
- Como los componentes son *standalone*, cada pipe se importa en el `imports`
  del componente. Si lo olvidas, la plantilla no compila.
- Se pueden encadenar: `{{ name() | lowercase | titlecase }}`.

### Leer el título de la ruta

Cada ruta de `app.routes.ts` tiene su `title`:

```ts
{
  path: 'basic',
  title: 'Basic Pipes',
  loadComponent: () => import('./pages/basic-page/basic-page.component'),
},
```

Dentro del componente, `ActivatedRoute` sabe en qué ruta está. Su propiedad
`snapshot.title` es una **foto** del título en el momento de crear el
componente: un `string` (o `undefined` si la ruta no tiene título), no una
señal. Por eso en la plantilla se escribe `title`, **sin paréntesis**. Escribir
`title()` falla, porque `title` no es una función.

Si necesitaras que el título se actualice mientras el componente sigue vivo,
usarías `toSignal(this.route.title)`; entonces sí se llama `title()`.

### Errores comunes

- **Olvidar el pipe en `imports`.** La plantilla marca que el pipe no existe.
- **Tratar el título del snapshot como señal** (`title()`): no es una función.
- **Pensar que el pipe cambia el dato.** Sólo cambia lo que se ve.

### Resumen

Un pipe transforma un valor sólo para mostrarlo. `lowercase`, `uppercase` y
`titlecase` cubren los casos de texto. El título de la ruta se lee con
`inject(ActivatedRoute)` y `snapshot.title`.

### Preguntas de entrevista

#### 1. ¿Qué es un pipe y por qué usarlo en vez de transformar en la clase?

**Respuesta:**

Es una pieza que transforma un valor al mostrarlo en la plantilla. Se usa
porque separa el dato (que queda intacto) de su presentación, y porque la misma
transformación se reutiliza en cualquier plantilla sin repetir código en cada
clase.

#### 2. ¿Qué significa que un pipe sea «puro»?

**Respuesta:**

Que con la misma entrada siempre da la misma salida y no tiene efectos
secundarios. Angular aprovecha eso: sólo lo ejecuta de nuevo cuando cambia el
valor de entrada, así que es barato usarlo en la plantilla.

#### 3. ¿Qué diferencia hay entre `snapshot.title` y `toSignal(route.title)`?

**Respuesta:**

`snapshot.title` es una lectura única, hecha cuando se crea el componente: sirve
cuando la ruta no cambia mientras el componente está vivo. `route.title` es un
`Observable`; con `toSignal` se convierte en una señal que se actualiza si el
título cambia, y se lee con `title()`.

#### 4. ¿Por qué el pipe va en `imports` del componente?

**Respuesta:**

Porque en los componentes *standalone* no existe un módulo que declare lo
disponible: cada componente declara lo que usa su plantilla. Así Angular sabe
qué pipes, directivas y componentes puede resolver, y el empaquetado puede
descartar lo que nadie importa.

<!-- /study-guide:section:pipes-pp1-pipes-de-texto -->

<!-- study-guide:section:pipes-pp2-pipes-de-numeros -->

## Módulo PP2: Pipes de números: `number`, `currency` y `percent`

### El problema que resuelve

Tienes el número `2433232.5567`. En pantalla quieres `2,433,232.56`, o
`$2,433,232.56` si es dinero, y para `0.8567` quieres `85.67%`. Redondear,
poner separadores de miles y agregar el símbolo a mano en la clase es
repetitivo y depende del idioma. Los pipes `number`, `currency` y `percent` lo
hacen según la configuración regional (*locale*).

### El código

```ts
export default class NumbersPageComponent {
  route = inject(ActivatedRoute)
  title = this.route.snapshot.title

  totalSales = signal(2_433_232.5567)
  percent = signal(0.8567)
}
```

El componente importa `DecimalPipe`, `PercentPipe` y `CurrencyPipe`. Ojo: el
pipe se escribe `number` en la plantilla, pero la clase que se importa es
`DecimalPipe`.

```html
{{ totalSales() | number: '1.2-2' }}
{{ totalSales() | currency: 'CAD' : 'symbol-narrow' : '1.2-2' }}
{{ percent() | percent: '1.2-2' }}
```

Con el *locale* por defecto (`en-US`) se ve:

| Pipe | Entrada | Salida |
| ---- | ------- | ------ |
| `number: '1.2-2'` | `2433232.5567` | `2,433,232.56` |
| `currency: 'CAD' : 'symbol-narrow' : '1.2-2'` | `2433232.5567` | `$2,433,232.56` |
| `percent: '1.2-2'` | `0.8567` | `85.67%` |

### Cómo funciona por dentro

**Qué significa `'1.2-2'`.** Se lee `mínimoDeEnteros.mínimoDeDecimales-máximoDeDecimales`:

- `1`: al menos un dígito en la parte entera (`0.5`, no `.5`).
- `2-2`: entre 2 y 2 decimales, o sea siempre exactamente 2. Redondea y
  rellena con ceros si hace falta.

Con `'1.0-3'` mostrarías entre 0 y 3 decimales, sin ceros de relleno.

**`currency` recibe más argumentos:** el código de moneda (`'CAD'`), cómo
mostrar el símbolo y el formato de dígitos. Con `'symbol'` el dólar canadiense
sale como `CA$`; con `'symbol-narrow'` sale como `$`.

**`percent` multiplica por 100.** El valor `0.8567` es el 85,67 %. Si guardas
`85.67` y lo pasas por `percent`, verás `8,567.00%`.

Los tres pipes dan el formato del *locale* activo: en otro idioma cambian los
separadores de miles y decimales.

### Errores comunes

- **Pasar a `percent` un número ya multiplicado por 100.**
- **Importar `NumberPipe`:** no existe; la clase es `DecimalPipe`.
- **Esperar que el pipe cambie el valor guardado:** sólo cambia lo que se ve.
- **Confundir el orden de los argumentos de `currency`:** primero la moneda,
  luego el símbolo, luego los dígitos.

### Resumen

`number` formatea cantidades, `currency` agrega moneda y `percent` muestra
proporciones. El texto `'1.2-2'` controla dígitos enteros y decimales. Los tres
respetan el *locale*.

### Preguntas de entrevista

#### 1. ¿Qué significa el formato `'1.2-2'`?

**Respuesta:**

Al menos 1 dígito entero, y entre 2 y 2 decimales (siempre 2). El primer número
es el mínimo de enteros; después del punto van el mínimo y el máximo de
decimales separados por un guion.

#### 2. ¿Por qué `percent` con el valor `85.67` muestra `8,567.00%`?

**Respuesta:**

Porque `percent` espera una proporción: multiplica por 100. El valor correcto
para 85,67 % es `0.8567`.

#### 3. ¿Qué diferencia hay entre `'symbol'` y `'symbol-narrow'` en `currency`?

**Respuesta:**

`'symbol'` usa el símbolo completo, que distingue monedas parecidas (`CA$` para
el dólar canadiense). `'symbol-narrow'` usa el símbolo corto (`$`). Conviene el
corto cuando el contexto ya deja clara la moneda.

#### 4. ¿Cómo mostrarías el número en español de España?

**Respuesta:**

Registrando los datos del *locale* (`registerLocaleData` con
`@angular/common/locales/es`) y entregando `LOCALE_ID` con `'es'` (o pasando el
*locale* como último argumento del pipe). Entonces `2433232.5567` se ve como
`2.433.232,56`: los separadores cambian con el idioma.

<!-- /study-guide:section:pipes-pp2-pipes-de-numeros -->
