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
* Entrada - subjectName, subjectCode, courseId, color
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
  * Devuelve un objeto de tipo Subject{id:..., name:..., subject_code:...,course_id:..., color:...}

### assignSubjectToStudent
* Entrada - nip, subjectCode, organization_id
* Salida
  * Devuelve un objeto de tipo Enrollment { student_id: 2346, subject_id: 778 } 

### assignSubjectToTeacher
* Entrada - nip, subjectCode, organization_id
* Salida
  * Devuelve un objeto de tipo Teaching { teacher_id: 2346, subject_id: 778 } 

### assignSubjectToStudents
* Entrada - nips, subjectCode, organization_id
* Salida
  * Devuelve una lista de objetos de tipo Enrollment [{ student_id: 2346, subject_id: 778 }}

### assignSubjectToTeachers
* Entrada - nips, subjectCode, organization_id
* Salida
  * Devuelve una lista de objetos de tipo Teachings [ { teacher_id: 2346, subject_id: 778 } ]
