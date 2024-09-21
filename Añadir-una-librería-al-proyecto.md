## Problema
Si queremos añadir una librería a nuestro proyecto deberemos ejecutar algo con el siguiente formato:
```bash
$ npm install <libreria>
```
o
```bash
$ npm i <libreria>
```

Si ejecutamos esto, en nuestra carpeta *node_modules* se incluirán las librerías necesarias.

Ahora bien, existe un problema: los *node_modules* no son subidos a GitHub (están en el .gitignore), es decir, cada persona posee su propio *node_modules*. Si importamos una librería, subimos nuestros cambios al código, un compañero se trae esos cambios e intenta ejecutar la aplicación, no le funcionará. Tendrá que ejecutar el comando de importación de la librería.

---
## Procedimiento
El procedimiento para evitar estos conflictos será el siguiente:

0. En la carpeta raíz del repositorio existe un fichero llamado *install.sh*.

1. En dicho fichero, se incluirá el comando del tipo `npm i <lib>` o `npm install <lib>`.

2. Se subirán los cambios a GitHub.

3. Al traer cambios de otros compañeros, si al ejecutar la aplicación se muestra un error de librerías, ejecutar el script *install.sh*.