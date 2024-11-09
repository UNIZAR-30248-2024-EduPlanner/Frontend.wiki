# Usuarios

### Todas las funciones se encuentran implementadas y probadas

### registerUser
* Entrada - (name, nip, pass, role, organization_id)
* Salida
  *  Devuelve tanto 'data' como 'error' para una respuesta consistente.
     Para las respuestas de tipo: data = null, error = Error. El registro no se ha realizado correctamente.
     Para las respuestas de tipo: data = {name, nip, pass, role, organization_id}, error = null. El registro se ha realizado correctamente

### loginUser
* Entrada - (nip, pass, role, organization_id)
* Salida
  *  Devuelve true si el login se ha efectuado correctamente, en caso contrario devuelve en el objeto [error] la causa del incorrecto funcionamiento.

### getUserIdByNip
* Entrada - (nip, organization_id)
* Salida
  *  Devuelve el id del usuario asociado al nip introducido en el objeto [data], en caso de error, se devuelve la traza en el objeto [error].

### getUserInfoByNIP
* Entrada - (nip, organization_id)
* Salida
  *  Devuelve en el objeto [data] la información relativa a un usuario en caso de éxito, en caso contrario devuelve la traza en el objeto [error].

### getUserInfoByNIP
* Entrada - (id)
* Salida
  *  Devuelve en el objeto [data] la información relativa a un usuario en caso de éxito, en caso contrario devuelve la traza en el objeto [error].