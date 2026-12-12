## instalación de proxmox

- Descarga la ISO más reciente de Proxmox VE desde [https://www.proxmox.com/en/downloads] (https://www.proxmox.com/en/downloads)

-  Descarga Balena Etcher
    > Ojo: Balena Etcher necesita permisos de admin. Ejecútalo desde terminal: `sudo /Applications/balenaEtcher.app/Contents/MacOS/balenaEtcher`


- En el target pc, booteas desde el usb y eliges **Install Proxmox VE (Graphical)**. A partir de ahí es todo siguiente -> siguiente (región, idioma, contraseña, etc.)

![](https://i.imgur.com/rXmUH4k.jpg)

- En la sección de red, pones un FQDN cualquier (*hostname.domain_name*) y en la ip cualquiera que no esté en el rango dhcp del router ISP, gateway el del ISP y el servidor DNS. Luego -> Instalar

> El equipo proxmox necesita estar conectado por cable al router ISP

![](https://i.imgur.com/q6lTMZy.jpg)

- Al reiniciar, mostrará pantalla de login. Ya puedes dejar el t480 cerrado y gestionarlo remoto.

> Ojo: en el t480, al bajar la tapa el equipo entra en suspensión. Modifica el `/etc/systemd/logind.conf.d` y todo lo que ponga `HandleLidSwitch` lo pones en ignore. Luego reinicias el proceso con `systemctl restart systemd-logind`

- Ahora toca desactivar las suscripciones de proxmox (parches de seguridad, corrección de errores, etc.). En la vm -> updates -> repositories, desactiva la ceph y la pve (que son las oficiales de proxmox y hay que pagar) y añades un repo `No-Subscription` para recibir las actualizaciones

> Ambos repos reciben lo mismo; el No-Subscription lo recibe antes y el enterprise, después de más pruebas.


![](https://i.imgur.com/BZYAczW.png)

- Ahora, desde ssh en el pc de gestión ejecutas `sudo apt update && sudo apto full-upgrade -y`

> IMPORTANTE: Proxmox crea dos almacenamientos al instalarse, sobre el mismo disco: **local**: una carpeta normal (`/var/lib/vz`) del sistema de ficheros del host donde se guardan los ISOs, plantillas de contenedores, backups y snippets de cloud-init. Y **local-lvm**: un pool **LVM-thin**. Guarda **discos de VMs y contenedores**.

## comandos proxmox

### nodo

|Comando|Qué hace|
|---|---|
|**pveversion -v**|Versión de Proxmox y paquetes|
|**pvesh get /nodes**|Lista nodos y estado: RAM, CPU, online|
|**apt update && apt full-upgrade -y**|Actualizar el sistema (nunca apt upgrade a secas)|
|**systemctl status pveproxy**|Estado de la interfaz web|
|**systemctl status pvedaemon**|Estado del daemon|
|**systemctl restart pveproxy**|Reiniciar la web (puerto 8006) si no carga|
|**journalctl -xe**|Logs recientes del sistema|
|**pvereport**|Informe completo del nodo (diagnóstico)|
|**pvesm status**|Almacenamientos y espacio libre|
|**pvesm list local**|Contenido de un almacenamiento|

### máquinas virtuales

|Comando|Qué hace|
|---|---|
|**qm list**|Lista VMs con estado|
|**qm status** _vmid_|Estado de una VM|
|**qm config** _vmid_|Ver configuración (CPU, RAM, discos, red)|
|**cat** _/etc/pve/qemu-server/vmid.conf_|Archivo de configuración de la VM|
|**qm start** _vmid_|Arrancar|
|**qm shutdown** _vmid_|Apagado ordenado (ACPI)|
|**qm stop** _vmid_|Apagado forzado (como quitar corriente)|
|**qm reboot** _vmid_|Reiniciar|
|**qm set** _vmid_ **--name** _nombre_|Cambiar nombre|
|**qm set** _vmid_ **--memory** _MB_|Cambiar RAM (MB)|
|**qm set** _vmid_ **--cores** _n_|Cambiar núcleos|
|**qm set** _vmid_ **--onboot 1**|Arranque automático con el nodo|
|**qm clone** _vmid_ _nuevo_id_ **--name** _nombre_|Clonar VM|
|**qm template** _vmid_|Convertir en plantilla|
|**qm destroy** _vmid_ **--purge**|Borrar VM y sus discos|
|**qm unlock** _vmid_|Quitar bloqueo (tras backup/snapshot fallido)|
|**qm terminal** _vmid_|Consola serie (si está configurada)|

### snapshots

|Comando|Qué hace|
|---|---|
|**qm snapshot** _vmid_ _snapshot_name_|Crear snapshot|
|**qm listsnapshot** _vmid_|Listar snapshots|
|**qm rollback** _vmid_ _snapshot_name_|Volver a un snapshot|
|**qm delsnapshot** _vmid_ _snapshot_name_|Borrar snapshot|

### backups y restauración

|Comando|Qué hace|
|---|---|
|**vzdump** _vmid_ **--storage local --mode snapshot --compress zstd**|Backup en caliente|
|**vzdump --all --storage local**|Backup de todo|
|**qmrestore** _archivo.vma.zst_ _vmid_|Restaurar VM|
