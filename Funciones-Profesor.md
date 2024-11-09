# ✅ Implementada y probada
# 🔧 Implementada sin probar
# ❌ No implementada

# Profesores

### registerArrayTeachers ✅
* Entrada - Array de profesiores de forma: [ {name: ..., nip: ..., pass: ... }, {...}, ... ] + id de la organización (logeada)
* Salida
  * True si profesores insertados correctamente, false caso contrario.

### getSubjectsByTeacherId ✅
* Entrada - id de un teacher
* Salida
  * Array de asignaturas de la forma [ {name:..., subject_code:..., course_id:...},{...},...]

### assignTeacher ✅
* Entrada - teacher_nip, subject_name
* Salida
  * Objeto de tipo Teachings con la asignatura asignada al profesor. Ej: { teacher_id: x, subject_id: y }

### unassignaTeacher ✅
* Entrada - teacher_nip, subject_name
* Salida
  * Objeto de tipo Teachings con la asignatura desasignada al profesor. Ej: { teacher_id: x, subject_id: y }

### assingArraySubjectsToTeacher ✅
* Entrada - teacher_nip , array de subject_code ej: [85427, 75814]
* Salida
  * Tantos objetos de tipo Teachings como asignaturas asignadas al profesor. Ej: { teacher_id: x, subject_id: y }

### unassingArraySubjectsToTeacher ✅
* Entrada - teacher_nip , array de subject_code ej: [85427, 75814]
* Salida
  * Tantos objetos de tipo Teachings como asignaturas desasignadas al profesor. Ej: { teacher_id: x, subject_id: y }

### getTeacherByNIP ✅
* Entrada - nip
* Salida
  * Id del profesor correspondiente.
