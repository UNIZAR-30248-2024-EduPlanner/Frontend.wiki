# ✅ Implementada y probada
# 🔧 Implementada sin probar
# ❌ No implementada

# Evento Personalizado + Academico

---

### createCustomAcademicEvent ✅
* Entrada - userId, eventId
* Salida
  * Objecto de tipo CustomAcademicEvent. Ej: [ { user_id: 43, event_id: 34, visible: true } ]

### editCustomAcademicEventVisibility ✅
* Entrada - userId, eventId, visible. Siendo visible un booleano (por default a TRUE)
* Salida
  * Objecto de tipo CustomAcademicEvent editado. Ej: [ { user_id: 43, event_id: 34, visible: false } ]

### getFullVisibleAcademicEventsForUser 🔧
* Entrada - userId
* Salida
  * Lista de objetos de tipo AcademicEvent cuya relacion con CustomAcademicEvent esta visible para el usuario de id dado

### getVisibleAcademicEventsForUser 🔧
* Entrada - userId
* Salida
  * Lista de objetos de tipo CustomAcademicEvent visibles para el usuario de id dado

###deleteCustomAcademicEvent ✅
* Entrada - userId, eventId
* Salida
  * No devuelve nada. Solo elimina la fila de la BBDD.