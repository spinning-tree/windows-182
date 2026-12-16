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

- Crear un usuario de servicio para que glpi (Domain User) pueda consultar la base de datos de AD

```
New-ADUser -Name serv-glpi -SamAccountName serv-glpi -UserPrincipalName serv-glpi@december.lab -AccountPassword (Read-Host -AsSecureString) -PasswordNeverExpires $true -Enabled $true
```

- En el dashboard de GLPI -> Setup > Authentication > LDAP directories > Add
  - Preconfiguration: Active Directory.
  - Name: december.lab.
  - RootDN: Usar el UPN de la cuenta de servcio (serv-glpi@december.lab)
  - Active: Yes
  - Server: dc1.december.lab, puerto 389.
  - BaseDN: DC=december,DC=lab.
  - BindDN: serv-glpi@december.lab y su contraseña.
  - Marcar Default server y finalmente Save.
  - Pestaña Test para comprobar la conexión
  - Administration > Users > LDAP directory link -> Import new users -> Search -> marcar usuarios a importar


![foto](https://imgur.com/UafGmuo.png)


![foto](https://imgur.com/4QqWL6s.png)


**Ajustar DNS en el servidor GLPI**

  - Editar Netplan (`sudo nano /etc/netplan/50-cloud-init.yaml`) con lo siguiente (ip de servidor dns y dominio)
  
  
```
nameservers:
  addresses:
  - 10.0.0.10
  search:
  - december.lab
```

- Aplicar y comprobar

```
sudo netplan apply
resolvectl status
resolvectl query dc1.december.lab
```

- Configurar el cambio para que sobreviva a reinicio

``` 
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

**GPO para aceptar LDAP sin TLS**

- Group Policy Management -> Default Domain Controllers Policy -> Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options.
  - Domain controller: LDAP server signing requirements en **None**
  - Domain controller: LDAP server signing requirements Enforcement en **Disabled**


![foto](https://imgur.com/gXry7wk.png)

> En un entorno de producción se recomienda implementar LDAPS. Es más seguro.


> Si todo sale bien, probar a entrar con usuario del dominio para generar los primeros tickets

![foto](https://imgur.com/uDOjVE1.png)

**[opcional] Crear categorías y grupo**

- Para crear grupos: Administration -> Groups -> Add -> Name (por ejemplo Economia) -> marcar Requester (departamento de usuarios) o Assigned to (equipo de soporte) -> Guardar-> Abrir el grupo -> Users -> añadir usuarios.
- Para categorías ITIL: Setup -> Dropdowns -> Assistance -> ITIL Categories -> Add -> Name -> Marcar Visible in the simplified interface, Visible for an incident y Visible for a request -> Add (Para anidar una categoría, usa As child of)
- Solution Type: Setup > Dropdowns > Assistance > Solution Types, por ejemplo Resuelto por el usuario

## ciclo de vida de un ticket

- Entrar como usuario regular del dominio -> Report an issue o Request a service -> Rellenar con Category, Title, Description -> Submit

![foto](https://imgur.com/fatCEdi.png)

- IT recibe el ticket: Assistance > Tickets -> El ticket aparece con Status: New.
- Triaje: En el panel derecho revisar Category y Urgency, y ajustar Impact. Priority se calcula sola -> Assigned To: añade  usuario it (el Status pasa a Processing - assigned) -> Items: asociar el equipo afectado -> Save.
- Comunicación y trabajo: Answer (abajo a la izquierda) para hablar con el usuario, con Private para notas internas;  Create a task para registrar trabajo; Add a document para adjuntar archivos.

![foto](https://imgur.com/ufivly8.png)


> El trabajo técnico se hace fuera de GLPI (acceso remoto, DC, etc.). El ticket lo documenta.

- Resolución: Desplegable junto a Answer > Add a solution -> Elegir Solution type -> Escribir qué pasó y qué se hizo -> Add -> El Status pasa a Solved.
- Cierre: El usuario puede aceptarla o rechazarla (si rechaza, vuelve a Processing) -> Closed: cierre definitivo, ya no se reabre. Se llega por aceptación del usuario o por cierre automático tras el plazo.

![foto](https://imgur.com/G5GODup.png)


> El plazo es el tiempo que GLPI espera tras un ticket en Solved antes de cerrarlo solo: Setup > General > Assistance -> Automatic ticket closing delay (en días). Si se pone 0, el cierre automático está desactivado y el ticket se queda en Solved hasta que alguien lo cierre.

> En Setup -> General -> Assistance puedes cambiar la Priority Matrix (tabla que calcula la Priority a partir de la urgencia (la define el usuario) y el impacto (la define el técnico). Así la prioridad es un valor real de a cuánta gente o servicio afecta la incidencia, y no de lo mucho que insista quien llama.





    