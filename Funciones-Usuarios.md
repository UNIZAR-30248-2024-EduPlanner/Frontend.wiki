# ✅ Implementada y probada
# 🔧 Implementada sin probar
# ❌ No implementada

# Usuarios

### registerUser ✅
* Entrada - name, nip, pass, role, organization_id
* Salida
  *  Devuelve tanto 'data' como 'error' para una respuesta consistente.
     Para las respuestas de tipo: data = null, error = Error. El registro no se ha realizado correctamente.
     Para las respuestas de tipo: data = {name, nip, pass, role, organization_id}, error = null. El registro se ha realizado correctamente