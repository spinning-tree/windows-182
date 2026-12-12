# instalación de proxmox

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
