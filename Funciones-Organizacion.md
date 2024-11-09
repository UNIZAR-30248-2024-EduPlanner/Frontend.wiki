# Organización

### Todas las funciones se encuentran implementadas y probadas

### registerOrganization
* Entrada - (name, nip, pass)
* Salida
  * Registra una nueva organización, si no ha habido ningún problema devuelve un array vacío en [data], en caso contrario el objeto error es distinto de null y contiene el error ocurrido.

### loginOrganization - (id, nip, pass)
* Entrada - (id, nip, pass)
* Salida
  * Loguea una organización existente, si no ha habido ningún problema devuelve un array vacío en [data], en caso contrario el objeto error es distinto de null y contiene el error ocurrido.

---

### getAllCourses
* Entrada - organizationId 
* Salida
  * Devuelve data como un array de cursos de tipo [ {Curso}, ...] si no ha habido ningun problema, y un array vacio [] si, por el contrario, ha habido algun problema; y el error, que será null si no ha habido ningun problema, o un objeto Error si, por el contrario, lo ha habido.

### createCourse
* Entrada - name, nip, pass, organizationId
* Salida
  * Devuelve, si no ha habido ningun problema, data como un tipo Curso, y error como null; si ha habido algun error, devuelve data como null y error como un tipo Error.

### eliminateCourse
* Entrada - courseId
* Salida
  * Elimina el curso de Id dado en la entrada. Devuelve un tipo Error si no se ha eliminado correctamente.

### editCourse
* Entrada - courseId, objeto con los datos a modificar, ej: { name:..., organizationId:... } 
* Salida
  * Edita el curso de Id dado en la entrada. Devuelve un tipo Error si no se ha eliminado correctamente.

---

### getAllStudents
* Entrada - organizationId
* Salida
  * Devuelve un array de tipo Alumno [ {Alumno}, ... ]

### createStudent
* Entrada - (name, nip, pass, organizationId)
* Salida
  * Crea el alumno dado en la entrada

### eliminateStudent
* Entrada - studentId
* Salida
  * Elimina el alumno dado en la entrada

### editStudent
* Entrada - studentId, objeto con los datos a modificar, ej: { name:..., organizationId:... } 
* Salida
  * Edita el alumno
---
### getAllTeachers
* Entrada - organizationId
* Salida
  * Devuelve un array de tipo Profesor [ {Profesor}, ... ]

### createTeacher
* Entrada - (name, nip, pass, organizationId)
* Salida
  * Crea el profesor dado en la entrada

### eliminateTeacher
* Entrada - teacherId
* Salida
  * Elimina el profesor dado en la entrada

### editTeacher
* Entrada - teacherId, objeto con los datos a modificar, ej: { name:..., organizationId:... } 
* Salida
  * Edita el profesor

---

### getOrganizationIdByName
* Entrada - name
* Salida
  * Da el id de la organización a la que pertenece el nombre

### getUserIdByNIP
* Entrada - (nipUsuario, idOrganización)
* Salida
   * Da el id del usuario

### getUserInfoByNIP
* Entrada - (name, organizationId)
* Salida
  * Devuelve, si el usuario existe, toda la información relativa a él

### getAllOrganizations
* Entrada
* Salida
  * Devuelve los JSON de cada organizacion registrada

### getOrganizationById
* Entrada
* Salida
  * Devuelve la información de una organización registrada dado su id