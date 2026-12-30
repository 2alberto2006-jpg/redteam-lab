# redteam-lab

Laboratorio personal de red team montado en VMware. Ataco máquinas vulnerables a propósito, en una red aislada, y documento cada paso: reconocimiento, explotación, escalada de privilegios y cómo se corregiría.

## Entorno

| Máquina | Sistema | Función |
|---|---|---|
| KALI | Kali Linux 2026.3 | Atacante |
| MEDICITA | Docker Desktop en Windows | Objetivo |

Virtualización: VMware Workstation Pro 26H1. El objetivo solo es accesible desde la red de VMware.

## Objetivos

- [x] MediCita (aplicación web de citas médicas en contenedores)
- [x] OWASP Juice Shop (reto de login con SQL injection)
- [ ] Metasploitable 2 (pendiente, opcional)

## Resumen de hallazgos (MediCita)

- Control de acceso roto: panel de administración accesible sin login.
- Contraseñas almacenadas y expuestas en texto plano.
- Exposición de información sensible: configuración interna con credenciales de base de datos y clave secreta de la aplicación.
- XSS reflejado.
- IDOR: acceso a citas médicas de cualquier paciente sin autenticación.
- Inyección SQL explotada con UNION SELECT para extraer la tabla de usuarios.
- Docker API expuesto sin autenticación: toma completa del servidor (lectura arbitraria de ficheros mediante un contenedor con la raíz montada).

## Diario

- [Día 1: preparación del entorno](diario/dia-01.md)
- [Día 2: reconocimiento](diario/dia-02.md)
- [Día 3: fallos en las rutas web](diario/dia-03.md)
- [Día 4: explotación y toma del servidor](diario/dia-04.md)

## Aviso

Todo se hace únicamente contra máquinas de este laboratorio o plataformas que lo permiten. No se publican contraseñas reales ni direcciones fuera del laboratorio.
