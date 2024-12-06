# Estudiantes

### Todas las funciones se encuentran implementadas y probadas

### registerArrayStudents
* Entrada -  array de estudiantes de la forma [ {name: ..., nip: ..., pass: ... }, {...}, ... ]
* Salida
  * False si no se han insertado, true si se han insertado.

### getSubjectsByStudentId
* Entrada - student_id
* Salida
  * Array de asignaturas de la forma [ {name:..., subject_code:..., course_id:...},{...},...]

### matriculateStudent
* Entrada - (student_nip, subject_code)
* Salida
  * Objeto de tipo Enrollment con la asignatura matriculada. Ej: { student_id: x, subject_id: y }. Si la asignatura tenía eventos academicos previos a la matriculación, se copiarán en el calendario personalizado del alumno automáticamente.

### unenrollStudent
* Entrada - student_nip, subject_code
* Salida
  * Objeto de tipo Enrollment con la asignatura desmatriculada. Ej: { student_id: x, subject_id: y }. Se eliminarán de la tabla de eventos académicos personalizados, todos los eventos relacionados con la asignatura.

### matriculateStudentOnMultipleSubjects
* Entrada - student_nip, array de subject_code ej: ['20001', '20002']
* Salida
  * Tantos objetos de tipo Enrollment como asignaturas matriculadas. Ej: { student_id: x, subject_id: y }

### unenrollStudentFromMultipleSubject
* Entrada - student_nip, array de subject_code ej: ['20001', '20002']
* Salida
  * Tantos objetos de tipo Enrollment como asignaturas desmatriculadas. Ej: { student_id: x, subject_id: y }

### getStudentIdByNIP
* Entrada - nip
* Salida
  * Id del estudiante correspondiente.

### getStudentsBySubject
* Entrada - subject_id
* Salida
  * lista de Users de la forma [ {id: ..., name: ..., nip: ..., pass: ..., role: 'student', orgId: ...}, {...}, ... ]

### getSubjectsInfoByStudent
* Entrada - student_id
* Salida
  * lista de Subjects de la forma [ {id: ..., name: ..., subject_code: ..., course_id: ... }, {...} ... ]
