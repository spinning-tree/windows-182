## Glosario básico

- **Entra ID**: Antes Azure AD, es el directorio de identidades en la nube de Microsoft. Es el equivalente de Active Directory, pero en la nube: guarda usuarios, grupos y dispositivos, y es contra lo que se autentica cualquiera que use M365 (Outlook, Teams, SharePoint...). 
- **Entra Connect**: Es un programa que se instala en un servidor del dominio que copia los usuarios y grupos de AD a Entra ID. Así los usuarios tienen una sola identidad: la de AD, replicada a la nube.

## Puente a la nube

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

- **Crear un tenant vacío en Azure / Entra ID**: dar de alta una cuenta en portal.azure.com o entra.microsoft.com. Con esto basta para tener un tenant con Entra ID Free (sin coste por usuario, hasta un límite de objetos muy alto).
- **Validar el dominio corporativo**: añadir un registro TXT o MX en el proveedor de DNS para que los usuarios sean @tuempresa.com en vez de @tuempresa.onmicrosoft.com.
- **Asignar licencias de Entra ID**: si se necesita más que el Free, comprar solo las licencias de Microsoft Entra ID P1 (para Conditional Access, grupos dinámicos, self-service password reset con writeback) o P2 (para Identity Protection y PIM), asignándolas por usuario sin pagar por Exchange, Teams ni Office.
- **AD On-Premises**: Si se tiene AD on-premises, instalar Microsoft Entra Connect Sync (o Cloud Sync) para sincronizar los usuarios desde el servidor local a la nube.

>Para aplicaciones externas (Google Workspace, Slack, Salesforce, VPNs, etc.), dar de alta en Entra ID > Enterprise applications mediante SAML o OIDC para centralizar el inicio de sesión (Single Sign-On, SSO) y el MFA en Entra ID.

## Sincronización con Entra ID

En este paso conectaremos Active Directory local con Microsoft Entra ID. Descargaremos Cloud Sync para sincronizar usuarios, grupos y hashes de contraseñas hacia la nube, permitiendo que los usuarios utilicen las mismas credenciales para acceder tanto a los recursos locales como a Microsoft 365, manteniendo Active Directory como origen de sus identidades.

>Para este ejemplo hemos creado un tenant en admin.microsoft.con con el nombre coincidente decemberlab.onmicrosoft.com, y un usuario cloudamind

### Connect Sync vs Cloud Sync
La principal diferencia de estos dos _directory sync engines_ es dónde reside la lógica de sincronización. Connect Sync es un servidor/servicio de sincronización clásico (pesado, con su propia base de datos SQL Express LocalDB y el motor _ADSync_ instalado en local). Cloud Sync ees un **agente ligero** (_lightweight provisioning agent_): el software instalado en el DC es solo un túnel mínimo que hace lo que le manda la nube, sin base de datos ni reglas locales.

> Cloud Sync **no sustituye a Entra Connect Sync** en todo. Por ejemplo, si despliegas hybrid entra connect para equipos de AD, necesitas Entra Connect.

#### Cloud Sync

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

#### Entra Connect


#### PHS vs Password Writeback

Por defecto, la sincronización entre un AD local y Entra ID va **en una sola dirección** (de abajo arriba):  
- **Password Hash Sync (PHS):** lee el hash de la contraseña en AD local y lo sube a Entra ID para que el usuario pueda iniciar sesión en Microsoft 365 con la misma clave.
- **Password Writeback:** abre el camino **de vuelta** (de arriba abajo). Cuando un usuario cambia o restablece su contraseña en la nube, Entra ID manda una orden al agente de Cloud Sync que tienes instalado en tu red; el agente usa los permisos de su gMSA (`pGMSA_c004bc62$`) para escribir esa nueva contraseña directamente en el objeto del usuario en tu Active Directory local y que siga funcionando en los equipos del dominio.
#### Módulo AADCloudSyncTools

Cloud Sync trae de serie un módulo de PowerShell (`AADCloudSyncTools`) para administrar y diagnosticar el agente. 

