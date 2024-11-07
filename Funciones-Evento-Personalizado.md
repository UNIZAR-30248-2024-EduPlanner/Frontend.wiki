# ✅ Implementada y probada
# 🔧 Implementada sin probar
# ❌ No implementada

# Evento Personalizado

---

### createCustomEvent ✅
* Entrada - name, description, groupName, date, startTime, endTime, userId
* Salida
  * El evento creado. Ej: [
  {
    id: 21,
    name: 'Evento Test',
    description: 'Descripción del evento',
    group_name: 'Grupo Test',
    date: '2021-12-02',
    start_time: '10:00:00',
    end_time: '12:00:00',
    user_id: 43
  }
]

### editCustomEvent ✅
* Entrada - eventId, updates. updates de la forma: { name: 'Evento Test Editado', description: 'Descripción editada' }
* Salida
  * El evento editado.

### deleteCustomEvent ✅
* Entrada - eventId
* Salida
  * No devuelve nada por consola. Solo elimina el evento de la BBDD.

### getCustomEventsByUser ✅
* Entrada - userId
* Salida
  * Devuelve una lista de eventos de userId dado. Ej: [
  {
    id: 28,
    name: 'Evento 1',
    description: 'Descripción 1',
    group_name: 'Grupo A',
    date: '2021-12-02',
    start_time: '10:00:00',
    end_time: '12:00:00',
    user_id: 43
  },
  {
    id: 29,
    name: 'Evento 2',
    description: 'Descripción 2',
    group_name: 'Grupo B',
    date: '2021-12-02',
    start_time: '10:00:00',
    end_time: '12:00:00',
    user_id: 43
  }
]

### getCustomEventById ✅
* Entrada - eventID
* Salida
  * Objecto de tipo Evento de id dado.
