# ✅ Implementada y probada
# 🔧 Implementada sin probar
# ❌ No implementada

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

### createSubject ✅
* Entrada - subjectName, subjectCode, courseId
* Salida
  * Crea la asignatura dada en la entrada

### eliminateSubject ✅
* Entrada - subjectId
* Salida
  * Elimina la asignatura dada en la entrada

### editSubject ✅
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