> Para ver la lista exacta de funciones: `Get-Command -Module AADCloudSyncTools

Para consultar los datos del agente: fecha de descubrimiento de dominio, valores FQDN y el id exacto del job (si queremos reiniciarlo o suspenderlo).
- **Importar el módulo:** `Import-Module "C:\Program Files\Microsoft Azure AD Connect Provisioning Agent\Utility\AADCloudSyncTools.psm1"` 
2. **Instalar prerequisitos:** `Install-AADCloudSyncToolsPrerequisites` (solo hace falta **la primera vez** en ese servidor; ya no tienes que repetirlo más).  
3. **Conectarte:** `Connect-AADCloudSyncTools -LoginHint cloudadmin@decemberlab.onmicrosoft.com`
4. **Consultar los jobs:** `Get-AADCloudSyncToolsJobSettings`.
## Seguridad de identidad

### MFA: registro, métodos y reset

Cuando un usuario inicia sesión en cualquier app de M365 (o cuando entras a `myaccount.microsoft.com`), Entra ID intercepta la petición, valida la contraseña y, antes de emitir el token de acceso, comprueba qué política de MFA aplica a esa cuenta.
#### Políticas MFA

**Security Defaults**: Viene activado por defecto (`Entra ID > Overview > Properties > Manage security defaults`). Obliga a todos los usuarios a registrarse en Microsoft Authenticator, pide MFA siempre a los administradores y bloquea _legacy authentication_. No permite excepciones por grupo ni por ubicación.  

![foto](https://imgur.com/TAQJ8Rk.png)

**Conditional Access** Se configura en `Entra ID > Conditional Access > Policies` con reglas tipo "si pasa X, exige Y". Por ejemplo: exigir MFA a todos los usuarios (o solo a un grupo), o pedirlo solo cuando se conecten desde fuera de la red de la oficina. 

> Para usarlo hay que desactivar antes Security Defaults.  

![foto](https://imgur.com/NHeRW34.png)

**Per-user MFA** (legacy): está en `Identity > Users > All users > Per-user MFA`. Es un toggle individual por usuario con tres estados (`Disabled`, `Enabled`, `Enforced`). No se recomienda usarlo si ya tienes Conditional Access, porque pisa la lógica de las políticas y no distingue contexto (pide MFA siempre, aunque estés en la oficina).
#### Authentication methods
Son las vías de autenticación que el administrador permite (`Entra ID > Authentication methods > Policies`): TAP, software token (Bitwarden), passkey (apple password), email OTP, etc.

Como ejemplo, configuraremos un TAP para Laura (con rol administrativo). 

1. **Generar el TAP para Laura:** `Entra ID > Users > All users > n1.laura > Authentication methods` y pulsar **+ Add authentication method**.  
2. Elegir **Temporary Access Pass** -> **Activation duration**: `60` minutos -> **One-time use** en **Yes** -> **Add**.  

![foto](https://imgur.com/zIXKd0Q.png)

3. En ventana privada -> `https://aka.ms/mfasetup` -> `n1.laura@decemberlab.onmicrosoft.com`-> ingresar TAP

