
# ✅ Implementada y probada
# 🔧 Implementada sin probar
# ❌ No implementada

# Organización

### register ✅
### login ✅

---

### getAllCourses ✅
* Entrada
* Salida
  * Devuelve todos los cursos que posee la organización

### createCourse ✅
* Entrada
* Salida
  * Crea el curso dado en la entrada

### eliminateCourse ✅
* Entrada
* Salida
  * Elimina el curso dado en la entrada

### editCourse ✅
* Entrada
* Salida
  * Edita el curso

---

### getAllStudents ✅
* Entrada
* Salida
  * Devuelve todos los alumnos que posee la organización

### createStudent ✅
* Entrada
* Salida
  * Crea el alumno dado en la entrada

### eliminateStudent ✅
* Entrada
* Salida
  * Elimina el alumno dado en la entrada

### editStudent ✅
* Entrada
* Salida
  * Edita el alumno
---
### getAllTeachers ✅
* Entrada
* Salida
  * Devuelve todos los profesores que posee la organización

### createTeacher ✅
* Entrada
* Salida
  * Crea el profesor dado en la entrada

### eliminateTeacher ✅
* Entrada
* Salida
  * Elimina el profesor dado en la entrada

### editTeacher ✅
* Entrada
* Salida
  * Edita el profesor

### getOrganizationIdByNIP ✅
* Entrada nipOrganización
* Salida
  * Da el id de la organización a la que pertenece el nip

### getUserIdByNIP ✅
* Entrada nipUsuario ^ idOrganización
* Salida
   * Da el id del usuario

### getOrganizationByNIP ✅
* Entrada nipOrganización
* Salida
  * Da el json de la organizacion

### getAllOrganizations ✅
* Entrada
* Salida
  * Devuelve los JSON de cada organizacion registrada

---

# Curso

### register ✅

### login ✅

---

### registerArrayCourses ✅
* Entrada - Array de cursos de forma: [ {name: ..., nip: ..., pass: ... }, {...}, ... ] + id de la organización (logeada)
* Salida
  * True si cursos insertados correctamente, false caso contrario.


### getAllSubjects ✅
* Entrada - courseId
* Salida
  * Devuelve todas los asignaturas que posee el curso

### createSubject 🔧
* Entrada - subjectName, subjectCode, courseId
* Salida
  * Crea la asignatura dada en la entrada

### eliminateSubject 🔧
* Entrada - subjectId
* Salida
  * Elimina la asignatura dada en la entrada

### editSubject 🔧
* Entrada - subjectId
* Salida
  * Edita la asignatura

### getCourseIdByNIP ✅
* Entrada - nip
* Salida
  * Devuelve un objeto Curso

### getSubjectIdByCode✅
* Entrada - subject_code
* Salida
  * Devuelve un Integer con el id de la Asignatura de codigo dado.

---

# Estudiantes

### registerArrayStudents ✅
* Entrada -  array de estudiantes de la forma [ {name: ..., nip: ..., pass: ... }, {...}, ... ]
* Salida
  * False si no se han insertado, true si se han insertado.

---

# Profesores

### registerArrayTeachers ✅
* Entrada - Array de profesiores de forma: [ {name: ..., nip: ..., pass: ... }, {...}, ... ] + id de la organización (logeada)
* Salida
  * True si profesores insertados correctamente, false caso contrario.

---

# Usuarios

### registerUser ✅
* Entrada - name, nip, pass, role, organization_id
* Salida
  *  Devuelve tanto 'data' como 'error' para una respuesta consistente.
     Para las respuestas de tipo: data = null, error = Error. El registro no se ha realizado correctamente.
     Para las respuestas de tipo: data = {name, nip, pass, role, organization_id}, error = null. El registro se ha realizado correctamente