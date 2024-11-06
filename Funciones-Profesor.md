# ✅ Implementada y probada
# 🔧 Implementada sin probar
# ❌ No implementada

# Profesores

### registerArrayTeachers ✅
* Entrada - Array de profesiores de forma: [ {name: ..., nip: ..., pass: ... }, {...}, ... ] + id de la organización (logeada)
* Salida
  * True si profesores insertados correctamente, false caso contrario.

### getSubjectsByTeacherId 🔧
* Entrada - id de un teacher
* Salida
  * Array de asignaturas de la forma [ {name:..., subject_code:..., course_id:...},{...},...]

### assignTeacher ✅
* Entrada - teacher_nip, subject_name
* Salida
  * No hay salida por pantalla, simplemente se ve reflejada la accion en la tabla teachings y los correspondientes cambios.

### assingArraySubjectsToTeacher ✅
* Entrada - teacher_nip , array de subject_name ej: ['Matematicas 1', 'Matematicas 2']
* Salida
  * No hay salida por pantalla, simplemente se ve reflejada la accion en la tabla enrollments y los correspondientes cambios.

### getTeacherByNIP ✅
* Entrada - nip
* Salida
  * Id del profesor correspondiente.
