# Día 4: Explotación y toma del servidor

- Login en /login con las credenciales filtradas el día anterior (admin / SuperPass2024!): acceso confirmado como rol admin.
- IDOR en /api/cita/<id>: cambiando el número se ven citas médicas de otros pacientes sin autenticación, incluyendo datos de salud sensibles (ej. analítica de VIH).
- Inyección SQL en /buscar (parámetro medico): una comilla simple rompe la consulta y revela el SQL interno. Con UNION SELECT se extrae la tabla completa de usuarios (usuario, contraseña en texto plano, rol, email) a través del buscador.
- Docker API expuesto en el puerto 2375 sin autenticación: se listan los contenedores (web, base de datos, el propio proxy del API) y se crea un contenedor nuevo con la raíz del servidor montada dentro. Resultado: lectura de /etc/passwd del servidor desde fuera, sin ninguna credencial. Es el hallazgo más grave del laboratorio, equivale a control total del servidor.
- OWASP Juice Shop (contenedor en Kali, puerto 3000): reto de login como administrador mediante SQL injection en /rest/user/login, sin conocer la contraseña real.
