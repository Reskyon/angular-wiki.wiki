# Angular UFH

Repositorio de estudio del curso de Angular (UFH). Cada carpeta numerada del
repositorio es un proyecto independiente; esta wiki reúne la teoría.

**Si llegas por primera vez:** abre la [Guía de estudio](study-guide) y
empieza por la Parte 1. Cada parte tiene su propia página, con la teoría de
cada tema y preguntas de entrevista con su respuesta.

La wiki se escribe en el repositorio privado `github.com/Reskyon/angular-ufh` y se copia
sola a [github.com/Reskyon/angular-wiki](https://github.com/Reskyon/angular-wiki/wiki),
que es pública y de sólo lectura. También está como sitio web en
[angular-wiki.reskyon.com](https://angular-wiki.reskyon.com/).

## Navegación

- [Guía de estudio](study-guide): índice, mapa general y ruta recomendada.
- Partes del curso. Cada proyecto tiene su propia página, con la teoría de cada
  tema y preguntas de entrevista de nivel senior:
  - [Parte 1: TypeScript sin framework](01-typescript-intro) —
    `01-typescript-intro/`, introducción a TypeScript con Vite, sin framework.
  - [Parte 2: Angular](02-bases) — `02-bases/`, crear el proyecto y los
    primeros conceptos.
  - [Parte 3: GIFs App](03-gifs-app) — `03-gifs-app/`, una aplicación de GIFs
    con SCSS y Tailwind CSS.
  - [Parte 4: Country App](04-country-app) — `04-country-app/`, una aplicación
    de países con Tailwind CSS y daisyUI.
  - [Parte 5: Pipes App](05-pipes-app) — `05-pipes-app/`, una aplicación para
    aprender pipes: texto, números, monedas, porcentajes, fechas, un pipe propio,
    pipes poco comunes, `AsyncPipe`, un componente compartido, un pipe propio
    con argumento, constantes, pipes con `enum`, ordenación de arrays,
    filtrado y limpieza del campo de búsqueda.
  - [Parte 6: Reactive Forms App](06-reactive-forms-app) —
    `06-reactive-forms-app/`, una aplicación para aprender formularios
    reactivos con Bootstrap: `FormGroup`, `FormBuilder`, validadores, estado
    del formulario, mensajes de error, listas dinámicas con `FormArray`, radios,
    switches y casillas, patrones, validación entre campos, validadores asíncronos
    y selectores anidados con datos de una API.
  - [Parte 7: Lifecycle Hooks](07-lifecycle-hooks) — `07-lifecycle-hooks/`,
    una aplicación para ver el orden de los hooks del ciclo de vida de un
    componente en la consola del navegador, cómo `ngOnChanges` avisa de un
    input que cambia y la diferencia entre una propiedad normal y una señal.
  - [Parte 8: Maps App](08-maps-app) — `08-maps-app/`, una aplicación de
    mapas con Mapbox GL JS: la clave de Mapbox, el mapa con un pin, un control
    de zoom con señales, el título de la página con `TitleStrategy`, las
    coordenadas y los controles del mapa, marcadores arrastrables, una lista
    de marcadores que se agregan con un clic y un mini mapa reutilizable por
    tarjeta.
- [CI/CD y despliegue](ci-cd-y-despliegue): cómo llega a internet cada app y
  esta wiki, cómo se guardan las claves de API sin subirlas a git, y un guion
  para contarlo en una entrevista.
- [Hoja de atajos de Angular](cheatsheet): referencia rápida de sintaxis, con
  lo que es legacy y su forma actual.
- [Formato del código](formato-del-codigo): comillas simples y sin punto y
  coma, con Prettier, ESLint y formateo al guardar en VS Code.
- [Plantilla de un proyecto nuevo](nuevo-proyecto): los pasos para dejar un
  proyecto recién creado igual que los demás (formato, Tailwind y daisyUI,
  clave de API con proxy, Docker, Coolify y subdominio) y cómo armar tu propia
  skill con tus carpetas.

## Sitios publicados

Las aplicaciones de ejemplo están publicadas con Coolify, el panel que las
compila y las pone en un dominio (se explica en
[CI/CD y despliegue](ci-cd-y-despliegue)):

| Parte                | Proyecto          | Sitio publicado                                                    |
| -------------------- | ----------------- | ------------------------------------------------------------------ |
| Parte 2: Angular     | `02-bases/`       | [angular-basics.reskyon.com](https://angular-basics.reskyon.com/)  |
| Parte 3: GIFs App    | `03-gifs-app/`    | [angular-gifs.reskyon.com](https://angular-gifs.reskyon.com/)      |
| Parte 4: Country App | `04-country-app/` | [angular-country.reskyon.com](https://angular-country.reskyon.com/) |
| Parte 5: Pipes App | `05-pipes-app/` | [angular-pipes.reskyon.com](https://angular-pipes.reskyon.com/basic) |
| Parte 6: Reactive Forms App | `06-reactive-forms-app/` | [angular-forms.reskyon.com](https://angular-forms.reskyon.com/reactive/basic) |
| Parte 7: Lifecycle Hooks | `07-lifecycle-hooks/` | [angular-lifecycle.reskyon.com](https://angular-lifecycle.reskyon.com/) |
| Parte 8: Maps App | `08-maps-app/` | [angular-maps.reskyon.com](https://angular-maps.reskyon.com/fullscreen) |

La Parte 1 (`01-typescript-intro/`) no se publica: sus resultados se ven en la
consola del navegador al ejecutarla en local.
