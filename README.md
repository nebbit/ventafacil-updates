# VentaFácil — Canal de actualizaciones

Este repositorio publica el archivo `version.json`, que VentaFácil consulta al
arrancar para avisar si hay una versión nueva.

## Cómo publicar una actualización

Editá `version.json`:

```json
{
  "version": "4.0.3",
  "notas": "• Novedad 1\n• Novedad 2",
  "url": "https://.../instalador-4.0.3.exe",
  "obligatoria": false
}
```

- **version**: número de la última versión disponible (debe ser mayor que la instalada).
- **notas**: texto que verá el usuario en el aviso (usá `\n` para saltos de línea).
- **url**: dirección de descarga del instalador (puede ser un Release de GitHub o tu propio hosting).
- **obligatoria**: por ahora el aviso es siempre opcional; el campo queda para el futuro.
