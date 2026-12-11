# Reglas de Firebase (Cajeros): usuarios compartidos de Control VP

Bloque agregado a las reglas de Firestore del proyecto de Cajeros, debajo de `tablero_cvp`.
Usa la función `esControlVP()` que ya estaba (dispositivo conectado con "Invitar a Control VP").

```
    // NUEVO: usuarios y claves de Control VP (un doc por usuario; la clave va como huella, nunca la clave).
    // Los leen y escriben solo los dispositivos de Control VP y el admin.
    match /usuarios_cvp/{id} {
      allow read, delete: if esAdmin() || esControlVP();
      allow create, update: if (esAdmin() || esControlVP())
        && request.resource.data.keys().hasOnly(['datos', 'por'])
        && request.resource.data.datos is string
        && request.resource.data.datos.size() <= 2000;
    }
```
