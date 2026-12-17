# Día 2: Reconocimiento

- Escaneo de puertos con nmap: 5000 (Flask/Werkzeug), 5432 (PostgreSQL), 2375 (Docker API, sin autenticación).
- curl -I confirma Werkzeug/2.0.1 Python/3.11.18, sin cabeceras de seguridad (CSP, X-Frame-Options, HSTS).
- curl a la raíz revela todas las rutas de la app: /login, /registro, /buscar, /api/cita/<id>, /admin/panel, /saludo, /descargar, /api/preview, /config.
- Primeras sospechas: SQLi en /buscar y /login, IDOR en /api/cita, XSS en /saludo, path traversal en /descargar, SSRF en /api/preview.
