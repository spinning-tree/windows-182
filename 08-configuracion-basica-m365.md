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

## Adquiriendo un tenant

aadadd

>Al momento de escribir esta guía, se puede comprobar manualmente si existe o no el dominio en m365. Ejemplo: (https://login.microsoftonline.com/getuserrealm.srf?login=test@decemberlab.onmicrosoft.com&json=1)












