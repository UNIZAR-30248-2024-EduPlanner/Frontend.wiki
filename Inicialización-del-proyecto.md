Aquí se detallan los pasos seguidos para inicializar el proyecto Frontend:

**0. Requerimientos:**
- Visual Studio Code
- npm
- Docker
- Extensión de VSCode *Dev Containers*


**1. Clonación** de este repositorio

**2. Ejecución** de los siguientes comandos para iniciar el proyecto en React

```bash
$ npm create vite

? Proyect name: frontend
? Select a framework: › - Use arrow-keys. Return to submit.
    Vanilla
    Vue
❯   React
    Preact
    Lit
    Svelte
    Solid
    Qwik
    Others
? Select a variant: › - Use arrow-keys. Return to submit.
    TypeScript
    TypeScript + SWC
    JavaScript
❯   JavaScript + SWC
    Remix ↗
```

```bash
$ cd frontend
$ npm install
$ npm run dev
```

Ahora observamos que el proyecto corre localmente correctamente.


**3. Creación del contenedor** *Dev Container*. Para ello, creamos la carpeta *.devcontainer* en el repositorio. Dentro de esta carpeta se crea el siguiente fichero llamado *devcontainer.json*, que tiene instalado npm, con el siguiente contenido:

```js
// For format details, see https://aka.ms/devcontainer.json. For config options, see the
// README at: https://github.com/devcontainers/templates/tree/main/src/javascript-node
{
	"name": "Node.js",
	// Or use a Dockerfile or Docker Compose file. More info: https://containers.dev/guide/dockerfile
	"image": "mcr.microsoft.com/devcontainers/javascript-node:1-20-bullseye",

	// Features to add to the dev container. More info: https://containers.dev/features.
	// "features": {},

	// Use 'forwardPorts' to make a list of ports inside the container available locally.
	// "forwardPorts": [5173]

	// Use 'postCreateCommand' to run commands after the container is created.
	// "postCreateCommand": "yarn install",

	// Configure tool-specific properties.
	// "customizations": {},

	// Uncomment to connect as root instead. More info: https://aka.ms/dev-containers-non-root.
	// "remoteUser": "root"
}
```

**4.** Ahora si probasemos a ejecutar `npm run dev` veríamos que no es posible visualizar la aplicación en nuestro navegador. Esto se debe a un problema de visibilidad del puerto en el que se lanza. Para poder solucionarlo debemos modificar el fichero *package.json*.

Se necesita cambiar:
```js
"scripts": {
   "dev": "vite",
}
```

Por:
```js
"scripts": {
   "dev": "vite --host",
}
```

Con esto ahora se prueba a ejecutar `npm run dev` y se ve que el problema queda solucionado.