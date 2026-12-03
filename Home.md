# Guía de Angular: de básico a intermedio

> Esta guía se basa en los ejercicios del curso
> [Angular: De cero a experto](https://www.udemy.com/course/angular-fernando-herrera/)
> de Fernando Herrera en Udemy.

**Angular se aprende construyendo aplicaciones completas, no leyendo la
documentación de punta a punta.** Esta wiki es el cuaderno de ese recorrido:
una guía en español para aprender **TypeScript y Angular desde cero**,
escrita mientras se seguía el curso. Cada tema parte de un caso real, muestra
el código completo y termina con preguntas de entrevista que llevan su
respuesta a la vista. Sirve para tres cosas: aprender Angular en orden,
repasar un concepto puntual y preparar una entrevista técnica.

> **Estado, 27 de noviembre de 2026.** Las Partes 1 a 8 están completas, y
> cada aplicación de las Partes 2 a 8 está publicada en internet (la Parte 1 no
> es una página, sino ejemplos que se ven en la consola). La Parte 9 (Teslo
> Shop) está en construcción: el frente de la tienda ya está publicado, pero
> todavía no muestra productos. La portada dibuja una tarjeta por cada
> producto de la API, y esa API corre sólo en la máquina de quien la
> desarrolla.
>
> **Lo que viene:** los siguientes pasos de la tienda, que se agregan al final
> de la página de la Parte 9 a medida que se construyen.

**Si llegas por primera vez**, abre la [Guía de estudio](study-guide) y empieza
por la Parte 1. Si buscas un tema puntual, la navegación de abajo lo ubica.

La guía está dividida en **partes**, y cada parte construye una aplicación
pequeña de principio a fin: una galería de GIFs, un buscador de países, un
mapa, una tienda. Cada parte tiene su propia página, con un **módulo** por cada
paso de esa aplicación: primero el problema que resuelve, después el código del
repositorio, cómo funciona por dentro, los errores típicos y las preguntas de
entrevista. Las aplicaciones terminadas están publicadas en internet (tabla al
final), así que puedes tener abierta la aplicación mientras lees la página que
la explica. Los ejemplos están escritos con **Angular 22**, la versión actual.

## Navegación

El orden de las partes es el orden del curso: cada una usa lo que la anterior
dejó resuelto.

- [Guía de estudio](study-guide): el índice. Cómo usar la guía, la tabla de
  páginas, el mapa de todos los módulos y la ruta recomendada.
- Partes del curso, en el orden en que conviene leerlas:
  - [Parte 1: TypeScript sin framework](01-typescript-intro): el lenguaje de
    Angular, solo, con ejemplos que imprimen en la consola del navegador
    (tipos, interfaces, funciones, clases, genéricos, decoradores).
  - [Parte 2: Angular](02-bases): crear el primer proyecto, entender cada
    carpeta, navegar entre páginas, pasar datos entre componentes, guardar
    estado en un servicio, publicar la aplicación en internet y entender
    cuándo compila Angular las plantillas (AOT y JIT).
  - [Parte 3: GIFs App](03-gifs-app): una galería de GIFs que pide datos a una
    API. Rutas con carga perezosa, estado con *signals*, historial de
    búsquedas, scroll infinito, depuración y la clave de la API protegida con
    un proxy.
  - [Parte 4: Country App](04-country-app): un buscador de países con Tailwind
    CSS y daisyUI. Rutas por funcionalidad, componentes compartidos, servicios
    tipados, `resource` y `rxResource`, búsqueda mientras se escribe, caché y la
    búsqueda guardada en la URL.
  - [Parte 5: Pipes App](05-pipes-app): los *pipes*, las funciones que dan
    formato a texto, números, monedas y fechas en la plantilla; pipes propios,
    `AsyncPipe`, un componente compartido, ordenación y filtrado de listas.
  - [Parte 6: Reactive Forms App](06-reactive-forms-app): formularios
    reactivos con Bootstrap. `FormGroup`, `FormBuilder`, validadores, mensajes
    de error, listas dinámicas con `FormArray`, radios y casillas, validación
    entre campos, validadores asíncronos y selectores anidados con datos de una
    API.
  - [Parte 7: Lifecycle Hooks](07-lifecycle-hooks): el ciclo de vida de un
    componente visto en la consola del navegador: qué corre primero, cuándo
    avisa `ngOnChanges` y la diferencia entre una propiedad normal y una señal.
  - [Parte 8: Maps App](08-maps-app): un mapa con Mapbox GL JS. La clave de
    Mapbox, el mapa en pantalla, zoom con señales, marcadores arrastrables, una
    lista de marcadores guardada en `localStorage`, un mini mapa reutilizable y
    el mapa convertido en un componente propio.
  - [Parte 9: Teslo Shop](09-teslo-shop): una tienda en línea en construcción.
    Rutas con un layout compartido y carga perezosa, un navbar que se adapta al
    celular, fuentes y animaciones propias en Tailwind y el servicio que pide
    los productos a una API.
- [CI/CD y despliegue](ci-cd-y-despliegue): cómo llega a internet cada
  aplicación y esta misma wiki, cómo se guardan las claves de API sin subirlas
  a git, y cómo contarlo en una entrevista.
- [Microfrontends en Angular](microfrontends): una clase de arquitectura sobre
  cómo partir una aplicación grande en varias que cada equipo publica por su
  cuenta, cuándo conviene y cuándo no, y cómo se arma con la federación de
  módulos.
- [MCP en Angular](mcp): qué es MCP, por qué ayuda a un asistente de IA y cómo
  instalar y usar el servidor oficial de Angular en Claude Code, Codex y otros
  editores.
- [Angular: preguntas y respuestas de entrevista](entrevista-angular): cuarenta
  preguntas generales de entrevista técnica, de principiante a experto, cada una
  con su respuesta, ejemplos y, en los niveles altos, criterios de decisión.
- [Hoja de atajos de Angular](cheatsheet): referencia rápida de sintaxis para
  consultar mientras escribes código, con la forma actual de cada cosa y la
  forma antigua marcada como *legacy*.
- [Formato del código](formato-del-codigo): cómo se mantiene un estilo único
  (comillas simples y sin punto y coma) con Prettier, ESLint y el formateo al
  guardar de VS Code.
- [Plantilla de un proyecto nuevo](nuevo-proyecto): receta paso a paso para
  dejar un proyecto de Angular recién creado con las mismas herramientas que
  usan los de esta guía (formato automático, Tailwind y daisyUI, clave de API
  detrás de un proxy, Docker y publicación).

## Sitios publicados

Leer sobre una aplicación y tenerla abierta al lado son dos experiencias
distintas: cada módulo describe algo que se puede ver, tocar y romper en el
sitio publicado. Ábrelo mientras lees la página.

| Parte                       | Proyecto                 | Sitio publicado                                                                   |
| --------------------------- | ------------------------ | --------------------------------------------------------------------------------- |
| Parte 2: Angular            | `02-bases/`              | [angular-basics.reskyon.com](https://angular-basics.reskyon.com/)                 |
| Parte 3: GIFs App           | `03-gifs-app/`           | [angular-gifs.reskyon.com](https://angular-gifs.reskyon.com/)                     |
| Parte 4: Country App        | `04-country-app/`        | [angular-country.reskyon.com](https://angular-country.reskyon.com/)               |
| Parte 5: Pipes App          | `05-pipes-app/`          | [angular-pipes.reskyon.com](https://angular-pipes.reskyon.com/basic)              |
| Parte 6: Reactive Forms App | `06-reactive-forms-app/` | [angular-forms.reskyon.com](https://angular-forms.reskyon.com/reactive/basic)     |
| Parte 7: Lifecycle Hooks    | `07-lifecycle-hooks/`    | [angular-lifecycle.reskyon.com](https://angular-lifecycle.reskyon.com/)           |
| Parte 8: Maps App           | `08-maps-app/`           | [angular-maps.reskyon.com](https://angular-maps.reskyon.com/fullscreen)           |
| Parte 9: Teslo Shop         | `09-teslo-shop/`         | [angular-teslo.reskyon.com](https://angular-teslo.reskyon.com/) (en construcción) |

La Parte 1 (`01-typescript-intro/`) no se publica: no es una página, sino una
colección de ejemplos cuyo resultado se ve en la consola del navegador al
ejecutarla en local. La Parte 9 está publicada a medias: el frente de la
tienda carga, pero los productos salen de una API que todavía no está en
internet, así que la portada no los muestra.

## Dónde está todo

Todo el código vive en un solo lugar. La columna «Proyecto» de la tabla es la
carpeta de `angular-ufh`, el repositorio de estudio donde está el código de
cada parte, una carpeta numerada por parte. La wiki se escribe en ese
repositorio y se publica como sitio web en
[angular-wiki.reskyon.com](https://angular-wiki.reskyon.com/) y como wiki
pública en
[github.com/Reskyon/angular-wiki](https://github.com/Reskyon/angular-wiki/wiki);
las dos copias son de sólo lectura. Cada página muestra el código completo de
lo que explica, así que no hace falta el repositorio para seguirla.
