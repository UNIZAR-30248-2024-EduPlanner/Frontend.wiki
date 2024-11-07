# ✅ Implementada y probada
# 🔧 Implementada sin probar
# ❌ No implementada

# Evento

---

### getAllEventsForUser ✅
* Entrada - userId
* Salida
  * Lista con los eventos del usuario con id dado de la forma [ Evento1, Evento2 ]. Pudiendo ser estos tanto académicos como personalizados como la mezcla de ambos. Ambos eventos tienen los mismos campos. Los campos que no tiene un evento academico, aparencen como null y viceversa. Ej: 
Eventos para el usuario 43: [
  {
    name: 'Evento Académico 1',
    description: 'Descripción 1',
    group_name: 'Grupo A',
    start_time: '10:00:00',
    end_time: '12:00:00',
    user_id: null,
    id: 33,
    type: 'Académico',
    place: 'Clase 1',
    end_date: '2021-12-01',
    subject_id: 12,
    periodicity: 1,
    starting_date: '2021-12-01'
  },
  {
    name: 'Evento 1',
    starting_date: null,
    end_date: null,
    group_name: 'Grupo A',
    periodicity: null,
    description: 'Descripción 1',
    start_time: '10:00:00',
    end_time: '12:00:00',
    subject_id: null,
    id: 20,
    date: '2021-12-02',
    user_id: 43
  }
]