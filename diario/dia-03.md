# Día 3: Fallos en las rutas web

- GET /admin/panel: sin autenticación, devuelve la lista completa de usuarios con contraseñas en texto plano (Broken Access Control + almacenamiento inseguro de contraseñas).
- GET /config: sin autenticación, expone DATABASE_URL, DB_PASSWORD y SECRET_KEY de Flask (Exposición de información sensible; con el SECRET_KEY se podrían falsificar sesiones).
- GET /saludo?nombre=: refleja el parámetro sin escapar en el HTML (XSS reflejado).
- Pendiente para el día 4: probar login con las credenciales filtradas, IDOR en /api/cita/<id>, inyección SQL en /buscar.
