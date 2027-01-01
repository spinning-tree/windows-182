## Contratar M365 Business Premium

1. Entrar en [Microsoft 365 Admin Center](https://admin.microsoft.com)
2. Iniciar sesión con la cuenta de administrador del tenant.
3. Acceder a Marketplace o, en la vista simplificada, a Facturación → Agregar más productos.
2. Buscar Microsoft 365 Empresa Premium.
3. Seguir el asistente.
4. Microsoft 365 aparecerá como producto

> Microsoft 365 incorpora automáticamente Microsoft Entra ID Free. No hay que contratar previamente una suscripción de Azure ni disponer de un dominio propio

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

![foto](https://imgur.com/IZoVVfz.png)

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

## Teams, Sharepoint y OneDrive

Microsoft Teams es el _hub_ central de colaboración de M365. Es una capa visual (un _front-end_) montada sobre servicios que ya existen en el tenant. Cuando creas un _team_ en Teams, en realidad M365 crea un **Microsoft 365 Group** en Entra ID que provisiona automáticamente:  
- Un buzón compartido del grupo en Exchange Online.  
- Un sitio de **SharePoint Online** para los archivos (cada canal del _team_ es simplemente una carpeta dentro de la biblioteca `Documents` de ese sitio).  
- Un calendario compartido y otros satélites como Planner o OneNote.

> En resumen: Teams es la interfaz donde la gente habla y se reúne, SharePoint es el disco duro de los equipos/departamentos, y OneDrive es el disco duro personal de cada usuario.

### Creación de un team en Teams

En este ejemplo crearemos un **Microsoft 365 Group** en Entra ID cuya pertenencia depende directamente del grupo `GG_Operaciones` sincronizado desde AD on-premises, y después montaremos el _team_ de Teams encima. Así, al añadir/quitar a alguien en `GG_Operaciones` desde `dc1`, Cloud Sync lo sube y el _team_ se actualiza solo.

> En Entra Id puedes crear un team directamente (se creará por debajo un grupo 365 automáticamente)

> En este ejemplo veremos una configuración Dynamic Membership (si añades/quitas miembros en DC se refleja en 365 y en Teams), pero es posible crear el team (o el grupo 365) _Operaciones_ y añadir miembros a mano también.

Seguidamente, crearemos un grupo 365 con pertenencia dinámica mapeado a un grupo existente en AD (Operaciones) basado en el atributo Department

- **Obtener el Object ID del grupo de AD en Entra ID**: En Entra admin center -> `Groups` -> `All groups` -> buscar `GG_Operaciones` -> abrir su ficha -> copiar el valor de `Object Id`

![foto](https://imgur.com/pLSzhtZ.png)

- **Crear el Microsoft 365 Group dinámico en Entra ID**:  `Groups` -> `All groups` -> `New group` -> `Group type: Microsoft 365` -> `Group name: Operaciones` -> `Membership type`: `Dynamic User`

![foto](https://imgur.com/WfM5Ogs.png)

- Hacer clic en `Add dynamic query` -> `Property: department` -> `Operator: Equals` -> `Value: Operaciones`

![foto](https://imgur.com/hg5KNY1.png)

- **Añadir Microsoft Teams encima del grupo creado**: Microsoft 365 admin center -> `Teams & groups` -> `Active teams & groups` -> pestaña `Teams & Microsoft 365 groups` -> marcar la casilla del grupo `Operaciones` -> `Agregar Teams` (`Add Teams`) en la barra superior.

![foto](https://imgur.com/RZNm8Zm.png)

- **Añadir un propietario:** En esta caso añadiremos a `chachi` como propietario del grupo porque `cloudadmin` no tiene licencia.  
- **Comprobar miembros**: En el grupo `Operaciones`-> `Pertenencia`-> Comprobar que aparecen todos los miembros de _GG_Operaciones_ (agregar miembros debe aparecer en gris)
- **Abrir Teams y comprobar SharePoint**: en Teams -> canal `General` -> pestaña `Shared` (antes `Files`) -> `Open in SharePoint`.

> La regla práctica: tema rápido y efímero -> **Chat**; trabajo continuo de un equipo con archivos ordenados -> **Canal**; comunicación abierta para toda la empresa -> **Community**.

![](https://imgur.com/YmgB5ep.png)

### Políticas de uso compartido

Cuando compartes un documento (generado en Teams o en tu carpeta propia de One Drive), se aplican las políticas de uso compartido de la organización (`SharePoint admin center` -> `Policies` -> `Sharing`).

![foto](https://imgur.com/2Ln6WvL.png)

Por debajo funciona como un **techo máximo por capas** en el que cada nivel solo puede restringir lo que permite el superior, nunca ampliarlo: **nivel de tenant** es el límite global; **nivel de OneDrive**; y **Nivel de enlace**: el usuario solo podrá elegir entre las opciones que hayan dejado abiertas las dos capas anteriores.

> Debajo de los deslizadores, en **Más configuraciones externas para compartir**, también puedes limitar el uso compartido por dominio (permitir solo `proveedor.com` o bloquear `gmail.com`); expiraciones de permisos, etc.

- **Si el tenant está en** _**Invitados existentes**_ **o** _**Solo los miembros de su organización**_**:** ningún miembro puede crear un invitado nuevo desde **Share** ni añadir a alguien de fuera en un sitio o archivo. Solo puede crearlo un administrador en **Entra ID**. Aunque también es necesario restringir esto a nivel de tenant en **Entra ID** (`External collaboration settings` -> _Guest invite settings_).
- **Si el tenant está en** _**Invitados nuevos y existentes**_**:** cuando un usuario comparte un archivo con `pepe@gmail.com`, **Microsoft 365 sí puede darlo de alta automáticamente como invitado en Entra ID** (si en **Entra ID** -> `External Identities` -> `External collaboration settings` está permitido que los miembros inviten externos, que viene activo por defecto).

#### External collaboration settings

**SharePoint** cierra la puerta de los archivos; **Entra ID** cierra la puerta de creación de invitados en todo el tenant.

![foto](https://imgur.com/whjQYrp.png)

- **`Guest invite settings`** **->** **`Anyone in the organization can invite guest users including guests and non-admins (most inclusive)`**: tal cual está, no solo cualquier usuario puede invitar a externos, sino que **incluso un propio invitado** podría invitar a otro. Si quieres que solo IT cree invitados en el tenant, tienes que bajarlo a **`Only users assigned to specific admin roles can invite guest users`**.  
- **`Guest user access`** **->** **`Guest user access is restricted to properties and memberships of their own directory objects (most restrictive)`**: La recomendada en producción es la más restrictiva (la tercera), para que un invitado no pueda enumerar la lista de usuarios, grupos o correos de tu empresa.  
- **`Collaboration restrictions`** **->** **`Allow invitations to be sent to any domain (most inclusive)`**: es el equivalente en Entra ID al filtro de dominios de SharePoint.

Cómo quedaría en la práctica:

- **Nivel de tenant**: (`SharePoint admin center -> Policies-> Sharing`): dejarlo en **Invitados nuevos y existentes (**_**New and existing guests**_**)** tanto en SharePoint como en OneDrive: los usuarios pueden compartir sus propios archivos de OneDrive o colaborar en sitios abiertos.
- **Nivel de sitio individual** (`share point -> Active sites -> Settings`): bajas a  _Only people in your organization_ en los sitios de departamentos sensibles. Aunque el tenant permita externos, esos sitios quedan completamente cerrados hacia fuera.  

> Un **sitio de SharePoint** es el contenedor web donde viven los archivos: sitios de comunicación (la intranet de la empresa: noticias, manuales); sitios de grupo (se crean automáticamente por cada grupo Teams)

![foto](https://imgur.com/bth34dw.png)





### One Drive y KFM

**KFM (Known Folder Move)** permite redirigir las carpetas locales del perfil de Windows (`Desktop`, `Documents`, `Pictures`) dentro de la carpeta sincronizada de OneDrive (En lugar de vivir en `C:\Users\jnavarro\Desktop`, pasan a `C:\Users\jnavarro\OneDrive - decemberlab\Desktop`.)

> Además, permite recuperar elementos borrados (`second-stage recycle bin`desde OneDrive web del usuario); y contar con historial de versiones (click derecho `Version history`)

![foto](https://imgur.com/1P49Bgl.png)




---
## Diagnóstico y seguridad básica

### ==🔴Phishing: reporte y contención básica

Cuando un usuario reenvía un correo sospechoso o ha hecho click al enlace, el objetivo es: **quitar el correo de en medio** antes de que otros lo abran y **contener la cuenta** si hubo clic. 

1. Reportar el correo y comprobar si hubo impacto
	- Indicar al usuario que no haga clic en enlaces ni descargue adjuntos -> reportar el mensaje desde Outlook con el botón `Report` -> `Report phishing` (no reenviarlo como correo normal, porque pierde cabeceras y puede disparar filtros) -> borrarlo de `Inbox`.
	- Abrir Microsoft Defender portal (`security.microsoft.com`) -> `Email & collaboration` -> `Explorer` (o `Review` -> `Submissions` si no hay licencia Defender Plan 2) -> buscar por `Sender`, `Subject` o `Recipient` -> identificar cuántos buzones recibieron el mismo correo.  
	- Si el correo llegó a más usuarios, seleccionarlo en `Explorer` -> `Take action` -> `Soft delete` (lo manda a `Deleted Items` / `Recoverable Items` para que no esté a la vista; `Hard delete` o purga permanente suele reservarse a N2/N3 si hace falta).  
	- Si el usuario no picó, añadir el dominio o la IP remitente en `Tenant Allow/Block Lists` (`security.microsoft.com` -> `Policies & rules` -> `Threat policies` -> `Tenant Allow/Block Lists`) -> `Domains & addresses` -> `Block`.  

2. Contención si el usuario hizo clic o metió credenciales
	- Abrir Microsoft Entra admin center -> buscar al usuario -> `Revoke sessions` (invalida todos los _refresh tokens_ activos y fuerza nuevo login en Outlook, Teams y navegador). Cambiar la contraseña sin revocar sesiones deja al atacante dentro hasta que caduque el token actual.  
	- En la ficha del usuario -> `Reset password` (o forzar cambio en AD on-premises si está sincronizado con Cloud Sync, ya que la contraseña real manda allí) -> ir a `Authentication methods` -> `Require re-register multifactor authentication` si pudo aprobar un prompt de MFA fraudulento.  
	- Revisar `Sign-in logs` del usuario (últimas 24–48 h) -> buscar accesos desde IPs, países o dispositivos desconocidos -> en Exchange Online, comprobar si hay reglas de bandeja de entrada o reenvíos sospechosos creados por el atacante (`Mailbox` -> `Inbox rules` / `Mail flow` -> `Forwarding`).
    
