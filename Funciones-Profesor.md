# Profesores

### Todas las funciones se encuentran implementadas y probadas

### registerArrayTeachers
* Entrada - Array de profesiores de forma: [ {name: ..., nip: ..., pass: ... }, {...}, ... ] + id de la organización (logeada)
* Salida
  * True si profesores insertados correctamente, false caso contrario.

### getSubjectsByTeacherId
* Entrada - id de un teacher
* Salida
  * Array de asignaturas de la forma [ {id:...,name:..., subject_code:..., course_id:...},{...},...]

### assignSubjectToTeacher
* Entrada - teacher_nip, subject_name
* Salida
  * Objeto de tipo Teachings con la asignatura asignada al profesor. Ej: { teacher_id: x, subject_id: y } Si se crean eventos académicos antes de que el usuario profesor se relacione con la asignatura, se cargará en su tabla personalizada los eventos relativos a esa asignatura.

### unassignSubjectFromTeacher
* Entrada - teacher_nip, subject_name
* Salida
  * Objeto de tipo Teachings con la asignatura desasignada al profesor. Ej: { teacher_id: x, subject_id: y } Se eliminarán de la tabla de eventos personalizados todo lo relacionado con la asigantura {subject_name}

### assingArraySubjectsToTeacher
* Entrada - teacher_nip , array de subject_code ej: [85427, 75814]
* Salida
  * Tantos objetos de tipo Teachings como asignaturas asignadas al profesor. Ej: { teacher_id: x, subject_id: y }

### unassingArraySubjectsToTeacher
* Entrada - teacher_nip , array de subject_code ej: [85427, 75814]
* Salida
  * Tantos objetos de tipo Teachings como asignaturas desasignadas al profesor. Ej: { teacher_id: x, subject_id: y }

### getTeacherByNIP
* Entrada - nip
* Salida
  * Id del profesor correspondiente.

### getTeacherById
* Entrada - id
* Salida
  * Objeto de tipo User. Ej: {id:..., name:..., pass:..., role: teacher, organization_id:... }

### getTeachersBySubjectCode
* Entrada - subject_code
* Salida
  * Lista de objetos de tipo User. Ej: [ {id:..., name:..., pass:..., role: teacher, organization_id:... }, {...}, ...]

### letTeacherAssociateStudentToSubject
* Entrada - teacherNip, studentNip, subject_code
* Salida
  * Objeto de tipo Enrollment {student_id:..., subject_id:...}

### letTeacherAssociateArrayStudentsToSubject
* Entrada - teacherNip, studentsNip: Ej [111111, 222222], subject_code
* Salida
  * Objetos de tipo Enrollment [{student_id:..., subject_id:...}, {...}, ...}

### letTeacherUnAssociateStudentFromSubject
* Entrada - teacherNip, studentNip, subject_code
* Salida
   * Objeto de tipo Enrollment {student_id:..., subject_id:...}

### getStudentsAssignedToSubject
* Entrada - teacherNip, subject_code
* Salida
  * Lista de ids de los estudiantes matriculados en esa asignatura: [ {id:...} {...} ... ]