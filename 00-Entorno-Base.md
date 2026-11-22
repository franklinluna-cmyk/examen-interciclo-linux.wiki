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
<img width="1365" height="539" alt="image" src="https://github.com/user-attachments/assets/456fb9e9-0298-49b9-b875-ae4ecc9bacf4" />
<img width="1366" height="171" alt="image" src="https://github.com/user-attachments/assets/9064b0ed-48dd-44d2-aa47-3aae88256db8" />
