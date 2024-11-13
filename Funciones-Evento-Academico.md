# Evento Academico

### Todas las funciones se encuentran implementadas y probadas

---

### createAcademicEventAndPublish
* Entrada - Elementos de un academicEvent de la forma: name, startingDate, endDate, groupName, periodicity, description, type, place, startTime, endTime, subjectId
* Salida 
  * Devuelve el evento creado, añade en la bbdd el evento a la tabla academic_event, además de su referencia a la tabla custom_academic_event

### createAcademicEvent
* Entrada - Elementos de un academicEvent de la forma: name, startingDate, endDate, groupName, periodicity, description, type, place, startTime, endTime, subjectId
* Salida
  * Devuelve el evento creado, añade en la bbdd el evento a la tabla academic_event

### editAcademicEvent
* Entrada - id del evento a editar + campos a editar. Ej: id:1, {name: Editado}
* Salida
  * Devuelve el evento editado, edita en la bbdd el evento de id dado

### deleteAcademicEvent
* Entrada - id del evento a eliminar.
* Salida
  * No devuelve nada, eliminar el evento de id dado de la bbdd

### getAcademicEventsBySubject
* Entrada - id de la asignatura a consultar
* Salida - 
  * Devuelve una lista con los eventos de dicha asignatura. Ej: 
      [{ id: 28,
      name: 'Evento Académico 2',
      starting_date: '2021-12-01',
      end_date: '2021-12-01',
      group_name: 'Grupo A',
      periodicity: 1,
      description: 'Descripción 2',
      start_time: '10:00:00',
      end_time: '12:00:00',
      subject_id: 12,
      type: 'Académico',
      place: 'Clase A'}]

### getAcademicEventsByType
* Entrada - Un string con el tipo de evento. Los tipos de evento se guardan en un Enum y pueden ser (Clase Magistral, Problemas, Practicas, Entrega, Examen)
* Salida
  * Devuelve una lista de objetos de tipo academicEvent con los eventos que sean del tipo introducido.