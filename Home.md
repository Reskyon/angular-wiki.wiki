# Angular UFH

Repositorio de estudio del curso de Angular (UFH). Cada carpeta numerada del
repositorio es un proyecto independiente; esta wiki reúne la teoría.

La wiki se escribe en el repositorio privado `github.com/Reskyon/angular-ufh` y se copia
sola a [github.com/Reskyon/angular-wiki](https://github.com/Reskyon/angular-wiki/wiki),
que es pública y de sólo lectura.

Las aplicaciones de ejemplo de cada proyecto están publicadas con Coolify:

| Parte                | Proyecto          | Sitio publicado                                                    |
| -------------------- | ----------------- | ------------------------------------------------------------------ |
| Parte 2: Angular     | `02-bases/`       | [angular-basics.reskyon.com](https://angular-basics.reskyon.com/)  |
| Parte 3: GIFs App    | `03-gifs-app/`    | [angular-gifs.reskyon.com](https://angular-gifs.reskyon.com/)      |
| Parte 4: Country App | `04-country-app/` | [angular-country.reskyon.com](https://angular-country.reskyon.com/) |

La Parte 1 (`01-typescript-intro/`) no se publica: sus resultados se ven en la
consola del navegador al ejecutarla en local. Esta wiki también está como
sitio web en [angular-wiki.reskyon.com](https://angular-wiki.reskyon.com/).

## Navegación

- [Guía de estudio](study-guide): índice, mapa general y ruta recomendada.
- [CI/CD y despliegue](ci-cd-y-despliegue): cómo se publican las aplicaciones y
  esta wiki, con diagramas y un guion para explicarlo en una entrevista.
- Partes del curso. Cada proyecto tiene su propia página, con la teoría de cada
  tópico y preguntas de entrevista de nivel senior:
  - [Parte 1: TypeScript sin framework](01-typescript-intro)
  - [Parte 2: Angular](02-bases)
  - [Parte 3: GIFs App](03-gifs-app)
  - [Parte 4: Country App](04-country-app)
- [Hoja de atajos de Angular](cheatsheet): referencia rápida de sintaxis, con
  lo que es legacy y su forma actual.

## Proyectos

| Carpeta                | Contenido                                                |
| ---------------------- | -------------------------------------------------------- |
| `01-typescript-intro/` | Introducción a TypeScript con Vite, sin framework        |
| `02-bases/`            | Bases de Angular: crear el proyecto y primeros conceptos |
| `03-gifs-app/`         | Aplicación de GIFs con SCSS y Tailwind CSS               |
| `04-country-app/`      | Aplicación de países con Tailwind CSS y daisyUI          |

## Formato del código (Prettier y ESLint)

La convención del repositorio es **comillas simples y sin punto y coma**. Para
que se cumpla sola al grabar un archivo, se combinan tres piezas:

| Pieza | Para qué sirve |
| ----- | -------------- |
| Prettier | **Reescribe** el archivo con el estilo acordado |
| Formatear al guardar (VS Code) | Ejecuta Prettier cada vez que se graba |
| ESLint | **Avisa** de lo que no cumple (subrayado y `npm run lint`), pero no reformatea |

### A nivel de repositorio (lo que hay)

Hay **un solo** `.prettierrc` en la raíz del repositorio:

```json
{
  "printWidth": 100,
  "singleQuote": true,
  "semi": false,
  "endOfLine": "auto",
  "overrides": [
    { "files": "*.html", "options": { "parser": "angular" } }
  ]
}
```

Prettier busca la configuración subiendo desde el archivo y usa **la primera que
encuentra**: no mezcla la de la raíz con la del proyecto. Por eso los proyectos
no tienen `.prettierrc` propio (se quitaron los tres, que eran idénticos). Para
comprobar qué configuración usa un archivo, dentro del proyecto:

```bash
npx prettier --find-config-path src/app/app.ts
# ../.prettierrc
```

### A nivel de proyecto (cambiar el estilo sólo en uno)

Se crea un `.prettierrc` **dentro de la carpeta del proyecto**. Como reemplaza
al de la raíz por completo, hay que repetir **todas** las opciones:

```json
{
  "printWidth": 120,
  "singleQuote": true,
  "semi": true,
  "endOfLine": "auto",
  "overrides": [
    { "files": "*.html", "options": { "parser": "angular" } }
  ]
}
```

Para volver al estilo del repositorio, se borra ese archivo.

### Formatear al guardar en VS Code

1. Instalar la extensión **Prettier - Code formatter** (`esbenp.prettier-vscode`).
2. Agregar a la configuración de la carpeta que abres (`.vscode/settings.json`):

```json
{
  "prettier.requireConfig": true,
  "[typescript]": { "editor.defaultFormatter": "esbenp.prettier-vscode", "editor.formatOnSave": true },
  "[html]": { "editor.defaultFormatter": "esbenp.prettier-vscode", "editor.formatOnSave": true },
  "[scss]": { "editor.defaultFormatter": "esbenp.prettier-vscode", "editor.formatOnSave": true }
}
```

- `prettier.requireConfig` hace que sólo formatee cuando hay un `.prettierrc`.
- Se activa por lenguaje a propósito: con un `formatOnSave` global también
  se reformatearían los `.md` y los `.json`.
- **`.vscode/` está ignorado por git en todo el repositorio**, así que esta
  configuración es local de cada computadora: hay que repetirla en cada una.
- El `.css` queda fuera: Prettier cambiaría las comillas de
  `@import "tailwindcss"` y reorganizaría la lista `themes` de daisyUI en
  `src/tailwind.css`.

### Scripts de npm

En `02-bases`, `03-gifs-app` y `04-country-app`:

| Script | Qué hace |
| ------ | -------- |
| `npm run format` | Reescribe los `.ts`, `.html` y `.scss` de `src/` con Prettier |
| `npm run format:check` | Sólo **lista** los archivos que no cumplen (no escribe). Sirve en CI o antes de un commit |

```json
"scripts": {
  "format": "prettier --write \"src/**/*.{ts,html,scss}\"",
  "format:check": "prettier --check \"src/**/*.{ts,html,scss}\""
}
```

### ESLint: la regla de "sin punto y coma"

Hoy está en `04-country-app`. Para repetirlo en otro proyecto (**a nivel de
proyecto**, porque el repositorio no tiene un `package.json` raíz):

```bash
npm install -D eslint typescript-eslint @stylistic/eslint-plugin
```

```js
// eslint.config.mjs
import { defineConfig, globalIgnores } from 'eslint/config'
import stylistic from '@stylistic/eslint-plugin'
import tseslint from 'typescript-eslint'

export default defineConfig([
  globalIgnores(['dist/', '.angular/', 'node_modules/', 'coverage/']),
  {
    files: ['**/*.ts'],
    languageOptions: { parser: tseslint.parser },
    plugins: { '@stylistic': stylistic },
    rules: {
      '@stylistic/semi': ['error', 'never'],
    },
  },
])
```

```json
"scripts": {
  "lint": "eslint \"src/**/*.ts\"",
  "lint:fix": "eslint \"src/**/*.ts\" --fix"
}
```

`npm run lint` marca cada `;` sobrante como *Extra semicolon*, y `lint:fix` los
quita. Con la extensión **ESLint** (`dbaeumer.vscode-eslint`) aparecen
subrayados en el editor.

### Cosas a tener en cuenta

- **`endOfLine: "auto"`:** en Windows, con `core.autocrlf=true`, git deja los
  archivos con final de línea CRLF en el disco. Prettier exige LF por defecto y
  daría por mal formateado un archivo que está bien. Con `auto` respeta el final
  de línea que ya tiene cada archivo y `format:check` sólo marca lo que de
  verdad no cumple. Un `.prettierrc` de proyecto debe repetir esta opción,
  porque reemplaza al de la raíz por completo.

- **Primera pasada:** el código que genera `ng new` trae punto y coma, así que
  el primer `npm run format` cambia muchos archivos. Conviene hacerlo en un
  commit aparte, para no mezclarlo con cambios de verdad.
- **Excepción que Prettier respeta:** sin punto y coma, una línea que empieza
  por `(`, `[` o una plantilla literal (con comillas invertidas) puede
  confundirse con la anterior.
  En ese caso Prettier agrega un `;` **al principio** de la línea.
- **Prettier y ESLint hacen cosas distintas:** Prettier arregla; ESLint avisa.
  Sirven juntos: ESLint hace visible la regla aunque alguien guarde sin la
  extensión.
