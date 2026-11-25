# Formato del código

**El estilo del código no cambia lo que hace el programa, pero decide cuánto
ruido lleva cada cambio.** Cuando varias personas (o una sola, en días
distintos) escriben código, cada archivo termina con un estilo: unas líneas
con punto y coma y otras sin él, comillas dobles aquí y simples allá. Nada de
eso cambia el resultado, pero ensucia las diferencias entre versiones (los *diffs*) y las revisiones. Esta página
explica cómo los proyectos de `angular-ufh` (el repositorio de estudio de este
curso) dejan ese estilo en manos de dos herramientas, para no pensar en él.
**Prettier** es un formateador: **reescribe** el archivo con un estilo fijo
(comillas, punto y coma, ancho de línea, sangría), y no opina sobre el código,
sólo sobre su forma. **ESLint** es un analizador (*linter*): lee el código y
**avisa** de lo que no cumple una regla, con un subrayado en el editor o un
error en la terminal, pero no cambia nada por sí solo.

La convención del repositorio es **comillas simples y sin punto y coma**. Es
una elección de estilo, no una regla de TypeScript: JavaScript no necesita el
punto y coma al final de cada línea (el intérprete lo agrega solo), así que
quitarlo deja el código con menos ruido, y las comillas simples son las que
usa la mayoría del código de Angular y de sus documentos. Lo único que importa
es que el estilo sea **uno solo** y que lo aplique una herramienta, no la
memoria de cada uno. Para que se cumpla sin esfuerzo se combinan tres piezas:

| Pieza | Para qué sirve |
| ----- | -------------- |
| Prettier | **Reescribe** el archivo con el estilo acordado |
| Formatear al guardar (VS Code) | Ejecuta Prettier cada vez que se graba |
| ESLint | **Avisa** de lo que no cumple (subrayado y `npm run lint`), pero no reformatea |

Esta página es una receta para configurar tu computadora y para repetir la
configuración en un proyecto nuevo. No hace falta leerla para seguir la
[guía de estudio](study-guide) (el índice de todas las partes del curso); si
vas a crear un proyecto desde cero, la receta completa, con este paso y los
demás, está en [Plantilla de un proyecto nuevo](nuevo-proyecto).

### A nivel de repositorio (lo que hay)

Una sola configuración para todos los proyectos evita que cada uno derive por
su lado. Hay **un solo** `.prettierrc` (el archivo de configuración de
Prettier) en la raíz del repositorio:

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

- `printWidth`: el ancho máximo de línea antes de partirla.
- `singleQuote` y `semi`: comillas simples y sin punto y coma.
- `endOfLine: "auto"`: respeta el final de línea que ya tiene cada archivo
  (explicado al final, en «Cosas a tener en cuenta»).
- `overrides`: los `.html` se formatean con el parser de Angular, que entiende
  `@if`, `@for` y los bindings de las plantillas.

Prettier busca la configuración subiendo desde el archivo y usa **la primera que
encuentra**: no mezcla la de la raíz con la del proyecto. Por eso los proyectos
no tienen `.prettierrc` propio. Para comprobar qué configuración usa un archivo,
dentro del proyecto:

```bash
npx prettier --find-config-path src/app/app.ts
# ../.prettierrc
```

Si tu proyecto no está dentro de `angular-ufh`, crea ese mismo `.prettierrc`
en su raíz.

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

Todos los proyectos de Angular del repositorio (`02-bases` en adelante) tienen
los dos scripts de Prettier en su `package.json`:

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

Para que los scripts funcionen, Prettier tiene que estar instalado en el
proyecto (`npm install -D prettier`); la extensión de VS Code no alcanza.

### ESLint: la regla de "sin punto y coma"

Una regla que nadie ve no se cumple. Prettier ya quita los puntos y coma al
formatear; ESLint se suma para que la regla sea **visible**: si alguien guarda
un archivo sin formatearlo, el editor lo subraya y `npm run lint` lo marca.
Está en `04-country-app` y en todos los proyectos siguientes (`05` a `09`);
`02-bases` y `03-gifs-app` sólo tienen Prettier. Para repetirlo en otro proyecto (**a nivel de proyecto**, porque el
repositorio no tiene un `package.json` raíz):

```bash
npm install -D eslint typescript-eslint @stylistic/eslint-plugin
```

`typescript-eslint` es lo que le permite a ESLint leer TypeScript, y
`@stylistic/eslint-plugin` trae las reglas de estilo (la del punto y coma
entre ellas). La configuración va en `eslint.config.mjs`, en la carpeta del
proyecto:

```js
// eslint.config.mjs
import { defineConfig, globalIgnores } from 'eslint/config'
import stylistic from '@stylistic/eslint-plugin'
import tseslint from 'typescript-eslint'

// Only code style rules live here. Prettier formats the files; ESLint makes the "no
// semicolons" convention visible (editor underline, `npm run lint`) even if a file was
// saved without formatting.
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

Cuatro detalles que no se notan hasta que causan un problema.

- **`endOfLine: "auto"`:** los archivos de texto terminan cada línea con un
  carácter invisible, que es distinto en Windows (CRLF) y en macOS y Linux
  (LF). En Windows, con la opción `core.autocrlf=true` de git, los archivos
  quedan con CRLF en el disco; Prettier exige LF por defecto y daría por mal
  formateado un archivo que está bien. Con `auto` respeta el final de línea
  que ya tiene cada archivo y `format:check` sólo marca lo que de verdad no
  cumple. Un `.prettierrc` de proyecto debe repetir esta opción, porque
  reemplaza al de la raíz por completo.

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
