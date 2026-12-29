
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

## Seguridad de identidad

