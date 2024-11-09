# ✅ Implementada y probada
# 🔧 Implementada sin probar
# ❌ No implementada

# Estudiantes

### registerArrayStudents ✅
* Entrada -  array de estudiantes de la forma [ {name: ..., nip: ..., pass: ... }, {...}, ... ]
* Salida
  * False si no se han insertado, true si se han insertado.

### getSubjectsByStudentId ✅
* Entrada - id de un student
* Salida
  * Array de asignaturas de la forma [ {name:..., subject_code:..., course_id:...},{...},...]

### matriculateStudent ✅
* Entrada - student_nip, subject_code
* Salida
  * Objeto de tipo Enrollment con la asignatura matriculada. Ej: { student_id: x, subject_id: y }

### unenrollStudent ✅
* Entrada - student_nip, subject_code
* Salida
  * Objeto de tipo Enrollment con la asignatura desmatriculada. Ej: { student_id: x, subject_id: y }

### matriculateStudentOnMultipleSubjects ✅
* Entrada - student_nip, array de subject_code ej: ['20001', '20002']
* Salida
  * Tantos objetos de tipo Enrollment como asignaturas matriculadas. Ej: { student_id: x, subject_id: y }

### unenrollStudentFromMultipleSubject ✅
* Entrada - student_nip, array de subject_code ej: ['20001', '20002']
* Salida
  * Tantos objetos de tipo Enrollment como asignaturas desmatriculadas. Ej: { student_id: x, subject_id: y }

### getStudentIdByNIP ✅
* Entrada - nip
* Salida
  * Id del estudiante correspondiente.
