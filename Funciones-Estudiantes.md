# ✅ Implementada y probada
# 🔧 Implementada sin probar
# ❌ No implementada

# Estudiantes

### registerArrayStudents ✅
* Entrada -  array de estudiantes de la forma [ {name: ..., nip: ..., pass: ... }, {...}, ... ]
* Salida
  * False si no se han insertado, true si se han insertado.

### getSubjectsByStudentId 🔧
* Entrada - id de un student
* Salida
  * Array de asignaturas de la forma [ {name:..., subject_code:..., course_id:...},{...},...]

### matriculateStudent ✅
* Entrada - student_nip, subject_name
* Salida
  * No hay salida por pantalla, simplemente se ve reflejada la accion en la tabla enrollments y los correspondientes cambios.

### matriculateStudentOnMultipleSubjects ✅
* Entrada - student_nip, array de subject_name ej: ['Matematicas 1', 'Matematicas 2']
* Salida
  * No hay salida por pantalla, simplemente se ve reflejada la accion en la tabla enrollments y los correspondientes cambios.

### getStudentIdByNIP
* Entrada - nip
* Salida
  * Id del estudiante correspondiente.
