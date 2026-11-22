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
```

**Bloque configurado en `/etc/named.conf`:**
```text
options {
        listen-on port 53 { 127.0.0.1; 192.168.0.121; };
        // listen-on-v6 port 53 { ::1; };
        directory       "/var/named";
        allow-query     { localhost; any; };
        recursion yes;
        dnssec-validation no;
};

zone "luna.lab" IN {
        type master;
        file "luna.lab.db";
        allow-update { none; };
};
```

**Contenido de la zona `/var/named/luna.lab.db`:**
```text
$TTL 86400
@   IN  SOA     ns1.luna.lab. admin.luna.lab. (
                2026112101  ; Serial
                3600        ; Refresh
                1800        ; Retry
                604800      ; Expire
                86400 )     ; Minimum TTL

@       IN  NS      ns1.luna.lab.

ns1     IN  A       192.168.0.121
web     IN  A       192.168.0.121
ssh     IN  A       192.168.0.121
```

**Validación y arranque del servicio:**
```bash
sudo named-checkconf
sudo named-checkzone luna.lab /var/named/luna.lab.db
sudo systemctl enable --now named
```

## 03 Aseguramiento Seguridad SELinux/Firewall
Se asignó la propiedad del archivo de zona al grupo `named`, se restauró el contexto de seguridad SELinux (`named_zone_t`) sin desactivar la protección y se habilitó exclusivamente el servicio `dns` en `firewalld`:

```bash
sudo chown root:named /var/named/luna.lab.db
sudo chmod 640 /var/named/luna.lab.db
sudo restorecon -Rv /var/named/luna.lab.db

sudo firewall-cmd --add-service=dns --permanent
sudo firewall-cmd --reload
```

## 04 Pruebas de Aceptación y Troubleshooting
* **Evidencias funcionales:**
  * Desde la máquina anfitriona (Windows), apuntando el DNS al servidor `192.168.0.121`, se ejecutó `nslookup web.luna.lab` resolviendo correctamente a `192.168.0.121`.

![Resolucion DNS](https://github.com/franklinluna-cmyk/examen-interciclo-linux/blob/main/03-dns.png?raw=true)

* **Incidente encontrado y solución:**
  * **Incidente:** Durante la edición inicial de `/etc/named.conf`, la omisión del punto y coma (`;`) al final de las listas `listen-on` y `allow-query` generaba un error de sintaxis.
  * **Solución:** Se añadieron los puntos y coma faltantes tras la IP `192.168.0.121` y `any`, se comentó `listen-on-v6` y se validó con `named-checkconf` antes de iniciar `named`.