![foto](https://imgur.com/W0ILC18.png)

> Los logs de registro los encuentras en: `Entra ID -> Identity -> Monitoring & health -> Sign-in logs -> Authentication Details`

> El correo electrónico (Email OTP) no vale como MFA para usuarios (solo SSPR). SMS y llamadas de voz suelen evitarse como MFA por seguridad
#### Re-register MFA
Es el botón de "borrón y cuenta nueva" que borra los MFA registrados de un usuario (asociaciones de Microsoft Authenticator, tokens OATH y teléfonos) y le exige un nuevo registro (`aka.ms/mfasetup`).

> `Entra ID > Users > [Usuario] > Authentication methods`

![foto](https://imgur.com/In1tlM7.png)

  
> **No resetea la contraseña:** el usuario sigue entrando con su contraseña de siempre; lo único que se borra es el segundo factor.  
#### Conditional Access

**Conditional Access** sustituye a **Security Defaults** y permite definir de forma explícita a quién se le exige MFA, en qué aplicaciones y con qué excepciones

En este ejemplo, crearemos una policy para exigir MFA a todos los usuarios de soporte que accedan desde un navegador en Windows

- **Desactivar Security Defaults**: `entra.microsoft.com` -> `Identity` -> `Overview` -> `Properties` -> pulsar **Manage security defaults** -> cambiar a **Disabled** -> elegir un motivo y pulsar **Save**.
- **Desactivar la política de Microsoft** : Microsoft crea 4 políticas predefinidas (quitaremos la de `All users` porque la vamos a crear manual): **Multifactor authentication for all users** (`Created by: MICROSOFT`) -> cambiar `Enable policy` a **Off** -> pulsar **Save**.

![foto](https://imgur.com/8LJws8J.png)
  
- **Crear la política de MFA**: `Conditional Access` -> `Policies` -> pulsar **+ New policy** -> asignar un nombre descriptivo 
- En `Assignments` -> `Users` -> `Include`, marcar los `Helpdesk-n1` y `Helpdesk-N2`

![foto](https://imgur.com/3V18fZH.png)

> En el día a día, una cuenta break-glass está excluida de todo MFA. Esta cuenta  debe llevar una contraseña larguísima, aleatoria, sin usar en el día a día y con alertas en **Audit/Sign-in logs** por si alguien intenta entrar con ella.
  
- En `Target resources` -> `Include`, seleccionar **All cloud apps** (o **All resources (formerly 'All cloud apps')**, según aparezca en pantalla).  
- **`Conditions`** **(para SO y navegador):** pulsa en `0 conditions selected` y configura dos bloques:  
- **`Device platforms`****:** `Configure: Yes` -> `Include` -> `Select device platforms` -> marca **Windows** (dejando **macOS** desmarcado).  
- **`Client apps`****:** `Configure: Yes` -> marca solo **Browser** y desmarca el resto.
- En `Access controls` -> `Grant`, marcar **Grant access** -> marcar **Require multifactor authentication** -> pulsar **Select**.  
- Abajo, en `Enable policy`, seleccionar **On** (en producción real se empieza siempre en `Report-only` para auditar en los _Sign-in logs_ antes de bloquear) -> pulsar **Create**.
### SSPR

**SSPR (Self-Service Password Reset)** es la función de **Microsoft Entra ID** que permite a los usuarios restablecer o desbloquear su propia contraseña desde la nube.

En este ejemplo, activaremos SSPR para los usuarios cloud y los híbridos (sincronizados desde AD on-premises).

- Ir a `entra.microsoft.com` -> `Users` -> `Password reset` -> `Properties` -> marcar **All** (o **Selected** si quieres acotarlo a un grupo concreto mientras pruebas) -> pulsar **Save**.
- Ir a `Password reset` -> `Authentication methods` -> fijar `Number of methods required to reset` en `1` (o `2` en producción) -> marcar los métodos permitidos (**Email**, **Mobile phone**, **Mobile app code**, etc.) -> pulsar **Save**.
  
> Aquí sí sirve **Email** porque es un flujo de SSPR, no de MFA. 
  
- Verificar la integración on-premises (Password writeback en Cloud Sync): `Password reset` -> `On-premises integration` -> marcar **Enable password write back for synced users**  y **Write back passwords wirh Microsoft Entra Connect cloud sync** -> **Save**

> Si usas **Entra Cloud Sync**, **Password hash sync** se activa en la configuración de `Cloud sync`, pero **Password writeback** se activa en `Password reset` -> `On-premises integration` (marcando las opciones de Cloud Sync), siempre que la gMSA del agente tenga permisos de **Reset Password** y **WriteProperty** en la OU de AD.
  
![foto](https://imgur.com/jHW2VIu.png)
- Opcional para usuarios de escritorio Windows: en `On-premises integration`, marcar **Allow users to unlock accounts without resetting their password** -> elegir `Yes` si quieres que también puedan desbloquear cuentas bloqueadas por intentos fallidos en AD.

### Sign-in logs

Los **Sign-in logs** de Microsoft Entra ID te dicen exactamente en qué paso del pipeline de autenticación se rompió el inicio de sesión: si falló la credencial, el MFA, una política de Conditional Access o el dispositivo.

- Abrir Microsoft Entra admin center -> `Monitoring & health` -> `Sign-in logs` -> filtrar por `User` o `Status: Failure` y ajustar el rango de fechas (por defecto son las últimas 24 h).
  
> Si el usuario falla en Outlook o Teams sin que le salga la pantalla de login, mirar también la pestaña `User sign-ins (non-interactive)` porque los tokens caducados o revocados aparecen ahí.  
  
- Hacer clic en la fila con `Status: Failure` -> revisar la pestaña `Basic info` -> anotar `Sign-in error code`, `Failure reason` y `Application` (el servicio concreto donde falló).
  
> Los códigos más habituales en soporte son **50126** (contraseña incorrecta o no sincronizada), **50053** (cuenta bloqueada por Smart Lockout) y **53003** (bloqueado por Conditional Access).  
  
![foto](https://imgur.com/uEnASCF.png)

- Ir a la pestaña `Authentication Details` -> comprobar qué paso se completó y en cuál murió el flujo (por ejemplo, contraseña válida pero MFA denegado o no registrado).  
- Si el fallo apunta a políticas, abrir la pestaña `Conditional Access` -> identificar qué directiva aparece en estado `Failure` -> hacer clic en su nombre para ver qué condición (`Location`, `Device state`, `App`) bloqueó el acceso.
 
 > Si una directiva está en `Report-only`, no ha bloqueado al usuario; el fallo real estará en otra fila o en otra pestaña.  
  
- Revisar `Device info` y `Location` -> confirmar si el equipo figura como `Compliant` / `Managed` o si la IP/país coincide con lo esperado (útil para descartar bloqueos por ubicación o intentos de phishing).  

> Si hace falta buscar el código de error exacto en [Microsoft Learn - Entra ID error codes](https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes) -> copiar el `Sign-in error code` y verificar si requiere resetear contraseña, re-registrar MFA o escalar a N3 por ajuste de política.

## Intune y endpoints

