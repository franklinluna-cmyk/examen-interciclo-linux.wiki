## 01 Arquitectura y Requisitos
* **Rol del servicio:** Demonio de acceso remoto seguro (`sshd` / OpenSSH) endurecido mediante el cambio del puerto estándar `22` al puerto personalizado `2222`.
* **Hostname e IP:** `srv-luna` / `192.168.0.121`
* **Puerto y protocolo:** `2222/TCP`
* **Paquetes instalados:** `openssh-server`, `policycoreutils-python-utils`
* **Rutas de configuración y respaldo:**
  * Configuración principal: `/etc/ssh/sshd_config`
  * Respaldo previo: `/root/backups_interciclo/sshd_config.bak_2026-11-21_1926`

## 02 Despliegue y Configuración
Se generó el respaldo preventivo de `/etc/ssh/sshd_config`, se modificó el puerto de escucha a `2222` y se reinició el servicio:

```bash
# Respaldo previo obligatorio
sudo cp -p /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.bak_$(date +%F_%H%M)
```

**Directiva configurada en `/etc/ssh/sshd_config`:**
```text
Port 2222
```

**Reinicio y verificación de escucha:**
```bash
sudo systemctl restart sshd
sudo ss -tlnp | grep 2222
```

## 03 Aseguramiento Seguridad SELinux/Firewall
Para permitir que `sshd` escuche en el puerto no estándar `2222` sin deshabilitar SELinux, se etiquetó el puerto bajo el tipo `ssh_port_t` mediante `semanage`, se abrió `2222/tcp` y se cerró el servicio estándar `ssh` (puerto 22) en `firewalld`:

```bash
sudo dnf install -y policycoreutils-python-utils
sudo semanage port -a -t ssh_port_t -p tcp 2222

sudo firewall-cmd --add-port=2222/tcp --permanent
sudo firewall-cmd --remove-service=ssh --permanent
sudo firewall-cmd --reload
```

## 04 Pruebas de Aceptación y Troubleshooting
* **Evidencias funcionales:**
  * Verificación en servidor con `ss -tlnp | grep 2222` mostrando `sshd` en estado `LISTEN` sobre `0.0.0.0:2222`.
  * Conexión remota exitosa desde Windows utilizando el nombre de dominio y el puerto personalizado: `ssh -p 2222 luna1234@ssh.luna.lab`, obteniendo el prompt `luna1234@srv-luna`.
  * Auditoría final de `firewalld` (solo puertos necesarios activos) y `SELinux` en modo `Enforcing`.

![Conexion SSH](https://github.com/franklinluna-cmyk/examen-interciclo-linux/blob/main/05-ssh.png?raw=true)

![Firewall y SELinux](https://github.com/franklinluna-cmyk/examen-interciclo-linux/blob/main/06-firewall.png?raw=true)

* **Incidente encontrado y solución:**
  * **Incidente:** Al editar `/etc/ssh/sshd_config`, se cambió el número a `2222` manteniendo inicialmente el carácter `#` al inicio (`#Port 2222`), por lo que el demonio seguía interpretando la línea como comentario.
  * **Solución:** Se eliminó el `#` para dejar activa la directiva `Port 2222`, se reinició `sshd` y se confirmó la escucha en el puerto `2222` mediante `ss -tlnp`.