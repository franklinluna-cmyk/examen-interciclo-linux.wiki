## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servidor web Apache (`httpd`) encargado de servir la página de prueba institucional por defecto mediante el dominio `web.luna.lab` resuelto por el DNS local.
* **Hostname e IP:** `srv-luna` / `192.168.0.121`
* **Puerto y protocolo:** `80/TCP` (HTTP)
* **Paquetes instalados:** `httpd`
* **Rutas de configuración y respaldo:**
  * Configuración principal: `/etc/httpd/conf/httpd.conf`
  * Directorio raíz web (sin modificar, modalidad individual): `/var/www/html/`
  * Respaldo previo: `/root/backups_interciclo/httpd.conf.bak_2026-11-21_1925`

## 02 Despliegue y Configuración
Se instaló el paquete `httpd`, se respaldó el archivo de configuración principal antes de iniciar el servicio y se habilitó su arranque automático manteniendo intacta la página por defecto:

```bash
# Instalación y copia de seguridad previa
sudo dnf install -y httpd
sudo cp -p /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.bak_$(date +%F_%H%M)

# Habilitación y arranque del servicio web
sudo systemctl enable --now httpd
```

## 03 Aseguramiento Seguridad SELinux/Firewall
Se mantuvo SELinux en modo `Enforcing` respetando los contextos por defecto (`httpd_sys_content_t`) y se autorizó únicamente el tráfico `http` (puerto `80/TCP`) en `firewalld`:

```bash
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
getenforce
```

## 04 Pruebas de Aceptación y Troubleshooting
* **Evidencias funcionales:**
  * Verificación del servicio activo en el servidor (`systemctl is-active httpd` -> `active`).
  * Acceso desde el navegador de la máquina anfitriona mediante `http://web.luna.lab/`, cargando la página por defecto de Apache/CentOS sin alteraciones.

![Servidor Web](https://github.com/franklinluna-cmyk/examen-interciclo-linux/blob/main/04-web.png?raw=true)

* **Incidente encontrado y solución:**
  * **Incidente:** El navegador del cliente no resolvía `web.luna.lab` mientras existía un servidor DNS secundario configurado en el adaptador de red de Windows.
  * **Solución:** Se dejó únicamente la IP del servidor Linux (`192.168.0.121`) como servidor DNS preferido en el adaptador Ethernet de Windows, logrando la carga inmediata de `http://web.luna.lab/`.