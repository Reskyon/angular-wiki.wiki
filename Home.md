# Guía de Angular: de básico a intermedio

> Esta guía se basa en los ejercicios del curso
> [Angular: De cero a experto](https://www.udemy.com/course/angular-fernando-herrera/)
> de Fernando Herrera en Udemy.

Esta wiki es una guía para aprender **TypeScript y Angular desde cero**,
escrita en español mientras se seguía ese curso. Es para quien quiere
aprender Angular, repasar un concepto concreto o preparar una entrevista:
cada tema se explica con un caso real, el código completo y preguntas de
entrevista con su respuesta. **Si llegas por primera vez**, abre la
[Guía de estudio](study-guide) y empieza por la Parte 1; si buscas un tema
puntual, la navegación de abajo lo ubica.

La guía está dividida en **partes**. Cada parte construye una aplicación
pequeña de principio a fin (una galería de GIFs, un buscador de países, un
mapa…) y tiene su propia página, con un **módulo** por cada paso de esa
aplicación. Las aplicaciones terminadas están publicadas en internet (tabla
al final) para que puedas ver funcionando lo que cada página explica. Los
ejemplos están escritos con **Angular 22**, la versión actual.

## Navegación

- [Guía de estudio](study-guide): el índice. Cómo usar la guía, la tabla de
  páginas, el mapa de todos los módulos y la ruta recomendada.
- Partes del curso, en el orden en que conviene leerlas:
  - [Parte 1: TypeScript sin framework](01-typescript-intro): el lenguaje de
    Angular, solo, con ejemplos que imprimen en la consola del navegador
    (tipos, interfaces, funciones, clases, genéricos, decoradores).
  - [Parte 2: Angular](02-bases): crear el primer proyecto, entender cada
    carpeta, navegar entre páginas, pasar datos entre componentes, guardar
    estado en un servicio y publicar la aplicación en internet.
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

Cada parte termina con una aplicación publicada en internet (la Parte 9, que
sigue en construcción, todavía no). Ábrela mientras lees la página: cada módulo describe algo que se puede ver ahí.

| Parte                       | Proyecto                 | Sitio publicado                                                               |
| --------------------------- | ------------------------ | ----------------------------------------------------------------------------- |
| Parte 2: Angular            | `02-bases/`              | [angular-basics.reskyon.com](https://angular-basics.reskyon.com/)             |
| Parte 3: GIFs App           | `03-gifs-app/`           | [angular-gifs.reskyon.com](https://angular-gifs.reskyon.com/)                 |
| Parte 4: Country App        | `04-country-app/`        | [angular-country.reskyon.com](https://angular-country.reskyon.com/)           |
| Parte 5: Pipes App          | `05-pipes-app/`          | [angular-pipes.reskyon.com](https://angular-pipes.reskyon.com/basic)          |
| Parte 6: Reactive Forms App | `06-reactive-forms-app/` | [angular-forms.reskyon.com](https://angular-forms.reskyon.com/reactive/basic) |
| Parte 7: Lifecycle Hooks    | `07-lifecycle-hooks/`    | [angular-lifecycle.reskyon.com](https://angular-lifecycle.reskyon.com/)       |
| Parte 8: Maps App           | `08-maps-app/`           | [angular-maps.reskyon.com](https://angular-maps.reskyon.com/fullscreen)       |
| Parte 9: Teslo Shop         | `09-teslo-shop/`         | Todavía no está desplegado                                                    |

La Parte 1 (`01-typescript-intro/`) no se publica: no es una página, sino una
colección de ejemplos cuyo resultado se ve en la consola del navegador al
ejecutarla en local.

## Dónde está todo

La columna «Proyecto» de la tabla es la carpeta de `angular-ufh`, el
repositorio de estudio donde vive el código de cada parte, una carpeta
numerada por parte. La wiki se escribe en ese repositorio y se publica como
sitio web en [angular-wiki.reskyon.com](https://angular-wiki.reskyon.com/) y
como wiki pública en
[github.com/Reskyon/angular-wiki](https://github.com/Reskyon/angular-wiki/wiki);
las dos copias son de sólo lectura. Cada página muestra el código completo de
lo que explica, así que no hace falta el repositorio para seguirla.
