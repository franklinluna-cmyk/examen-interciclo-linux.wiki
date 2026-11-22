## 01 Arquitectura y Requisitos
* **Rol del componente:** Configuración base del servidor Linux (CentOS/RHEL), identificación del nodo mediante hostname personalizado, verificación de conectividad hacia Internet y gestión preventiva de copias de seguridad.
* **Hostname asignado:** `srv-luna`
* **Usuario administrativo:** `luna1234`
* **Dirección IP del servidor:** `192.168.0.121` (interfaz `enp0s3` en modo puente)
* **Directorio de respaldos:** `/root/backups_interciclo/`

## 02 Despliegue y Configuración
Se configuró el hostname del servidor para garantizar su identificación en el prompt y registros del sistema, y se creó el directorio dedicado para almacenar los respaldos previos a cualquier modificación:

```bash
# Configuración de hostname personalizado
sudo hostnamectl set-hostname srv-luna
exec bash

# Verificación de direccionamiento IP y salida a Internet (10 paquetes)
ip a
ping -c 10 8.8.8.8

# Creación de carpeta dedicada de respaldos
sudo mkdir -p /root/backups_interciclo/
```

## 03 Aseguramiento Seguridad SELinux/Firewall
Se verificó que tanto `firewalld` como `SELinux` permanezcan activos y en modo estricto (`Enforcing`) desde el despliegue inicial, manteniendo restringido el acceso al directorio `/root/backups_interciclo/`:

```bash
sudo systemctl status firewalld
getenforce
sudo ls -ld /root/backups_interciclo/
```

## 04 Pruebas de Aceptación y Troubleshooting
* **Evidencias funcionales:**
  * Identificación del nodo (`whoami`, `hostname`, `ip a`) y prueba de conectividad externa con `ping -c 10 8.8.8.8` (10 paquetes enviados, 0% pérdida).
  * Listado de copias de seguridad generadas con marca de tiempo (`httpd.conf.bak_2026-11-21_1925`, `named.conf.bak_2026-11-21_1906`, `sshd_config.bak_2026-11-21_1926`).

<img width="1001" height="508" alt="image" src="[https://github.com/user-attachments/assets/3dae1770-537a-487b-85db-43a9c7285d30](https://github.com/user-attachments/assets/3dae1770-537a-487b-85db-43a9c7285d30)" />

<img width="634" height="169" alt="image" src="[https://github.com/user-attachments/assets/643f9268-4a92-4bb3-a1ff-9c147ecbfc3a](https://github.com/user-attachments/assets/643f9268-4a92-4bb3-a1ff-9c147ecbfc3a)" />

* **Incidente encontrado y solución:**
  * **Incidente:** Tras ejecutar `hostnamectl set-hostname srv-luna`, la sesión actual de terminal seguía mostrando el nombre anterior hasta reiniciar el intérprete de comandos.
  * **Solución:** Se ejecutó `exec bash` para recargar la sesión y actualizar el prompt a `luna1234@srv-luna`.