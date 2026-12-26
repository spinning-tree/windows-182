## glosario básico

- **Entra ID**: Antes Azure AD, es el directorio de identidades en la nube de Microsoft. Es el equivalente de Active Directory, pero en la nube: guarda usuarios, grupos y dispositivos, y es contra lo que se autentica cualquiera que use M365 (Outlook, Teams, SharePoint...). 
- **Entra Connect**: Es un programa que se instala en un servidor del dominio que copia los usuarios y grupos de AD a Entra ID. Así los usuarios tienen una sola identidad: la de AD, replicada a la nube.

## Puente a m365

### Sufijo UPN enrutable

Para implementar m365 en un lab, hay que cambiar el sufijo UPN (en este caso december.lab). La idea es contar con un dominio público propio (.lab, .local, .lan, no son dominios enrutables en internet) que m365 acepte. 

> Si no se cambia el sufijo antes de la sincronización, no es que vaya a fallar, pero los usuarios tendrían dos nombres de usuarios y daría problemas a la larga.

- El sufijo se añade en Active Directory Domains and Trusts: Clic derecho en la raíz del árbol (Active Directory Domains and Trusts) -> Properties -> pestaña UPN Suffixes -> escribe sufijo UPN de m365 -> Add. 


![foto](https://imgur.com/pDbCVML.png)


- Cambiar el UPN de los usuarios (Properties -> pestaña Account -> desplegable de User logon name). Para una lista extensa, mejor tirar de powershell (en este caso, excluir la cuenta de servicio de glpi)

```powershell
Get-ADUser -Filter "SamAccountName -ne 'serv-glpi'" -SearchBase "OU=Users,OU=December,DC=december,DC=lab" |
  ForEach-Object {
    Set-ADUser $_ -UserPrincipalName "$($_.SamAccountName)@decemberlab.onmicrosoft.com"
  }
  
  #comprobar
  
  Get-ADUser -Filter * -SearchBase "OU=Users,OU=December,DC=december,DC=lab" -Properties UserPrincipalName | 
  Select-Object SamAccountName, UserPrincipalName
```

![foto](https://imgur.com/oESAxPv.png)

### Limpieza de atributos

Antes de sincronizar, es buena práctica revisar que ningún usuario tenga atributos que Entra rechace al sincronizar: caracteres no válidos (espacios o tildes en el UPN, por ejemplo) y valores duplicados en mail, proxyAddresses o userPrincipalName. 

> Un usuario con error simplemente no se sincroniza, y es una causa típica de "no aparece en M365".

```powershell
Get-ADUser -Filter * -SearchBase "OU=Users,OU=December,DC=december,DC=lab" -Properties mail, proxyAddresses, userPrincipalName |
  Select-Object SamAccountName, userPrincipalName, mail, @{n='proxy';e={$_.proxyAddresses -join ';'}}
```

> `proxyAddresses` es un atributo de AD que guarda todas las direcciones de correo de un usuario, no solo la principal. Es multivalor: puede tener varias y no debe haber la misma dirección en dos usuarios (duplicados)

También es buena práctica configurar la dirección de correo que recibirán los usuarios de Exchange Online (aunque no es mandatory)

```powershell
Get-ADUser -Filter * -SearchBase "OU=Users,OU=December,DC=December,DC=lab" |
>> ForEach-Object { Set-ADUser $_ -EmailAddress $_.UserPrincipalName }
```

## Creación de tenant

- Acceder a [Microsoft 365 Empresa Premium](https://www.microsoft.com/es-es/microsoft-365/business/microsoft-365-business-premium)
- Seleccionar Probar gratis durante 1 mes.
- Introducir tu correo electrónico de contacto y seguir los pasos del formulario

> Microsoft 365 incorpora automáticamente Microsoft Entra ID Free. No hay que contratar previamente una suscripción de Azure ni disponer de un dominio propio

> Al momento de escribir esta guía, se puede comprobar manualmente si existe o no el dominio en m365. Ejemplo: (https://login.microsoftonline.com/getuserrealm.srf?login=test@decemberlab.onmicrosoft.com&json=1)

### Sincronización con Entra ID

En este paso conectaremos Active Directory local con Microsoft Entra ID. Descargaremos Cloud Sync para sincronizar usuarios, grupos y hashes de contraseñas hacia la nube, permitiendo que los usuarios utilicen las mismas credenciales para acceder tanto a los recursos locales como a Microsoft 365, manteniendo Active Directory como origen de sus identidades.

>Para este ejemplo hemos creado un tenant en admin.microsoft.con con el nombre coincidente decemberlab.onmicrosoft.com, y un usuario cloudamind

**connect sync vs cloud sync**
La principal diferencia es dónde reside la lógica de sincronización. Connect Sync (legacy) la ejecuta localmente, requiere SQL Server y ofrece mayor control y funcionalidades avanzadas, a costa de más recursos y mantenimiento. Cloud Sync utiliza un agente ligero en Windows Server y centraliza la configuración, las reglas y los filtros en Microsoft Entra ID, sin necesidad de una base de datos local.

1. Entrar en el portal de [Entre Id](https://entra.microsoft.com) logueado con cloudadmin@decemberlab.onmicrosoft.com.
2. Descargar el agente: Entra Connect > Cloud sync > Agents > Download on-premises agent.
3. Instalar en DC: Iniciar sesión con cloudadmin@decemberlab.onmicrosoft.com -> Introducir las credenciales del administrador del dominio local  para que cree la cuenta de servicio administrada (gMSA) -> Exit
4. Verificar que aparece registrado el agente en Entra Connect -> Cloud sync -> Agents

![foto](https://imgur.com/kBEG7r2.png)

5. Crear la configuración en la nube: New configuration -> december.lab -> Create.
5. Configurar el alcance: Add scoping filters -> Sync selected organizational units -> `OU=Users,OU=December,DC=december,DC=lab` y 
`OU=Groups,OU=December,DC=december,DC=lab`

> En este punto, se recomienda mover serv-glpi y cualquier otra cuenta de servicio a una OU diferente para evitar la sincronización de estas cuentas de servicio.

![foto](https://imgur.com/Zvh6Fal.png)

5. Probar la configuración: Overview -> Test your configuration → Provision on demand -> ingresar el DistinguishedName de un usuario aleatorio (ej. `CN=chachi manuel,OU=Users,OU=DECEMBER,DC=december,DC=lab`)

![foto](https://imgur.com/zH6U22r.png)

6. Activar la configuración: Overview -> Enable your configuration -> Enable
7. Comprobar que aparecen los usuarios importados: Cloud Sync -> Audit logs, o bien Users en el panel lateral general.

![foto](https://imgur.com/uZc3laN.png)

### Contratar Microsoft 365 Business Premium

1. Entrar en [Microsoft 365 Admin Center](https://admin.microsoft.com)
2. Iniciar sesión con la cuenta de administrador del tenant.
3. Acceder a Marketplace o, en la vista simplificada, a Facturación → Agregar más productos.
2. Buscar Microsoft 365 Empresa Premium.
3. Seguir el asistente.
4. Microsoft 365 aparecerá como producto

## administración básica

### Alta/baja de usuario en la nube

Los usuarios y grupos de AD que se sincronizan en la nube, no se pueden modificar desde el admin center: los miembros y atributos se cambian en dc1 (ADUC). Solo se gestionan en la nube sus licencias y buzón. En este caso crearemos un usuario en la nube y lo incluiremos en un grupo de seguridad en la nube

> Un usuario creado en la nube no se sincroniza hacia dc1.

>En la nube encontraremos dos tipos de grupo: Seguridad (aquí también van los grupos de AD sincronizados) y Microsoft 365 (para colaborar: buzón compartido, calendario, sitio de SharePoint).

1. Alta: Usuarios > Usuarios activos > Agregar un usuario (sin licencia).

![foto](https://imgur.com/T6IWC0m.png)

2. Grupo: Equipos y grupos > grupo de seguridad > añadir miembro.

![foto](https://imgur.com/VDO5CSm.png)

3. Baja: primero Bloquear inicio de sesión, después eliminar.

![foto](https://imgur.com/3zZxkiX.png)

4. Restaurar: Usuarios > Usuarios eliminados > Restaurar usuario (30 días).

![foto](https://imgur.com/ODwOdnK.png)

### Asignar licencias

### Por usuario
1. Usuarios > Usuarios activos > abrir el usuario.
2. Licencias y aplicaciones.
3. Elegir Ubicación de uso.
4. Marcar la licencia (ej.: Microsoft 365 Business Premium).
5. En Aplicaciones, desmarcar los servicios que no deba tener (sin Exchange Online no hay buzón).
6. Guardar cambios.

> Para quitarla: desmarcar la licencia y guardar.

![foto](https://imgur.com/QiZcAAB.png)


### Por grupo (lo habitual)
1. Equipos y grupos > grupo de seguridad (cloud o sincronizado de AD).
2. Licenses and apps > asignar la licencia.
3. Comprobar en la ficha de un miembro que le llega por el grupo.

![foto](https://imgur.com/MJEjlRd.png)
### roles y mínimo privilegio

En m365 los roles permite definir quién hace que. Un rol de admin da permisos sobre el tenant; mínimo privilegio es dar solo el que hace falta para la tarea.

| Rol | Para qué |
|---|---|
| Administrador del servicio de asistencia (Helpdesk Administrator) | Reset de contraseñas y cierre de sesiones de usuarios sin rol |
| Administrador de usuarios (User Administrator) | Altas, bajas y grupos |
| Administrador de licencias (License Administrator) | Asignar y quitar licencias |
| Administrador global (Global Administrator) | Todo; muy pocas cuentas |

Para este caso, Laura Gil (Helpdesk-N1) pasará a ser Administrador del servicio de asistencia

- En su ficha, Administrar roles, darle Administrador del departamento de soporte técnico.

![](https://imgur.com/ZdSiMJD.png)

- En una ventana privada, entrar en admin.microsoft.com como Laura y registrar MFA.
- Restablecer la contraseña de Grisel: debería dejar.

![](https://imgur.com/FO9ow5p.png)

- Intentar asignarle una licencia: no debería.

![](https://imgur.com/9Xk3MI4.png)

### Office 365 apps

Cuando un usuario tiene asignada una licencia m365, tiene varias formas de acceder a las apps del paquete: por la web (desde myaccount.microsoft.com -> Mis aplicaciones, o bien, descargando el paquete de office al ordenador.

**Instalación local**

Antes se descargaba un msi, ahora se descarga el OfficeSetup.exe que descarga la suite completa. 

- Desde myaccounts.microsoft.com

![foto](https://imgur.com/yMlLBaj.png)

- En la nueva página -> esquina superior derecha -> descargar -> en portal.office.com -> descargar Office

![foto](https://imgur.com/u0pyYbr.png)

O bien, se puede configurar para instalar solamente las apps deseadas. 
- En https://www.microsoft.com/en-us/download/details.aspx?id=49117 -> Download
- Ejecutar el .exe y extraerlo en C:\ODT.
- En la nueva carpeta, crear un XML `parameters.xml` con lo siguiente y quitar de ExcludedApp las apps que sí queremos instalar

```xml
<Configuration>
  <Add OfficeClientEdition="64" Channel="Current">
    <Product ID="O365BusinessRetail">
      <Language ID="es-es" />
      <ExcludeApp ID="Word" />
      <ExcludeApp ID="Access" />
      <ExcludeApp ID="Excel" />
      <ExcludeApp ID="Groove" />
      <ExcludeApp ID="Lync" />
      <ExcludeApp ID="OneDrive" />
      <ExcludeApp ID="OneNote" />
      <ExcludeApp ID="Outlook" />
      <ExcludeApp ID="OutlookForWindows" />
      <ExcludeApp ID="PowerPoint" />
      <ExcludeApp ID="Publisher" />
      <ExcludeApp ID="Teams" />
    </Product>
  </Add>
  <Display Level="Full" AcceptEULA="TRUE" />
</Configuration>
```
- Ejeuctar en CMD: `setup.exe /configure parameters.xml`
- Abrir las apps de office y abrir sesión.

![foto](https://imgur.com/P3vn4Nb.png)

## Exchange

Exchange es el servidor de correo y calendario de Microsoft: recibe, envía y guarda el correo, y gestiona calendarios, contactos y buzones compartidos. Se gestiona desde admin center -> panel izquierdo -> admin centers -> exchange

![foto](https://imgur.com/A1odqHc.png)

> Outlook es solo el cliente con el que el usuario accede a todo eso.

### Buzones compartidos

Es un buzón común que usan varias personas, cada una desde su propia cuenta. Sirve para direcciones de equipo como `soporte@` o `facturas@`: todos ven los mismos correos, saben qué está atendido y contestan con la misma dirección. En este caso, agregaremos a todo el equipo de soporte a un buzón compartido.

- En Exchange admin center -> Recipients -> Mailboxes -> Add a shared mailbox

![foto](https://imgur.com/MdoyYS6.png)

- Configurar los permisos: Abrir el buzón -> Delegation -> Configurar `Send As` y `Full Access` 

![foto](https://imgur.com/C1mTzoU.png)


| Permiso | Permite |
|---|---|
| **Read and manage (Full Access)** | Abrir, leer y borrar. No enviar |
| **Send as** | Enviar como `soporte`. No leer |

> Los usuarios necesitan licencia; la shared mailbox no, hasta 50 GB.

- Abrir la cuenta de uuario de soporte y verificar que aparece el buzón compartido (automapping)

![foto](https://imgur.com/FPT7ViW.png)

- En caso de que no funcione el automapping, añadirlo a mano: clic derecho sobre Inbox -> Add shared folder or mailbox y escribir soporte@decemberlab.onmicrosoft.com.

![foto](https://imgur.com/o3J8yCH.png)

### Alias

Un alias es una dirección adicional del mismo buzón: lo que envíes a ayuda@ llega a soporte@, sin crear otro buzón ni gastar licencia. Tampoco sirve para iniciar sesión por sí mismo ni tiene contraseña propia.

>Por defecto es para recibir: al responder, sale la dirección principal, salvo que se envíe expresamente desde el alias (Exchange Online lo permite si está activado en el tenant).

En este caso crearemos un alias `ayuda@` y `soportetecnico@` para el buzón compartido de soporte:

> OJO: si el objeto viene sincronizado desde AD, el alias se añade en proxyAddresses en dc1, no en la nube. En ADUC, con View > Advanced Features, abrir el usuario y en Attribute Editor > proxyAddresses añadir SMTP: con su dirección actual (principal) y smtp: con el alias (secundaria).

- En el Exchange admin center: Recipients > Mailboxes > soporte > Manage email address types y añadir ayuda@decemberlab.onmicrosoft.com.

![foto](https://imgur.com/S1voeTz.png)

- En Settings > Mail flow, activar Turn on sending from aliases y guardar. Afecta a todo el tenant, así que en una empresa esto lo decide un admin, no N1/N2.

![foto](https://imgur.com/PnkAC7B.png)

- Esperar a que se propague; puede tardar unas horas.
- Desde chachi, envíar un correo nuevo a ayuda@decemberlab.onmicrosoft.com.

![foto](https://imgur.com/J45aPfm.png)

- Como Laura, en Outlook on the web, abrir soporte y darle a Reply.

![foto](https://imgur.com/OJ2ENcA.png)

- En From (si no se ve, activarlo en Options > Show From), comprobar que pone ayuda@. Si pone soporte@, elegir Other email address y escribir el alias.

![foto](https://imgur.com/1b4BifC.png)

- En chachi, mirar la dirección del remitente en los detalles del mensaje, no solo el nombre, que puede seguir siendo el de soporte.

![foto](.png)

### Listas de distribución

Una lista de distribución es una dirección que reparte una copia a cada miembro. No tiene buzón propio: a diferencia de soporte, cada uno recibe el correo en su Inbox y responde como él mismo.

- En Exchange admin center: Recipients > Groups > Distribution list > Add a group.

![foto](https://imgur.com/DxewGX4.png)

- Ponerle nombre (Ej. Técnicos), con la dirección tecnicos@decemberlab.onmicrosoft.com y cloudadmin como owner.

![foto](https://imgur.com/WRDKMsi.png)

- Añadir a Laura, Pedro y Marta, y dejar sin marcar el acceso a remitentes externos.

![foto](https://imgur.com/s8E6onr.png)

- Desde chachi, envíar un correo a tecnicos@ y comprobar que le llega a laura.

![foto](https://imgur.com/AzlMm77.png)

- Envíar un correo desde correo externo (dirección gmail cualquiera por ejemplo): debería devolver un NDR de rechazo.

![foto](https://imgur.com/y7YXOY0.png)

- En la lista, en Settings, permitir remitentes externos y repetir el paso anterior.

![foto](https://imgur.com/EF3KIPl.png)



![](https://imgur.com/aApb0th.png)

#### Mail-enabled security

Si rellenamos en dc1 el atributo mail (o proxyAddresses) de un grupo., al sincronizar, un security group pasa a ser un mail-enabled security group. Los miembros se gestionan desde AD, así que sería automática en el sentido de que metes a alguien en el grupo y empieza a recibir el correo.

En este ejemplo definiremos una dirección de correo para el grupo Operaciones.

- En dc1, abrir Active Directory Users and Computers e ir a DECEMBER -> Groups -> GG_Operaciones -> pestaña General.
- En E-mail, escribir operaciones@decemberlab.onmicrosoft.com -> OK.

> OJO: si la dirección es @*.onmicrosoft.com, como en el lab, Exchange Online no la respeta y usa el nombre del grupo (GG_Operaciones@decemberlab.onmicrosoft.com). En producción, con dominio propio verificado, sí se aplica.

![foto](https://imgur.com/Q0NUccq.png)

- Esperar unos minutos a que sincronice Cloud Sync.
- En el Exchange admin center, ir a Recipients > Groups > Mail-enabled security y actualizar la lista. Comprobar la dirección que le ha quedado y que los miembros son los de AD.

![foto](https://imgur.com/snEJyJF.png)

- Desde Laura, envíar un correo a esa dirección y comprueba que le llega a chachi.

![foto](https://imgur.com/1waJCfF.png)

### Send on behalf

Send on Behalf permite a alguien enviar correo en representación de un buzón dejando claro quién lo escribió: el destinatario ve "_usuario on behalf of grupo_".

> Con Send As, en cambio, solo ve "soporte", como si lo enviara el propio buzón. Si un usuario tiene los dos, manda Send As.

En este caso, configuraremos a Pedro (del buzón compartido soporte) como send on behalf
- Quita a Pedro Ramos de Send as en la shared mailbox soporte.

![foto](https://imgur.com/nrwVVnX.png)

- En el Microsoft 365 admin center, ve a Teams & groups > Shared mailboxes > soporte > Send on behalf of permissions y añádelo.

![foto](https://imgur.com/w0kM8EA.png)

- Envía un correo de prueba en su nombre desde soporte.

![foto](https://imgur.com/Qep9BUY.png)

### Permisos de calendario

Cada usuario decide quién ve o modifica su calendario, con independencia de su cargo. Existen dos niveles de permisos: Ver y Edit (con Delegate incluido que acepta invitaciones). 

En este ejemplo, Pedro podrá modificar el de Laura, y Marta podrá ver los de ambos sin tocar nada.

#### Can edit

- Entrar en Outlook en la web como Laura -> Abrir **Calendar** -> clic derecho en su calendario -> elegir **Sharing and permissions**

    > OJO: Can edit permite modificar, pero no aceptar invitaciones en nombre de Laura; eso es solo de Delegate

  ![foto](https://imgur.com/q5KA32U.png)

- Escribir `Pedro Ramos`, elegir **Can edit** y pulsar **Share**

  ![foto](https://imgur.com/KcKVNWG.png)

- Entrar como Pedro y aceptar la invitación del correo

  ![foto](https://imgur.com/QG2JD7L.png)

- Modificar una cita de Laura para comprobarlo

  ![foto](https://imgur.com/4sJGYO2.png)

#### Solo ver

- Entrar como Laura y abrir **Calendar** -> clic derecho en su calendario -> Sharing and permissions -> Elegir Marta Soto -> Can view all details

  ![foto](https://imgur.com/tcbLCt6.png)

- Pulsar **Share**

  ![foto](https://imgur.com/1ifDAey.png)

- Entrar como Pedro y repetir el proceso -> Entrar como Marta y aceptar las dos invitaciones -> Abrir ambos calendarios e intentar mover una cita (no debe dejar)

  ![foto](https://imgur.com/acCZ3v4.png)



### Recuperación de correos

Para recuperar un correo eliminado, tanto eliminado (enviado a la papelera), como eliminado definitivamente basta con pulsar el botón Recover dentro de papelera (14 días de plazo)

![foto](https://imgur.com/IdFMDMY.png)

Esta función permite recuperar cualquier correo eliminado de las dos formas

![foto](https://imgur.com/7KDGg50.png)

#### Recuperación por admin

Una tercera opción sería si el usuario purga un correo también desde Recoverable Items (deja de verlo), pero sigue en una carpeta oculta (Purges) hasta que vence el plazo de 14 días. Funciona gracias a single item recovery, activado por defecto en Exchange Online.

> Antes hay que activar el rol Mailbox Import Export, que no trae nadie por defecto, ni siquiera el Global Administrator:  En Exchange admin center -> Roles -> Admin roles -> Organization Management -> añadir el rol Mailbox Import Export (puede tardar un rato en aplicarse)

![foto](https://imgur.com/4bA9WNK.png)

> Para ahorrar recursos, Microsoft crea los tenants con ciertos objetos (role groups, algunas directivas) compartidos a partir de una plantilla común, que puedes usar pero no modificar del todo. Se puede consultar con la propiedad `Get-OrganizationConfig | Format-List IsDehydrated`. Por defecto, viene en True, hay que modificar con `Enable-OrganizationCustomization` pero para que funcione hay que instalar el módulo `Install-Module ExchangeOnlineManagement`, habilitar la ejecución de scripts: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned`, luego conectarse `Connect-ExchangeOnline -UserPrincipalName cloudadmin@decemberlab.onmicrosoft.com`.

- Como Chachi, borrar un correo con Shift+Supr -> Recover items deleted from this folder -> seleccionarlo -> Purge
- Como cloudadmin: Recipients -> Mailboxes -> Chachi -> Others -> Recover deleted items -> filtrar -> seleccionar -> Recover

![foto](.png)

### Message trace

Es el seguimiento del correo en Exchange Online: te dice qué pasó con un mensaje. No muestra el contenido, solo remitente, destinatario, asunto, fecha y recorrido. Está en Exchange admin center -> Mail flow -> Message trace, y lo habitual es filtrar por remitente, destinatario y fechas.

![](https://imgur.com/kpAKTVl.png)

Para este tema, enviaremos un correo desde chachi a una dirección inexistente y buscaremos en el apartado Failed

- Enviar correo desde chachi a dirección inexistente

![foto](https://imgur.com/FDxhsJK.png)

- Comprobar que falló en el Message trace

![foto](https://imgur.com/qjCgSsT.png)






### Cuarentena

La cuarentena retiene correos sospechosos antes de que lleguen al buzón. El admin revisa el motivo y, si es legítimo, lo libera. Aquí se provoca con una regla de transporte.

- Entrar en Exchange admin center como `cloudadmin` -> **Flujo de correo** -> **Reglas** -> crear una regla

  ![foto](https://imgur.com/S486yOP.png)

- Condición: el asunto o el cuerpo incluye `virus` o `bomba` -> Acción: enviar el mensaje al buzón de cuarentena

  > OJO: afecta a toda la organización; usarla solo como prueba

  ![foto](https://imgur.com/NH1Ssub.png)

- Guardar la regla -> habilitarla desde **Reglas** -> esperar unos minutos

  > OJO: se crea deshabilitada

  ![foto](https://imgur.com/Wc7OIsq.png)

- Entrar como Chachi -> enviar a Pedro un correo con `bomba` en el asunto -> comprobar que Pedro no lo recibe

  ![foto](https://imgur.com/vLGZjSQ.png)

- Entrar como `cloudadmin` en security.microsoft.com/quarantine -> abrir el correo -> revisar **Motivo de la cuarentena** y **Nombre de la directiva**

> También puede hacerse desde message trace

  ![foto](https://imgur.com/mEwkTBa.png)

- Pulsar **Liberar correo electrónico** -> comprobar que llega a Pedro

  ![foto](https://imgur.com/9R5leC4.png)

- Deshabilitar la regla

  ![foto](https://imgur.com/emmzQ5U.png)


###  Reglas y forwarding

Una inbox rule actúa sobre los correos que cumplen una condición (mover, borrar, reenviar). El forwarding reenvía todo lo que llega al buzón y no aparece en la lista de reglas.

- Entrar como Chachi -> **Settings** -> **Mail** -> **Rules** -> **Add new rule** -> Condición **From** -> acción **Move to** -> elegir la carpeta -> **Save**

  ![foto](https://imgur.com/TtUt7Z0.png)


- Entrar como Chachi -> **Settings** -> **Mail** -> **Forwarding** -> activar el reenvío a Marta guardando copia -> **Save**

  > OJO: un reenvío que el usuario no reconoce puede indicar una cuenta comprometida; escalarlo

  ![foto](https://imgur.com/wgTWcr1.png)

## Seguridad de identidad






