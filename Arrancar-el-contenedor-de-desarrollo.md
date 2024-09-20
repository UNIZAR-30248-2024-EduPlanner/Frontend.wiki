Para arrancar el contenedor de desarrollo es necesario disponer de:
- Visual Studio Code
- Docker
- Extensión de Visual Studio Code *Dev Containers*

Para entrar en el contendor, abriremos nuestro repositorio en Visual Studio Code. 

Clicaremos en el botón azul visible en la parte inferior izquierda de VSCode:
![imagen](https://github.com/user-attachments/assets/1087e3ed-aa72-4c00-bdac-8088be086c61)

Ahora, en el panel desplegado, pinchamos en *Reopen in Container*:
![imagen](https://github.com/user-attachments/assets/aa2bb87d-dad5-41af-a2c1-98b8fd2a5551)

El contenedor ahora arrancará. 

**ATENCIÓN**: la primera vez que se arranca puede tardar algunos minutos en terminar de configurarse.

Una vez dentro del contendor, deberíamos ser capaces de abriendo una terminal, ejecutar 

```bash
$ npm install
$ npm run dev
``` 

y que nuestro proyecto se ejecute en nuestro navegador correctamente.