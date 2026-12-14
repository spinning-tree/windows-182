## Instalación de GLPI

- En Proxmox crear una VM con Debian 13 (2 vCPU, 4 GB, 32 GB de disco, IP fija) e instalar el servidor web (Apache), la base de datos (MariaDB) y PHP con sus módulos (-y confirma sin preguntar).

```
apt update 
apt install -y apache2 mariadb-server libapache2-mod-php php php-{mysql,curl,gd,intl,mbstring,xml,bcmath,ldap,zip,bz2}
```

- Crea la base de datos y un usuario con permisos solo sobre ella.

```
sudo mysql
CREATE USER 'glpi'@'localhost' IDENTIFIED BY 'contraseña';
GRANT ALL ON glpi.* TO 'glpi'@'localhost';
```

- Descargar GLPI, descomprimirlo en destino (con `-C`) y dar la propiedad al usuario Apache (-R en todas las subcarpetas).

```
wget https://github.com/glpi-project/glpi/releases/download/12.0.3/glpi-12.0.3.tgz
tar -xzf glpi-12.0.3.tgz -C /var/www/ 
chown -R www-data:www-data /var/www/glpi
```

- Configurar Apache para servir GLPI (crea un archivo .conf del sitio, lo activa y lo srive en el puerto 80)

```
cat > /etc/apache2/sites-available/glpi.conf <<'EOF'
<VirtualHost *:80>
    DocumentRoot /var/www/glpi/public
    <Directory /var/www/glpi/public>
        Require all granted
        RewriteEngine On
        RewriteCond %{HTTP:Authorization} ^(.+)$
        RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php [QSA,L]
    </Directory>
</VirtualHost>
EOF
a2enmod rewrite
a2dissite 000-default 
a2ensite glpi 
systemctl restart apache2
```

- Finalmente entrar en la ip configurada de la vm de debian y seguir el asistente.

> Es buena idea configurar un registro A para la web (glpi.december.lab)

![foto](https://imgur.com/nSOXswT.png)
>[](.png)

## Configuración inicial

- En la web: Go to install page -> Idioma -> Aceptar licencia -> Install -> Continuar
- En Database Connection Setup:
  - SQL server: localhost
  - SQL user: glpi
  - SQL password: contraseña

![foto](https://imgur.com/pfi86f7.png)

- Seleccionar la base de datos existente -> Continuar -> Continuar -> loguearse (usuario: glpi, contraseña: glpi)

![foto](https://imgur.com/qSj925d.png)

- Cambiar contraseña a usuario GLPI (opcionalmente marcar como inactvios el resto de usuarios si no se van a utilizar. A excepción de glpi-system que es una cuenta interna del sistema).

![foto](https://imgur.com/IxappCw.png)

- Borrar el instalador de la VM de Debian

```
sudo rm /var/www/glpi/install/install.php
```

- [Opcional] Apagar la VM y crear una snapshot

```
qm shutdown 9000
qm snapshot 9000 base
```

## Instalar GLPI-Agent por GPO

- Activar el inventario en GLPI -> Administration > Inventory > marca Enable inventory -> Authentication: Basic authentication -> Usuario/Contraseña -> Save.

![foto](https://imgur.com/LzTdNba.png)

- Descargar el agent: https://github.com/glpi-project/glpi-agent/releases/download/1.21/GLPI-Agent-1.21-x64.msi
- Copiarlo a una carpeta compartida (Ej. C\apps\glpi-agent.msi)

> La carpeta debe ir con Advanced Sharing -> Everyone -> Full Control. Luego en Security -> Advanced -> Quitar herencia -> Dejar solo SYSTEM y Administrators -> Domain Computers con Read & Execute.

- Crear la GPO -> Computer Configuration > Policies > Windows Settings > Scripts -> Startup -> Show Files -> Creamos un .bat

```
msiexec /i "\\DC01\apps\glpi-agent.msi" /quiet SERVER="http://glpi.december.lab/" USER="glpi" PASSWORD="password" RUNNOW=1
```

![foto](https://imgur.com/JqfyMmf.png)

- Actualizar gpo en cliente y reiniciar. Luego comprobar con `Get-Service glpi-agent`

> Si falla la instalación, tirar de `Computer Configuration > Policies > Administrative Templates > System > Logon > Always wait for the network at computer startup and logon > Enabled` y de `Computer Configuration > Policies > Administrative Templates > System > Group Policy > Specify startup policy processing wait time > Enabled, Amount of time to wait (in seconds): 120`

- En el dashboard de GLPI, comprobar que se ha registrado el ordenador

![foto](https://imgur.com/9HaVZqW.png)

## Conectar GLPI con AD







