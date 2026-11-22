### Página 2: `01-DNS`

```markdown
## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servidor de nombres autoritativo (`named` / BIND) encargado de resolver los registros de la zona directa `luna.lab` hacia la IP del servidor.
* **Hostname e IP:** `srv-luna` / `192.168.0.121`
* **Puerto y protocolo:** `53/TCP` y `53/UDP`
* **Paquetes instalados:** `bind`, `bind-utils`
* **Rutas de configuración y respaldo:**
  * Configuración principal: `/etc/named.conf`
  * Archivo de zona directa: `/var/named/luna.lab.db`
  * Respaldo previo: `/root/backups_interciclo/named.conf.bak_2026-11-21_1906`

## 02 Despliegue y Configuración
Se instaló BIND, se generó la copia de seguridad previa con marca de tiempo y se configuró la zona directa `luna.lab` con registros `NS` y `A`:

```bash
# Instalación y respaldo previo
sudo dnf install -y bind bind-utils
sudo cp -p /etc/named.conf /root/backups_interciclo/named.conf.bak_$(date +%F_%H%M)