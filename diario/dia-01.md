# Día 1: preparación del entorno

- Instalado VMware Workstation Pro 26H1
- Descargada e importada la máquina virtual oficial de Kali Linux 2026.3
- Teclado en español y sistema actualizado
- Instalado GitHub CLI y clonado este repositorio dentro de Kali
- El objetivo MediCita (web en Flask con base de datos PostgreSQL y un servicio que expone la API de Docker) se despliega con Docker Compose en Docker Desktop
- Los tres puertos publicados (5000, 5432 y 2375) se atan a la IP del adaptador VMnet8 del anfitrión, para que no queden abiertos en la red local
- Regla de firewall de Windows que permite esos puertos solo desde la red de VMware
- Desde Kali (192.168.192.128) la web responde en el puerto 5000 y lista sus rutas: login, registro, búsqueda, descarga de ficheros, vista previa de URL, panel de administración y configuración

Siguiente: reconocimiento con Nmap.
