# Curso

### Todas las funciones se encuentran implementadas y probadas

### registerCourse
* Entrada - (name, nip, pass, organization_id)
* Salida
  * Devuelve un array vacío si el registro se completó correctamente, en caso contrario se muestra el error en el objeto [Error].

### loginCourse
* Entrada - (nip, pass)
* Salida
  * Devuelve true si el login se completó correctamente, en caso contrario se muestra el error en el objeto [Error].

---

### registerArrayCourses
* Entrada - Array de cursos de forma: [ {name: ..., nip: ..., pass: ... }, {...}, ... ] + id de la organización (logeada)
* Salida
  * True si cursos insertados correctamente, false caso contrario.

### getAllSubjects
* Entrada - courseId
* Salida
  * Devuelve todas los asignaturas que posee el curso

### createSubject
* Entrada - subjectName, subjectCode, courseId
* Salida
  * Crea la asignatura dada en la entrada

### eliminateSubject
* Entrada - subjectId
* Salida
  * Elimina la asignatura dada en la entrada

### editSubject
* Entrada - subjectId
* Salida
  * Edita la asignatura

### getCourseIdByNIP
* Entrada - nip
* Salida
  * Devuelve un objeto Curso

### getSubjectIdByCode
* Entrada - subject_code
* Salida
  * Devuelve un Integer con el id de la Asignatura de codigo dado.

### getSubjectById
* Entrada - subjectId
* Salida
  * Devuelve un objeto de tipo Subject{id:..., name:..., subject_code:...,course_id:...}
