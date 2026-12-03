# MCP en Angular

**Un asistente de IA sabe mucho de Angular en general y nada de tu proyecto en
particular.** Aprendió con documentación que ya puede ser vieja, y no sabe qué
versión usas ni si tu código compila. MCP (*Model Context Protocol*) resuelve
eso: es una forma común de darle herramientas y datos. Esta página explica qué
es, por qué se usa y cómo aprovechar el MCP oficial de Angular.

Forma parte de una guía que sigue un curso de Angular. Su código está en
`angular-ufh`, un repositorio de estudio con un proyecto por carpeta numerada.
Para seguirla basta con saber crear un proyecto, como explica el
[Módulo A2 de la Parte 2 (Angular)](02-bases#módulo-a2-crear-un-proyecto-con-ng-new).
Va después de las partes del curso porque una herramienta así ayuda más cuando
ya puedes juzgar lo que propone.

**Proyecto:** todo el repositorio. La configuración está en la raíz
(`.mcp.json` y `.codex/config.toml`). No se publica: corre en tu computadora.

> **Estado, 3 de diciembre de 2026.** El MCP de Angular está configurado para
> Claude Code y Codex. Los datos de esta página son de Angular CLI 22.2.6.

**Qué vas a aprender:**

- [Módulo MC1](#módulo-mc1-qué-es-mcp): **Qué es MCP.** Un enchufe común entre
  los asistentes de IA y las herramientas.
- [Módulo MC2](#módulo-mc2-para-qué-y-por-qué-se-usa): **Para qué y por qué se
  usa.** Qué gana un asistente que puede comprobar lo que dice.
- [Módulo MC3](#módulo-mc3-cómo-funciona-por-dentro): **Cómo funciona por
  dentro.** Quién habla con quién y qué mensajes se mandan.
- [Módulo MC4](#módulo-mc4-el-mcp-de-angular): **El MCP de Angular.** Sus nueve
  herramientas, sus beneficios y sus límites.
- [Módulo MC5](#módulo-mc5-instalación): **Instalación.** Claude Code, Codex,
  VS Code y Cursor.
- [Módulo MC6](#módulo-mc6-uso-y-ejemplos): **Uso y ejemplos.** Qué pedir y qué
  hace el asistente con eso.
- [Módulo MC7](#módulo-mc7-comandos): **Comandos.** Los que sirven para agregar,
  revisar y quitar un servidor.
- [Módulo MC8](#módulo-mc8-buenas-prácticas): **Buenas prácticas.** Permisos,
  seguridad y costumbres que evitan sorpresas.

Cada módulo cuenta el problema, cómo funciona, un ejemplo, los errores comunes
y preguntas de entrevista con su respuesta.

[Índice de la guía](study-guide) ·
[Anterior: Microfrontends en Angular](microfrontends) ·
[Siguiente: preguntas y respuestas de entrevista](entrevista-angular)

---

<!-- study-guide:section:module-mc1-que-es -->
## Módulo MC1: Qué es MCP

**MCP es un idioma común para que un asistente de IA use herramientas hechas
por otros.** Es un estándar abierto que Anthropic presentó en noviembre de 2024
y que hoy usan muchos asistentes.

### El problema que resuelve

Un modelo de lenguaje sólo produce texto. Para leer un archivo, buscar en una
página o compilar un proyecto, la aplicación que lo rodea tiene que darle esa
capacidad. Sin un estándar, cada asistente necesita una integración distinta
para cada herramienta: cinco asistentes y diez herramientas pueden terminar en
cincuenta integraciones.

Con MCP, cada herramienta publica **un servidor** y cada asistente aprende **un
protocolo**. Un protocolo es un acuerdo sobre qué mensajes se mandan y qué
significan.

```text
Sin MCP                              Con MCP

Claude ──┬── Angular                 Claude ──┐         ┌── Angular
         └── GitHub                  Codex  ──┼── MCP ──┼── GitHub
Codex  ──┬── Angular (otra vez)      Cursor ──┘         └── base de datos
         └── GitHub  (otra vez)
```

**Una analogía.** MCP se parece a USB-C: un mismo enchufe para aparatos
distintos. La comparación se queda corta en algo importante: un cable no decide
nada, y aquí el modelo elige cuándo usar cada herramienta.

### Mito → realidad

- **«MCP es un modelo de IA.»** No. Es el acuerdo para conectar una aplicación
  de IA con herramientas y datos.
- **«Es lo mismo que una API.»** No. Una API es la puerta de un servicio. Un
  servidor MCP suele usar APIs por dentro y las presenta de una forma que el
  asistente puede descubrir solo.
- **«El servidor siempre está en internet.»** No. El de Angular es un programa
  que corre en tu computadora.

### Errores comunes

- **Esperar que haga más listo al modelo.** Le da datos y herramientas; el
  modelo todavía puede entenderlos mal.
- **Instalar un servidor para todo.** Si el asistente ya lo hace bien con la
  terminal, otro servidor sólo suma opciones.

### Preguntas de entrevista (senior)

#### 1. ¿Qué es MCP y qué problema resuelve?

**Respuesta:**

Es un estándar abierto para conectar aplicaciones de IA con herramientas y
datos. Evita escribir una integración distinta por cada pareja de asistente y
herramienta: la herramienta publica un servidor y cualquier asistente
compatible lo puede usar.

#### 2. ¿En qué se diferencia de una API REST?

**Respuesta:**

Una API REST está pensada para que una persona programe contra ella. Con MCP,
el asistente le pregunta al servidor qué herramientas tiene, recibe su
descripción y sus parámetros, y elige cuál llamar. No compiten: muchos
servidores MCP llaman a una API REST por dentro.

<!-- /study-guide:section:module-mc1-que-es -->

---

<!-- study-guide:section:module-mc2-por-que -->
## Módulo MC2: Para qué y por qué se usa

**Un asistente sin herramientas recuerda; uno con herramientas comprueba.** Esa
es la razón principal para usar MCP.

### El problema que resuelve

Le preguntas a un asistente cómo mostrar una lista en Angular y responde con
`*ngFor`. No inventó nada: esa era la forma habitual en el código con el que
aprendió. Pero Angular actual usa `@for`. El modelo no tiene cómo enterarse si
nadie le muestra la documentación de tu versión.

### Para qué se usa

Los usos habituales se parecen en algo: acercan al asistente lo que no tiene.

| Necesidad | Lo que hace un servidor MCP |
|---|---|
| Documentación actual | La busca en la fuente oficial |
| Conocer el proyecto | Lee su configuración y su versión |
| Comprobar un cambio | Compila o corre las pruebas |
| Trabajar con otro servicio | Lee tareas, diseños o datos con tu permiso |

### Por qué conviene

El beneficio es acortar el camino. Si el asistente no puede ejecutar nada,
copias el error de la terminal, lo pegas en el chat, copias la respuesta y
pruebas. Con MCP, el asistente compila, lee el error, corrige y vuelve a
compilar. Tú revisas el resultado.

El costo es que le das más poder. Una herramienta que ejecuta comandos puede
cambiar cosas, y cada herramienta ocupa parte del texto que el modelo puede
atender a la vez (su contexto, *context*). El
[Módulo MC8](#módulo-mc8-buenas-prácticas), más adelante, explica cómo cuidarlo.

### Cuándo no hace falta

Para renombrar una variable o explicar un archivo que ya está abierto, MCP no
agrega nada. Conviene cuando la respuesta depende de datos que cambian o de
algo que se puede comprobar.

### Errores comunes

- **Creer que la respuesta ya es correcta porque usó una herramienta.** Pide la
  fuente o el resultado de la compilación.
- **No decir que la use.** El asistente puede contestar de memoria si la
  pregunta parece fácil.

### Preguntas de entrevista (senior)

#### 1. ¿Por qué usar MCP si el modelo ya conoce Angular?

**Respuesta:**

Porque lo conoce hasta la fecha en que se entrenó y no ve tu proyecto. MCP le
da la documentación de tu versión y una forma de comprobar sus cambios con el
build o las pruebas. Pasa de «creo que funciona» a «compiló».

#### 2. ¿Qué costo tiene agregar servidores MCP?

**Respuesta:**

Más permisos que controlar y más herramientas entre las que elegir. Cada
definición puede ocupar contexto, y un servidor externo suma un riesgo de
seguridad. Por eso se instalan pocos, conocidos y útiles para la tarea.

<!-- /study-guide:section:module-mc2-por-que -->

---

<!-- study-guide:section:module-mc3-por-dentro -->
## Módulo MC3: Cómo funciona por dentro

**El modelo nunca ejecuta nada: pide, y la aplicación decide si lo hace.** Saber
quién hace cada paso explica por qué aparecen los avisos de permiso.

### Las tres piezas

El **anfitrión** (*host*) es la aplicación que usas: Claude Code, Codex o
VS Code. Dentro crea un **cliente** (*client*) por cada servidor, que mantiene
la conexión. El **servidor** (*server*) es el programa que ofrece las
herramientas.

```text
┌──────── Anfitrión: Claude Code o Codex ────────┐
│                                                │
│  Tú ⇄ Modelo ⇄ Cliente MCP                     │
└────────────────────┬───────────────────────────┘
                     │ mensajes
              Servidor: ng mcp
                     │
       tu proyecto · angular.dev · ng build
```

### Qué ofrece un servidor

- **Herramientas** (*tools*): acciones que el modelo puede pedir, como buscar o
  compilar.
- **Recursos** (*resources*): datos para leer, como una guía.
- **Plantillas** (*prompts*): instrucciones ya escritas que la persona elige.

El de Angular ofrece herramientas y un recurso con sus buenas prácticas.

### Cómo viajan los mensajes

Hay dos caminos habituales. Con **stdio**, el anfitrión inicia el programa en
tu computadora y le habla por su entrada y salida de texto. Con **HTTP**, el
servidor está en una dirección web. El de Angular usa stdio.

Los mensajes son JSON. Para buscar `linkedSignal`, el cliente manda algo así:

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "name": "search_documentation",
    "arguments": { "query": "linkedSignal", "version": 22 }
  }
}
```

El servidor responde con títulos y enlaces de angular.dev. El recorrido es:

1. El cliente pregunta qué herramientas hay (`tools/list`).
2. El modelo lee sus descripciones y pide una.
3. El anfitrión revisa los permisos y, si hace falta, te pregunta.
4. El cliente la llama (`tools/call`) y recibe el resultado.
5. El modelo usa ese resultado para responderte o seguir trabajando.

### Errores comunes

- **Abrir `ng mcp` a mano y pensar que se colgó.** Está esperando mensajes; lo
  tiene que iniciar el asistente.
- **Pensar que «local» significa «privado».** El servidor corre en tu
  computadora, pero el resultado llega al modelo, que suele estar en internet.

### Preguntas de entrevista (senior)

#### 1. ¿Qué diferencia hay entre anfitrión, cliente y servidor?

**Respuesta:**

El anfitrión es la aplicación de IA. El cliente es la pieza que crea dentro
para hablar con un servidor. El servidor ofrece las herramientas. Hay un
cliente por cada servidor conectado.

#### 2. ¿Quién decide si una herramienta se ejecuta?

**Respuesta:**

El modelo la pide y el anfitrión decide según los permisos configurados o la
respuesta de la persona. El servidor puede describir una herramienta como de
sólo lectura, pero esa descripción es una pista y no una garantía.

<!-- /study-guide:section:module-mc3-por-dentro -->

---

<!-- study-guide:section:module-mc4-angular -->
## Módulo MC4: El MCP de Angular

**Si tienes Angular CLI, ya tienes el servidor: viene dentro y se inicia con
`ng mcp`.** Lo mantiene el equipo de Angular y no necesita una clave.

### Las herramientas

Estas son las nueve que muestra la versión 22.2.6:

| Herramienta | Para qué sirve |
|---|---|
| `list_projects` | Encuentra los proyectos, su versión y sus tareas |
| `get_best_practices` | Lee las buenas prácticas de tu versión |
| `search_documentation` | Busca en angular.dev; necesita internet |
| `run_target` | Ejecuta una tarea del proyecto, como `build` o `test` |
| `devserver_start` | Inicia el servidor de desarrollo |
| `devserver_wait_for_build` | Espera la compilación y devuelve sus mensajes |
| `devserver_stop` | Detiene el servidor de desarrollo |
| `onpush_zoneless_migration` | Da un plan para migrar a `OnPush` o sin Zone.js |
| `ai_tutor` | Convierte al asistente en un tutor de Angular |

`onpush_zoneless_migration` no cambia archivos: devuelve instrucciones que el
asistente puede seguir.

### Beneficios en un repositorio de Angular

Aquí hay ocho proyectos de Angular separados. Llamado desde la raíz,
`list_projects` los encuentra y dice la versión de cada uno. Así el asistente
sabe que `09-teslo-shop` contiene el proyecto `teslo-shop` antes de compilar.

También recibe reglas de la versión correcta. Por ejemplo, la guía de Angular 22
dice que no hay que escribir `OnPush`, porque ya es el valor por defecto.

| Sin el MCP | Con el MCP |
|---|---|
| Responde con lo que recuerda | Busca en la documentación oficial |
| Supone la versión | La lee del proyecto |
| Busca por su cuenta cómo compilar | Conoce las tareas de cada proyecto |
| Lee la salida suelta de la terminal | Recibe el estado y los mensajes ordenados |

### Sus límites

No entiende las reglas de tu negocio ni decide si un diseño es bueno. Tampoco
prueba la pantalla como una persona: que compile no significa que funcione.
Y `run_target` sólo ofrece las tareas que el proyecto tiene en `angular.json`.

### Errores comunes

- **Pedir `lint` con `run_target` si no está en `angular.json`.** En estos
  proyectos las tareas son `build`, `serve` y `test`; el lint es un script de
  npm.
- **Pasar una ruta inventada.** Primero va `list_projects`, que da la correcta.

### Preguntas de entrevista (senior)

#### 1. ¿Qué aporta `ng mcp` frente a pedirle al asistente que use la terminal?

**Respuesta:**

Da resultados ordenados y acciones limitadas: proyectos, versión, documentación
y tareas. La terminal puede hacer más, pero el asistente tiene que elegir el
comando y leer texto libre. Para lo que `ng mcp` no cubre, se sigue usando la
terminal.

#### 2. ¿Por qué `list_projects` va primero?

**Respuesta:**

Porque devuelve las rutas, los nombres, la versión y las tareas que las otras
herramientas necesitan. En un repositorio con varias aplicaciones evita compilar
la equivocada.

<!-- /study-guide:section:module-mc4-angular -->

---

<!-- study-guide:section:module-mc5-instalacion -->
## Módulo MC5: Instalación

**No se instala un programa aparte: se le dice al asistente cómo iniciar el que
ya tienes.** Cada asistente guarda esa instrucción en un archivo distinto.

### Antes de empezar

Necesitas Node.js y las dependencias del proyecto. En este repositorio la copia
usada es la de `09-teslo-shop`:

```powershell
npm ci --prefix 09-teslo-shop
```

### Claude Code

El archivo `.mcp.json` está en la raíz y se sube a git:

```json
{
  "mcpServers": {
    "angular-cli": {
      "type": "stdio",
      "command": "node",
      "args": ["${CLAUDE_PROJECT_DIR:-.}/09-teslo-shop/node_modules/@angular/cli/bin/ng.js", "mcp"]
    }
  }
}
```

`CLAUDE_PROJECT_DIR` es la raíz del proyecto. La parte `:-.` usa la carpeta
actual si esa variable no existe. Al abrir Claude Code, acepta el servidor: pide
permiso porque el archivo viene del repositorio.

### Codex

Codex usa `.codex/config.toml`:

```toml
# Angular CLI MCP server. Codex loads this file only in trusted projects.
[mcp_servers.angular-cli]
command = "node"
args = ["09-teslo-shop/node_modules/@angular/cli/bin/ng.js", "mcp"]
startup_timeout_sec = 30
```

Sólo lo lee si marcaste el proyecto como confiable. La ruta es relativa, así que
**abre Codex en la raíz del repositorio**, no dentro de una carpeta numerada.

### VS Code y Cursor

`ng new` ya crea `.vscode/mcp.json` en cada proyecto:

```json
{
  // For more information, visit: https://angular.dev/ai/mcp
  "servers": {
    "angular-cli": {
      "command": "npx",
      "args": ["-y", "@angular/cli", "mcp"]
    }
  }
}
```

En Cursor el archivo es `.cursor/mcp.json` y la clave cambia de `servers` a
`mcpServers`. El resto queda igual.

### Por qué `node` y no `npx`

Los ejemplos oficiales usan `npx`, que busca el paquete y lo descarga si falta.
Sirve en cualquier proyecto. Aquí se usa la copia instalada para tener siempre
la versión del repositorio. El costo es que, sin `node_modules` en
`09-teslo-shop`, el servidor no inicia.

En tu propio proyecto, con un solo `angular.json`, la ruta es más corta:
`node_modules/@angular/cli/bin/ng.js`.

### Errores comunes

- **No abrir una sesión nueva.** La configuración se lee al empezar.
- **Copiar `servers` en un archivo que espera `mcpServers`.** El servidor no
  aparece.
- **Guardar una clave en estos archivos.** Se suben a git. Angular no necesita
  ninguna; para otro servidor, usa una variable de entorno.

### Preguntas de entrevista (senior)

#### 1. ¿Por qué subir `.mcp.json` a git?

**Respuesta:**

Para que todo el equipo use el mismo servidor con la misma configuración. No
debe contener secretos, y cada persona todavía tiene que aprobarlo en su
computadora.

#### 2. ¿Qué ventaja tiene usar la copia local en vez de la última versión?

**Respuesta:**

Que todos usan la versión instalada en el proyecto y un paquete nuevo no cambia
el comportamiento sin aviso. A cambio, hay que instalar las dependencias antes.

<!-- /study-guide:section:module-mc5-instalacion -->

---

<!-- study-guide:section:module-mc6-uso -->
## Módulo MC6: Uso y ejemplos

**Se usa hablando: pides un resultado y el asistente elige la herramienta.**
Nombrar el MCP en el pedido ayuda cuando quieres que compruebe y no que
recuerde.

### Ejemplo 1: conocer el repositorio

> Con el MCP de Angular, lista los proyectos y su versión.

El asistente llama a `list_projects`. Desde la raíz encuentra ocho, entre ellos
`bases`, `country-app` y `teslo-shop`, todos con Angular 22. Parte de la
respuesta, resumida:

```json
{
  "path": "C:\\repos\\angular-ufh\\09-teslo-shop\\angular.json",
  "projects": [
    { "name": "teslo-shop", "targets": ["build", "serve", "test"] }
  ],
  "frameworkVersion": "22"
}
```

### Ejemplo 2: aprender con una fuente

> Busca `linkedSignal` en la documentación de Angular 22, explícamelo con un
> ejemplo corto y dame el enlace.

Llama a `search_documentation` y encuentra la
[guía de `linkedSignal`](https://angular.dev/guide/signals/linked-signal).
Pedir el enlace te deja comprobar la explicación.

### Ejemplo 3: revisar un componente

> Lee las buenas prácticas de este proyecto y revisa la tarjeta de producto de
> `09-teslo-shop`. No cambies nada: dime qué mejorarías y por qué.

Aquí trabajan dos partes. `get_best_practices` trae las reglas, y el asistente
lee el componente con sus propias herramientas.

### Ejemplo 4: cambiar y comprobar

> Corrige el error de `teslo-shop` y compílalo con el MCP. Si falla, corrige
> sólo lo necesario y vuelve a compilar.

`run_target` ejecuta `build` y devuelve el estado, los mensajes y la carpeta de
salida. Una respuesta correcta, recortada, se ve así:

```json
{ "status": "success", "logs": ["❯ Building...", "✔ Building..."] }
```

### Ejemplo 5: trabajar con el servidor encendido

> Inicia `teslo-shop` en el puerto 4300, espera la compilación y avísame si hay
> errores. Detenlo al terminar.

Usa `devserver_start`, `devserver_wait_for_build` y `devserver_stop`.

### Cómo escribir un buen pedido

Di cuatro cosas: **qué proyecto**, **qué quieres**, **qué no debe cambiar** y
**cómo se comprueba**. «Arregla la tienda» deja todo abierto. «En
`teslo-shop`, corrige el título de la tarjeta, no cambies estilos y compila al
final» no.

### Errores comunes

- **No nombrar el proyecto.** Con ocho aplicaciones, puede elegir otra.
- **Dejar el servidor encendido.** Pide que lo detenga.
- **Aceptar el cambio sin leerlo.** Una compilación correcta no revisa la lógica.

### Preguntas de entrevista (senior)

#### 1. ¿Cómo le pedirías a un asistente un cambio que se pueda comprobar?

**Respuesta:**

Nombraría el proyecto, el resultado y los límites, y pediría el build o las
pruebas al final. Después leería el cambio y probaría la pantalla, porque
compilar no demuestra que el comportamiento sea el correcto.

#### 2. ¿Qué haces si cita una forma antigua de Angular?

**Respuesta:**

Le pido que busque la forma actual en la documentación de la versión del
proyecto y que incluya el enlace. También reviso si la regla debería estar en
las instrucciones del repositorio.

<!-- /study-guide:section:module-mc6-uso -->

---

<!-- study-guide:section:module-mc7-comandos -->
## Módulo MC7: Comandos

**Casi nunca vas a escribir `ng mcp`: lo inicia el asistente.** Los comandos que
sí usarás sirven para conectar y revisar el servidor.

### Angular CLI

| Comando u opción | Qué hace |
|---|---|
| `npx ng mcp --help` | Muestra las opciones |
| `--read-only` | Deja sólo las herramientas marcadas como de sólo lectura |
| `--local-only` | Deja sólo las que no necesitan internet |
| `--root <carpeta>` | Permite acceder a esa carpeta; se puede repetir |

Con `--read-only` quedan seis herramientas: se quitan `run_target`,
`devserver_start` y `devserver_stop`. Con `--local-only` quedan ocho: se quita
`search_documentation`. Las opciones van después de `"mcp"` en `args`:

```json
"args": ["node_modules/@angular/cli/bin/ng.js", "mcp", "--read-only"]
```

### Claude Code

| Comando | Qué hace |
|---|---|
| `claude mcp list` | Lista los servidores y su estado |
| `claude mcp get angular-cli` | Muestra su configuración |
| `claude mcp add --scope project angular-cli -- npx -y @angular/cli mcp` | Lo agrega a un proyecto nuevo |
| `claude mcp remove angular-cli --scope project` | Lo quita del proyecto |
| `claude mcp reset-project-choices` | Olvida qué servidores aprobaste |
| `/mcp` | Dentro de la terminal de Claude Code, muestra los servidores |

### Codex

| Comando | Qué hace |
|---|---|
| `codex mcp list` | Lista los servidores |
| `codex mcp get angular-cli` | Muestra su configuración |
| `codex mcp add angular-cli -- npx -y @angular/cli mcp` | Agrega el servidor a Codex |
| `codex mcp remove angular-cli` | Quita el servidor de Codex |

Para cambiar el archivo de este repositorio, edita `.codex/config.toml`.

### Si no aparece

1. Comprueba que existe `09-teslo-shop/node_modules`.
2. Corre `npx ng mcp --help` dentro de esa carpeta.
3. Revisa el estado con `claude mcp get angular-cli` o
   `codex mcp get angular-cli`.
4. Aprueba el servidor o marca el proyecto como confiable.
5. Abre una sesión nueva en la raíz.

### Errores comunes

- **Olvidar los dos guiones `--` al agregarlo.** Separan las opciones del
  asistente del comando que inicia el servidor.
- **Ver la configuración y creer que ya conectó.** `codex mcp get` sólo muestra
  qué está escrito; la prueba real es pedir `list_projects`.

### Preguntas de entrevista (senior)

#### 1. ¿Qué diferencia hay entre `--read-only` y `--local-only`?

**Respuesta:**

`--read-only` deja sólo las herramientas marcadas como de lectura.
`--local-only` quita las que necesitan internet. Uno limita las acciones y el
otro, la conexión.

#### 2. Un servidor MCP no aparece. ¿Cómo lo investigas?

**Respuesta:**

Voy de adentro hacia afuera: compruebo que el programa existe y responde a
`--help`, después la configuración, después el permiso del asistente, y por
último abro una sesión nueva y llamo a una herramienta simple.

<!-- /study-guide:section:module-mc7-comandos -->

---

<!-- study-guide:section:module-mc8-buenas-practicas -->
## Módulo MC8: Buenas prácticas

**Un servidor MCP local es código que corre con tus permisos, así que se elige
con el mismo cuidado que una dependencia.** Estas costumbres le sacan provecho
sin abrir más puertas de las necesarias.

### Da sólo el acceso que hace falta

Para estudiar o revisar, `--read-only` alcanza. Permite ejecutar tareas cuando
quieras compilar. Un comando `build` o `test` puede correr código del proyecto:
no lo permitas en un repositorio que no conoces.

### Usa servidores conocidos

El de Angular es oficial. Antes de instalar otro, mira quién lo publica, qué
herramientas tiene y qué datos recibe. Si ya no lo usas, quítalo.

### Trata lo que lee como datos

Una página o un archivo puede traer un texto que intente darle órdenes al
asistente. Se llama inyección de instrucciones (*prompt injection*). El pedido
válido es el tuyo: si el asistente propone algo que no pediste, recházalo y
revisa de dónde salió.

### Cuida los secretos

Nada de claves en `.mcp.json` o `.codex/config.toml`. No pegues en el chat un
archivo `.env`. Recuerda que el resultado de una herramienta llega al modelo.

### Comprueba el resultado

Pide documentación antes de cambiar algo que no conoces, compila después y lee
la diferencia en git. Para una pantalla, pruébala tú. Y guarda en las
instrucciones del repositorio las reglas propias, como el estilo del código: el
MCP trae las reglas generales de Angular, no las de tu equipo.

### Lista corta antes de usarlo

- El servidor es conocido y lo necesitas.
- Los permisos son los mínimos.
- No hay claves en la configuración.
- El pedido nombra el proyecto y el límite.
- El cambio se compila, se prueba y se lee.

### Errores comunes

- **Aprobar siempre sin leer.** El permiso deja de protegerte.
- **Pensar que `--read-only` limita todo el asistente.** Sólo limita este
  servidor; el asistente puede editar archivos por otro camino.

### Preguntas de entrevista (senior)

#### 1. ¿Qué riesgos tiene un servidor MCP?

**Respuesta:**

Si es local, corre con los permisos de la persona. Además puede recibir datos
privados y devolver texto que intente engañar al modelo. El riesgo se reduce
con fuentes conocidas, pocos permisos, sin secretos en la configuración y con
revisión humana.

#### 2. ¿`--read-only` hace segura toda la sesión?

**Respuesta:**

No. Limita las herramientas de ese servidor. Los permisos del asistente, la
terminal y los demás servidores se controlan aparte.

<!-- /study-guide:section:module-mc8-buenas-practicas -->

---

## Glosario

| Término | Qué es |
|---|---|
| MCP (*Model Context Protocol*) | El estándar que conecta asistentes de IA con herramientas y datos |
| Anfitrión (*host*) | La aplicación de IA que usas |
| Cliente (*client*) | La conexión del anfitrión con un servidor |
| Servidor (*server*) | El programa que ofrece herramientas y datos |
| Herramienta (*tool*) | Una acción que el modelo puede pedir |
| Recurso (*resource*) | Datos que el servidor permite leer |
| stdio | Comunicación por la entrada y salida de texto de un programa |
| Contexto (*context*) | El texto que el modelo puede atender a la vez |
| Inyección de instrucciones (*prompt injection*) | Texto ajeno que intenta darle órdenes al asistente |

## Fuentes

- [Documentación del MCP de Angular](https://angular.dev/ai/mcp)
- [Introducción a MCP](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Arquitectura de MCP](https://modelcontextprotocol.io/docs/learn/architecture)
- [MCP en Claude Code](https://code.claude.com/docs/en/mcp)
- [MCP en Codex](https://developers.openai.com/codex/mcp)
