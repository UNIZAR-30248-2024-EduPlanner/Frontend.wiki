# Vacaciones

## Todas las funciones están testeadas e implementadas

---

### createHoliday
* Entrada - name, date, description, recurrent, organizationId
* Salida
  * Devuelve un tipo Holiday con la vacación creada. Ej: {
    id: 35,
    name: 'Día de la Independencia',
    date: '2024-09-16',
    description: 'Celebración nacional',
    recurrent: false,
    organization_id: 1
  }

### editHoliday
* Entrada - holidayId, updates. Siendo updates una lista de los objetos a editar. Ej: [ name: 'Día de la independencia modificado']
* Salida
  * Devuelve un tipo Holiday con la vacación editada.

### deleteHoliday
* Entrada - holidayId
* Salida
  * Devuelve un tipo Holiday con la vacación eliminada.

### deleteHolidayByDate
* Entrada - date. Ej: '2024-01-01'
* Salida
  * Devuelve un tipo Holiday con la vacación eliminada.

### getAllHolidaysByOrganization
* Entrada - organizationId
* Salida
  * Devuelve un array de objetos de tipo Holiday con las vacaciones registradas por la organización con id dado.