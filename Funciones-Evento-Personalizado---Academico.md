# Evento Personalizado + Academico

---

### createCustomAcademicEvent
* Entrada - userId, eventId
* Salida
  * Objecto de tipo CustomAcademicEvent. Ej: [ { user_id: 43, event_id: 34, visible: true } ]

### editCustomAcademicEventVisibility
* Entrada - userId, eventId, visible. Siendo visible un booleano (por default a TRUE)
* Salida
  * Objecto de tipo CustomAcademicEvent editado. Ej: [ { user_id: 43, event_id: 34, visible: false } ]

### getFullVisibleAcademicEventsForUser
* Entrada - userId
* Salida
  * Lista de objetos de tipo AcademicEvent cuya relacion con CustomAcademicEvent esta visible para el usuario de id dado

### deleteCustomAcademicEvent
* Entrada - userId, eventId
* Salida
  * No devuelve nada. Solo elimina la fila de la BBDD.

### getVisibleAcademicEventsForUser
* Entrada - userId
* Salida
  * Lista de ids de los eventos del usuario dado y que están visibles. Ej: [ {event_id: 250}, {event_id: 251} ]

### getFullNonVisibleAcademicEventsForUser
* Entrada - userId
* Salida
  * Lista de objetos de tipo AcademicEvent cuya relación con CustomAcademicEvent no esté visible para el usuario de id dado.

### getNonVisibleAcademicEventsForUser
* Entrada - userId
* Salida
  * Lista de ids de los eventos del usuario dado y que están visibles. Ej: [ {event_id: 248}, {event_id: 249} ]

### getFullVisibleAcademicEventsForUserByType
* Entrada - userId, type. Type es un tipo de academicEvent recogido en un enumerado con las siguientes posibilidades: Clase Magistral, Practicas, Problemas, Entrega, Examen.
* Salida
  * Lista de objetos de tipo AcademicEvent cuya relación con CustomAcademicEvent esté visible para el usuario de id dado y cuyo tipo de evento coincida con el dado por parámetros.

### getFullNonVisibleAcademicEventsForUserByType
* Entrada - userId, type. Type es un tipo de academicEvent recogido en un enumerado con las siguientes posibilidades: Clase Magistral, Practicas, Problemas, Entrega, Examen.
* Salida
  * Lista de objetos de tipo AcademicEvent cuya relación con CustomAcademicEvent no esté visible para el usuario de id dado y cuyo tipo de evento coincida con el dado por parámetros.