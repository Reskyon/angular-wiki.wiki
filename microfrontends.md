# Microfrontends en Angular

**Una aplicación grande no se vuelve lenta de golpe: se vuelve lenta de cambiar.**
Cuando cinco equipos tocan el mismo repositorio, cada cambio espera a los demás:
la misma compilación, las mismas pruebas, el mismo despliegue. Los
microfrontends (*micro-frontends*) son una forma de partir esa aplicación en
aplicaciones más chicas que cada equipo compila y publica por su cuenta, y que
el navegador junta en una sola pantalla. Esta página es una clase de teoría:
explica qué son, cuándo convienen y cuándo no, cómo se arman en Angular y qué
cuestan.

Esta página forma parte de una guía que sigue un curso de Angular, pero no
tiene carpeta propia en el repositorio de estudio `angular-ufh`: ninguna de las
aplicaciones del curso es un microfrontend. Los ejemplos de código son
ilustrativos, no fragmentos del repositorio. Para seguirla conviene conocer las
rutas con carga diferida (*lazy loading*), explicadas en el
[Módulo C3 de la Parte 4 (Country App)](04-country-app#módulo-c3-rutas-por-funcionalidad-con-loadchildren),
y los componentes standalone, de la
[Parte 2 (Angular)](02-bases). Va después de las partes del curso porque es un
tema de arquitectura: tiene sentido cuando ya sabes cómo se arma una aplicación
sola.

**Proyecto:** ninguno; es una clase de teoría con ejemplos.

**Qué vas a aprender:**

- [Módulo MF1](#módulo-mf1-qué-es-un-microfrontend): **Qué es un
  microfrontend.** Del monolito a varias aplicaciones que se despliegan por
  separado y se ven como una.
- [Módulo MF2](#módulo-mf2-cuándo-conviene-y-cuándo-no): **Cuándo conviene y
  cuándo no.** Las cinco señales que lo justifican, y por qué casi siempre la
  respuesta es «todavía no».
- [Módulo MF3](#módulo-mf3-la-arquitectura-un-shell-y-varios-remotos): **La
  arquitectura.** Un *shell* que orquesta y varios remotos, cada uno dueño de un
  área de negocio.
- [Módulo MF4](#módulo-mf4-la-federación-de-módulos-por-dentro): **La federación
  de módulos por dentro.** Cómo una aplicación carga, mientras corre, código que
  compiló otra.
- [Módulo MF5](#módulo-mf5-paso-a-paso-en-angular): **Paso a paso en Angular.**
  El *shell*, un remoto, las dependencias compartidas y el despliegue de cada
  uno.
- [Módulo MF6](#módulo-mf6-lo-que-se-gana-y-lo-que-se-paga): **Lo que se gana y
  lo que se paga.** Despliegue independiente a cambio de complejidad, pruebas y
  monitoreo.
- [Módulo MF7](#módulo-mf7-cómo-decidir): **Cómo decidir.** Las fronteras de
  negocio primero, la técnica después.

Cada módulo cuenta qué problema resuelve, cómo funciona, un ejemplo, los
errores comunes y preguntas de entrevista con su respuesta.

[Índice de la guía](study-guide) ·
[Anterior: Parte 9 (Teslo Shop)](09-teslo-shop) ·
[Siguiente: preguntas y respuestas de entrevista](entrevista-angular)

---

<!-- study-guide:section:module-mf1-que-es -->
## Módulo MF1: Qué es un microfrontend

**Un microfrontend es una parte de la interfaz que un equipo construye, prueba y
publica sin esperar a nadie.** El usuario ve una sola aplicación; por debajo
hay varias.

### El problema que resuelve

Piensa en el sistema interno de una empresa: una pantalla de finanzas, una de
recursos humanos y una de reportes. Al principio es una sola aplicación
Angular, un monolito (*monolith*): un repositorio, una compilación, un
despliegue. Funciona bien mientras el equipo es uno.

Con el tiempo hay tres equipos. El de finanzas arregla un error de un renglón y
tiene que esperar a que el de reportes termine su cambio, porque se publican
juntos. Una prueba rota en recursos humanos bloquea el despliegue de todos. La
compilación tarda cada vez más. El problema no es de código, es de
**coordinación**: todos comparten el mismo tren.

### La idea

Partir la aplicación por áreas de negocio, y que cada parte sea una aplicación
Angular completa, con su repositorio (o su carpeta), su compilación y su
despliegue:

```text
Antes: un monolito                    Después: microfrontends

┌──────────────────────────┐          ┌───────────── Shell ─────────────┐
│  Finanzas │ RR. HH. │ Rep.│          │  menú, sesión, rutas, errores   │
│  un build, un deploy     │   ──▶    └──┬───────────┬───────────┬──────┘
└──────────────────────────┘             │           │           │
                                     Finanzas     RR. HH.    Reportes
                                     (su build)  (su build)  (su build)
```

Cuando el usuario entra a `/finanzas`, el navegador descarga el código del
microfrontend de finanzas, que vive en otra dirección y se publicó cuando su
equipo quiso. Para el usuario es una sola aplicación: el mismo menú, la misma
sesión, la misma barra de arriba.

**Una analogía.** Un monolito es un edificio que construye una sola
constructora: para cambiar una ventana del quinto piso, se coordina la obra
entera. Los microfrontends son un centro comercial: cada local tiene su dueño y
remodela cuando quiere, y el centro pone los pasillos, la seguridad y la
entrada. La analogía se queda corta en una cosa: los locales de verdad no
comparten cañerías, y los microfrontends sí comparten piezas, como Angular
mismo. Ahí está la mayor parte de la dificultad, como se ve en el
[Módulo MF4](#módulo-mf4-la-federación-de-módulos-por-dentro).

### Mito → realidad

- **«Microfrontends es mezclar React, Vue y Angular en la misma página.»** No.
  Se puede, pero no es el objetivo y casi nunca conviene: cada framework suma
  su peso a la página. El objetivo es la **independencia de despliegue**; la
  mayoría de los proyectos usan el mismo framework en todas las partes.
- **«Es lo mismo que la carga diferida.»** No. La carga diferida parte el
  **código** de una aplicación en trozos que se descargan cuando hacen falta,
  pero todos salen de la misma compilación. Los microfrontends parten la
  **aplicación**: cada trozo se compila y se publica por separado.

### Errores comunes

- **Partir por capas técnicas** (un microfrontend de botones, otro de
  formularios) en vez de por áreas de negocio. Cada cambio vuelve a tocar
  varios a la vez, que es justo lo que se quería evitar.
- **Llamar «microfrontend» a un módulo con carga diferida.** Si sale del mismo
  build y del mismo despliegue, es una aplicación modular, y está bien que lo
  sea.

### Preguntas de entrevista (senior)

#### 1. ¿Qué problema resuelven los microfrontends?

**Respuesta:**

Un problema de organización más que técnico: que varios equipos puedan
publicar su parte de la interfaz sin coordinar cada despliegue con los demás.
Por eso tienen sentido cuando hay varios equipos y áreas de negocio separadas,
y no en una aplicación que mantiene un solo equipo.

#### 2. ¿En qué se diferencia un microfrontend de una ruta con `loadChildren`?

**Respuesta:**

`loadChildren` divide el código de una sola aplicación: el trozo se descarga
más tarde, pero sale del mismo build y se publica junto con el resto. Un
microfrontend es otra aplicación, con su propio build y su propio despliegue,
que la aplicación principal carga mientras corre. La primera técnica mejora el
tiempo de carga; la segunda, la independencia entre equipos.

<!-- /study-guide:section:module-mf1-que-es -->

---

<!-- study-guide:section:module-mf2-cuando-conviene -->
## Módulo MF2: Cuándo conviene y cuándo no

**Los microfrontends resuelven un problema de equipos, así que la pregunta
correcta no es «¿mi aplicación es grande?», sino «¿mis equipos se están
esperando?».** Esta sección repasa las señales que lo justifican y las que
indican que todavía no.

### Las señales que lo justifican

**Varias áreas de negocio que cambian por motivos distintos.** Finanzas cambia
por una norma contable; recursos humanos, por una política de vacaciones. Si
cada área tiene sus propias reglas, su propio ritmo y sus propios usuarios, son
candidatas naturales a separarse. Si todo cambia junto, separarlo sólo agrega
pasos.

**Varios equipos que trabajan en paralelo.** Con un equipo de cinco personas,
coordinarse cuesta una conversación. Con cinco equipos, cuesta reuniones,
ventanas de despliegue y esperas. Los microfrontends le dan a cada equipo su
propio camino a producción.

**Necesidad de desplegar cada parte por su cuenta.** Si finanzas necesita
publicar un arreglo hoy y reportes no está listo, un monolito obliga a
elegir: esperar o publicar algo a medio hacer. Con microfrontends, cada uno
publica cuando está listo.

**Una migración gradual.** Una aplicación vieja (AngularJS, o un Angular muy
desactualizado) no se reescribe en un fin de semana. Con un *shell* nuevo, se
puede reemplazar una pantalla por vez: lo nuevo es un microfrontend y lo viejo
sigue funcionando al lado, hasta que se apaga. A esto se lo llama el patrón
del estrangulador (*strangler fig*).

**Escala de organización grande.** Decenas de desarrolladores, varias zonas
horarias, dueños claros por área. Ahí el costo extra se paga solo.

### Y cuándo no

**Un solo equipo.** Si todos trabajan juntos, los microfrontends agregan
repositorios, pipelines y versiones que coordinar, sin ninguna espera que
evitar.

**Una aplicación mediana bien organizada.** Las rutas con carga diferida, las
carpetas por funcionalidad y un monorepo con límites claros (por ejemplo, con
Nx, que puede prohibir que una carpeta importe de otra) dan buena parte del
orden con una sola compilación y un solo despliegue.

**Para que la aplicación cargue más rápido.** Los microfrontends no la hacen
más rápida; suelen hacerla un poco más lenta, porque hay más archivos que
pedir y dependencias que negociar. Para la velocidad está la carga diferida.

### Mito → realidad

- **«Si la aplicación es grande, necesita microfrontends.»** No. El tamaño del
  código se maneja con buena organización. Lo que piden microfrontends es el
  tamaño de la **organización**: muchos equipos que se bloquean.
- **«Se puede empezar con microfrontends y ver.»** Se puede, pero es caro
  echarse atrás. Es más fácil partir después un monolito bien organizado que
  juntar microfrontends que crecieron cada uno a su manera.

### Errores comunes

- **Adoptarlos por moda** en un proyecto de un equipo: el resultado es un
  monolito repartido en varios repositorios, con todos los costos de los dos.
- **Partir antes de conocer el dominio.** Las fronteras equivocadas obligan a
  cambiar dos microfrontends por cada funcionalidad nueva.

### Preguntas de entrevista (senior)

#### 1. Un equipo de cuatro personas propone pasar su aplicación a microfrontends. ¿Qué le preguntas?

**Respuesta:**

Qué problema quieren resolver. Si es el tiempo de carga, la carga diferida es
la herramienta. Si es el orden del código, carpetas por funcionalidad y
límites en un monorepo. Los microfrontends resuelven esperas entre equipos que
despliegan por separado; con un solo equipo, agregan repositorios, pipelines y
versiones sin ganar independencia.

#### 2. ¿Cómo ayudan los microfrontends en una migración?

**Respuesta:**

Permiten migrar por partes. Un *shell* nuevo carga la aplicación vieja como
una parte más, y cada pantalla se reescribe como un microfrontend nuevo que lo
reemplaza. La aplicación sigue en producción todo el tiempo, y lo viejo se
apaga cuando ya no queda nada que lo use.

<!-- /study-guide:section:module-mf2-cuando-conviene -->

---

<!-- study-guide:section:module-mf3-arquitectura -->
## Módulo MF3: La arquitectura: un shell y varios remotos

**En una arquitectura de microfrontends hay una aplicación que manda y varias
que se dejan cargar.** La que manda es el *shell* (también llamado *host*); las
otras son los remotos (*remotes*).

### El shell: el orquestador

El *shell* es lo primero que descarga el navegador, y se ocupa de lo que es de
todos:

- **La navegación:** el menú y las rutas. Decide que `/finanzas` es del remoto
  de finanzas y lo carga cuando alguien entra.
- **La sesión:** quién es el usuario y qué puede ver. Que cada remoto pida el
  inicio de sesión por su cuenta sería una mala experiencia.
- **Lo común de la pantalla:** la barra de arriba, el pie, el tema visual.
- **Los errores de carga:** si el remoto de reportes no responde, el *shell*
  muestra un aviso en esa parte de la pantalla, y el resto sigue funcionando.

Lo importante es lo que el *shell* **no** tiene: reglas de negocio. Si el
*shell* sabe cómo se calcula un sueldo, se convirtió en un monolito con
satélites.

### Los remotos: uno por área de negocio

Cada remoto es una aplicación Angular completa: puede arrancar sola (útil para
desarrollarla) y además expone algo para que el *shell* la cargue, por ejemplo
sus rutas. El equipo de finanzas es dueño del remoto de finanzas de punta a
punta: código, pruebas, despliegue y lo que pasa en producción.

```text
                 ┌──────────────────────────────┐
                 │     Shell / Host (orquesta)  │
                 │  rutas · sesión · menú · UI  │
                 └──────┬────────┬────────┬─────┘
                        │        │        │   carga mientras corre
                 ┌──────▼──┐ ┌───▼────┐ ┌─▼────────┐
                 │ Finanzas│ │ RR. HH.│ │ Reportes │
                 │  (MFE)  │ │ (MFE)  │ │  (MFE)   │
                 └─────────┘ └────────┘ └──────────┘
                        └────────┼────────┘
                     Federación de módulos: cómo se cargan
                     y qué librerías se comparten
```

### Cómo se hablan entre ellos

El acoplamiento entre remotos es lo que más rápido arruina la arquitectura. Las
formas más sanas, de menos a más acoplada:

1. **La URL.** El remoto de reportes recibe `/reportes?mes=2026-11` y no
   necesita nada más. Es la forma más simple y la que mejor sobrevive a los
   cambios.
2. **Eventos del navegador.** Un remoto emite un `CustomEvent` («se guardó una
   factura») y otro lo escucha. Ninguno importa código del otro.
3. **Una librería compartida chica**, con contratos: interfaces y un servicio
   de sesión que el *shell* provee. Tiene que ser estable y versionada, porque
   todos dependen de ella.

Lo que conviene evitar es que un remoto importe componentes o servicios de otro
remoto: los dos quedan atados a desplegarse juntos, y se pierde la razón de
haberlos separado.

### Errores comunes

- **Un *shell* que crece:** empieza con el menú y termina con la mitad de las
  reglas de negocio.
- **Remotos que se llaman entre sí** directamente, en vez de pasar por la URL,
  eventos o un contrato compartido.
- **Una librería compartida que lo tiene todo:** cada cambio en ella obliga a
  redesplegar todos los remotos, que es el monolito otra vez.

### Preguntas de entrevista (senior)

#### 1. ¿Qué responsabilidades le das al shell y cuáles nunca?

**Respuesta:**

Le doy lo transversal: rutas de primer nivel, sesión y permisos, el marco de la
pantalla y el manejo de un remoto que no carga. Nunca le doy reglas de negocio
de un área, porque entonces cada cambio de esa área obliga a desplegar el
*shell*, y el *shell* lo carga todo el mundo.

#### 2. Dos microfrontends necesitan compartir el usuario actual. ¿Cómo lo resuelves?

**Respuesta:**

El *shell* es dueño de la sesión y la expone con un contrato estable: un
servicio en una librería compartida como *singleton*, o un evento al cambiar de
usuario. Los remotos leen ese contrato, no se lo piden el uno al otro. Así
cualquiera de los dos puede desplegarse sin que el otro se entere.

<!-- /study-guide:section:module-mf3-arquitectura -->

---

<!-- study-guide:section:module-mf4-federacion -->
## Módulo MF4: La federación de módulos por dentro

**La federación de módulos permite que una aplicación que ya está corriendo
cargue código que compiló otra aplicación, en otro momento y en otro
servidor.** Es la pieza técnica que hace posible todo lo anterior en Angular.

### El problema

Normalmente, una aplicación Angular conoce todo su código al compilar: el
compilador sigue cada `import` y arma los archivos que se publican. Un
`import()` dinámico divide ese código en trozos, pero todos se conocen en el
momento de compilar. Con microfrontends, el *shell* no puede conocer el código
de finanzas al compilar: finanzas todavía no lo escribió, o lo va a cambiar
mañana sin avisar.

### Cómo funciona

La federación de módulos (*module federation*) resuelve eso con dos piezas:

1. **Cada remoto publica un archivo de entrada** (*remote entry*) junto con su
   código: una lista de lo que expone («`./routes` está en este archivo») y de
   qué librerías necesita, con sus versiones.
2. **El *shell* sabe dónde buscar esos archivos**, normalmente con un
   **manifiesto**: un JSON que dice en qué dirección vive cada remoto. Cuando
   el usuario entra a `/finanzas`, el *shell* pide el archivo de entrada de
   finanzas, ve qué expone y descarga sólo ese código.

```text
1. El navegador abre el shell.
2. El shell lee el manifiesto:
     finanzas → https://finanzas.example.com/remoteEntry.json
3. El usuario entra a /finanzas.
4. El shell pide remoteEntry.json de finanzas:
     expone ./routes · necesita @angular/core ^22
5. Angular ya está cargado (lo trajo el shell) y la versión encaja:
     se reutiliza, no se descarga otra vez.
6. Se descarga sólo el código de finanzas, y sus rutas se suman a las del shell.
```

El paso 5 es lo que hace viable todo esto: **las dependencias compartidas**.
Sin ellas, cada remoto traería su propia copia de Angular, y la página
descargaría el framework tres veces. Peor: habría tres Angular distintos
corriendo a la vez, cada uno con sus propios servicios, y uno no vería lo que
guardó el otro.

Por eso las librerías como `@angular/core`, `@angular/router` o `rxjs` se
declaran **compartidas** y como ***singleton***: una sola copia para toda la
página. Si un remoto pide una versión que no encaja con la que ya está
cargada, la federación avisa, o falla si la versión se marcó como estricta.

### Dos implementaciones en Angular

| | Module Federation (webpack) | Native Federation |
|---|---|---|
| Sobre qué compilador | webpack, con un builder adicional | El compilador actual de Angular (esbuild) |
| Cómo carga el código | El sistema de módulos de webpack | Módulos estándar del navegador e *import maps* |
| Paquete habitual | `@angular-architects/module-federation` | `@angular-architects/native-federation` |
| Cuándo | Proyectos que ya compilan con webpack | Proyectos nuevos con el CLI actual |

Module Federation nació con webpack 5. Desde Angular 17 el CLI compila con
esbuild por defecto, y webpack quedó como una opción aparte; por eso apareció
Native Federation, que hace lo mismo con mecanismos estándar del navegador. Las
dos usan el mismo vocabulario: *host*, remoto, `exposes`, `shared`. Las
versiones de estos paquetes cambian rápido: antes de empezar, revisa en su
documentación cuál corresponde a tu versión de Angular.

### Mito → realidad

- **«La federación de módulos es una función de Angular.»** No. Es una técnica
  de los compiladores y del navegador, y Angular la usa a través de paquetes de
  terceros. Por eso su configuración vive en archivos propios
  (`federation.config.js`), no en el `angular.json` de siempre.
- **«Compartir dependencias es opcional.»** Técnicamente sí; en la práctica
  no. Sin compartir Angular, cada remoto arranca su propio framework, y la
  inyección de dependencias deja de funcionar entre ellos.

### Errores comunes

- **No marcar Angular como *singleton*:** dos copias del framework en la misma
  página, servicios que no se ven entre sí y errores difíciles de rastrear.
- **Compartir todo con versiones distintas:** un remoto con una versión menor
  de una librería y otro con una mayor, sin una regla de compatibilidad, y el
  primer despliegue que no coincide rompe la pantalla.
- **Escribir las direcciones de los remotos en el código del *shell*:** cada
  cambio de servidor obliga a recompilar. Para eso está el manifiesto, que se
  puede cambiar por entorno.

### Preguntas de entrevista (senior)

#### 1. ¿Qué pasa si dos microfrontends cargan versiones distintas de Angular?

**Respuesta:**

Si Angular se comparte como *singleton* y las versiones son compatibles, se
usa una sola copia. Si no son compatibles y la versión es estricta, la carga
falla con un error claro. Si no se compartió, cada uno arranca su propio
Angular: la página pesa más y los servicios de uno no existen para el otro. Por
eso conviene alinear la versión mayor de Angular en todos los remotos.

#### 2. ¿Por qué apareció Native Federation si ya existía Module Federation?

**Respuesta:**

Porque Module Federation depende de webpack, y el CLI de Angular pasó a
compilar con esbuild. Native Federation hace lo mismo sin depender del
compilador: publica los remotos como módulos estándar del navegador y los
resuelve con *import maps*. Para un proyecto nuevo con el CLI actual, es la
opción que no obliga a volver a webpack.

<!-- /study-guide:section:module-mf4-federacion -->

---

<!-- study-guide:section:module-mf5-paso-a-paso -->
## Módulo MF5: Paso a paso en Angular

**Armar el primer microfrontend lleva una tarde; armarlo para que siga siendo
independiente dentro de un año lleva decisiones.** Este módulo recorre los
cinco pasos con Native Federation, y en cada uno marca la decisión que importa.

> Los fragmentos son un ejemplo ilustrativo, no código de este repositorio. Los
> nombres de los comandos y de las funciones corresponden a
> `@angular-architects/native-federation`; confírmalos en su documentación para
> la versión que instales.

### 1. El shell

Una aplicación Angular normal a la que se le agrega la federación como
*host*:

```bash
ng new shell
cd shell
ng add @angular-architects/native-federation --project shell --port 4200 --type dynamic-host
```

El tipo `dynamic-host` significa que el *shell* no conoce a los remotos al
compilar: los lee de un manifiesto al arrancar. El comando deja ese
manifiesto en `public/federation.manifest.json`:

```json
{
  "finanzas": "http://localhost:4201/remoteEntry.json"
}
```

Y cambia el arranque: antes de levantar Angular, carga el manifiesto.

```ts
// main.ts: the shell reads where each remote lives, then starts Angular
import { initFederation } from '@angular-architects/native-federation'

initFederation('federation.manifest.json')
  .catch((err) => console.error(err))
  .then(() => import('./bootstrap'))
  .catch((err) => console.error(err))
```

**La decisión:** el manifiesto es un archivo que se sirve, no código. Cada
entorno (desarrollo, pruebas, producción) puede tener el suyo con direcciones
distintas, sin recompilar el *shell*.

### 2. Un remoto

Otra aplicación Angular, con la federación como remoto:

```bash
ng new finanzas
cd finanzas
ng add @angular-architects/native-federation --project finanzas --port 4201 --type remote
```

En su `federation.config.js` declara qué expone y qué comparte:

```js
// federation.config.js of the remote
const { withNativeFederation, shareAll } = require('@angular-architects/native-federation/config')

module.exports = withNativeFederation({
  name: 'finanzas',
  exposes: {
    './routes': './src/app/finanzas.routes.ts',
  },
  shared: {
    ...shareAll({ singleton: true, strictVersion: true, requiredVersion: 'auto' }),
  },
})
```

**La decisión:** qué exponer. Exponer las **rutas** del área, y no un
componente suelto, deja que el equipo de finanzas agregue pantallas sin tocar
el *shell*.

### 3. Cargar el remoto desde el shell

En las rutas del *shell*, el remoto se carga como cualquier ruta diferida, pero
con `loadRemoteModule` en vez de un `import()`:

```ts
// app.routes.ts of the shell
import { loadRemoteModule } from '@angular-architects/native-federation'

export const routes: Routes = [
  {
    path: 'finanzas',
    loadChildren: () =>
      loadRemoteModule('finanzas', './routes').then((m) => m.FINANZAS_ROUTES),
  },
]
```

Si el remoto no responde, la promesa falla. Conviene capturar ese error y
mostrar una pantalla de «esta sección no está disponible», para que una caída
de finanzas no deje en blanco toda la aplicación.

### 4. Compartir librerías propias

Los componentes y servicios comunes (el botón de la marca, el servicio de
sesión) van en una librería que usan todos. Dos formas habituales:

- **Un monorepo** con la librería en una carpeta, compartida por la
  federación como *singleton*. Sirve cuando los equipos aceptan la misma
  versión.
- **Un paquete publicado** con versión propia (`@empresa/ui@2.3.0`). Cada
  remoto elige cuándo actualizar, a cambio de convivir con versiones distintas.

**La decisión:** qué tan poco compartir. Todo lo que se comparte acopla; lo
mínimo es la sesión y las piezas visuales básicas.

### 5. Un CI/CD por microfrontend

Cada remoto tiene su propio pipeline: compila, prueba y publica su carpeta en
su dirección. El *shell* no se recompila cuando cambia finanzas: la próxima vez
que un usuario entra a `/finanzas`, el navegador descarga la versión nueva.

```text
push a finanzas ──▶ build de finanzas ──▶ pruebas ──▶ publica en finanzas.example.com
push al shell   ──▶ build del shell   ──▶ pruebas ──▶ publica en app.example.com
                      (ninguno espera al otro)
```

Lo que sí hace falta es una **prueba de integración**: que el *shell* de
producción cargue la versión nueva de cada remoto antes de dejarla
publicada. Sin eso, la independencia se paga con sorpresas.

### Errores comunes

- **Exponer componentes sueltos** en vez de rutas: el *shell* termina
  conociendo cada pantalla de cada equipo.
- **Olvidar el error de carga:** un remoto caído deja la pantalla en blanco.
- **Cachear el `remoteEntry.json` en el navegador:** el usuario sigue viendo la
  versión vieja del remoto después de un despliegue. Ese archivo se sirve sin
  caché larga, a diferencia de los archivos con huella en el nombre.

### Preguntas de entrevista (senior)

#### 1. ¿Por qué usarías un manifiesto en vez de escribir las direcciones de los remotos en el shell?

**Respuesta:**

Porque las direcciones cambian por entorno y con el tiempo. Un manifiesto que
se lee al arrancar permite apuntar a otro servidor, o volver a una versión
anterior de un remoto, sin recompilar el *shell*. Con las direcciones en el
código, cada cambio de infraestructura obliga a un despliegue del *shell*.

#### 2. Un remoto se publica con un error y rompe su sección. ¿Qué debería pasar?

**Respuesta:**

El *shell* captura el fallo de esa ruta y muestra un aviso en esa sección,
mientras el resto sigue funcionando. Después, el equipo del remoto vuelve a la
versión anterior desde su propio pipeline, sin tocar el *shell* ni a los demás.
Para que eso sea posible, cada remoto tiene que poder publicar una versión
anterior por su cuenta.

<!-- /study-guide:section:module-mf5-paso-a-paso -->

---

<!-- study-guide:section:module-mf6-pros-y-contras -->
## Módulo MF6: Lo que se gana y lo que se paga

**Los microfrontends no hacen más simple una aplicación: mueven la complejidad
del código a la integración.** Vale la pena cuando lo que se gana en
independencia es más que lo que se paga en coordinación técnica.

### Lo que se gana

**Despliegue independiente.** Cada equipo publica cuando está listo. Un arreglo
urgente en finanzas no espera a reportes.

**Autonomía de los equipos.** Cada equipo decide su ritmo, sus herramientas
internas y su forma de probar, dentro de los contratos acordados.

**Escala.** Sumar un área nueva es sumar un remoto y un equipo, sin hacer más
lenta la compilación de los demás.

**Flexibilidad tecnológica, con matices.** Un remoto puede actualizar Angular
antes que otro, o incluso usar otro framework. Es posible, pero cada diferencia
suma peso y riesgo: conviene usarla para migrar, no como costumbre.

**Llegar antes a producción**, cuando el cuello de botella eran las esperas
entre equipos. Si el cuello de botella era otro, esto no cambia.

### Lo que se paga

**Más complejidad.** Más repositorios o carpetas, más pipelines, más servidores
y un manifiesto que mantener. Alguien tiene que ser dueño de todo eso.

**Dependencias compartidas.** Alinear la versión de Angular entre equipos que
no se coordinan es la fricción más frecuente. Una actualización mayor exige que
todos se muevan juntos, que es justo lo que se quería evitar.

**Más esfuerzo de pruebas.** Además de las pruebas de cada remoto, hacen falta
pruebas de integración: el *shell* de producción con las versiones nuevas de
cada remoto, y los contratos entre ellos.

**Posible costo de rendimiento.** Más archivos que pedir al entrar a una
sección, y más código si las dependencias no se comparten bien. Se mide; no se
supone.

**Monitoreo más difícil.** Un error en la pantalla puede venir del *shell*, de
un remoto o de la combinación de dos versiones. Hace falta saber qué versión
de cada parte estaba cargada cuando ocurrió.

### Errores comunes

- **Contar sólo las ventajas** al decidir, y descubrir los costos en
  producción.
- **No medir el rendimiento** antes y después: los microfrontends pueden hacer
  más lenta la primera carga de una sección.
- **Registrar errores sin la versión** de cada remoto: el error no se puede
  reproducir.

### Preguntas de entrevista (senior)

#### 1. ¿Cuál es el costo de los microfrontends que más se subestima?

**Respuesta:**

Mantener alineadas las dependencias compartidas. Mientras todos usan la misma
versión de Angular, todo funciona; cuando llega una versión mayor, todos los
remotos tienen que actualizarse en una ventana compatible. Esa coordinación es
la que los microfrontends prometían evitar, y conviene planificarla desde el
principio.

#### 2. ¿Cómo depurarías un error que sólo aparece en producción con microfrontends?

**Respuesta:**

Primero, saber qué versión de cada parte estaba cargada: el *shell*, cada
remoto y el manifiesto. Por eso cada remoto debería informar su versión en los
registros de errores. Con eso se reproduce la misma combinación en local,
apuntando un manifiesto a esas versiones, y se ve si el error es de una parte
o del contrato entre dos.

<!-- /study-guide:section:module-mf6-pros-y-contras -->

---

<!-- study-guide:section:module-mf7-como-decidir -->
## Módulo MF7: Cómo decidir

**La arquitectura correcta es la que resuelve el problema que tienes, no el que
tienen las empresas que escriben sobre microfrontends.** Este último módulo
junta lo anterior en una forma de decidir.

### Las fronteras primero

Antes de elegir la técnica, dibuja las áreas de negocio: qué partes cambian
juntas, quién es dueño de cada una y qué datos comparten. Si las fronteras son
claras, los microfrontends pueden seguirlas. Si no lo son, separarlas en
código no las aclara: reparte la confusión en varios repositorios.

### Una escalera, no un salto

Hay un camino intermedio entre el monolito y los microfrontends, y cada
escalón resuelve algo:

```text
1. Una aplicación con carpetas por funcionalidad      → orden
2. Rutas con carga diferida                           → velocidad de carga
3. Un monorepo con límites entre carpetas y librerías → equipos sin pisarse
4. Microfrontends con federación                      → despliegues independientes
```

La mayoría de los proyectos se quedan en el 2 o el 3, y está bien. Se sube al 4
cuando los equipos de verdad se están esperando para desplegar, y no antes.

### Equilibrar beneficio y complejidad

Una buena forma de decidir es escribir, de un lado, las esperas concretas que
hoy tienen los equipos («finanzas esperó tres días a reportes para publicar un
arreglo») y, del otro, quién va a mantener los pipelines, el manifiesto y las
versiones compartidas. Si la primera lista está vacía, la respuesta es «todavía
no».

### Errores comunes

- **Elegir la técnica antes que las fronteras.**
- **Saltar del escalón 1 al 4** sin pasar por los intermedios, que suelen
  alcanzar.

### Preguntas de entrevista (senior)

#### 1. ¿Cómo explicarías a un líder técnico cuándo pasar a microfrontends?

**Respuesta:**

Cuando el problema es de coordinación entre equipos que despliegan juntos, y
no de tamaño de código o de velocidad de carga. Antes de eso hay escalones más
baratos: carpetas por funcionalidad, carga diferida y un monorepo con límites.
Los microfrontends son el último escalón, y se justifican con esperas
concretas, no con el tamaño de la aplicación.

<!-- /study-guide:section:module-mf7-como-decidir -->

---

## Glosario

| Término | Qué es |
|---|---|
| Microfrontend (*micro-frontend*) | Una parte de la interfaz que un equipo construye y publica por su cuenta |
| Monolito (*monolith*) | Una aplicación que se compila y se publica entera, de una vez |
| *Shell* o *host* | La aplicación que orquesta: rutas, sesión y marco de la pantalla |
| Remoto (*remote*) | Una aplicación que el *shell* carga mientras corre |
| Federación de módulos (*module federation*) | La técnica para cargar código que compiló otra aplicación |
| Archivo de entrada (*remote entry*) | El archivo de un remoto que dice qué expone y qué necesita |
| Manifiesto | El JSON que dice en qué dirección vive cada remoto |
| *Singleton* | Una sola copia de una librería para toda la página |
| *Import map* | La lista estándar del navegador que dice dónde está cada módulo |
| Patrón estrangulador (*strangler fig*) | Reemplazar un sistema viejo de a una parte, con el nuevo al lado |
