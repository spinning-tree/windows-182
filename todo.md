# Apuntes completos


---

## Archivo: README.md

# windows-182

Chuleta de configuración de windows server


---

## Archivo: comandos/macos.md

# macOS

## Sistema

|Comando|Qué hace|
|---|---|
|**sw_vers**|Versión de macOS|
|**sudo shutdown** {**-r** \| **-h**} **now**|Reinicia (**-r**) o apaga (**-h**) el sistema|
|**top -o** {**cpu** \| **mem**}|Procesos ordenados por CPU o memoria (**q** para salir)|
|**diskutil list**|Discos y particiones|
|**man** _comando_|Manual del comando (**/** _texto_ busca, **q** sale)|

## Conectividad

|Comando|Qué hace|
|---|---|
|**ifconfig** _interfaz_|Muestra detalles de una interfaz en concreto|
|**ping** [**-c** _n_] _ip_|Prueba conectividad IP (ICMP)|
|**traceroute** _ip_|Saltos hasta el destino|
|**arp -a**|Tabla ARP|
|**nc -vz** _ip_ _puerto_|Comprueba si un puerto TCP remoto está abierto|
|**lsof -iTCP -sTCP:LISTEN -n -P**|Puertos que están escuchando en el propio Mac|
|**curl -I** _url_|Pide solo las cabeceras HTTP (para probar un servicio web)|
|**ssh** _usuario_@_ip_|Conexión SSH (por ejemplo, al Proxmox)|

## DNS

|Comando|Qué hace|
|---|---|
|{**nslookup** \| **dig**} _nombre_|Resuelve un nombre; **dig** da más detalle|
|**networksetup -getdnsservers** _"servicio"_|Muestra los DNS configurados en el servicio|
|**sudo networksetup -setdnsservers** _"servicio"_ {_ip_dns_ ... \| **empty**}|Cambia los DNS; **empty** vuelve a los de DHCP|
|**sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder**|Vacía la caché DNS|

## Rutas

|Comando|Qué hace|
|---|---|
|**netstat -rn** [**\| grep** _texto_]|Tabla de rutas activa, opcionalmente filtrada|
|**route -n get** _ip_destino_|Indica qué ruta, gateway e interfaz usaría para llegar a ese destino|
|**sudo route -n add -net** _red/prefijo_ _gateway_|Añade una ruta **temporal** (se pierde al reiniciar)|
|**sudo route -n delete -net** _red/prefijo_|Borra una ruta temporal|
|**networksetup -getadditionalroutes** _"servicio"_|Muestra las rutas **persistentes** guardadas para ese servicio|
|**sudo networksetup -setadditionalroutes** _"servicio"_ [_red_ _máscara_ _gateway_] ...|Define rutas persistentes. **Sustituye** las existentes; sin argumentos, las borra todas|

---

## Archivo: comandos/powershell.md

# pipelines

Un pipeline es una cadena de montaje: el símbolo "|" pasa la salida de un comando (objetos) al siguiente.

> **esquema habitual:** obtener → filtrar → ordenar → seleccionar → mostrar, exportar o actuar.

| Cmdlet PowerShell                                                                                               | Para qué sirve                                   |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| **Get-Service** \| **Where-Object** { $_.**Status** **-eq** '_Stopped_' }                            | Filtrar por una condición                        |
| **Get-Process** \| **Sort-Object** **CPU** **-Descending**                                           | Ordenar por tiempo de CPU acumulado (no % de uso) |
| **Get-Process** \| **Select-Object** **-First** _5_ **Name**, **Id**                                 | Elegir objetos y propiedades                      |
| **Get-Service** \| **Measure-Object**                                                                | Contar objetos                                    |
| **Get-Service** \| **ForEach-Object** { $_.**Name** }                                                | Ejecutar algo por cada objeto                     |
| **Get-Service** **-Name** _Spooler_ \| **Restart-Service** **-WhatIf**                               | Simular una acción sin ejecutarla                |
| **Search-ADAccount** **-LockedOut** **-UsersOnly** \| **Select-Object** **Name**, **SamAccountName** | Listar usuarios bloqueados                        |
| **Get-ADUser** **-Filter** 'Enabled -eq $false' \| **Select-Object** **Name**, **SamAccountName**    | Listar usuarios deshabilitados                    |
| **Get-Service** \| **Export-Csv** **-Path** _ruta_ **-NoTypeInformation**                            | Exportar a CSV                                    |
| **Select-Object @{Name=**'*columna*'**; Expression={** *cálculo con $_* **}}**  | Columna calculada |
| **[math]::Round(** *valor*, *decimales* **)** |   Redondear |
| **Format-Table** { **-AutoSize** \| **-Wrap** } |   Ajustar columnas o mostrar el texto completo |
| **Write-Host** *texto* [**-ForegroundColor** *color*] [**-BackgroundColor** *color*] | Mostrar en pantalla (no va al pipeline) |
| **[pscustomobject]@{** *propiedad* **=** *valor* **}** |  Crear un objeto con columnas propias |
| *objetos* \| **Export-Csv** *ruta* **-NoTypeInformation -Append** |  Añadir filas a un CSV existente |
| **Import-Csv** *ruta* |   Leer un CSV como objetos |
| **@( comando ).Count**	|	Contar resultados aunque haya solo uno |
| **Where-Object { -not $_.atributo }** | Filtra por atributo vacío
| *comando* ... **-ErrorAction [Stop\|Continue\|SilentlyContinue]** | Convierte los errores no terminantes en terminantes (puedes capturarlos con **try/catch**);muestra el error y sigue; sigue sin mostrar nada |
| **Write-Warning** *texto* | Mostrar un aviso sin detener el script |

- **Filtra a la izquierda:** si el primer comando permite filtrar (**-Name**, **-Filter**), úsalo antes que **Where-Object**; suele ser más eficiente.
- **Format-Table y Format-List van al final:** devuelven objetos de formato, así que no los pongas antes de **Export-Csv**.
- **No todo encadena:** el segundo comando debe aceptar la entrada, por valor (tipo de objeto) o por nombre de propiedad. Compruébalo con **Get-Help** _cmdlet_ **-Full**.
- **Antes de modificar:** ejecuta primero sin la acción para ver qué objetos salen y después usa **-WhatIf**, si el cmdlet lo admite.

# scripting básico

Un script es un archivo **.ps1** con comandos que se ejecutan en orden.

## Variables y datos


| Cmdlet PowerShell                                             | Para qué sirve                                                                   |
| -------------------------------------------------- | --------------------------------------------------------------------------------- |
| **$**_nombre_ **=** _valor_                        | Guardar un valor o el resultado de un comando                                     |
| **$**_lista_ **= @(** _valor1_**,** _valor2_ **)** | Crear un array (lista)                                                            |
| **$**_nombre_ **= Read-Host** '_mensaje_'          | Pedir un dato al usuario                                                          |
| **Write-Output** "Hola $_nombre_"                  | Enviar texto a la salida; las comillas dobles expanden variables y las simples no |

## Operadores


| Cmdlet PowerShell                                   | Para qué sirve                                 |
| ---------------------------------------- | ----------------------------------------------- |
| **-eq** \| **-ne**                       | Igual\| distinto                                |
| **-gt** \| **-ge** \| **-lt** \| **-le** | Mayor\| mayor o igual \| menor \| menor o igual |
| **-like**                                | Comparar con comodines como *                   |
| **-match**                               | Comparar con expresiones regulares              |
| **-and** \| **-or** \| **-not**          | Y\| o \| negación                              |
| **-in**          |  Busca en una colección (Ej: `-in 2,3,4`)                              |

> En texto, estas comparaciones no distinguen mayúsculas de minúsculas.

## Condiciones y bucles


| Cmdlet PowerShell                                                                                                             | Para qué sirve                                         |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| **if (** _condición_ **) {** _acción_ **} elseif (** _condición_ **) {** _acción_ **} else {** _acción_ **}** | Decidir según condiciones                              |
| **switch (** _valor_ **) {** _caso_ **{** _acción_ **} default {** _acción_ **} }**                              | Elegir entre varios casos                               |
| **foreach (** _\$elemento_ **in**  _$lista_ **) {** _acción_ **}**                                                | Recorrer una lista                                      |
| **for (** _inicio_**;** _condición_**;** _incremento_ **) {** _acción_ **}**                                     | Repetir usando un contador                              |
| **while (** _condición_ **) {** _acción_ **}**                                                                   | Repetir mientras se cumpla; comprueba antes             |
| **do {** _acción_ **} while (** _condición_ **)**                                                                | Ejecutar al menos una vez y repetir mientras se cumpla  |
| **do {** _acción_ **} until (** _condición_ **)**                                                                | Ejecutar al menos una vez y repetir hasta que se cumpla |

> **foreach** es una instrucción del lenguaje; **ForEach-Object** procesa objetos dentro de un pipeline.

## Errores y ejecución


| Cmdlet PowerShell                                                             | Para qué sirve                                                                                                     |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **try {** _acción_ **} catch { $_.Exception.Message }**             | Capturar errores de terminación; en cmdlets, añade**-ErrorAction Stop** para convertir sus errores no terminantes |
| **#** _comentario_                                                  | Documentar el código                                                                                               |
| **Get-ExecutionPolicy** **-List**                                   | Ver la política de ejecución por ámbito                                                                          |
| **Set-ExecutionPolicy** **RemoteSigned** **-Scope** **CurrentUser** | Permitir scripts locales para tu usuario; a los descargados marcados les exige firma. Una GPO puede prevalecer      |

> La política de ejecución no es una barrera de seguridad.

## Funciones


| Cmdlet PowerShell                                                                               | Para qué sirve                                                                                                                                                                          |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **function** _Verbo-Sustantivo_ **{** _código_ **}**                                    | Crear una función con nombre estándar de PowerShell                                                                                                                                    |
| **param (** [**\[**_tipo_**\]**] **$**_Nombre_ [**=** _valor_] **)**                     | Definir las entradas, con tipo y valor por defecto opcionales                                                                                                                            |
| **\[**_tipo_**\[\]\]$**_Nombre_                                                          | El parámetro admite una lista de valores                                                                                                                                                |
| **\[Parameter(Mandatory=$true)\]**                                                       | Obligar a pasar el parámetro (lo pide si falta)                                                                                                                                         |
| **\[Parameter(ValueFromPipeline=$true)\]**                                               | Recibir objetos encadenados con\|                                                                                                                                                        |
| **\[Parameter(Mandatory=$true, ValueFromPipeline=$true)\]**                              | Exigir el parámetro y permitir recibirlo por pipeline                                                                                                                                   |
| **\[Parameter(ValueFromPipelineByPropertyName=$true)\]**                                 | Tomar del objeto del pipeline la propiedad que se llame como el parámetro                                                                                                               |
| **{** _código_ **}**                                                                    | Sin**begin**/**process**/**end**, se ejecuta una vez por llamada; con pipeline process se repite por cada elemento que llega mientras begin y end corren una sola vez (antes y después) |
| [**begin {** _preparar_ **}**] **process {** _procesar_ **}** [**end {** _cerrar_ **}**] | Para pipeline:**process** se repite por cada elemento; **begin** y **end** se ejecutan una vez, antes y después                                                                         |
| [**return**] _valor_                                                                     | Enviar a la salida (sale todo lo no capturado).**return** solo hace falta para salir antes del final                                                                                     |
| _Verbo-Sustantivo_ **-**_Nombre_ _valor_                                                 | Ejecutar pasando parámetros por nombre; más claro y permite cambiar el orden                                                                                                           |
| _Verbo-Sustantivo_ _valor1_ [_valor2_]                                                   | Ejecutar pasando parámetros por posición, en el orden de**param** y sin comas                                                                                                          |

> Las líneas **\[Parameter()\]** van dentro de **param ( )**, justo antes del parámetro al que afectan.


# comandos

## ayuda


| Cmdlet PowerShell                                   | Ejecutable / CMD | Para qué sirve                                               |
| --------------------------------------------------- | ---------------- | ------------------------------------------------------------- |
| **Get-Command** _patrón_ **[-Syntax]**             | —               | Busca comandos por nombre (por ejemplo,`*ADUser*`)            |
| **Get-Help** _cmdlet_ [**-Examples**] [**-Online**] | _comando_ **/?** | Muestra la ayuda;**-Examples** muestra ejemplos en PowerShell |
| **Get-Help** *cmdlet* **-Parameter** *nombre* |  | Ayuda de un solo parámetro |
| _comando_ \| **Get-Member**                         | —               | Ver el tipo de objeto, sus propiedades y métodos             |
| **Update-Help** [**-UICulture** *en-US*] |  | Descarga los archivos de ayuda |

## equipo y sistema


| Cmdlet PowerShell                                                          | Ejecutable / CMD                                                 | Para qué sirve                                                                                                  |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
|                                                                            | **whoami** [**/groups** \| **/priv** **/all**]                   | Muestra tu usuario; con**/groups**, grupos y nivel obligatorio; con**/priv**, privilegios,**/all** todo de golpe |
|                                                                            | **hostname**                                                     | Muestra el nombre del equipo                                                                                     |
| **Get-HotFix** [**-Id** _KB..._]                                         |                                                                  | Lista actualizaciones instaladas                                                                                 |
| **Restart-Computer** [**-ComputerName** _equipo_] [**-Force**] [**-Wait**] | **shutdown /r /t** _segundos_ [**/f**] [**/m** **\\\\**_equipo_] | Reinicia el equipo local o remoto;**-Wait** solo sirve en remoto                                                 |
| **Stop-Computer** [**-ComputerName** _equipo_] [**-Force**]                | **shutdown /s /t** _segundos_ [**/f**] [**/m** **\\\\**_equipo_] | Apaga el equipo local o remoto                                                                                   |
| —                                                                         | **shutdown /a** [**/m** **\\\\**_equipo_]                        | Cancela un reinicio o apagado pendiente durante el retardo                                                       |
| —                                                                         | **quser** [**/server:**_equipo_]                                 | Lista quién tiene sesión de escritorio en el equipo                                                            |
| —                                                                         | **logoff** _id_ [**/server:**_equipo_]                           | Cierra una sesión concreta (el_id_ sale de quser)                                                               |
| **Start-Process** _programa_ **-Verb RunAs**                               | —                                                               | Lanza el programa elevado; UAC pide confirmación a un admin o credenciales a un usuario estándar               |
| **Start-Process** _programa_ **-Credential** _dominio\usuario_             | **runas /user:**_dominio\usuario_ _programa_                     | Lanza el programa como otro usuario, sin elevarlo                                                                |

## servicios y procesos

| Cmdlet PowerShell                                                                       | Ejecutable / CMD                                                               | Para qué sirve                                                                         |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| **Get-Service** [_nombre_]                                                              | **sc.exe query** [_nombre_]                                                    | Muestra el estado de los servicios                                                      |
| {**Start-Service** \| **Stop-Service** \| **Restart-Service**} _nombre_                 | {**net start** \| **net stop**} _servicio_                                     | Arranca, detiene o reinicia un servicio;**net** no tiene opción de reinicio            |
| **Set-Service** _nombre_ **-StartupType** {**Automatic** \| **Manual** \| **Disabled**} | **sc.exe config** _nombre_ **start=** {**auto** \| **demand** \| **disabled**} | Cambia el tipo de inicio de un servicio                                                 |
| **Get-Process** [_nombre_]                                                              | **tasklist**                                                                   | Muestra los procesos en ejecución                                                      |
| **Get-Process -IncludeUserName**                                                        | **tasklist /v**                                                                | Muestra los procesos con su propietario; el cmdlet requiere elevación                  |
| **Stop-Process** {**-Name** _proceso_ \| **-Id** _pid_} [**-Force**]                    | **taskkill** {**/im** _proceso_**.exe** \| **/pid** _pid_} [**/f**]            | Cierra procesos; en**taskkill**, **/f** fuerza la terminación                          |
| **Get-Process \| Sort-Object WorkingSet64 -Descending \| Select-Object -First** _10_    | **taskmgr**                                                                    | Localiza los procesos que más memoria usan;**taskmgr** abre el Administrador de tareas |
| **Get-CimInstance Win32_Service -Filter** "State='Running'" \| **Select-Object Name,ProcessId** | | Servicios en ejecución con su PID (Si le añades **Where-Object** { $_.**ProcessId** **-eq** $proceso.**Id** } te da el servicio de ese proceso) |
| **Get-MpComputerStatus** | | Estado de Defender: protección y últimos análisis |
| **Get-HotFix** \| **Sort-Object InstalledOn -Descending** | | Últimas actualizaciones instaladas |



## reparación del sistema


| Cmdlet PowerShell                                                            | Ejecutable / CMD                                              | Para qué sirve                                                                                      |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| —                                                                           | **sfc /scannow**                                              | Comprueba y repara archivos del sistema                                                              |
| **Repair-WindowsImage -Online -RestoreHealth**                               | **DISM /Online /Cleanup-Image /RestoreHealth**                | Repara el almacén que usa**sfc**; después ejecuta **sfc /scannow**                                 |
| **Repair-Volume -DriveLetter** _letra_ {**-Scan** \| **-OfflineScanAndFix**} | **chkdsk** _unidad_**:** [**/f**]                             | Comprueba (**-Scan** o sin **/f**) o repara el sistema de archivos (**-OfflineScanAndFix** o **/f**) |
| **Export-WindowsDriver -Online -Destination** _ruta_                         | **DISM /Online /Export-Driver /Destination:**_ruta_           | Exporta los controladores de terceros                                                                |
| —                                                                           | **pnputil /add-driver** _ruta_\\\\*.inf **/subdirs /install** | Añade e instala los controladores exportados que correspondan al equipo                             |

## diagnóstico y hardware


| Cmdlet PowerShell                            | Ejecutable / CMD                                      | Para qué sirve                                                                                                  |
| -------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Get-CimInstance Win32_ComputerSystem**     | —                                                    | Muestra fabricante, modelo y RAM física utilizable (en bytes)                                                   |
| **Get-CimInstance Win32_BIOS**               | —                                                    | Muestra la versión de BIOS y el número de serie                                                                |
| **Get-CimInstance Win32_Processor**          | —                                                    | Muestra modelo, núcleos y carga de la CPU                                                                       |
| **Get-CimInstance Win32_OperatingSystem**    | **systeminfo**                                        | Muestra la RAM total y libre (el cmdlet, en KB)                                                                  |
| **Get-CimInstance Win32_PhysicalMemory**     | —                                                    | Muestra los módulos de RAM, su capacidad y velocidad                                                            |
| **Get-CimInstance Win32_Battery**            | —                                                    | Muestra el porcentaje de carga de la batería                                                                    |
| —                                           | **powercfg /batteryreport** [**/output** _ruta.html_] | Genera un informe para comparar la capacidad de diseño con la de carga completa                                 |
| **Get-PhysicalDisk**                         | —                                                    | Muestra el disco a nivel de hardware: tipo (SSD/HDD) y estado de salud                                           |
| **Get-Disk**                                 | **diskpart** → **list disk**                         | Muestra los discos que usa Windows: número y estado; el cmdlet indica además el estilo de partición (GPT/MBR) |
| **Get-Volume** [**-DriveLetter** _letra_]    | **fsutil volume diskfree** _unidad_**:**              | Muestra el espacio libre de los volúmenes; el cmdlet añade letra, sistema de archivos y estado                 |
| **Get-PnpDevice -PresentOnly -Status Error** | **pnputil /enum-devices /problem**                    | Lista dispositivos con problemas                                                                                 |
| **(Get-CimInstance Win32_OperatingSystem).LastBootUpTime** | **systeminfo** | Fecha del último arranque |

## archivos y carpetas


| Cmdlet PowerShell                                                                            | Ejecutable / CMD                              | Para qué sirve                                                                             |
| -------------------------------------------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Get-Location**                                                                             | **cd**                                        | Muestra la carpeta actual                                                                   |
| **Set-Location** _ruta_                                                                      | **cd /d** _ruta_                              | Cambia de carpeta (**/d** permite cambiar también de unidad)                               |
| **Get-ChildItem** [_ruta_] [**-Force**] [**-Recurse**]                                       | **dir** [_ruta_] [**/a**] [**/s**]            | Lista el contenido, con ocultos o subcarpetas si se indica                                  |
| **(Get-ChildItem** _ruta_ **-Recurse -File -Force \| Measure-Object Length -Sum).Sum / 1GB** | **dir** _ruta_ **/s /a**                      | Calcula el tamaño de una carpeta                                                           |
| **New-Item** _ruta_ **-ItemType Directory**                                                  | **mkdir** _ruta_                              | Crea una carpeta                                                                            |
| **New-Item** _archivo_ **-ItemType File**                                                    | **type nul >>** _archivo_                     | Crea un archivo vacío; si ya existe, ninguno borra su contenido (el cmdlet da error)       |
| **Set-Content** _archivo_ _"texto"_                                                          | **echo** _texto_ **>** _archivo_              | Escribe el texto y**sobrescribe** el contenido                                              |
| **Add-Content** _archivo_ _"texto"_                                                          | **echo** _texto_ **>>** _archivo_             | Añade el texto al final                                                                    |
| **Copy-Item** _origen_ _destino_ [**-Recurse**]                                              | **copy** _origen_ _destino_                   | Copia archivos; para árboles de carpetas en CMD, usa**robocopy** _origen_ _destino_ **/e** |
| **Move-Item** _origen_ _destino_                                                             | **move** _origen_ _destino_                   | Mueve archivos o carpetas                                                                   |
| **Rename-Item** _ruta_ _nombre_                                                              | **ren** _ruta_ _nombre_                       | Cambia el nombre                                                                            |
| **Remove-Item** _ruta_ [**-Recurse**]                                                        | {**del** _archivo_ \| **rmdir /s** _carpeta_} | Borra archivos o carpetas sin pasar por la papelera                                         |
| **Get-Content** _archivo_ [**-Tail** _n_] [**-Wait**]                                        | **type** _archivo_                            | Muestra un archivo;**-Tail** y **-Wait** permiten seguir sus últimas líneas               |
| —                                                                                           | **edit** _archivo_                            | Edita texto en la terminal (si está disponible)                                            |
| **Select-String -Path** _archivo_ **-Pattern** _"texto"_                                     | **findstr /i** _"texto"_ _archivo_            | Busca texto sin distinguir mayúsculas                                                      |
| **Get-ChildItem** *ruta* **-Recurse -File -Force** [**-ErrorAction SilentlyContinue**] \| **Sort-Object Length -Descending** \| **Select-Object -First** *n* |  | Archivos más grandes, ocultos incluidos y sin errores de acceso |

## optional features


| Cmdlet PowerShell                                                          | Ejecutable / CMD                                                   | Para qué sirve                                                                              |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| **Get-WindowsCapability -Online -Name** _patrón_                          | **DISM /Online /Get-Capabilities**                                 | Muestra el estado de las características a petición (p. ej.,`RSAT*`); DISM las lista todas |
| **Add-WindowsCapability -Online -Name** _característica_                  | **DISM /Online /Add-Capability /CapabilityName:**_característica_ | Instala una característica a petición                                                      |
| **Get-WindowsOptionalFeature -Online** [**-FeatureName** _nombre_]         | **DISM /Online /Get-Features**                                     | Lista las características opcionales y su estado                                            |
| **Enable-WindowsOptionalFeature -Online -FeatureName** _nombre_ [**-All**] | **DISM /Online /Enable-Feature /FeatureName:**_nombre_ [**/All**]  | Activa una característica; con**All**, también sus características superiores necesarias  |
| **Disable-WindowsOptionalFeature -Online -FeatureName** _nombre_           | **DISM /Online /Disable-Feature /FeatureName:**_nombre_            | Desactiva una característica                                                                |
| —                                                                         | **OptionalFeatures**                                               | Abre la ventana «Activar o desactivar las características de Windows» (cliente)           |

## cuentas y grupos


| Cmdlet PowerShell                                                                                  | Ejecutable / CMD                                               | Para qué sirve                                                  |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------- |
| **Get-LocalUser** [_nombre_]                                                                       | **net user** [_usuario_]                                       | Ver usuarios locales o el detalle de uno                         |
| **Set-LocalUser -Name** _usuario_ **-Password (Read-Host -AsSecureString)**                        | **net user** _usuario_ **\***                                  | Cambiar la contraseña local sin mostrarla                       |
| {**Enable-LocalUser** \| **Disable-LocalUser**} **-Name** _usuario_                                | **net user** _usuario_ **/active:**{**yes** \| **no**}         | Habilitar o deshabilitar una cuenta local                        |
| **Get-LocalGroup** [_grupo_]                                                                       | **net localgroup**                                             | Ver grupos locales                                               |
| **Get-LocalGroupMember -Group** _grupo_                                                            | **net localgroup** _grupo_                                     | Ver miembros de un grupo local                                   |
| {**Add-LocalGroupMember** \| **Remove-LocalGroupMember**} **-Group** _grupo_ **-Member** _usuario_ | **net localgroup** _grupo_ _usuario_ {**/add** \| **/delete**} | Añadir o quitar miembros locales (de dominio:_DOMINIO\usuario_) |
| —                                                                                                 | **net accounts**                                               | Ver la directiva local de contraseñas y bloqueo                 |

## recursos compartidos


| Cmdlet PowerShell                                                                                            | Ejecutable / CMD                                                                                                 | Para qué sirve                                                                                 |
| ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Get-ChildItem \\\\**servidor**\\**_recurso_                                                                | **dir \\\\servidor**\\\\_recurso_                                                                                | Probar el acceso; el_servidor_ puede ir por nombre o IP (o usa el dominio en rutas como SYSVOL) |
| **New-SmbMapping -LocalPath** _X:_ **-RemotePath** \\\\**servidor**\\**recurso** [**-Persistent** **$true**] | **net use** _X:_ **\\\\servidor**\\**recurso** **[/user:** *usuario* **]** [**/persistent:**{**yes** \| **no**}] | Mapear una unidad de red                                                                        |
| **Get-SmbMapping**                                                                                           | **net use**                                                                                                      | Ver las conexiones y unidades mapeadas                                                          |
| **Remove-SmbMapping -LocalPath** _X:_                                                                        | **net use** _X:_ **/delete**                                                                                     | Desconectar una unidad                                                                          |
| —                                                                                                           | **net view \\**_servidor_                                                                                        | Ver los recursos visibles de otro equipo                                                        |
| **Get-SmbShare** [**-Name** _nombre_]                                                                        | **net share** [_nombre_]                                                                                         | Ver los recursos compartidos del equipo; en un DC deben estar SYSVOL y NETLOGON                 |
| **Get-SmbShareAccess -Name** _recurso_                                                                       | **net share** _recurso_                                                                                          | Ver los permisos del recurso compartido                                                         |
| **Get-SmbSession**                                                                                           | **net session**                                                                                                  | Ver, elevado y en el servidor, quién está conectado                                           |
| **Get-SmbOpenFile**                                                                                          | **net file**                                                                                                     | Ver, elevado y en el servidor, los archivos abiertos por SMB                                    |

## permisos ntfs


| Cmdlet PowerShell                     | Ejecutable / CMD                                                               | Para qué sirve                                                                                                            |
| ------------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| **Get-Acl** _ruta_ \| **Format-List** | **icacls** _ruta_                                                              | Ver los permisos (el cmdlet muestra además el propietario)                                                                |
| —                                    | **icacls** _ruta_ **/grant "**_dominio\usuario:[(OI)(CI)] M\|F\|RX\|R\|W_**"** | Añadir un permiso a una carpeta, heredable por subcarpetas y archivos                                                     |
| —                                    | **icacls** _ruta_ **/grant:r "**_dominio\usuario:[(OI)(CI)] M\|F\|RX\|R\|W_**" | Sustituir los permisos explícitos concedidos a ese usuario                                                                |
| —                                    | **icacls** _ruta_ **/remove:g** _usuario_                                      | Quitar sus permisos explícitos de tipo Permitir                                                                           |
| —                                    | **icacls** _ruta_ **/inheritance:**{**e** \| **d** \| **r**}                   | Herencia:**e** habilita; **d** deshabilita copiando los heredados; **r** los elimina                                       |
| —                                    | **icacls** _ruta_**/remove**_usuario_                                         | Quita todos los permisos explícitos (Permitir y Denegar) del usuario                                                      |
| —                                    | **icacls** _ruta_ **/reset** [**/t**]                                          | Reemplazar las ACL por las heredadas;**/t** incluye todo el contenido (se pierden permisos personalizados)                 |
| —                                    | **takeown /f** _ruta_                                                          | Tomar posesión cuando se ha perdido el acceso; requiere derechos suficientes y no concede por sí solo todos los permisos |

> **Permisos:** `F` control total, `M` modificar, `RX` lectura y ejecución, `R` lectura, `W` escritura; **Herencia:** `(OI)` se aplica a archivos y `(CI)` a subcarpetas; para un archivo, omite ambos. **No propagar: `(NP)`** limita la herencia a los hijos directos; no afecta solo a archivos.

## red

| Cmdlet PowerShell                                   | Ejecutable / CMD                          | Para qué sirve                                                                                                                 |
| --------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Get-NetNeighbor**                                 | **arp -a**                                | Ver la caché de vecinos (IP ↔ MAC); el cmdlet incluye también IPv6                                                           |
| **Remove-NetNeighbor** [**-IPAddress** _ip_]        | **arp -d** [_ip_]                         | Borrar entradas de la caché, elevado; sin IP,**arp -d** borra las de ARP y el cmdlet pide confirmación para las que coincidan |
| **Get-NetIpConfiguration**                          | **ipconfig /all**                         | Ver IP, máscara, puerta de enlace, DNS, DHCP y MAC                                                                             |
| —                                                  | **ipconfig** {**/release** \| **/renew**} | Liberar o renovar la IP obtenida por DHCP; por SSH o RDP,**/release** puede cortarte la conexión                               |
| **Get-NetAdapter**                                  | —                                        | Ver los adaptadores, su estado y velocidad de enlace                                                                            |
| **Test-Connection** _destino_                       | **ping** [**-4** \| **-6**] _destino_     | Probar respuesta por ICMP; que no responda no demuestra que esté apagado                                                       |
| **Test-NetConnection** _destino_ **-TraceRoute**    | **tracert** _destino_                     | Ver los saltos hasta el destino                                                                                                 |
| **Test-NetConnection** _destino_ **-Port** _puerto_ | —                                        | Comprobar la conexión a un puerto TCP                                                                                          |
| **Test-NetConnection** *destino* **-CommonTCPPort** { **SMB** \| **RDP** \| **HTTP** \| **WINRM** } |  | Probar un puerto habitual por nombre |
| **Get-NetTCPConnection**                            | **netstat -ano**                          | Ver conexiones y puertos con su PID (**netstat** incluye también UDP)                                                          |
| **Get-NetRoute**                                    | **route print**                           | Ver la tabla de rutas; útil, por ejemplo, para revisar las que añade una VPN                                                  |
| **Test-Connection** *destino* **-Count** *n* **-Quiet** |  | Ping que devuelve solo True o False |

## dns


| Cmdlet PowerShell                                                                                                    | Ejecutable / CMD                                                                        | Para qué sirve                                                                                             |
| -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Clear-DnsClientCache**                                                                                             | **ipconfig /flushdns**                                                                  | Vaciar la caché DNS                                                                                        |
| **Get-DnsClientCache**                                                                                               | **ipconfig /displaydns**                                                                | Ver la caché DNS                                                                                           |
| **Register-DnsClient**                                                                                               | **ipconfig /registerdns**                                                               | Volver a registrar el equipo en DNS (elevado)                                                               |
| **Resolve-DnsName** _nombre_ [**-Server** _servidor_dns_] [**-Type** _tipo_] [**-DnsOnly**] [**-NoHostsFile**]       | **nslookup** [**-type=**_tipo_] _nombre_ [_servidor_dns_]                               | Resolver un nombre;**-DnsOnly** evita LLMNR y NetBIOS; **nslookup** consulta directamente a un servidor DNS |
| **Resolve-DnsName \_ldap.\_tcp.dc.\_msdcs.**_dominio_ **-Type SRV**                                                  | **nslookup -type=SRV \_ldap.\_tcp.dc.\_msdcs.**_dominio_                                | Ver los DC que anuncian LDAP en DNS                                                                         |
| **Get-DnsClientServerAddress**                                                                                       | **ipconfig /all**                                                                       | Ver los servidores DNS configurados                                                                         |
| **Set-DnsClientServerAddress -InterfaceAlias** _"interfaz"_ {**-ServerAddresses** _ip_ \| **-ResetServerAddresses**} | **netsh interface ipv4 set dnsservers name=**_"interfaz"_ {**static** _ip_ \| **dhcp**} | Fijar un DNS o volver al automático (elevado)                                                              |

## fecha y hora


| Cmdlet PowerShell               | Ejecutable / CMD                                                                                                                                                        | Para qué sirve                                                                                                 |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Get-Date**                    | {**date /t** \| **time /t**}                                                                                                                                            | Ver la fecha y hora                                                                                             |
| —                              | **w32tm /query /status**                                                                                                                                                | Ver la fuente y el estado de sincronización                                                                    |
| —                              | **w32tm /query /peers**                                                                                                                                                 | Ver el estado de los servidores configurados                                                                    |
| —                              | **w32tm /stripchart /computer:**_servidor_ **/samples:**_5_ **/dataonly**                                                                                               | Medir el desfase con otro servidor (en Kerberos, el margen predeterminado es de 5 minutos)                      |
| —                              | **w32tm /resync** [**/nowait**] [**/rediscover**]                                                                                                                       | Forzar la sincronización (elevado);**/rediscover** vuelve a detectar fuentes                                   |
| —                              | **w32tm /config /manualpeerlist:"0.es.pool.ntp.org,0x8 1.es.pool.ntp.org,0x8 2.es.pool.ntp.org,0x8 3.es.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update** | **PDC Emulator:** sincronizar con servidores externos en modo cliente (**0x8**) y anunciarse como fuente fiable |
| **Get-TimeZone**                | **tzutil /g**                                                                                                                                                           | Ver la zona horaria actual                                                                                      |
| **Get-TimeZone -ListAvailable** | **tzutil /l**                                                                                                                                                           | Listar las zonas horarias y sus ID                                                                              |
| **Set-TimeZone -Id** _"id"_     | **tzutil /s** _"id"_                                                                                                                                                    | Cambiar la zona horaria                                                                                         |
| **[DateTime]::FromFileTime(** *valor* **)**    |    | Castear a fecha un valor de tipo FileTime |
| **(Get-Date).AddDays(** *n* **)** |	| Calcular una fecha (en negativo calcula hacia atrás) | 
| **((Get-Date)** - *fecha* **).TotalHours** | | Horas transcurridas desde una fecha (también TotalDays, minutes, seconds) | 

## visor de eventos


| Cmdlet PowerShell                                                                                                               | Ejecutable / CMD                                                                       | Para qué sirve                                             |
| ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| —                                                                                                                              | **eventvwr.msc**                                                                       | Abrir el Visor de eventos                                   |
| **Get-WinEvent -ListLog** _patrón_                                                                                             | **wevtutil el**                                                                        | Listar registros; el cmdlet permite buscar (p. ej.,`*SMB*`) |
| **Get-WinEvent -LogName** _"registro"_ [**-MaxEvents** _n_]                                                                     | **wevtutil qe** _"registro"_ [**/c:**_n_] **/rd:true /f:text**                         | Ver eventos, del más reciente al más antiguo              |
| ****Get-WinEvent -FilterHashtable @{LogName=**_"registro"_**; Id=**_id1,id2_**}**                                               | **wevtutil qe** _"registro"_ **/q:"[System[(EventID=** *id* **)]]" /rd:true /f:text**  | Filtrar por ID (el ejemplo clásico, por uno)               |
| **Get-WinEvent -FilterHashtable @{LogName=**_"registro"_**; Id=** *id* **; StartTime=(Get-Date).AddMinutes(-** *minutos* **)}** | —                                                                                     | Filtrar por ID y tiempo                                     |
| **Get-WinEvent -FilterHashtable @{LogName=**_"registro"_**; Level=** *nivel* **}**                                              | **wevtutil qe** _"registro"_ **/q:"[System[(Level=** *nivel* **)]]" /rd:true /f:text** | Filtrar por nivel: 1 crítico, 2 error, 3 advertencia       |
| **Get-WinEvent** ... **\| Where-Object Message -like "***_texto_***"**                                                          | —                                                                                     | Filtrar por texto del mensaje (p. ej., una IP)              |
| **Get-WinEvent** ... **\| Format-List ***                                                                                       | —                                                                                     | Ver todos los campos                                        |
| **Get-WinEvent** ... **-ComputerName** _equipo_                                                                                 | **wevtutil qe** ... **/r:**_equipo_                                                    | Consultar otro equipo (requiere permisos y acceso remoto)   |

> Ejemplos de _registro_: `Security`, `System`, `Microsoft-Windows-SMBServer/Security` y `DFS Replication`.

## auditorías

| Cmdlet PowerShell | Ejecutable / CMD                                                                                                                                                             | Para qué sirve                                                                        |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| —                | **auditpol /get /category:***                                                                                                                                                | Ver toda la directiva de auditoría                                                    |
| —                | **auditpol /get** {**/category:**_"categoría"_ \| **/subcategory:**_"subcategoría"_}                                                                                       | Ver una categoría o subcategoría                                                     |
| —                | **auditpol /list /subcategory:***                                                                                                                                            | Listar categorías y subcategorías                                                    |
| —                | **auditpol /set** {**/category:**_"categoría"_ \| **/subcategory:**_"subcategoría"_} [**/success:**{**enable** \| **disable**}] [**/failure:**{**enable** \| **disable**}] | Activar o desactivar la auditoría de éxitos o fallos; indica al menos una de las dos |

## soporte remoto


| Cmdlet PowerShell                                                             | Ejecutable / CMD                | Para qué sirve                                                                                                                                    |
| ----------------------------------------------------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| —                                                                            | **mstsc /v:**_equipo_           | Conectar por Escritorio remoto                                                                                                                     |
| —                                                                            | **msra /offerra** [_equipo_]    | Ofrecer Asistencia remota para ver o controlar la sesión del usuario, con su consentimiento (requiere configuración previa, normalmente por GPO) |
| —                                                                            | **ssh** _usuario_**@**_equipo_  | Abrir una consola remota por SSH                                                                                                                   |
| **Test-WSMan** _equipo_                                                       | **winrm id -r:**_equipo_        | Comprobar que responde WinRM                                                                                                                       |
| **Enter-PSSession -ComputerName** _equipo_                                    | **winrs -r:**_equipo_ **cmd**   | Abrir una consola remota por WinRM (OJO: usar el nombre del equipo)                                                                                                                |
| **Exit-PSSession**                                                            | **exit**                        | Salir de la sesión remota                                                                                                                         |
| **Invoke-Command -ComputerName** _equipo_ **-ScriptBlock {** _comandos_ **}** | **winrs -r:**_equipo_ _comando_ | Ejecutar un comando en remoto; el cmdlet admite varios equipos (usar nombre de equipo, no la ip) separados por comas                                                                 |

## firewall


| Cmdlet PowerShell                                                                                                                                                                                                 | Ejecutable / CMD                                                                                                                                                                                         | Para qué sirve                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| —                                                                                                                                                                                                                | **wf.msc**                                                                                                                                                                                               | Abrir la consola del firewall                                                      |
| **Get-NetConnectionProfile**                                                                                                                                                                                      | —                                                                                                                                                                                                       | Ver el perfil de cada conexión activa                                             |
| **Set-NetConnectionProfile -InterfaceAlias** _"interfaz"_ **-NetworkCategory** {**Private** \| **Public**}                                                                                                        | —                                                                                                                                                                                                       | Cambiar el perfil de una red que no sea de dominio                                 |
| **Get-NetFirewallProfile -PolicyStore ActiveStore \| Format-Table Name, Enabled, AllowLocalFirewallRules**                                                                                                        | **netsh advfirewall show allprofiles**                                                                                                                                                                   | Ver el estado de los perfiles; el cmdlet muestra además si admiten reglas locales |
| **Set-NetFirewallProfile -Profile** _perfil_ **-Enabled** {**True** \| **False**}                                                                                                                                 | **netsh advfirewall set** {**domainprofile** \| **privateprofile** \| **publicprofile**} **state** {**on** \| **off**}                                                                                   | Activar o desactivar el firewall en un perfil                                      |
| **Get-NetFirewallRule -PolicyStore ActiveStore -DisplayGroup** _"grupo"_                                                                                                                                          | —                                                                                                                                                                                                       | Ver las reglas de un grupo                                                         |
| **Get-NetFirewallRule -PolicyStore ActiveStore -Enabled True -Direction** {**Inbound** \| **Outbound**} **-Action** {**Allow** \| **Block**}                                                                      | —                                                                                                                                                                                                       | Filtrar reglas habilitadas por sentido y acción                                   |
| **Get-NetFirewallRule -PolicyStore ActiveStore -DisplayName** _"nombre"_                                                                                                                                          | **netsh advfirewall firewall show rule name=**_"nombre"_                                                                                                                                                 | Ver una regla; con**ActiveStore**, **EnforcementStatus** y origen                  |
| **Set-NetFirewallRule -DisplayName** _"nombre"_ [**-Enabled** {**True** \| **False**}] [**-Profile** _perfil_] [**-Action** {**Allow** \| **Block**}] [**-RemoteAddress** _ip_]                                   | **netsh advfirewall firewall set rule name=**_"nombre"_ **new** [**enable=**{**yes** \| **no**}] [**profile=**_perfil_] [**action=**{**allow** \| **block**}] [**remoteip=**_ip_]                        | Modificar una regla existente (indica al menos un cambio)                          |
| {**Enable-NetFirewallRule** \| **Disable-NetFirewallRule**} **-DisplayName** _"nombre"_                                                                                                                           | **netsh advfirewall firewall set rule name=**_"nombre"_ **new enable=**{**yes** \| **no**}                                                                                                               | Habilitar o deshabilitar una regla                                                 |
| **Get-NetFirewallRule -PolicyStore** {**PersistentStore** \| **RSOP**}                                                                                                                                            | —                                                                                                                                                                                                       | Ver reglas del almacén local o las que llegan por GPO                             |
| **New-NetFirewallRule -DisplayName** _"nombre"_ **-Direction** {**Inbound** \| **Outbound**} **-Protocol** {**TCP** \| **UDP**} {**-LocalPort** \| **-RemotePort**} _puerto_ **-Action** {**Allow** \| **Block**} | **netsh advfirewall firewall add rule name=**_"nombre"_ **dir=**{**in** \| **out**} **protocol=**{**TCP** \| **UDP**} {**localport** \| **remoteport**}**=**_puerto_ **action=**{**allow** \| **block**} | Crear una regla; para un servicio entrante se usa el puerto local                  |
| {**Enable-NetFirewallRule** \| **Disable-NetFirewallRule**} **-DisplayGroup** _"grupo"_                                                                                                                           | **netsh advfirewall firewall set rule group=**_"grupo"_ **new enable=**{**yes** \| **no**}                                                                                                               | Habilitar o deshabilitar un grupo de reglas                                        |
| **Remove-NetFirewallRule -DisplayName** _"nombre"_                                                                                                                                                                | **netsh advfirewall firewall delete rule name=**_"nombre"_                                                                                                                                               | Borrar las reglas con ese nombre (compruébalas antes; puede haber varias)         |

## bitlocker


| Cmdlet PowerShell                                                                                                    | Ejecutable / CMD                                                             | Para qué sirve                                                                                            |
| -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Get-Tpm**                                                                                                          | **tpmtool getdeviceinformation**                                             | Ver si hay TPM y su estado;**tpmtool** muestra además versión y fabricante                               |
| **Get-BitLockerVolume** [**-MountPoint** _unidad_]                                                                   | **manage-bde -status** [_unidad_]                                            | Ver cifrado, protección y protectores                                                                     |
| **(Get-BitLockerVolume** _unidad_**).KeyProtector**                                                                  | **manage-bde -protectors -get** _unidad_                                     | Ver protectores, ID y clave de recuperación                                                               |
| **Enable-BitLocker -MountPoint** _unidad_ {**-TpmProtector** \| **-RecoveryPasswordProtector**} [**-UsedSpaceOnly**] | **manage-bde -on** _unidad_ [**-RecoveryPassword**] [**-UsedSpaceOnly**]     | Activar BitLocker; el protector TPM es para la unidad del sistema                                          |
| **Disable-BitLocker -MountPoint** _unidad_                                                                           | **manage-bde -off** _unidad_                                                 | Desactivarlo y**descifrar** la unidad                                                                      |
| **Add-BitLockerKeyProtector -MountPoint** _unidad_ {**-TpmProtector** \| **-RecoveryPasswordProtector**}             | **manage-bde -protectors -add** _unidad_ {**-tpm** \| **-RecoveryPassword**} | Añadir un protector                                                                                       |
| **Remove-BitLockerKeyProtector -MountPoint** _unidad_ **-KeyProtectorId "{_**ID**_}"**                               | **manage-bde -protectors -delete** _unidad_ **-id "{_**ID**_}"**             | Borrar un protector concreto                                                                               |
| **Backup-BitLockerKeyProtector -MountPoint** _unidad_ **-KeyProtectorId "{_**ID**_}"**                               | **manage-bde -protectors -adbackup** _unidad_ **-id "{_**ID**_}"**           | Guardar en AD el protector de contraseña de recuperación (AD debe estar preparado)                       |
| **Suspend-BitLocker -MountPoint** _unidad_ [**-RebootCount** _n_]                                                    | **manage-bde -protectors -disable** _unidad_ [**-RebootCount** _n_]          | Suspender la protección sin descifrar; en la unidad del sistema,**0** la deja suspendida hasta reanudarla |
| **Resume-BitLocker -MountPoint** _unidad_                                                                            | **manage-bde -protectors -enable** _unidad_                                  | Reanudar la protección                                                                                    |
| **Unlock-BitLocker -MountPoint** _unidad_ **-RecoveryPassword** _clave_                                              | **manage-bde -unlock** _unidad_ **-RecoveryPassword** _clave_                | Desbloquear con la clave de recuperación                                                                  |
| **Enable-BitLockerAutoUnlock -MountPoint** _unidad_                                                                  | **manage-bde -autounlock -enable** _unidad_                                  | Activar el desbloqueo automático de una unidad de datos                                                   |
| —                                                                                                                   | **manage-bde -forcerecovery** _unidad_                                       | **Con precaución:** elimina los protectores TPM y fuerza la recuperación en el siguiente arranque        |

# windows server


| **Cmdlet PowerShell**                                                                    | **Ejecutable / CMD** | **Para qué sirve**                                                        |
| ---------------------------------------------------------------------------------------- | -------------------- | -------------------------------------------------------------------------- |
| **Set-LapsADPasswordExpirationTime -Identity** _equipo_ **-ExpirationTime (Get-Date)** | —                   | Marca la contraseña LAPS como caducada al momento en AD                   |
| **klist get** _spn_                                                                     | —                   | Pide un ticket para un servicio concreto (p. ej.,`cifs/`_dc1.dominio.lab_) |
| **repadmin /replicate** _destino_ _origen__DC=dominio,DC=lab_                          | —                   | Fuerza la replicación de una partición entre dos DC                      |

## active directory


| Cmdlet PowerShell                                                                                                                                            | Ejecutable / CMD                                                      | Para qué sirve                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| **Get-ADComputer -Identity** _equipo_ [**-Properties** _propiedades_]                                                                                     | —                                                                    | Consulta en qué OU está el equipo, si está habilitado o su última conexión  |
| **Get-ADUser -Identity** _usuario_ [**-Properties** [_propiedades_ \| * ]                                                                              | **net user** _usuario_ **/domain**                                    | Ver un usuario de AD;**LastLogonDate** es aproximado                             |
| **Get-ADUser -Filter "Name -like '***texto****'"**      |                                                                                              —                                                                    | Buscar usuarios AD por nombre                                                    |
| **Get-ADUser -Filter** { *LastLogonDate* **-lt** *$fecha* } |  | Filtrar en AD con un bloque de script, sin problemas de comillas ni fechas |
| **Search-ADAccount** {**-LockedOut** \| **-AccountDisabled** \| **-PasswordExpired** \| **-AccountInactive** [**-TimeSpan** _90.00:00:00_]} [**-UsersOnly**] | —                                                                    | Buscar cuentas bloqueadas, deshabilitadas, caducadas por contraseña o inactivas |
| **Unlock-ADAccount -Identity** _usuario_                                                                                                                     | —                                                                    | Desbloquear una cuenta AD                                                        |
| **Set-ADAccountPassword -Identity** _usuario_ **-Reset -NewPassword (Read-Host -AsSecureString)**                                                            | **net user** _usuario_ *** /domain**                                  | Restablecer la contraseña sin mostrarla                                         |
| **Set-ADUser -Identity** _usuario_ **-ChangePasswordAtLogon $true**                                                                                          | —                                                                    | Obligar a cambiarla en el próximo inicio de sesión                             |
| {**Enable-ADAccount** \| **Disable-ADAccount**} **-Identity** _usuario_                                                                                      | **net user** _usuario_ **/active:**{**yes** \| **no**} **/domain**    | Habilitar o deshabilitar una cuenta AD                                           |
| **Get-ADGroup -Filter ***                                                                                                                                    | **net group /domain**                                                 | Listar grupos AD                                                                 |
| **Get-ADPrincipalGroupMembership -Identity** _usuario_                                                                                                       | **net user** _usuario_ **/domain**                                    | Ver los grupos directos de un usuario                                            |
| **Get-ADGroupMember -Identity** _grupo_ [**-Recursive**]                                                                                                     | **net group** _grupo_ **/domain**                                     | Ver miembros;**-Recursive** recorre grupos anidados                              |
| {**Add-ADGroupMember** \| **Remove-ADGroupMember**} **-Identity** _grupo_ **-Members** _usuario_                                                             | **net group** _grupo_ _usuario_ {**/add** \| **/delete**} **/domain** | Añadir o quitar miembros AD                                                     |
| **Get-ADDefaultDomainPasswordPolicy**                                                                                                                        | **net accounts /domain**                                              | Ver la directiva predeterminada del dominio                                      |
| **Get-ADUserResultantPasswordPolicy -Identity** _usuario_                                                                                                    | —                                                                    | Ver la FGPP resultante; si no devuelve nada, se aplica la directiva del dominio  |
| **Get-ADUser -Identity** *usuario* **-Properties msDS-UserPasswordExpiryTimeComputed** | — | Computa cuándo caduca la contraseña de un usuario | 
| **Get-ADUser -Filter** *filtro* [**-SearchBase** *ruta*] [**-SearchScope** { **Base** \| **OneLevel** \| **Subtree** }] | — | Busca usuarios limitando el alcance de la búsqueda (objeto \| hijos \| todo lo que cuelga). También se pueden emplear números (0,1,2) |
| **New-ADUser -SamAccountName** *usuario* **-Path** *"OU=Usuarios,OU=NOVEMBER,DC=november,DC=lab"* **-AccountPassword** (**Read-Host -AsSecureString**) **-Enabled** **$true**  | - | Crea un usuario con los parámetros mínimos necesarios |
| **Move-ADObject -Identity** *DN_o_GUID* **-TargetPath** *DN_de_la_OU* || Mover un objeto de AD a otra OU |
| **Get-ADObject -Identity** *DN_o_GUID* | Leer cualquier objeto de AD; no acepta SamAccountName |
| **Set-ADObject -Identity** *DN_o_GUID* **-Replace @{** *atributo* **=** *valor* **}** | Cambiar atributos genéricos de cualquier objeto |
| **Get-ADOrganizationalUnit -Filter** "Name -like '\*bajas\*'" | Comprobar que una OU existe antes de mover |

> Una cuenta de AD con accountExpires en 9223372036854775807 significa que nunca expira

## Dominio y relación de confianza


| Comando                                                           | Para qué sirve                                                                                           |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **nltest /dsgetdc:**_dominio_ [**/force**]                        | Localiza un DC del dominio como lo haría Netlogon;**/force** ignora la caché y obliga a buscar de nuevo |
| **Test-ComputerSecureChannel**                                    | Verifica la relación de confianza equipo ↔ DC                                                           |
| **Test-ComputerSecureChannel -Repair -Credential** _DOMINIO\user_ | Repara la relación de confianza                                                                          |
| **nltest /dsregdns**                                              | En el DC, vuelve a registrar sus SRV en el DNS                                                            |
| **Restart-Service netlogon**                                      | En el DC, vuelve a registrar sus SRV en el DNS (alternativa a nltest /dsregdns)                           |

## Kerberos


| Comando             | Para qué sirve                                                                                                          |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **klist**           | Lista los tickets de la sesión actual                                                                                   |
| **klist tgt**       | Muestra solo el TGT, con más detalle                                                                                    |
| **klist get** _spn_ | Pide un ticket para un servicio concreto, para comprobar si Kerberos funciona contra él (p. ej._cifs/dc1.november.lab_) |
| **klist purge**     | Borra los tickets de la sesión y obliga a pedir otros nuevos, por ejemplo tras añadir al usuario a un grupo            |
| **klist sessions**  | Lista las sesiones de inicio abiertas en el equipo, con su LogonId                                                       |

## GPO


| Comando                                                                                       | Para qué sirve                                                                                                                                |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **gpupdate** [**/force**] [**/target:**{**computer** \| **user**}] [**/boot** \| **/logoff**] | Aplica las GPO ya; /force las vuelve a aplicar todas, /target solo equipo o usuario, /boot y /logoff reinician o cierran sesión si hace falta |
| **gpresult /r** [**/scope** {**computer** \| **user**}]                                       | Resumen de las GPO aplicadas y filtradas                                                                                                       |
| **gpresult** [**/user** _DOMINIO\usuario_] **/h** _informe.html_ [**/f**]                     | Informe completo en HTML; /user elige el usuario y /f sobrescribe el archivo                                                                   |
| **gpresult /v**                                                                               | Detalle verbose en la consola (ajustes que ganaron)                                                                                            |
| **gpresult /z**                                                                               | Detalle super-verbose en la consola (ajustes que ganaron y los que perdieron)                                                                  |

## LAPS


| Comando                                                                                       | Para qué sirve                                                                                        |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Update-LapsADSchema** [**-Confirm:$false**]                                                 | Añade los atributos de LAPS al esquema de AD. Requiere Schema Admins                                  |
| **Set-LapsADComputerSelfPermission -Identity** _DN-OU_                                        | Deja que los equipos de la OU escriban su contraseña en AD                                            |
| **Set-LapsADReadPasswordPermission -Identity** _DN-OU_ **-AllowedPrincipals** _DOMINIO\grupo_ | Da a un grupo permiso para leer el atributo de la contraseña                                          |
| **Get-LapsADPassword -Identity** _equipo_ [**-AsPlainText**]                                  | Muestra la contraseña de LAPS de un equipo                                                            |
| **Invoke-LapsPolicyProcessing**                                                               | Fuerza ahora la revisión de LAPS: aplica la directiva y rota la contraseña**solo** si ha caducado    |
| **Reset-LapsPassword**                                                                        | Rota la contraseña al momento, haya caducado o no. Se ejecuta en el cliente, como administrador local |
| **Set-LapsADPasswordExpirationTime -Identity** _equipo_                                       | Marca la contraseña como caducada en AD, igual que_Expire now_                                        |

## Salud del DC

| Comando                                                           | Para qué sirve                                                        |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **dcdiag /v**                                                     | Diagnóstico completo del DC, con detalle                              |
| **dcdiag /q**                                                     | Diagnóstico del DC mostrando solo errores                             |
| **dcdiag /test:**{**dns** \| **replications** \| **sysvolcheck**} | Diagnosticar una parte concreta del DC (**dns** = prueba DNS completa) |

## Replicación de AD

| Comando                                                         | Para qué sirve                                       |
| --------------------------------------------------------------- | ----------------------------------------------------- |
| **netdom query fsmo**                                           | Ver qué DC tiene cada rol FSMO                       |
| **Get-ADDomain**                                                | Ver los roles de dominio (PDC, RID, Infraestructura)  |
| **repadmin /replsummary**                                       | Resumen de la replicación: deltas y fallos           |
| **repadmin /showrepl** [_DC_] [**/errorsonly**]                 | Estado de la replicación de entrada por partición   |
| **repadmin /queue**                                             | Ver las replicaciones pendientes                      |
| **repadmin /syncall** [**/AdeP**]                               | Forzar la replicación con todos los socios           |
| **repadmin /replicate** _destino_ _origen_ _DC=november,DC=lab_ | Forzar la replicación de una partición entre dos DC |
| **repadmin /showobjmeta** _DC_ "_DN-del-objeto_"                | Ver qué DC hizo cada cambio en un objeto y cuándo   |
| **repadmin /kcc**                                               | Recalcular la topología de replicación              |
| **Get-ADReplicationPartnerMetadata -Target** _DC2_              | Ver los socios y la última replicación (PowerShell) |
| **Get-ADReplicationFailure -Target** _DC2_                      | Ver los fallos de replicación (PowerShell)           |

---

## Archivo: comandos/proxmox.md

# Proxmox

## Nodo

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

## Máquinas virtuales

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

## Snapshots

|Comando|Qué hace|
|---|---|
|**qm snapshot** _vmid_ _snapshot_name_|Crear snapshot|
|**qm listsnapshot** _vmid_|Listar snapshots|
|**qm rollback** _vmid_ _snapshot_name_|Volver a un snapshot|
|**qm delsnapshot** _vmid_ _snapshot_name_|Borrar snapshot|

## Backups y restauración

|Comando|Qué hace|
|---|---|
|**vzdump** _vmid_ **--storage local --mode snapshot --compress zstd**|Backup en caliente|
|**vzdump --all --storage local**|Backup de todo|
|**qmrestore** _archivo.vma.zst_ _vmid_|Restaurar VM|

---

## Archivo: configuracion-avanzada-windows-server.md

# configuración avanzada

> Previamente es necesario [configurar windows server](configuracion-basica-windows-server.md)

## glosario básico

- **AGDLP** es la convención de Microsoft para dar acceso a recursos: los usuarios (Accounts) se meten en grupos **globales** que representan quiénes son (G_Economía), esos grupos se meten en grupos **locales de dominio**, uno por recurso y nivel de acceso (DL_Economía_Modificar, DL_Economía_Lectura), y los **permisos** se dan solo a los DL. Así, tras configurar los permisos una vez, las altas, bajas y cambios se gestionan moviendo usuarios entre grupos, sin volver a tocar las ACLs.
- **SMB (permisos de recurso compartido)**: solo se aplican al acceder por la red (\servidor\carpeta). Hay tres niveles: Lectura, Cambiar y Control total. Se configuran en Propiedades → Compartir → Uso compartido avanzado → Permisos. La práctica habitual es dejarlos abiertos (Usuarios autenticados → Control total) y controlar el acceso en NTFS.
- **NTFS (permisos del sistema de archivos)**: se aplican siempre, tanto por red como en local. Son granulares (Lectura, Lectura y ejecución, Escritura, Modificar, Control total) y se heredan de la carpeta padre a sus subcarpetas y archivos. Se configuran en Propiedades → Seguridad, y se asignan a los grupos DL_.
- **Access-Based Enumeration (ABE)**: cada usuario solo ve las carpetas y archivos a los que tiene acceso. Se activa en el recurso compartido. ABE solo oculta al acceder por la red, porque es una función de SMB. 
- **GPP (Group Policy Preferences)**: sección de una GPO que configura ajustes del día a día, como unidades de red, impresoras, accesos directos o claves de registro. A diferencia de las directivas, no se imponen: el usuario puede cambiarlos. Permiten _item-level targeting_, es decir, aplicar cada elemento solo si se cumple una condición (grupo, OU, equipo, IP…).
- **Default Domain Policy (DDP):** vinculada al **dominio**. Contiene las directivas de cuenta (contraseña, bloqueo, Kerberos) de todas las cuentas del dominio.
- **FGPP** (Fine-Grained Password Policies) son políticas de contraseña y bloqueo que se aplican a usuarios o grupos concretos y se saltan la regla general de la **DDP**.
- **RSAT**: Es el conjunto de consolas y módulos de PowerShell para administrar **cualquier rol** de Windows Server desde una PC (AD DS, Group Policy Management, DNS y DHCP, Server Manager, etc.) 
- **Relación de confianza**: Al unir un equipo al dominio, se crea en AD una cuenta de equipo con su propia contraseña, que el PC y el DC renuevan solos cada 30 días. Esa contraseña compartida es la **relación de confianza**. 
- **KDC** (_Key Distribution Center_): es el servicio que emite los tickets Kerberos. Corre en todos los DC. Si no puedes llegar a un DC, no consigues tickets nuevos.
- **TGT** (_Ticket Granting Ticket_): es el primer ticket que recibes al iniciar sesión (va cifrado con la clave krbtgt, la pc no lo descifra), y solo sirve para pedir otros tickets. En `klist` aparece como `krbtgt/NOVEMBER.LAB`. Dura 10 h y se puede renovar hasta 7 días.
- **krbtgt**: es una cuenta interna de AD que usa el KDC para crifrar los TGT. No es de ningún usuario y nadie inicia sesión con ella, no vive en el PC. Si su contraseña se ve comprometida, todos los tickets del dominio dejan de ser fiables.
	1. **Inicio de sesión:** PC le pide un TGT al **KDC** (DC1). El KDC se lo da, cifrado con la clave de krbtgt (y otros datos: usuario, grupos "congelados"). Esta es la razón por la que, cuando añades usuario a un grupo, debes purgar el klist.
	2. **Acceso a un servicio:** PC le presenta ese TGT al **KDC** y le pide un ticket para un SPN concreto, por ejemplo `cifs/DC1`. El KDC comprueba que la firma del TGT es buena (con la clave de krbtgt) y emite el ticket de servicio, cifrado con la clave de la cuenta que ejecuta ese servicio
	3. **Uso:** tu PC le entrega ese ticket al servicio, el SMB de DC1. El servicio lo descifra con su propia clave y te deja pasar **sin hablar con el KDC**.
- **SPN** (_Service Principal Name_): es el nombre exacto de un servicio en el dominio, con el formato `servicio/servidor[/dominio]`. Kerberos emite los tickets para ese nombre exacto, así que si accedes con otro nombre (corto, FQDN o IP), el ticket cambia o no hay ticket.
- **Ticket de servicio**: es el ticket que pides con el TGT para acceder a un servicio concreto. Hay uno por cada SPN que usas, y nunca dura más que el TGT del que salió.
- **cifs**: es el nombre de servicio que usa SMB (carpetas compartidas) en los SPN; CIFS es el nombre antiguo de SMB. Lo pides al acceder a `\\servidor\recurso`, a SYSVOL o a una unidad mapeada.
- **ldap**: LDAP es el protocolo para consultar AD, porque AD es el directorio y LDAP es la forma de preguntarle. Lo usan las GPO, ADUC y el inicio de sesión para leer tus grupos y tus atributos.
- **NTLM**: es el método de autenticación antiguo que usa Windows cuando Kerberos no está disponible, por ejemplo al acceder por IP. No deja tickets en `klist`.
- **mDNS**: al igual que **LLMNR** son servicios de DNS por multicast (misma red local) a la `224.0.0.252`. NetBIOS hace lo mismo por broadcast. mDNS añade el sufijo `.local`. Es un riesgo de seguridad.
- **SRV**: es un tipo de registro DNS que indica **qué servidor ofrece un servicio concreto en un dominio, y por qué puerto**. Ejemplo: `_ldap._tcp.dc._msdcs.november.lab` es un SRV que anuncia un servicio en dc por tcp para ldap en el dominio november.lab.

## gpos

Las GPO's son paquetes de configuraciones que se definen en el DC y se almacenan en la carpeta SYSVOL que los clientes descargan. Se linkean a una OU (afecta a todos los equipos/usuarios de esa OU)

> Ojo: clientes aquí se refiere tanto a pcs como usuarios: la gpos de equipo se aplica al arancar el pc, la de usuario, cuando inicia sesión). También se aplican cada 90 minutos (aunque puede forzarse con `gpupdate /force`)

Otra cosa:

> En las GPOS, te encontrarás dos secciones:
> - **Directivas**: se imponen. El usuario ve la opción en gris y no puede cambiarla, y si quitas la GPO, el ajuste desaparece.
>- **Preferencias**: escriben el ajuste como si lo hubiera configurado el usuario, así que puede cambiarlo. Por defecto se vuelven a aplicar en cada actualización de directivas, salvo que marques “Aplicar una vez”. Si quitas la GPO, el ajuste se queda, salvo que marques “Quitar este elemento cuando ya no se aplique”.
### gpos de usuarios

1. Abrir **gpmc.msc** en DC -> OU del dominio -> click derecho en Usuarios -> _Create a GPO in this domain, and Link it here_ → nombrarla

> Para este ejemplo vamos a bloquear el acceso al panel de control

![](https://imgur.com/qKFUF40.png)

2. Clic derecho en la GPO → **Edit** → _User Configuration → Policies → Administrative Templates → Control Panel_ → **Prohibit access to Control Panel and PC settings** → _Enabled_.

![](https://imgur.com/yQHYqKX.png)


3. Seguidamente, en la pc del usuario, ejecutamos `gpupdate /force` 

![](https://imgur.com/L0EkHGo.png)

4. Comprobamos que la GPO se aplicó correctamente con `gpresult /r`

![](https://imgur.com/N9md5dB.png)

5. Verificamos que no puede abrir el Panel de Control

![](https://imgur.com/oaU5hWa.png)

6. Esta GPO se aplica a todos los usuarios de la OU Usuarios, porque por defecto el filtrado de seguridad tiene a _Authenticated Users_ con Read + Apply. Si queremos que solo se aplique a un usuario tienes que hacer estos cambios:

- Quitar _Authenticated Users_ de _Security Filtering_. Mientras siga ahí, la GPO se aplica a todos.
- Añadir al usuario en _Scope → Security Filtering_. Así el usuario recibe Read + Apply y es el único al que se aplicará la GPO.

![](https://imgur.com/b6jdbEr.png)

- Añadir a _Domain Computers_ con Read en _Delegation → Advanced_. El PC descarga la GPO con su propia cuenta de equipo, y sin permiso de lectura no podría aplicarla ni al usuario.


![](https://imgur.com/kq3175G.png)


> **Delegation** contiene todos los permisos de una GPO, **Security Filtering** saca de esos permisos quién tiene *Read* and *Apply* (es decir quién puede leer la GPO y se le aplica al mimo tiempo). **Es obligatorio que los Authenticated Users tengan permiso de lectura.**
### gpos de grupos

1. **Creamos el grupo.** En dsa.msc, clic derecho en la OU **Grupos** → _New → Group_ → *nombre del grupo*, ámbito **Global**, tipo **Security**.

![](https://imgur.com/zFnJh0p.png)


2. **Añadir miembros.** Abrir el grupo → pestaña **Members** → añadir usuarios. 

![](https://imgur.com/sOmcep6.png)

3. **Cambiar el filtrado.** Finalmente, en la GPO, dentro de _Security Filtering_, quitar usuario específico y poner grupo. 

>_Domain Computers_ con Read se queda como estaba.

3. **Comprobar.** Cerrar la sesión los usuarios y volver a entrar (el token tiene que recoger el grupo nuevo).

### gpos de equipos

#### mensaje de bienvenida

1. **Crear la GPO:** En gpmc.msc, clic derecho en **Equipos** → _Create a GPO in this domain, and Link it here_ → nombre -> *mensaje*

![](https://imgur.com/K1wOz8k.png)

2. **Configurar la GPO:** _Edit_ → _Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options_:
    - **Interactive logon: Message title for users attempting to log on** → por ejemplo _Aviso_.
    - **Interactive logon: Message text for users attempting to log on** → por ejemplo _Equipo propiedad de November Lab._


![](https://imgur.com/yGbK0l4.png)


3. **Aplicar.** En los clientes ejecutar **gpupdate /force**
4. **Comprobar.** Cerrar la sesión; el mensaje debe aparecer antes de la pantalla de inicio. 
5. Con **gpresult /r /scope computer** debe aparecer la GPO aplicada

![](https://imgur.com/0Gt3AVg.png)

#### habilitar conexiones remotas desde dc

1. **Crear y vincular la GPO.** En la GPMC, clic derecho en la OU de equipos, _Crear un GPO en este dominio y vincularlo aquí_, con el nombre `EQ - Firewall - Admin remota`.
2. **Abrir el nodo del firewall.** Editar la GPO y luego: _Configuración del equipo → Directivas → Configuración de Windows → Configuración de seguridad → Firewall de Windows Defender con seguridad avanzada → Reglas de entrada_.
3. **Crear las reglas predefinidas.** Clic derecho, _Nueva regla → Predefinida → Compartir archivos e impresoras_. Marcar solo:
    - _Compartir archivos e impresoras (Solicitud de eco: ICMPv4 de entrada)_, perfil Dominio
    - _Compartir archivos e impresoras (SMB de entrada)_, perfil Dominio

![](https://imgur.com/n6KZ0Bi.png)

4. **Acción.** Elegir **Permitir la conexión** y finaliza.
5. **Limitar el origen.** Abrir cada regla, pestaña _Ámbito → Dirección IP remota → Estas direcciones IP_, y añadir las IP de DC1 y del cliente de administración.

![](https://imgur.com/D83OnBk.png)

6. **Aplicar en el cliente.** En PC-01, `gpupdate /force`.
7. **Verificar en el cliente:**
    - `gpresult /r /scope computer`: la GPO debe aparecer en la lista de aplicadas (powershell elevado).
    - `wf.msc → Reglas de entrada`: las dos reglas deben aparecer con el icono de directiva (no son editables en local).
8. **Probar desde DC1** (o desde el cliente de administración):
    - `ping PC-01`
    - `\\PC-01\c$` en el Explorador, con una cuenta que sea admin local del equipo.

#### Group Policy Update
En este caso, habilitaremos una GPO para actualizar las propias GPOS que creemos en el DC, desde el propio `gpmc.msc`(esto es para evitar tener que realizar `gpupdate /force` máquina por máquina)

- Creas la GPO en Equipos, y editar: _Computer Configuration > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security > Inbound Rules_.
- _New Rule_ > **Predefined: Remote Scheduled Tasks Management** > marcar las dos reglas (RPC y RPC-EPMAP) > **Allow the connection**.
- _New Rule_ > **Predefined: Windows Management Instrumentation (WMI)** > marcar solo **WMI-In** > **Allow the connection**.

> La primera vez hay que actualizar esta gpo máquina por máquina

- Otro método consiste en utilizar la Starter GPO que ya trae las reglas hechas. En `gpmc.msc` -> **Starter GPOs**. Si sale vacío o pide crear la carpeta, pulsar **Create Starter GPOs Folder**. Aparecerán las Starter GPO de sistema, entre ellas _Group Policy Remote Update Firewall Ports_.
- Clic derecho en **Group Policy Objects** > **New**. Nombre, por ejemplo **EQ_GPUPDATE_REMOTO**. En **Source Starter GPO**, elegir _Group Policy Remote Update Firewall Ports_.
- Clic derecho en **NOVEMBER > Equipos** > **Link an Existing GPO** > **EQ_GPUPDATE_REMOTO**.
- Opcional: editar la GPO y comprobar en _Inbound Rules_ que están las tres reglas (las dos de Remote Scheduled Tasks Management y WMI-In).

> En Windows, para entrar por RDP hay que pertenecer al grupo local **Remote Desktop Users** o al de **Administrators** del equipo. Una GPO abre la puerta (firewall y RDP activado), pero no decide quién tiene la llave: eso lo deciden los grupos locales de cada equipo.

1. Editar la GPO > _Computer Configuration > **Preferences** > Control Panel Settings > Local Users and Groups_.
2. Clic derecho > _New > Local Group_.
3. **Action: Update**. **Group name**: elegir en el desplegable _Remote Desktop Users (built-in)_.
4. En **Members** > **Add** > tu grupo de soporte del dominio (por ejemplo `NOVEMBER\`_GG_Soporte_) > **Action: Add to this group**.
5. **OK**, `gpupdate /force` en un cliente y comprobar con `net localgroup "Remote Desktop Users"` que aparece el grupo.

> Un detalle importante: usa **Update** y no **Replace**. Replace borra todos los miembros actuales del grupo local y deja solo los que pongas en la GPO. Con _Administrators_, ese error te puede dejar sin acceso.
### configuración avanzada gpos

#### Herencia
Si creas una sub-OU dentro de Equipos y modificas la misma GPO, el equipo hereda la de Equipos pero gana la que está más cerca del equipo, la de la sub-OU.

![](https://imgur.com/6Sbfs1U.png)

#### Block Inheritance
Se pone en una OU y corta todas las GPOs que vienen de arriba, menos las que están en _Enforced_. En este ejemplo, la sub-OU portátiles, no heredará las GPOs de la OU Equipos que la contiene.

![](https://imgur.com/WobfoyP.png)

#### Enforced
Se pone en el vínculo de una GPO (no en la OU), y gana a lo que digan las GPOs de las sub-OUs que haya debajo. Aunque la sub-OU tenga block inheritance, esta sí se impone.

![](https://imgur.com/TcY3E6Q.png)

#### Loopback processing
Generalmente, las GPOs de usuario dependen de la OU del usuario. Con loopback que dependan solamente del equipo en el que inicia sesión, o del equipo más el usuario. 

> Tiene dos modos: **Merge**, el usuario recibe sus GPOS y las del equipo (si hay contradicción, gana el equipo). **Replace**, el usuario recibe las OUs del equipo e ignora las suyas.

1. **Crea la GPO.** Una nueva GPO vinculada a la sub-OU de equipos: _C-Loopback-Portatiles_.
2. **Activa loopback.** En _Computer Configuration → Policies → Administrative Templates → System → Group Policy → Configure user Group Policy loopback processing mode_, activa la directiva de loopback en modo **Merge**/**Replace**
3. **Añade la restricción.** En la misma GPO, activa la GPO deseada.
4. **Aplícala.** Ejecuta **gpupdate /force** en el equipo y cierra la sesión.
5. **Comprueba.** El mismo usuario, con un resultado distinto según el equipo.

![](https://imgur.com/bH6iVqz.png)

#### DDP/FGPP
En la Default Domain Policy (Una GPO que afecta a todo el dominio) se definen generalmente las políticas de contraseña y bloqueo, etc. 

1. En GPMC, clic derecho en **Default Domain Policy** > **Editar**
2. Ir a **Configuración del equipo > Directivas > Configuración de Windows > Configuración de seguridad > Directivas de cuenta > Directiva de contraseñas** y configurar:
    - **Exigir historial de contraseñas:** 24
    - **Vigencia máxima de la contraseña:** 90 días
    - **Vigencia mínima de la contraseña:** 1 día
    - **Longitud mínima de la contraseña:** 12
    - **La contraseña debe cumplir los requisitos de complejidad:** Habilitada
    - **Almacenar contraseñas con cifrado reversible:** Deshabilitada (no tocar)
3. En **Directiva de bloqueo de cuenta**:
    - **Umbral de bloqueo de cuenta:** 5 intentos
    - **Duración del bloqueo de cuenta:** 15 minutos
    - **Restablecer el contador de bloqueos de cuenta tras:** 15 minutos
4. Cerrar el editor y en DC1 ejecutar `gpupdate /force`.

![](https://imgur.com/MOX96zG.png)

Para **FGPP** (*Fine-Grained Password Policies*), definimos una política más robusta que sobreescribe los valores de la DDP (ideal para altos cargos o admins)

> Ojo: Una FGPP no es una GPO, sob objetos de AD llamados PSO (Password Settings Object)

1. Abrir el **Centro de administración de Active Directory**
2. En el panel izquierdo cambiar a **vista de árbol** e ir a **november (local) > System > Password Settings Container**.
3. En el panel derecho, **Nuevo > Configuración de contraseña**
4. Rellenar:
    - **Nombre:** PSO_Admins
    - **Precedencia:** 10 (si un usuario tiene varias reglas de contraseña, gana la más baja)
    - **Exigir longitud mínima:** 15
    - **Exigir historial:** 24
    - **Requisitos de complejidad:** marcado
    - **Exigir vigencia mínima:** 1 día
    - **Exigir vigencia máxima:** 60 días
    - **Exigir directiva de bloqueo:** 3 intentos, contador a 30 min, bloqueo durante 30 min
    - Dejar marcado **Proteger contra eliminación accidental**
5. En **Se aplica directamente a**, pulsar **Agregar** y elegir **Domain Admins**
6. Pulsar **Aceptar**. 

![](https://imgur.com/TpKhUkR.png)

>No hace falta `gpupdate`, porque no es una GPO: se aplica en cuanto replica.

7. Verificar:
    - En ADAC, clic derecho en un usuario Domain Admin > **Ver configuración de contraseña resultante**.
# SMB + NTFS

Microsoft utiliza una convención para dar acceso a recursos llamada AGDLP ((Accounts → Global → Domain Local → Permissions). Básicamente defines Grupos Globales (agupan usuarios por departamento, ej. Economía) y Grupos locales de dominio (DL) por cada recurso y nivel de acceso (quién puede hacer qué sobre qué), ejemplo: DL_Economía_Modificar, DL_Economía_Lectura, DL_Impresora_Imprimir, etc.

> Los usuarios van en los G_, los G_ van dentro de los DL_. Así, los permisos NTFS se dan solo a los DL_. **¿Por qué?** Porque tras configurar los permisos una vez, las altas, bajas y cambios se gestionan solo moviendo usuarios entre grupos.

Para este ejemplo, crearemos la siguiente estructura:

```
LAB
├── Equipos
│   ├── PC-01
│   └── PC-02
├── Servidores        
├── Usuarios
│   ├── Economía      → thiago, riri
│   └── Operaciones   → chachi
└── Grupos
    ├── G_Economía             (Global)       → thiago, riri
    ├── G_Operaciones          (Global)       → chachi
    ├── DL_Economía_Modificar  (Dominio local) → G_Economía
    └── DL_Economía_Lectura    (Dominio local) → G_Operaciones
```

![](https://imgur.com/0UPSLBl.png)

1. Creamos carpeta `C:\DPTOS\Economia` -> Propiedades de `Economia` → **Sharing** → **Advanced Sharing**.

> El botón Share… es un asistente simplificado que también toca los permisos NTFS sin avisarte claramente, y así no ves qué capa estás configurando.

2. Marcar **Share this folder**.
3. **Permissions** → quitar **Everyone** → **Add** → **Authenticated Users** → marcar **Full Control** -> Aceptar todo.

![](https://imgur.com/xHOnVLr.png)

> la práctica habitual es dejar SMB abierto (Usuarios autenticados con Control total o Cambiar) y hacer todo el control fino en NTFS, con los grupos DL_

4. Luego Propiedades de `Economia` → **Security** → **Advanced** -> **Disable inheritance** → **Convert inherited permissions into explicit permissions**. 

> Esto permite conservar los permisos actuales como base, pero ya no dependen de `C:\`.


5. En la lista, quitar **Users** y dejar **SYSTEM**, **Administrators** y **CREATOR OWNER**. Luego **Add** → **Select a principal** → **DL_Economia_Modificar** → marcar **Modify** → Aceptar y finalmente **Add** → **DL_Economia_Leer** → dejar **Read & execute** → Aplicar y Aceptar.

![](https://imgur.com/fA2k7Rc.png)

## abe
Access-Based Enumeration (ABE) permite que los usuarios solo vean la carpeta y archivos a los que tienen acceso. Se activa en el recurso compartido, no en NTFS:

1. **Server Manager** → **File and Storage Services** → **Shares**.
2. Clic derecho en **Economia** → **Properties** → **Settings**.
3. Marcar **Enable access-based enumeration** → Aceptar.

> En el ejemplo anterior, dentro de la carpeta compartida de Economía, creamos una subcarpeta `Presupuesto 2026` a la que deshabilitamos herencia y eliminamos el DL_Leer. De modo que los usuarios que no eran del grupo economía no podían acceder

![](https://imgur.com/QXV8al5.png)

## gpp

El siguiente escenario es crear una gpp para que cada usuario tenga una unidad de red mapeada a la carpeta de su departamento, además de una segunda unidad de red **recursos** donde todos pueden acceder, pero solo rh puede modificar. Para este ejemplo, hemos creado la siguiente estructura:

```
C:\DPTOS → contenedor local, no compartido 
├── Economia → \\DC1\Economia (ABE) 
├── RH → \\DC1\RH (ABE) 
└── OPS → \\DC1\OPS (ABE) 
C:\RECURSOS → \\DC1\RECURSOS (ABE)
```

| Grupo DL_                | Permiso NTFS | Recurso  | Miembros      |
| ------------------------ | ------------ | -------- | ------------- |
| DL_Economia_Modificar    | Modificar    | Economia | G_Economia    |
| DL_Operaciones_Modificar | Modificar    | OPS      | G_Operaciones |
| DL_RH_Modificar          | Modificar    | RH       | G_RH          |
| DL_Recursos_Modificar    | Modificar    | RECURSOS | G_RH          |
| DL_Recursos_Leer         | Lectura      | RECURSOS | Domain Users  |

1. **GPMC** → clic derecho en la OU **Usuarios** → **Create a GPO in this domain, and Link it here** → nombre: `U_Unidades_Red`.
2. Clic derecho en la GPO → **Edit** → **User Configuration** → **Preferences** → **Windows Settings** → **Drive Maps**.
3. Clic derecho → **New** → **Mapped Drive**:
    - **Action**: Update
    - **Location**: `\\DC1\Economia`
    - **Reconnect**: marcado
    - **Label as**: Economia
    - **Drive Letter**: Use → **S:**

![](https://imgur.com/1Cji1ng.png)

4. Pestaña **Common** → marcar **Item-level targeting** → **Targeting…** → **New Item** → **Security Group** → los tres puntos -> **G_Economia** -> Check → OK.

![](https://imgur.com/jL5hCYA.png)

5. Repetir los pasos 3 y 4 para `\\DC1\RH` (S:, G_RH) y `\\DC1\OPS` (S:, G_Operaciones).
6. Una última unidad para `\\DC1\RECURSOS`, letra **R:**, **sin** item-level targeting.
## redirección de carpetas

Consiste en que Documentos y Escritorio de cada usuario no se guarden en el disco del PC, sino en una carpeta suya del servidor, aunque el usuario las siga viendo en el sitio de siempre. 

> Por dentro, la GPO cambia la ruta de esas carpetas en el registro del usuario para que apunten a algo como `\\DC1\Perfiles$\%USERNAME%\Documents`. El resto del perfil (AppData, configuración) sigue siendo local.

1. Crear `C:\Redireccion`.
2. Compartir como **Redireccion$**

> El `$` permite ocultar la carpeta al navegar por la red. 

4. Compartir (Adavanced Sharing -> Autheticated Users -> Full Control), activar ABE, en pestaña Security -> Opciones avanzadas → Deshabilitar herencia → Quitar todos los permisos heredados 

> Aquí Domain Users debe tener permisos de _Recorrer carpeta_, _Mostrar carpeta / Leer datos_, _Leer atributos_ y _Crear carpetas / Anexar datos_ → **Solo esta carpeta** (Cada usuario puede crear su propia carepta pero no puede ver/entrar al resto)

5. En GPMC, crear **U_Redireccion_Carpetas** en **Usuarios**.
6. Luego _User Configuration -> Policies -> Windows Settings -> Folder Redirection -> Documents_ → clic derecho → Properties.
7. Pestaña _Target_:
    - Setting: **Basic**.
    - Target folder location: **Create a folder for each user under the root path**.
    - Root path: `\\DC1\Redireccion$`

> Ojo, poner la ruta de red, no la ruta local `C:\Redireccion`

8. Pestaña _Settings_:
    - Desmarcar **Grant the user exclusive rights** (para que los admins puedan entrar)
    - Dejar marcado **Move the contents…**.
9. Repetir los pasos 6–9 con **Desktop**.

![](https://imgur.com/Q40U9zo.png)

# RSAT 
Es importante tener en cuenta que la contraseña Administrator no debe usarse para el día. Lo ideal es crear una cuenta separada para cada admin (trazabilidad) y que el DC pueda gestionarse desde una estación a través de RSAT.

En este ejemplo, utilizaremos el usuario `cesar` y la cuenta `adm-cesar`

1. **Crear la OU:** en ADUC, dentro de **LAB**, crear la OU **Admins** y deja marcada la protección contra eliminación accidental.

> Es buena práctica crear una OU separada para los Domain Admins, o para los usuarios con privilegios administrativos en general.

2. **Crear usuario normal:** **cesar** en **LAB/Usuarios**, sin grupos de administración. 
3. **Crear la cuenta de admin:** **adm-cesar** en **LAB/Admins**. En la pestaña **Miembro de**, agregarla a **Domain Admins**.
4. **Instalar la GPMC en PC-01**  
    `Add-WindowsCapability -Online -Name Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0`
5. **Iniciar sesión en pc como cesar**
6. **Abrir las consolas como adm-cesar sin cerrar sesión.** 

> Lo dicho: **Retirar Administrator del día a día es recomendable**: ponerle una contraseña larga, guardarla y, en lo adelante, administrar solo con adm-cesar desde pc.




---

## Archivo: configuracion-basica-windows-server.md

# configuración de windows server

> Previamente hay que [instalar windows server](instalacion-windows-server-proxmox.md)

## glosario básico

- **SYSVOL**: carpeta compartida de cada DC donde se guardan las GPO y los scripts. Se replica entre DCs para que todos tengan lo mismo.
- **NETLOGON**: es un recurso compartido dentro de SYSVOL donde van los scripts de inicio de sesión, y también el servicio que autentica a usuarios y equipos y registra en DNS los registros del DC.
- **KDC (Key Distribution Center)**: el servicio de Kerberos. Cuando inicias sesión, te da el “ticket” que demuestra quién eres para acceder a recursos sin volver a meter la contraseña.
- **Kerberos**: el protocolo de autenticación de AD. Es sensible a la hora: si los relojes difieren más de 5 minutos, falla.0
- **GC (Catálogo Global)**: copia resumida de todos los objetos del bosque, para búsquedas rápidas y para el inicio de sesión.
- **DFSR**: el mecanismo que replica SYSVOL entre DCs.
- **DSRM (Directory Services Restore Mode)**: un modo de arranque especial del DC con AD apagado, como el “modo seguro” de un controlador de dominio. Se usa para reparar o restaurar la base de datos de AD.
- **RODC (Read-Only Domain Controller)**: un DC de solo lectura, pensado para sitios poco seguros como una sucursal pequeña. Tiene una copia de AD que no se puede modificar ahí; los cambios se hacen en un DC normal y le llegan replicados. Por defecto no guarda las contraseñas de los usuarios, solo las de quienes autorices. 
- **Registros SRV**: son las entradas DNS que dicen dónde está el DC, por ejemplo “LDAP de november.lab está en dc1, puerto 389”. Los clientes los consultan para encontrar el DC al unirse al dominio o iniciar sesión. El servicio Netlogon los crea en DNS al arrancar.
- **UNC** (_Universal Naming Convention_) es el formato Windows para escribir la ruta de un recurso de red: `\\servidor\recurso\archivo`. Aquí _servidor_ puede ser un nombre corto, un FQDN o una IP y _recurso_ es el nombre del recurso compartido, no la carpeta física del disco. Las **Hardened UNC Paths** son reglas que el cliente aplica a ciertas rutas UNC concretas, como `\\*\SYSVOL` y `\\*\NETLOGON`, exigiendo autenticación mutua para conectarse a ellas.
## primeros pasos

1. Definir un nombre de host en Server Manager -> Local Server -> Computer name

![](https://imgur.com/8PpSjwx.png)

2. Definir IP: Local Server -> Ethernet -> Properties -> IPV4

![](https://imgur.com/qVBOIoz.png)

> En este punto, sería buena idea instalar windows app y gestionar el server desde escritorio remoto. Hay que habilitarlo en Local Server -> Remote Desktop -> Enable

3. Ahora instalamos el rol. Server Manager → **Manage → Add Roles and Features** → Role-based → este servidor → marcar **Active Directory Domain Services** (aceptar las herramientas que añade) → Install.

![](https://i.ibb.co/mF2py1Sy/Screenshot-2026-11-05-at-12-34-14.png)

4. Promover a DC. Pulsar la bandeja de aviso -> **Promote this server to a domain controller**

![](https://imgur.com/r7Dmg5q.png)
> Esperar al reinicio posterior a la promoción y unos 10-15 minutos, para que DNS, Netlogon y SYSVOL terminen de inicializarse y registrarse, luego ejecutar `dcdiag /q` para verificar que no haya errores.

5. **Configurar el asistente**
	- **Deployment:** _Add a new forest_.
	- **Root domain name:** evitar `.local` e `.internal` (reservado para uso privado)
	- **Niveles funcionales:** Windows Server 2025.
	- Dejar marcados **DNS server** y **Global Catalog** (el DC hará de DNS Server, lo recomendado. Además, el primer DC debe tener activado el catálogo global: es la guía telefónica de todo el bosque, sabe quién está en cada dominio sin tener que preguntarle a cada uno)
	- **RODC** queda desmarcado (esto se utiliza para crear DC con una copia de AD de solo lectura, ideal en entornos de poca seguridad)
	- **Contraseña DSRM:** sirve para la recuperación de AD.
	- Ignorar el aviso de delegación DNS, el nombre NetBIOS sugerido y las rutas por defecto.
	- Install. Se reinicia solo.

> Sobre DNS delegation: Sirve para que el DNS de la zona padre (`lab` en este ejemplo) redirija las consultas de `november.lab` hacia el DC. Como nadie gestiona `lab`, no hay dónde crear esa delegación, y por eso sale el aviso.

![](https://imgur.com/IBY6e8G.png)

6. **Ajustar DNS**
	- Durante la promoción a DC, el asistente configura la 127.0.0.1 como dns preferido, hay que cambiar esto y poner la ip del DC como preferida: Config -> Red -> tarjeta Ethernet -> DNS server assignment -> Edit -> preferido: ip del DC / alternativo: 127.0.0.1
	- Además, hay que configurar un dns de internet (el dc solo responde consultas de su dominio `november.lan`. Para consultas externas hay que pasarle un dns de internet): Server Manager -> Tools -> DNS -> click derecho en DC1 -> Properties -> Forwarders -> Edit -> 1.1.1.1 

> Comprobamos con `nslookup dc1.november.lab` y luego `nslookup google.com`

![](https://imgur.com/HZFokvj.png)

7. **Ajustar la zona de búsqueda inversa**

	- ya tienes la zona directa configurada (tus servidores dns traducirán nombres a ip). La zona inversa hace lo contrario (asocia una ip a un nombre). Sirve para que `nslookup` muestre el nombre del servidor en vez de “UnKnown”; logs, herramientas y algunos servicios muestren nombres en lugar de IPs, etc.
	- En Server Manager -> Tools -> DNS -> Reverse Lookup Zones -> New Zone
	- Primary Zone (con "Store the zone in Active Directory" marcado) -> IPv4 Reverse Lookup Zone -> Network ID: 10.10.10 (creará la zona `10.10.10.in-addr.arpa`) -> Dynamic updates: Allow only secure dynamic updates -> Finish
	- Comprobamos:

```powershell
PS C:\WINDOWS\system32> nslookup 10.10.10.10
Server:  UnKnown
Address:  ::1

*** UnKnown can't find 10.10.10.10: Non-existent domain
PS C:\WINDOWS\system32> ipconfig /registerdns

Windows IP Configuration

Registration of the DNS resource records for all adapters of this computer has been initiated. Any errors will be reported in the Event Viewer in 15 minutes.
PS C:\WINDOWS\system32> nslookup 10.10.10.10
Server:  UnKnown
Address:  ::1

Name:    DC1.november.lab
Address:  10.10.10.10

PS C:\WINDOWS\system32>
```

8. **Configurar NTP**
Es buena práctica configurar un servidor NTP externo

```powershell
w32tm /config /manualpeerlist:"hora.roa.es pool.ntp.org" /syncfromflags:manual /reliable:yes /update
Restart-Service w32time
w32tm /query /status

# si falla forzar la sincronización
w32tm /resync /rediscover
w32tm /query /status
```
## configuración de DHCP

1. **Instalar el rol:** Server Manager → Manage → Add Roles and Features → Role-based → DC1 → marcar **DHCP Server** (aceptar añadir las herramientas) → Next hasta Install.

![](https://imgur.com/0go0zy3.png)

2. Al terminar, clic en la bandera amarilla → **Complete DHCP configuration** → Commit (Esto crea los grupos de seguridad y autoriza el servidor en AD con las credenciales del dominio)

![](https://imgur.com/Lnt42op.png)

3. **Crear el ámbito**: Tools -> DHCP -> desplegar dc1 -> click derecho en IPV4 -> New scope

![](https://imgur.com/LlSE6nf.png)


4. **Crear el ámbito:** Tools → DHCP → desplegar dc1 → clic derecho en **IPv4** → **New Scope**:
    - Nombre: LAB
    - Rango: 10.10.10.100 – 10.10.10.200, máscara 255.255.255.0
    - Exclusiones: ninguna (el pool ya no incluye .1 ni .10)
    - Duración de la concesión: por defecto (8 días)
    - Configure options now: **Yes**
    - Router (003): 10.10.10.1 → Add
    - Domain name (015) y DNS (006): el asistente rellena el dominio. En DNS dejar solo 10.10.10.10 y eliminar cualquier otra IP que proponga.
    - WINS: saltar
    - Activate scope now: **Yes**

> Verificar en la consola DHCP, IPv4 debe tener el icono verde (autorizado y activo). Si sale una flecha roja, clic derecho en dc1 → **Authorize** y luego refrescar.

## configuración OUs
En Server Manager -> Tools -> Active Directory Users and Computers:
1. Clic derecho en **november.lab** → New → Organizational Unit → **LAB** → OK.
2. Clic derecho en **LAB** → New → Organizational Unit, y repetir para cada una: **Equipos**, **Servidores**, **Usuarios**, **Grupos**.
3. Dejar marcada “Protect container from accidental deletion” en todas.
4. Redirigir los nuevos equipos/usuarios a las carpetas creadas

```
PS C:\WINDOWS\system32> redircmp "OU=Equipos,OU=LAB,DC=november,DC=lab"
Redirection was successful.
PS C:\WINDOWS\system32> redirusr "OU=Usuarios,OU=LAB,DC=november,DC=lab"
Redirection was successful.
PS C:\WINDOWS\system32>
```

![](https://imgur.com/WyhwApt.png)

### Delegación de control
En vez de hacer Domain Admin a todo el que tenga que resetear contraseñas, es buena práctica crear un grupo con  permisos (resetear contraseñas, desbloquear cuentas), y solo sobre una OU concreta. 

> El asistente de delegación añade automáticamente entradas a la ACL de esa OU.

1. **Crear el grupo:** en LAB/Grupos, un grupo global de seguridad **G_Helpdesk**.
2. **Crear un técnico de prueba:** en LAB/Usuarios, un usuario **soporte1**, y añadirlo a G_Helpdesk.
3. **Primera delegación, para resetear contraseñas:**
    - Clic derecho en la OU **LAB/Usuarios** > **Delegar control**.
    - Agregar **G_Helpdesk**.
    - Marcar **Restablecer contraseñas de usuario y forzar el cambio de contraseña en el siguiente inicio de sesión**.
    - Finalizar.
4. **Segunda delegación, para desbloquear.** Desbloquear no viene en las tareas comunes. Hay que hacerlo aparte:
    - Otra vez **Delegar control** sobre LAB/Usuarios, con **G_Helpdesk**.
    - Elegir **Crear una tarea personalizada**.
    - **Sólo los siguientes objetos de la carpeta** > marcar **Objetos Usuario**
    - En permisos, desmarcar **General** y marcar **Específicos de propiedades**
    - Marcar **Leer lockoutTime** y **Escribir lockoutTime**.
    - Finalizar.
5. **Instalar RSAT en PC-01:** Configuración -> Sistema -> Características opcionales -> Agregar -> **RSAT: Herramientas de Active Directory Domain Services**.

> Para este paso ver la sección [RSAT](configuracion-avanzada-windows-server#RSAT)

> Para comprobar, en ADUC -> **Ver > Características avanzadas**. En LAB/Usuarios -> Propiedades -> **Seguridad** -> **Opciones avanzadas**. Aparecerán las entradas de G_Helpdesk.


## Unir equipo al dominio

> Antes de unir un equipo al dominio, conviene crear una cuenta de usuario en AD. 

1. Ejecutar `sysdm.cpl` → pestaña Computer Name → **Change**.
2. Ahí cambiar el nombre y unir en el mismo paso: marcar **Domain** -> escribir el dominio → OK.
3. Credenciales: Administrador del dominio y su contraseña.
4. Esperar confirmación -> reiniciar.

![](https://imgur.com/kr5lIQS.png)

> Seguir con [configuracion avanzada windows server](configuracion-avanzada-windows-server.md)




---

## Archivo: cv-cesar-cuervo.md

# CÉSAR CUERVO ORIZONDO
**Ingeniero Informático | Soporte IT N1/N2 & Sistemas | Cisco CCNA**

Santiago de Compostela, A Coruña · 623 932 263 · cuervo63542@gmail.com  
[linkedin.com/in/cesarcuervo](https://linkedin.com/in/cesarcuervo) · [github.com/spinning-tree](https://github.com/spinning-tree) · Carné B · Disponibilidad inmediata

## PERFIL PROFESIONAL
Ingeniero en Ciencias Informáticas (titulación con equivalencia oficial a Grado universitario en España) y certificado **Cisco CCNA** con 8 años de experiencia previa en soporte técnico N1/N2, administración de sistemas Windows Server/Active Directory y mantenimiento de redes. Recientemente reincorporado al sector tecnológico mediante certificación CCNA, nivel C1 de inglés y despliegue de laboratorio empresarial propio. Especializado en diagnóstico estructurado, resolución de incidencias bajo presión y documentación técnica.

## CERTIFICACIONES Y FORMACIÓN ACADÉMICA
* **Cisco Certified Network Associate (CCNA)** — Cisco | Octubre de 2026
* **Google IT Support Professional Certificate** — Google | Noviembre de 2025
* **Ingeniero en Ciencias Informáticas** — Universidad de las Ciencias Informáticas (La Habana) | 2010 *(Equivalencia oficial al nivel académico de Grado reconocida en España)*

## PROYECTOS Y ACTUALIZACIÓN TÉCNICA (2025 – 2026)
* **Laboratorio de Infraestructura y Redes (Proxmox / Windows Server / Linux):** Despliegue y administración de entorno virtualizado con Windows Server 2022, clientes Windows 10/11 unidos a dominio, Active Directory, GPO, LAPS, BitLocker y servicios DNS, DHCP, SMB, web y SSH. Integración en GNS3 con routers OpenWrt para escenarios de routing, switching, VLANs, redundancia y seguridad perimetral.
* **Administración de Microsoft 365:** Gestión de usuarios, licencias, Entra ID, Exchange Online (buzones compartidos, grupos de distribución) y políticas de autenticación multifactor (MFA).
* **Gestión de Servicios IT (ITSM):** Simulación de flujos de escalado N1/N2, gestión de SLAs y base de conocimiento en Jira Service Management y GLPI.
* **Documentación y Automatización:** Guías técnicas paso a paso, diagramas de red y scripts de diagnóstico en PowerShell y Bash publicados en [github.com/spinning-tree](https://github.com/spinning-tree).

## COMPETENCIAS TÉCNICAS
* **Soporte y Operaciones IT:** Service Desk N1/N2 presencial y remoto (AnyDesk, RDP), ticketing y flujos ITSM/ITIL (Jira Service Management, GLPI), inventario de activos, diagnóstico de hardware/periféricos y redacción de procedimientos.
* **Sistemas y Cloud:** Windows 10/11, Windows Server 2022, Active Directory (usuarios, OU, GPO, replicación), DNS/DHCP, BitLocker, LAPS, Microsoft 365 / Entra ID / Exchange Online, Linux (Debian, gestión de servicios systemd, permisos, SSH, cron), virtualización con Proxmox VE, PowerShell y Bash básico.
* **Redes y Seguridad:** Configuración de switching y routing Cisco, VLANs, trunking, EtherChannel, OSPF, NAT, VPN, redundancia, hardening básico y respaldo/restauración de configuraciones.
* **Idiomas:** Español (nativo) · Inglés (C1 Avanzado — certificado EF SET, noviembre de 2026).

## EXPERIENCIA PROFESIONAL IT
**Administrador de Sistemas y Soporte IT** | Ministerio de Energía y Minas (La Habana, Cuba) | *2013 – 2018*
* Resolución de 20–35 incidencias diarias de sistemas Windows, aplicaciones corporativas, hardware y conectividad mediante atención telefónica y soporte remoto (AnyDesk, RDP).
* Administración de Active Directory: gestión del ciclo de vida de usuarios, equipos, unidades organizativas (OU) y directivas de grupo (GPO).
* Diagnóstico, reparación y mantenimiento preventivo/correctivo de estaciones de trabajo e impresoras en red; despliegue de sistemas operativos y sustitución de componentes.

**Redactor Técnico IT (Jornada parcial)** | Softalian S.A. (Remoto) | *2013 – 2018*
* Elaboración, traducción técnica (inglés-español) y adaptación de manuales de usuario, guías de configuración y procedimientos de resolución de problemas.

**Administrador de Sistemas y Soporte IT** | Centro de Estudios Militares (La Habana, Cuba) | *2010 – 2013*
* Administración integral de red corporativa con Windows Server y Active Directory para ~50 puestos de trabajo, actuando como único punto de contacto para soporte IT.
* Instalación, configuración, clonado y recuperación de equipos; diagnóstico y resolución de incidencias de sistemas, red local y software.
* Control de inventario de hardware y licencias mediante hojas de cálculo avanzadas y elaboración de documentación interna para incidencias recurrentes.

## EXPERIENCIA COMPLEMENTARIA (2018 – 2026)
**Camarero** | Restaurante Krystal (Santiago de Compostela) | *Febrero de 2025 – Noviembre de 2026 (Empleo temporal de transición)*  
**Recepcionista** | Hostal Riosol (Monforte de Lemos, Lugo) | *Marzo de 2018 – Febrero de 2025*  
* *Competencias transferibles a Soporte IT:* Atención directa al público y gestión de incidencias en tiempo real bajo alta presión, comunicación efectiva con clientes nacionales e internacionales (uso diario de inglés), manejo de software de gestión/reservas y trabajo coordinado en equipo.


---

## Archivo: instalacion-ct-proxmox.md

# Instalación CT en proxmox

# conceptos previos

- **rootfs**: _root filesystem_ es el sistema de archivos raíz de Linux: todo lo que cuelga de `/` (`/etc`, `/bin`, `/home`, `/var`...) además de todos los archivos dentro (programas, librerías, configuraciones). En este caso, es el "disco" del CT. Se descarga como plantilla (arhivos de Debian **sin kernel**) que proxmox descomprime dentro del volumen rootfs del CT.

# descargar plantilla e instanciar

**Paso 1. Subir plantilla**

En **local (november)** -> CT Templates -> Templates -> **debian-13-standard**
	- **Upload:** subir una plantilla desde el ordenador.
	- **Download from URL:** descargar una plantilla desde un enlace.
	- **Templates:** mostrar el catálogo oficial de Proxmox, con plantillas listas para descargar. 

![](https://imgur.com/jGQoRtO.png)

**Paso 2. Crear el contenedor: pestaña General** 

Pulsar **Create CT** (arriba a la derecha) y rellenar:
	- **Node:** Es el host físico donde se ejecutará el contenedor.
	- **CT ID:** el id que tendrá el CT.
	- **Hostname:** nombre del sistema dentro del contenedor.
	- **Unprivileged container:** marcado. El usuario root del contenedor corresponde en el host (proxmox) a un usuario sin privilegios (UID 100000), así que una fuga del contenedor no da acceso de root a Proxmox.
	- **Nesting:** marcado. Permite ejecutar contenedores anidados.
	- **Resource Pool:** vacío. Sirve para agrupar máquinas y asignar permisos a otros administradores; no es necesario en este caso.
	- **Password / Confirm password:** la contraseña de root del contenedor.
	- **SSH public key:** para iniciar sesión por SSH con una clave pública en lugar de con contraseña. 

**Paso 3. Pestaña Template**

- **Storage:** local. Es el almacenamiento de tipo directorio del host, donde Proxmox guarda las plantillas de contenedor, las ISOs y las copias de seguridad.
- **Template:** Cargar la plantilla descargada: `debian-13-standard_…_amd64.tar.zst`. 

**Paso 4. Pestaña Disks**

- **rootfs:** es el disco raíz del contenedor (`/`), donde quedará todo su sistema de archivos: `/etc`, `/var`, `/home`, etc. 
> Se pueden añadir más discos con **Add**, pero no hace falta para este caso.
- **Storage:** local-lvm. Es el almacenamiento LVM-thin del host, donde se guardan los discos de VMs y CTs. 
> Con _thin provisioning_, el volumen solo ocupa espacio real a medida que se escriben datos.
- **Disk size (GiB):** Para un sistema funcional 8GB es mínimo recomendable.
- **Resto de opciones** (mount options, ACLs, quota): por defecto. Son ajustes avanzados de montaje y control de espacio que no se necesitan aquí.

**Paso 5. Pestaña CPU**
- **Cores:** 1. Es el número de núcleos que el contenedor puede ver y usar. No se reservan en exclusiva: el kernel del host los reparte entre todas las máquinas mediante cgroups.
- **CPU limit / CPU units** (opciones avanzadas): por defecto. La primera pone un tope de uso de CPU y la segunda da prioridad a un contenedor frente a otros cuando hay competencia. 

**Paso 6. Pestaña Memory**
- **Memory (MiB):** 512. Es la RAM máxima que puede usar el contenedor. Es un límite, no una reserva: el contenedor solo consume lo que usa de verdad, que en este caso serán unas decenas de MB.
- **Swap (MiB):** 512. Es memoria de reserva en disco que se usa si se llena la RAM. Evita que el sistema mate procesos por falta de memoria, a cambio de ir más lento.

**Paso 7. Pestaña Network**

- **Name:** eth0. Es el nombre de la interfaz de red dentro del contenedor.
- **MAC address:** auto. Proxmox genera una dirección MAC única para la interfaz virtual.
- **Bridge:** Es el switch virtual al que se conecta la interfaz.
- **VLAN Tag:** vacío. Sirve para etiquetar el tráfico en una VLAN concreta del bridge.
- **Firewall:** por defecto. Activa el firewall de Proxmox en esta interfaz, pero solo filtra si el firewall también está habilitado a nivel de datacenter y del contenedor.
- **IPv4:** Configurar IP/CIDR y máscara
- **Opciones avanzadas** (Disconnect, MTU, Rate limit): por defecto. Sirven para desconectar la interfaz, cambiar el tamaño máximo de paquete o limitar el ancho de banda.

**Paso 8. Pestaña DNS**
- **DNS domain:** Es el sufijo DNS que se añade a los nombres cortos.
- **DNS servers:** Es el servidor que resuelve los nombres. 

> Si queda vacío, Proxmox usa el del host.

![](https://imgur.com/7ZDMCBM.png)

**Paso 9. Crear e iniciar el contenedor**
Proxmox abrirá una ventana de tarea. Cuando aparezca **TASK OK**, el contenedor estará creado y arrancado. Levantar el CT.





---

## Archivo: instalacion-linux-proxmox.md

# instalar linux en proxmox

1. Abrimos la consola de proxmox y traemos un qcow2 de debian desde sus servidores

```shell
wget https://cloud.debian.org/images/cloud/trixie/latest/debian-13-genericcloud-amd64.qcow2
```

2. Ahora descargamos **libguestfs-tools**, un paquete de herramientas que nos permitirá "inyectarle" el qemu agent (para que proxmox se comunique con la vm) al qcow2 antes de convertirlo en plantilla

```shell
apt install -y libguestfs-tools
virt-customize -a debian-13-genericcloud-amd64.qcow2 --install qemu-guest-agent --truncate /etc/machine-id
```

3. Creamos la VM:
	- **General:** VM ID `9000`, Name `debian13-tpl`
	- **OS:** _Do not use any media_, Type _Linux_
	- **System:** Qemu Agent marcado, SCSI Controller _VirtIO SCSI single_ (el resto por defecto)
	- **Disks:** borra el disco (el disco será el propio qcow2)
	- **CPU:** 1 core, Type _host_ (la vm ve la cpu del equipo directamente y logra mayor rendimiento)
	- **Memory:** 1024
	- **Network:** Bridge `vmbr1`, Model _VirtIO_, Firewall desmarcado
	- **Confirm:** _Finish_ sin arrancar


![](https://imgur.com/lh4Lw66.png)


4. Creada la VM vacía sin disco, ahora tocar mapear esa vm al qcow2 de debian. Desde la consola de proxmox, ejecutamos

```bash
qm disk import 9000 /root/debian-13-genericcloud-amd64.qcow2 local-lvm
```

5. Aparecerá un unused disk 0 en la pestaña VM -> Hardware -> Unused Disk 0. Lo configuramos con estos valores:
	- **Bus/Device:** SCSI 0 (el puerto donde se conecta el disco)
	- **Discard:** marcado (cuando debian borra ficheros, avisa al host para que recupere ese espacio)
	- **IO thread:** marcado (gana rendimiento)
	- **SSD emulation:** marcado (en _Advanced_) para que la vm vea un disco ssd


[![](https://imgur.com/XHXPwqb.png)


> Aquí conviene aumentar el tamaño por defecto del disco (3gb) para contar con espacio de sobra: _Hardware → Hard Disk (scsi0) → Disk Action → Resize_ → **Size Increment: 17** → **Resize disk**.

6. Ahora cloud-init. Debian (la imagen cloud, no una ISO normal) viene con un programa llamado cloud-init que es el que busca en el primer arranque para cargar la configuración del sistema (username, password, dns, ip, ssh, etc.). La idea aquí es montar una unidad virtual para que debian encuentre esos datos.
	- Para ello borramos la unidad de CD/DVD que trae la VM
	- **Add → CloudInit Drive**, con Bus _IDE 2_ y Storage `local-lvm` → **Add**

7. En la pestaña **Cloud-Init** rellenamos los datos sin tocar la ip config (como queremos convertirlo en plantilla, no definimos ip, cada clon tendrá la suya propia más adelante). Damos a **Regenerate Image**

![](https://imgur.com/QrX5Tk5.png)

8. En Options -> Boot Order: Ajustar el orden de arranque: marca SCSI0 y subirlo al primer puesto

![](https://imgur.com/rmB4HLo.png)

9. En Hardware -> Add -> Serial Port -> 0 -> **Add**, luego Hardware -> Display -> Graphic card -> Serial Terminal 0 -> OK

> Esto es para que la consola de promox utilice xterm.js. Las imágenes cloud están pensadas para servidores sin pantalla. Con este paso desviamos la consola al puerto serie para poder interactuar con debian.

![](https://imgur.com/gYgjOLq.png)


10. Ahora toca convertir la VM en plantilla. Clic derecho en **9000 (debian13-template) → Convert to template** → **Yes**.

> Esta paso no se puede deshacer: una plantilla no vuelve a ser VM. Si quisieramos modificar algo, hacemos un clon, modificamos y convertimos ese clon en la nueva plantilla.


11. Ahora click derecho en la plantilla -> Clone
	- VM ID: tal cual
	- Name: cualquiera
	- Mode: Full/Linked
	- Target: local-lvm

12. En Cloud-Init del nuevo clone, configuramos IP Config (ip estática y gateway de proxmox en vmbr1). Luego **Regenerate Image**

![](https://imgur.com/K3n9JrI.png)


13. Arrancamos la VM y comprobamos que obtuvo ip

```shell
ip -4 a; ip r; cat /etc/resolv.conf; ping -c 3 8.8.8.8
```



---

## Archivo: instalacion-proxmox.md

# instalación de proxmox

2. Descarga la ISO más reciente de Proxmox VE desde [https://www.proxmox.com/en/downloads](https://www.proxmox.com/en/downloads)

3. Descarga Balena Etcher

> Ojo: Balena Etcher necesita permisos de admin. Ejecútalo desde terminal: `sudo /Applications/balenaEtcher.app/Contents/MacOS/balenaEtcher`

4. En el target pc, booteas desde el usb y eliges **Install Proxmox VE (Graphical)**. A partir de ahí es todo siguiente -> siguiente (región, idioma, contraseña, etc.)

![](https://i.imgur.com/rXmUH4k.jpg)

5. En la sección de red, pones un FQDN cualquier (*hostname.domain_name*) y en la ip cualquiera que no esté en el rango dhcp del router ISP, gateway el del ISP y el servidor DNS. Luego -> Instalar

> El equipo proxmox necesita estar conectado por cable al router ISP

![](https://i.imgur.com/q6lTMZy.jpg)

6. Al reiniciar, mostrará pantalla de login. Ya puedes dejar el t480 cerrado y gestionarlo remoto.

> Ojo: en el t480, al bajar la tapa el equipo entra en suspensión. Modifica el `/etc/systemd/logind.conf.d` y todo lo que ponga `HandleLidSwitch` lo pones en ignore. Luego reinicias el proceso con `systemctl restart systemd-logind`

7. Ahora toca desactivar las suscripciones de proxmox (parches de seguridad, corrección de errores, etc.). En la vm -> updates -> repositories, desactiva la ceph y la pve (que son las oficiales de proxmox y hay que pagar) y añades un repo `No-Subscription` para recibir las actualizaciones

> Ambos repos reciben lo mismo; el No-Subscription lo recibe antes y el enterprise, después de más pruebas.


![](https://i.imgur.com/BZYAczW.png)

8. Ahora, desde ssh en el pc de gestión ejecutas `sudo apt update && sudo apto full-upgrade -y`
9. Ya puedes [instalar windows](instalacion-windows-proxmox.md), [instalar linux](instalacion-linux-proxmox.md), [instalar windows server](instalacion-windows-server-proxmox)

> IMPORTANTE: Proxmox crea dos almacenamientos al instalarse, sobre el mismo disco: **local**: una carpeta normal (`/var/lib/vz`) del sistema de ficheros del host donde se guardan los ISOs, plantillas de contenedores, backups y snippets de cloud-init. Y **local-lvm**: un pool **LVM-thin**. Guarda **discos de VMs y contenedores**.
## setear threshold de batería

1. verifica primero el threshold

```
root@november:~# cat /sys/class/power_supply/BAT0/charge_control_start_threshold 
root@november:~# cat /sys/class/power_supply/BAT0/charge_control_end_threshold 
root@november:~# cat /sys/class/power_supply/BAT1/charge_control_start_threshold 
root@november:~# cat /sys/class/power_supply/BAT1/charge_control_end_threshold 
```

2. configura los valores deseados

```
root@november:~# echo 75 > /sys/class/power_supply/BAT0/charge_control_start_threshold
root@november:~# echo 80 > /sys/class/power_supply/BAT0/charge_control_end_threshold
root@november:~# echo 75 > /sys/class/power_supply/BAT1/charge_control_start_threshold
root@november:~# echo 80 > /sys/class/power_supply/BAT1/charge_control_end_threshold
```

> No queda demostrado que estos valores se conserven si el euiqpo se reinicia.



---

## Archivo: instalacion-windows-proxmox.md

# instalación de windows

> Previamente hay que [instalar proxmox](instalacion-proxmox.md)

## virtio-win.iso

1. Lo primero es instalar los drivers del hardware de proxmox (disco, red, etc.). Sin ellos Windows no reconoce el disco ni la tarjeta de red VirtIO.
2. En local -> ISO Images -> Download from URL, pegamos esto:
   `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso`
3. Esperamos a que salga `TASK OK`

![](https://i.imgur.com/SBypM6I.png)
## crear la vm de windows

1. En la web de windows (https://www.microsoft.com/es-es/evalcenter) descargar la .iso de windows 11 enterprise
2. Una vez descargadas, cargarlas en proxmox: Local -> ISO Images -> Upload

![](https://i.imgur.com/5ERrkf5.png)

3. Cargadas las .iso, vamos a **Create VM**. En **General** ponemos un nombre a la VM

![](https://i.imgur.com/BhS6z7R.png)

4. En la pesataña **OS**, configuramos

	- Storage: local
	- ISO Image: La ISO que descargamos
	- Type: Microsoft Windows
	- Add additional drive for VirtIO drivers: Seleccionamos la ISO de VirtIO

![](https://i.imgur.com/RbRexgh.png)

5. En **System**
	- Machine: q35 (es más moderno)
	- BIOS: OVMF (UEFI) porque SEABIOS es legacy
	- Add EFI Disk: activado.
	- EFI Storage: local-lvm. en un PC real, UEFI guarda su configuración (orden de arranque, claves de Secure Boot) en una memoria NVRAM de la placa. En la VM, esa memoria es este pequeño disco; sin él, la configuración se pierde en cada arranque. Va en `local-lvm` porque ahí se guardan los discos de las VMs, mientras que `local` es para ficheros como ISOs y backups
	- SCSI Controller: VirtIO SCSI single. Es el controlador de virtio-win que windows necesita
	- Qemu Agent: activado. crea un canal de comunicación entre Proxmox y la VM
	- Add TPM: activado. añade un TPM 2.0 virtual emulado por software (en una pc real, el tpm es un chip físico de seguridad que guarda claves de BitLocker, cifrado, etc.)
	- TPM-Storage: local-lvm
	- Version: 2.0

![](https://i.imgur.com/TMmbgll.png)

6. Pestaña Disks:
	- **Bus/Device:** _SCSI_, _0_. Usa el controlador VirtIO SCSI elegido
	- **Storage:** `local-lvm`.
	- **Disk size:** **64 GiB**, el mínimo que exige Windows 11. Con LVM-thin solo se ocupa en el disco físico lo que realmente se escribe.
	- **Cache:** _Default (No cache)_. Oopción segura frente a cortes de corriente.
	- **Discard:** marcado. Cuando Windows borra archivos, avisa al almacenamiento y Proxmox recupera ese espacio en el thin pool (TRIM).
	- **IO thread:** marcado. Da al disco su propio hilo de E/S.
	- **SSD emulation:** Windows trata el disco como SSD (no lo desfragmenta y usa TRIM).
	- **Backup:** marcado para que el disco se incluya en los backups.

![](https://i.imgur.com/0x4jalY.png)

7. Pestaña **CPU:**
	- **Sockets:** 1. Es el número de procesadores físicos que simula la VM; con uno basta.
	- **Cores:** **2**. Windows 11 exige un mínimo de 2 núcleos, así que con 1 la instalación falla. 
	- **Type:** **host**. Pasa a la VM el modelo real de la CPU, lo que da el máximo rendimiento.
	- **Lo demás** (CPU units, limit, affinity, NUMA, flags): queda como está

8. Pestaña **Memory**:
	- Minimum Memory: 4096
	- **Ballooning Device:** marcado. Así la VM tiene siempre 4 GB fijos (con 32 GB no necesitas ballooning dinámico). 
	- **Allow KSM:** marcado. KSM (_Kernel Samepage Merging_) fusiona las páginas de memoria idénticas entre VMs, lo que ahorra RAM cuando tienes varios Windows iguales. 

9. Pestaña **Network** marcamos `No network device` si la intención es crear una red privada virtual. De lo contrario si lo configuramos con los valores por defecto, la VM aparecerá en la red doméstica y recibirá IP por DHCP.

> Como la intención es crear una LAN privada virtual (con un DC con DHCP y varios clientes), lo mejor es configurarlo más adelante.


## antes de levantar la vm... crear el bridge

1. Antes de proceder a levantar la VM, necesitamos crear un switch virtual aislado (las VMS que conectemos a él se verán entre sí y verán a proxmox que tendrá una ip en esa subred, y es la ip que precisamente hará de gateway)
2. Vamos al nodo -> Network -> Create -> Linux Bridge y configuramos el bridge así:
	- IPV4/CIDR: configuramos la ip del proxmox en esa subred y definimos la máscara
	- Gateway: vacío (el host ya tiene salida por vmbr0)
	- autostart: activado
	- bridge ports: vacío. Aquí se indica qué tarjeta física conectar al bridge, pero el bridge queda aislado, que es la idea.

![](https://i.imgur.com/GAzNm2e.png)

> Importante: Recuerda que un nodo es una máquina física con proxmox instalado (en principio solo tienes uno por cada pc). Si quisieras unir luego varios nodos (varias pcs), se unen en un clúster desde Datacenter -> Cluster

3. Pulsar **Apply configuration** y verificar que el bridge aparece activo
4. En la shell del nodo editamos `nano /etc/network/interfaces` y justo después de bridge-fd 0, añadimos esto (respetando la identación):

```shell
           post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
           post-up   iptables -t nat -A POSTROUTING -s '10.10.10.0/24' -o vmbr0 -j MASQUERADE
           post-down iptables -t nat -D POSTROUTING -s '10.10.10.0/24' -o vmbr0 -j MASQUERADE
```

> Aquí básicamente hacemos dos cosas: **`ip_forward = 1`** permite que el kernel reenvíe paquetes entre interfaces (actúa como router). Por defecto Linux no lo hace. Y con **MASQUERADE** declaramos dos condiciones: que los paquetes con origen `10.10.10.0/24` y que **salgan por `vmbr0`** (no hace falta NAT para que las vms se comuniquen entre ellas) se les cambia la IP de origen por la de `vmbr0` (`192.168.1.99`).

5. Guardamos (`ctrl + X`), cargamos la config y verificamos

```shell
root@november:~# cat /proc/sys/net/ipv4/ip_forward

0

root@november:~# iptables -t nat -S POSTROUTING

-P POSTROUTING ACCEPT

root@november:~# ifreload -a

root@november:~# cat /proc/sys/net/ipv4/ip_forward

1

root@november:~# iptables -t nat -S POSTROUTING

-P POSTROUTING ACCEPT

-A POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE

root@november:~#
```

6. Añadir la tarjeta de red a la VM. En la VM -> Hardware -> Add -> Network Device

![](https://i.imgur.com/CgT7Nk0.png)

7. Configuramos así (firewall desmarcado para evitar conflictos con NAT):

![](https://i.imgur.com/R5YdNcB.png[/img)

## instalación de windows 11

1. Arrancar la vm. Siguiente -> Siguiente

![](https://i.imgur.com/Wm57D9m.png)

2. En la pestaña de discos aparecerá vacío (lo normal, hay que cargar los drivers para que windows vea los discos). `Load Driver -> Browse -> CD Drive virtio-win -> vioscsi -> w11 -> amd64`

![](https://i.imgur.com/z6nXotF.png)


3. El disco de 64 gb debería aparecer.

> Es buena idea cargar también los drivers de red `Load Driver -> Browse -> CD Drive virtio-win -> netKVM -> w11 -> amd64` para que Windows ya los tenga.

4. Instalar

![](https://i.imgur.com/YHpWX9F.png)


> En versiones recientes, si pide conexión y solo queremos usuario local: `start ms-cxh:localonly` abre directamente la creación de una cuenta local, sin reiniciar.`OOBE\BYPASSNRO` funciona en versiones anteriores a 2025

5. Cuando reinicie, poner "i don't have internet", configurar un nombre de usuario, contraseña, etc.
6. Una vez en el escritorio de windows, ejecutar el `virtio-win-guest-tools.exe` 

![](https://i.imgur.com/ZQPMnsx.png)

> Recordar: este paso permite instalar el QEMU Guest Agent, un servicio de windows que habla con proxmox por un canal serie virtual sin pasar por la red. Esto permite ver las ips de la vm, apagarla, reiniciarla limpiamente, hacer snapshots, etc.

7. Como paso final, configurar una ip estática y probar conexión con el gateway e internet.

# convertir una vm en plantilla

1. Es buena idea tomar una vm y convertirla en plantilla de otras vms (esto evita tener que repetir todos los pasos anteriores)
2. Opcional:
    - Windows Update hasta que no quede nada pendiente.
    - `virtio-win-guest-tools.exe`: instala los drivers que falten y el QEMU Guest Agent.
    - Zona horaria (Madrid) e idioma/teclado correctos.
    - Activa RDP para administrar los clones
    - Plan de energía en Alto rendimiento
    - Limpieza: `Dism /Online /Cleanup-Image /StartComponentCleanup` y vaciar temporales, para que la plantilla ocupe menos.
3. Lo primero es preparar el sistema. En CMD, ejecutar 

```
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown
```

> Durante este proceso, BitLocker puede dar problemas, mejor desactivarlo con `manage-bde -off C:` con permisos de admin.
> En la práctica, es mejor desactivarlo completo con `PreventDeviceEncryption` = 1 (DWORD) en `HKLM\SYSTEM\CurrentControlSet\Control\BitLocker`.

![](https://i.imgur.com/PB2FqjB.png)

3. Cuando la VM se apague, click derecho en VM100 -> Convert to template

> Esto es irreversible. La vm no se puede arrancar, solo sirve para clonar.

4. Aquí conviene saber: 
	- **Full-Clone**: se hará una copia completa e independiente del disco (tarda más y ocupa más, pero puedes borrar o modificar la plantilla sin afectar al clon.
	- **Linked clone:** el clon solo guarda los **cambios** respecto al disco de la plantilla. Se crea al instante y ocupa muy poco, pero depende de ella: no se puede borrar la plantilla mientras existan clones enlazados, y si su disco se corrompe, caen todos.

5. Para clonar, click derecho en la plantilla -> Clone, le damos un nombre y elegimos linked o full

![](https://imgur.com/RDJ5rzU.png)

6. Iniciamos la VM y pasamos el asistente. Listo!

> Si quieres que tus equipos de la red de fuera vean los equipos de la red interna de proxmox (vmbr1) tienes que aplicar rutas estáticas. En mi caso, una mac, basta con añadir la ruta de la red interna hacia la ip de proxmox en la red externa `sudo route -n add -net 10.10.10.0/24 192.168.1.99` 




---

## Archivo: instalacion-windows-server-proxmox.md

# instalación de windows server

> Previamente hay que [instalar proxmox](instalacion-proxmox.md)

## instalación de windows server

1. La instalación de windows server sigue los mismos pasos que para [instalar windows](instalacion-windows-proxmox.md) 

> OJO: si hemos creado el bridge vmbr1, lo seleccionamos en la pestaña Network. El resto de pasos son los mismos.


![](https://imgur.com/Ac4TDWb.png)

2. Arrancamos la VM. Siguiente -> Siguiente -> Elegir Windows Server Desktop Experience
3. En la pestaña de discos aparecerá vacío (lo normal, hay que cargar los drivers para que windows vea los discos). `Load Driver -> Browse -> CD Drive virtio-win -> vioscsi -> 2k25 -> amd64`

> Cargamos también los drivers de red: `CD Drive virtio-win -> NetKVM -> 2k25 -> amd64`


![](https://imgur.com/DhDtKuF.png)

4. Instalar

![](https://imgur.com/weyPGDG.png)

5. Configuramos una contraseña e iniciamos sesión

> En la pestaña de la consola tenemos un acceso directo para `ctrl + alt + del`

6. En el escritorio, abrimos el CD e instalamos virtio-win-guest-tools

![](https://imgur.com/4OEoBgP.png)

7. Opcional:
	- Windows Update hasta que no quede nada pendiente. 
	- `virtio-win-guest-tools.exe`: instala los drivers que falten y el QEMU Guest Agent. 
	- Zona horaria (Madrid) e idioma/teclado correctos.
	- Activa RDP para administrar los clones
	- Plan de energía en Alto rendimiento
	- Limpieza: `Dism /Online /Cleanup-Image /StartComponentCleanup` y vaciar temporales, para que la plantilla ocupe menos.

8. Coinvertir a plantilla
```cmd
`C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown`.
```

![](https://imgur.com/MqtlHw2.png)

8. Finalmente, click derecho en la vm -> Convert to Template
9. Clonamos la plantilla, le damos un nombre y elegimos Full/linked clone
10. Lo siguiente es [configurar el servidor](configuracion-basica-windows-server.md)

---

## Archivo: miscelaneas.md

# tlp - ajuste de batería
tlp es una app para gestionar la energía de un equipo: umbrales de batería, frecuencia y modo de la CPU, ahorro de energía en PCIe, USB, SATA, Wi-Fi, Bluetooth y audio, etc.

En este ejemplo lo utilizaremos para gestionar los umbrales de carga de la batería de un t480.

| Comando                                                                                                        | Para qué sirve                                                           |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **apt install tlp**                                                                                            | Instala TLP                                                              |
| **nano /etc/tlp.d/**_01-bateria.conf_                                                                          | Crea un fichero de configuración propio (no toca el `tlp.conf` original) |
| **systemctl enable --now tlp**                                                                                 | Activa TLP en el arranque y lo arranca ya, aplicando los umbrales        |
| **tlp start**                                                                                                  | Vuelve a aplicar la configuración si la cambia                           |
| **tlp-stat -b**                                                                                                | Muestra el estado de las baterías y los umbrales activos                 |
| **cat /sys/class/power_supply/**{**BAT0** \| **BAT1**}**/charge_control_**{**start** \| **end**}**_threshold** | Comprueba un valor directamente en el kernel                             |

En `/etc/tlp.d/01-bateria.conf`:

```
START_CHARGE_THRESH_BAT0=75
STOP_CHARGE_THRESH_BAT0=80
START_CHARGE_THRESH_BAT1=75
STOP_CHARGE_THRESH_BAT1=80
```

Para forzar la descarga sin desenchufar:
```
echo force-discharge > /sys/class/power_supply/BAT1/charge_behaviour
```
Luego restableces la configuración:
```
echo auto > /sys/class/power_supply/BAT1/charge_behaviour
```
Finalmente, confirmar con 
```
tlp-stat -b
```

> No puedes forzar la descarga en ambas baterías. Descargas una y luego descargas la otra. Para mantener un seguimiento: `watch -n 60 cat /sys/class/power_supply/BAT0/capacity`

# monitorización con lm-sensors
lm-sensors es una herramienta para leer los sensores de hardware del equipo: temperaturas de CPU, NVMe y chipset, velocidad de ventiladores y voltajes, según lo que exponga cada placa.

En este ejemplo lo utilizaremos para vigilar temperaturas y ventilador de un t480.

| Comando                             | Para qué sirve                                                          |
| ----------------------------------- | ----------------------------------------------------------------------- |
| **apt install lm-sensors**          | Instala lm-sensors                                                      |
| **sensors-detect** [**--auto**]     | Busca chips de sensores y propone qué módulos cargar                    |
| **sensors**                         | Muestra todas las lecturas actuales                                     |
| **watch -n** _segundos_ **sensors** | Refresca las lecturas cada _segundos_ en tiempo real                    |

En la salida de `sensors`:

- `coretemp-isa-0000`: temperatura de cada núcleo de la CPU
- `thinkpad-isa-0000`: ventilador (RPM) y sensores de la placa
- `nvme-pci-*`: temperatura del SSD
- `acpitz-acpi-0`: zona térmica ACPI

# iperf3 - medir ancho de banda
Herramienta para probar el ancho de banda entre dos equipos en la misma red.

| **Columna**    | **Qué significa**                                                                                                                                                              | **Cómo leerla en la práctica**                                                                                                                                               |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`[ ID]`**    | Identificador del flujo/socket de red (por ejemplo `[ 5]`).                                                                                                                    | Útil si lanzas varios flujos en paralelo (`-P`) para distinguir cada hilo.                                                                                                   |
| **`Interval`** | Tramo de tiempo medido (normalmente cada `1.00` segundo).                                                                                                                      | Te muestra si el rendimiento es estable o tiene subidas, caídas o microcortes.                                                                                               |
| **`Transfer`** | Cantidad total de datos transmitidos en ese intervalo (en `KBytes`, `MBytes` o `GBytes`).                                                                                      | Es el volumen efectivo enviado en ese segundo.                                                                                                                               |
| **`Bitrate`**  | Velocidad media en ese intervalo (`Mbits/sec` o `Gbits/sec`).                                                                                                                  | Ojo: `1 Byte = 8 bits`, y `iperf3` usa unidades decimales/binarias según el modo; fíjate en `Mbits/sec` para comparar con velocidades de enlace (100 Mbps, 1 Gbps, etc.).    |
| **`Retr`**     | **Retransmisiones TCP**: número de segmentos/paquetes que el emisor tuvo que reenviar en ese segundo porque no llegó confirmación (_ACK_) a tiempo o se perdieron/descartaron. | Valores bajos o puntuales son normales; **muchos `Retr` sostenidos** indican pérdida de paquetes, colas llenas (_bufferbloat_), congestión o un enlace/dispositivo saturado. |
| **`Cwnd`**     | **Congestion Window (Ventana de congestión)**: cuántos datos puede tener TCP enviados y pendientes de confirmación (_ACK_) en un momento dado sin saturar la red.              | Es el "acelerador/freno" de TCP: sube cuando la red va fluida y **se reduce cuando TCP detecta pérdidas/retransmisiones** para no ahogar el enlace.                          |

| **Comando**                                                                                | **Descripción**                                                                                                                                   |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **iperf3 -s**                                                                              | Inicia `iperf3` en modo servidor a la espera de conexiones entrantes.                                                                             |
| **iperf3 -c** _ip_servidor_                                                                | Ejecuta un test TCP como cliente apuntando al servidor indicado.                                                                                  |
| **iperf3 -c** _ip_servidor_ **-p** _puerto_                                                | Especifica el puerto TCP/UDP donde escucha el servidor (por defecto el `5201`).                                                                   |
| **iperf3 -c** _ip_servidor_ **-t** _segundos_                                              | Define la duración de la prueba en segundos (por defecto `10`).                                                                                   |
| **iperf3 -c** _ip_servidor_ **-P** _num_flujos_                                            | Abre varios flujos paralelos simultáneos para medir concurrencia o saturar enlaces.                                                               |
| **iperf3 -c** _ip_servidor_ **-R**                                                         | Invierte el sentido del tráfico (el servidor envía datos al cliente).                                                                             |
| **iperf3 -c** _ip_servidor_ **--bidir**                                                    | Envía y recibe tráfico de forma bidireccional y simultánea.                                                                                       |
| **iperf3 -c** _ip_servidor_ **-u** [**-b** _ancho_banda_]                                  | Cambia a modo UDP y fija opcionalmente el ancho de banda objetivo (ej. `100M`, `1G`, o `0` sin límite) para medir _jitter_ y pérdida de paquetes. |
| **iperf3 -c** _ip_servidor_ **-i** _segundos_                                              | Ajusta el intervalo de tiempo entre reportes intermedios en pantalla.                                                                             |
| **iperf3 -c** _ip_servidor_ **-J**                                                         | Muestra el resultado completo en formato JSON, útil para guardar o automatizar.                                                                   |
| **iperf3 -c** _ip_servidor_ [**-w**_tam_ventana_] [**-l** _tam_bloque_] [**-4** \| **-6**] | Ajusta opcionalmente el tamaño de ventana TCP, el tamaño de bloque/paquete o fuerza IPv4 o IPv6.                                                  |
## tailscale

**1. En el host Proxmox (habilitar el TUN)**

| Comando                                                             | Para qué sirve                              |
| ------------------------------------------------------------------- | ------------------------------------------- |
| **pct stop** _ID_                                                   | Parar el CT antes de tocar su configuración |
| **nano /etc/pve/lxc/_**ID**_.conf**                                 | Editar la configuración del CT              |
| **lxc.cgroup2.devices.allow:** c 10:200 rwm                         | Añadir: permite el TUN en el CT             |
| **lxc.mount.entry:** /dev/net/tun dev/net/tun none bind,create=file | Añadir: monta el TUN dentro del CT          |
| **pct start** _ID_                                                  | Arrancar el CT con el TUN disponible        |
> Un TUN es una interfaz de red virtual, con su ip y tabla de rutas propias (pero sin cable físico). Lo que sale por ahí se lo entrega el kernel a Tailscale, y al revés, lo que envía Tailscale por ahí, el kernel lo trata como un paquete que llega por la red.

**2. Dentro del CT (instalar y anunciar la red)**

| Comando                                                                                   | Para qué sirve                                                                 |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **apt update && apt install -y curl**                                                     | Instalar curl                                                                  |
| **curl -fsSL [https://tailscale.com/install.sh](https://tailscale.com/install.sh) \| sh** | Instalar Tailscale con el script oficial                                       |
| **echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-tailscale.conf**                      | Activar el reenvío de IP de forma permanente                                   |
| **sysctl -p /etc/sysctl.d/99-tailscale.conf**                                             | Aplicar el reenvío ya                                                          |
| **tailscale up --advertise-routes=**_10.0.0.0/24_ **[--ssh]**                             | Conectar a la tailnet y anunciar la red del lab (`--ssh` activa Tailscale SSH) |

> `tailscale up` te da una URL para iniciar sesión: abrirla en el navegador y entrar con la cuenta indicada.

> Por defecto Linux se comporta como un PC: si le llega un paquete que no es para él, lo descarta. Con `net.ipv4.ip_forward = 1`  en un .conf dentro de sysctl (lo lee el sistema al arrancar) pasa a comportarse como un router y reenvía ese paquete hacia donde corresponda. 

> `--advertise-routes=10.0.0.0/24` le dice a Tailscale qué red ofrecer al resto de tu tailnet: "si quieres llegar a 10.0.0.x, mándame el tráfico a mí".

**3. Aprobar la ruta**

- En `login.tailscale.com/admin/machines`, abrir el menú del CT, entrar en _Edit route settings_ y activa `10.0.0.0/24`. En el mismo menú desactivar el vencimiento de la clave (_Disable key expiry_).
- En el iPhone, abrir Tailscale, iniciar sesión con la misma cuenta y activar la VPN.
- Para probar, desactivar el Wi-Fi y usa 5G. Conectar por SSH con una app a la IP 100.x del CT y luego a `10.0.0.10` (DC1).


---

## Archivo: servicios-infraestructura-windows-server.md

# servicios de infraestructura de windows server

> Para este módulo consultar las secciones 
> - [configuracion basica de windows server](configuracion-basica-windows-server) 
> - [configuracion avanzada de windows server](configuracion-avanzada-windows-server)

# glosario básico

- **rsop.msc**: es la versión gráfica y antigua de gpresult. Abre una consola con el aspecto del editor de GPO, pero solo de lectura, y muestra la configuración final que tiene aplicada ese equipo y ese usuario, junto con la GPO que ganó cada ajuste.
- **eventvwr.msc**: Es el libro de registro del sistema. Cada componente de Windows (el kernel, los servicios, AD, DNS, las GPO) apunta lo que hace en su propio libro, y el visor te deja leerlos, filtrarlos y buscar en ellos
- **LAPS** (Local Administrator Password Solution) gestiona la contraseña del **administrador local** de cada equipo. Le pone una contraseña aleatoria y distinta en cada PC, la cambia sola cada cierto tiempo (30 días por defecto) y la guarda en AD, en el objeto de equipo. Las IPs no intervienen en nada de esto.
- **Asistencia Remota de Windows (`msra.exe`)** se inicia la conexión al PC del usuario, él solo pulsa “Aceptar” y ve lo mismo que el técnico. Si le da permiso, puede tomar el control. Se configura por GPO.
- **Servidor de Impresión**: es un Windows Server que tiene instaladas las impresoras, sus drivers y sus colas. Los clientes no hablan con la impresora: mandan el trabajo al servidor (`\\servidor\impresora`), el servidor lo encola y se lo pasa a la impresora por red.
- **TPM**: (*Trusted Platform Module*) es un módulo de seguridad del equipo, que puede ser un chip físico o emulado. Guarda y cifra claves, como la de bitlocker.
- **Bitlocker**: Es una herramienta de cifrado de disco en Windows: windows genera la clave que cifra/descifra el disco -> se la entrega a TPM que la sella y la guarda en disco -> el equipo inicia sin problemas -> el gestor de arranque toma esta clave y se la entrega al TPM -> TPM la descifra y se la entrega a Windows que carga la clave en RAM durante el uptime para cifrar/descifrar.

# herramientas de diagnóstico y soporte

## event Viewer

Para este ejemplo, simularemos dos escenarios: el usuario inserta mal la contraseña, y finalmente, el usuario bloquea su cuenta tras superar el límite de intentos configurado en la DDP.

Antes de proceder, tener en cuenta lo siguiente:
- **Firewall de los clientes por GPO**: habilitar el grupo **Remote Event Log Management** (NP-In, RPC, RPC-EPMAP), con Scope limitado a DC1 y a los PCs de administración.
- **Cuenta**: Al conectarse por otra pc, la MMC le exige elevación, así que se lanza con `Start-Process powershell -Verb RunAs` y desde ahí `eventvwr.msc`.
- En **Connect as another user**, poner el nombre completo del equipo (**Check Names** → PC-02.november.lab).
- Para actualizar las GPOs en clientes -> click derecho en la OU Equipos -> Group Policy Updates. Esto puede dar fallo si la GPO del Firewall no tiene habilitado **Remote Scheduled Tasks Management (RPC, RPC-EPMAP)** y **WMI (WMI-In)**.

![400](https://imgur.com/8rE1MXM.png)

1. Simulamos el intento fallido, tres veces y consultamos desde el eventvwr.msc para la máquina en concreto
	- El 4625 (Inicio de sesión fallido) se registra en la máquina donde se intentó iniciar la sesión, no en el DC.
	- Sub Status **0xC000006A**: el usuario existe y la contraseña es incorrecta.

![400](https://imgur.com/JUhZHeG.png)

2. Comprobamos el evento en DC-1. 
Solo registraba los eventos con éxito del 4776. Se activaron las auditorías para las categorías necesarias. Ver [activar auditoría en DDCP](#activar-auditoria-en-la-ddcp)

- Activadas las auditoría, el DC registra correctamente los intentos fallidos con código `0xC000006A`

![400](https://imgur.com/TIHog60.png)

2. Seguidamente, provocamos el bloqueo de cuenta por exceder el número de intentos.

- Se crea la custom view cuentas_bloqueadas y se filtra por seguridad y 4740 como event id.

![400](https://imgur.com/U0LaStY.png)

> Conclusión: Para seguir el rastro: **4740** (cuenta bloqueada) → **4776** en el DC (_Source Workstation_) → **4625** en el equipo destino (_Source Network Address_ = .100).
### activar auditoria en la DDCP
1. Abrir GPMC y edita **Default Domain Controllers Policy**.
2. Ir a **Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration > Audit Policies**.
3. Configurar las subcategorías de la tabla.
4. En el DC, ejecuta `gpupdate /force` y comprueba con `auditpol /get /category:*`.

![400](https://imgur.com/6VjHmnf.png)

|Categoría > Subcategoría|Valor|
|---|---|
|Account Logon > Credential Validation|Success and Failure|
|Account Logon > Kerberos Authentication Service|Success and Failure|
|Account Logon > Kerberos Service Ticket Operations|Success and Failure|
|Logon/Logoff > Logon|Success and Failure|
|Logon/Logoff > Logoff|Success|
|Logon/Logoff > Account Lockout|Failure|
|Account Management > User Account Management|Success and Failure|
|Account Management > Security Group Management|Success|
|_Opcional:_ Policy Change > Audit Policy Change|Success|
|_Opcional:_ Account Management > Computer Account Management|Success|
|_Opcional:_ Logon/Logoff > Special Logon|Success|

> En cuanto defines la auditoría avanzada por GPO, todas las subcategorías que no configures se quedan en _No Auditing_, hay que configurarlas todas.
### principales event ids

#### security

| Código                   | Significado                                                                    |
| ------------------------ | ------------------------------------------------------------------------------ |
| 551 (SMBServer/Security) | Fallo de autenticación de sesión SMB                                           |
| 4604 (DFS Replication)   | SYSVOL inicializado en un DC nuevo                                             |
| 4624                     | Inicio de sesión correcto                                                      |
| 4625                     | Inicio de sesión fallido (en el equipo destino)                                |
| 4634                     | Cierre de sesión                                                               |
| 4648                     | Inicio de sesión con credenciales explícitas (runas, unidades con otra cuenta) |
| 4672                     | Inicio de sesión con privilegios de administrador                              |
| 4720 / 4726              | Usuario creado / eliminado                                                     |
| 4722 / 4725              | Cuenta habilitada / deshabilitada                                              |
| 4723 / 4724              | El usuario cambia su contraseña / un admin la resetea                          |
| 4728 / 4732 / 4756       | Miembro añadido a un grupo global / local de dominio / universal               |
| 4740                     | Cuenta bloqueada (en el PDC)                                                   |
| 4767                     | Cuenta desbloqueada                                                            |
| 4768 / 4769              | Kerberos: petición de TGT / de ticket de servicio                              |
| 4770                     | Renovación de ticket de servicio Kerberos                                      |
| 4771                     | Fallo de preautenticación Kerberos (en el DC)                                  |
| 4772/4773                | Fallo al pedir TGT/ticket de servicio                                          |
| 4776                     | Validación NTLM (en el DC)                                                     |
| 1102                     | Log de Security borrado                                                        |


**Status / Sub Status (4625, 4776)**

|Código|Significado|
|---|---|
|0xC000006D|Genérico: credenciales incorrectas (mira el Sub Status)|
|0xC000006A|Contraseña incorrecta (el usuario existe)|
|0xC0000064|El usuario no existe|
|0xC0000234|Cuenta bloqueada|
|0xC0000072|Cuenta deshabilitada|
|0xC0000071|Contraseña caducada|
|0xC0000193|Cuenta caducada|
|0xC0000224|Debe cambiar la contraseña en el próximo inicio|
|0xC000006F|Fuera del horario de inicio de sesión permitido|
|0xC0000070|Equipo no permitido para esa cuenta|
|0xC000015B|Tipo de inicio de sesión no concedido (p. ej., sin permiso de RDP)|
|0xC0000133|Desfase horario con el DC|

**Failure Code del 4771 (Kerberos)**

|Código|Significado|
|---|---|
|0x18|Contraseña incorrecta|
|0x12|Cuenta deshabilitada, bloqueada o caducada|
|0x17|Contraseña caducada|
|0x25|Desfase horario (Kerberos tolera 5 minutos)|
|0x6|Usuario desconocido|

**Logon Type**

|Código|Significado|
|---|---|
|2|Interactivo, delante del teclado|
|3|Red (carpetas compartidas, RDP con NLA)|
|4 / 5|Proceso por lotes (tarea programada) / servicio|
|7|Desbloqueo de pantalla|
|10|Escritorio remoto (sesión creada)|
|11|Credenciales en caché|

#### system

|Código|Significado|
|---|---|
|41 (Kernel-Power)|Reinicio sin apagado limpio|
|6008|Apagado inesperado anterior|
|1074|Apagado o reinicio iniciado por un usuario o proceso|
|1030 / 1058 / 1129|Fallos de GPO (no obtiene la directiva / no lee gpt.ini / sin red hacia el DC)|
|5719 (Netlogon)|No puede establecer el canal seguro con un DC|
|3210 (Netlogon)|No puede autenticarse con el DC (relación de confianza rota)|
## soporte remoto

### rdp

Hablitar RDP requiere lo siguiente:
- **Crear grupo Helpdesk** (G_Helpdesk) con las cuentas de soporte 

> Es buena idea no entrar por RDP con cuenta Domain Admin porque expone credenciales

- **Crear la GPO**: En GPMC -> OU Equipos -> crear nueva GPO (GPO_RDP_Clientes)
- **Habilitar RDP.** _Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections > Allow users to connect remotely by using Remote Desktop Services_ → **Enabled**.

![400](https://imgur.com/yNmh0IT.png)

- **Exigir NLA.** En la misma rama, dentro de _Security_: _Require user authentication for remote connections by using Network Level Authentication_ → **Enabled**.

> NLA (Network Level Authentication) permite comprobar las credenciales antes de iniciar sesión en el equipo remoto (seguridad, y ahorro de recursos)

![400](https://imgur.com/WVp8fYz.png)

- **Firewall.** _Computer Configuration > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security > Inbound Rules > New Rule > Predefined: Remote Desktop_. Marcar las reglas que ofrece y elegir **Allow**. Después, en cada regla, ir a _Properties > Scope > Remote IP address_ y poner las IPs de los PCs de los técnicos.

![400](https://imgur.com/nlaLqYP.png)

- **Autorizar al grupo.** _Computer Configuration > Preferences > Control Panel Settings > Local Users and Groups > New > Local Group_:
    - Group name: **Remote Desktop Users (built-in)**
    - Action: **Update**
    - Members: **Add** → _G_Helpdesk_

![400](https://imgur.com/cEL0JoP.png)

- **Aplicar en el cliente.** En la OU Equipos -> click derecho -> Group Policy Update

> Para aplicar desde DC, hay que habilitar primero por GPO las reglas inbound del firewall para **Remote Schedule Task Management** y **Windows Management Instrumentation (WMI)**

![400](https://imgur.com/WHZBvLE.png)

- **Verificar.**
    - En el cliente, `gpresult /r` para confirmar que se aplica _GPO_RDP_Clientes_.
    - Desde tu PC, `Test-NetConnection pc-02 -Port 3389`.
    - Conéctate con `mstsc /v:pc-02.november.lab` usando la cuenta de soporte.

### laps

Generalmente, la idea es que, en muchas empresas, todos los PCs tengan el mismo administrador local con la misma contraseña, lo cual es un problema grave de seguridad. LAPS se encarga de gestionar estas contraseñas y guardarlas en AD.

1. **Extender el esquema.** En DC1, desde un PowerShell elevado con una cuenta de **Schema Admins**:  
    `Update-LapsADSchema`
2. **Dejar que los equipos escriban su contraseña** en su objeto de AD:  
    `Set-LapsADComputerSelfPermission -Identity "OU=Equipos,DC=november,DC=lab"`
3. **Dar permiso de lectura a Helpdesk.** Domain Admins ya lo tiene por defecto.  
    `Set-LapsADReadPasswordPermission -Identity "OU=Equipos,DC=november,DC=lab" -AllowedPrincipals "NOVEMBER\G_Helpdesk"`

![677](https://imgur.com/Q0NVVeH.png)

4. **Crear la GPO** _GPO_LAPS_, vinculada a la OU de equipos. Los ajustes están en _Computer Configuration > Policies > Administrative Templates > System > LAPS_:
- _Configure password backup directory_ → **Enabled** → **Active Directory**
- _Password Settings_ → **Enabled** (complejidad alta, longitud 14 o más, antigüedad 30 días)

![678](https://imgur.com/Q0NVVeH.png)

- _Enable password encryption_ → **Enabled**. Requiere nivel funcional 2016 o superior.
- _Configure authorized password decryptors_ → **Enabled** → _NOVEMBER\DL_LAPS_Decrypt_

> Para el último paso, crear ung grupo DL donde pongas a los usuarios que pueden ver la contraseña (por ejemplo: G_Helpdesk y Domain Admins)

> LAPS rota la contraseña sola después de que alguien use la cuenta. Si no se configura _Post-authentication actions_, por defecto, 24 horas después de usar localadmin, **cambiar la contraseña y cerrar la sesión** de esa cuenta.

5. **Comprobar que la cuenta esté habilitada**: LAPS gestiona por defecto el **Administrator** integrado, y en Windows 11 viene **deshabilitado**. LAPS le cambia la contraseña igualmente, pero no se podrá entrar con esa cuenta. En la misma GPO: _Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options > Accounts: Administrator account status_ → **Enabled**.

> En caso de tener otra cuenta configurada como administrador local (Ej. `localadmin`) hay que activarlo por GPO -> _Administrative Templates > System > LAPS > Name of administrator account to manage_ → **Enabled** → _localadmin_

![400](https://imgur.com/cuphS0R.png)

6. **Aplicar en el cliente.** `gpupdate /force` y después `Invoke-LapsPolicyProcessing` para forzar la primera rotación.
7. **Verificar.**
- En el cliente: Visor de eventos > _Applications and Services Logs > Microsoft > Windows > LAPS > Operational_.
- En ADUC: _Propiedades_ de pc-02 > pestaña **LAPS**.

![400](https://imgur.com/CUZYlSC.png)

- En PowerShell: `Get-LapsADPassword -Identity pc-02 -AsPlainText`

![400](https://imgur.com/w6vBToj.png)

### winrm
Para habilitar la inyecciones de comandos remotos por PowerShell en clientes.

> La política “Allow remote server management through WinRM” crea un listener HTTP en el 5985. Y cuando se lanza `Invoke-Command` contra un equipo del dominio, Windows usa Kerberos por su cuenta (va por Negotiate) y cifra la sesión sin que tengamos que configurar nada. En caso de necesitar HTTPS por el 5986 (por ejemplo, si no hay Kerberos) habría que montar una CA en el AD.

1. **Crear la GPO** en OU Equipos: _Computer Configuration > Policies > Administrative Templates > Windows Components > Windows Remote Management (WinRM) > WinRM Service > Allow remote server management through WinRM_ → **Enabled**. En el filtro IPv4 pon `*`.

![400](https://imgur.com/YLuSdhh.png)

2. Luego _Computer Configuration > Policies > Windows Settings > Security Settings > System Services > Windows Remote Management (WS-Management)_ → **Automatic**.

![400](https://imgur.com/PXqkuY5.png)

3. En el firewall, añade la regla predefinida **Windows Remote Management**, con el Scope limitado a DC1 y a los PCs de los técnicos.

![400](https://imgur.com/4oq9LCS.png)

4. Aplicar la GPO y reiniciar cliente para que levante el servicio.

> Se puede configurar una GPP (_Computer Configuration > Preferences > Control Panel Settings > Services_, marcando _Startup:_ **Automatic** y _Service action:_ **Start service**) para arrancar el servicio directamente, solo tener en cuenta que no bloquea el servicio (un admin puede detenerlo)

![400](https://imgur.com/Cd4GMgs.png)

6. Probar la conexión

- `Test-NetConnection PC-01 -Port 5985`
- `Test-WSMan PC-01`
- **Sesión interactiva**, como un SSH: `Enter-PSSession -ComputerName pc-02` (para salir, `Exit-PSSession`).
- **Enviar un comando a uno o varios equipos**: `Invoke-Command -ComputerName pc-01,pc-02 -ScriptBlock { Disable-LocalUser -Name admin }`

![596](https://imgur.com/fu9NxLM.png)

# servidor de impresión

## paso previo

1. Para simular el comportamiento de una impresora real, creamos un contenedor LXC de Debian (Para esta sección ver [instalacion-CT-proxmox](instalacion-ct-proxmox))

> Al crear el contenedor, en la pestaña Network, configurar el bridge **vmbr1** con IP fija **10.10.10.50/24** y gateway **10.10.10.1**

2. En el CT, ejecutamos `apt update && apt upgrade -y` y seguidamente `apt install netcat-openbsd`  

> **netcat** es una herramienta que abre conexiones TCP/UDP o escucha en un puerto. Hará de “impresora” escuchando en el 9100.

3. Abrimos el puerto y lo dejamos escuchando. Lo recibido irá a un .prn: `nc -lk 9100 >> /root/trabajos.prn` 

> `-l` lo deja en modo escucha (_listen_); `-k` hace que siga escuchando cuando se cierra una conexión, porque si no se cerraría tras el primer trabajo; `>>` añade lo recibido al final del archivo sin sobrescribirlo; `&` lo ejecuta en segundo plano y te devuelve el prompt.

> `.prn` es la extensión que se usa por convención para los datos “listos para imprimir”: lo que el driver genera y la impresora interpreta, en PCL, PostScript o texto plano según el driver.

4. Comprobar conexiones con `ss -tlnp` desde el CT, y `Test-NetConnection 10.10.10.50 -Port 9100` desde el DC

> Listar los puertos TCP en escucha y el proceso que los usa. `-t` TCP, `-l` en escucha, `-n` números en lugar de nombres, `-p` muestra el proceso. Debe aparecer `0.0.0.0:9100` con user `nc`.

![](https://imgur.com/H3Qt1PZ.png)

6. El siguiente paso es dejar el servicio de escucha fijo, para ello lo convertimos en un servicio de systemd (si se reinicia el CT, el servicio levanta solo)

> systemd es el gestor de servicios de Linux, el equivalente a `services.msc` en Windows. Un archivo _unit_ le dice qué ejecutar, cuándo arrancarlo y qué hacer si se cae.

- Matamos el proceso (`kill <pid>`) que levantamos manual
- Crear el archivo del servicio: `nano /etc/systemd/system/impresora.service`
- Pegamos dentro: 

```ini
[Unit]
Description=Impresora simulada RAW en el puerto 9100
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/bin/sh -c 'exec /usr/bin/nc -lk 9100 >> /root/trabajos.prn'
Restart=always

[Install]
WantedBy=multi-user.target
```

- Activar el servicio

|Comando|Para qué sirve|
|---|---|
|**systemctl daemon-reload**|Hace que systemd vuelva a leer los archivos de servicio y detecte el nuevo.|
|**systemctl enable --now** _impresora_|Lo habilita para que arranque con el sistema (`enable`) y lo inicia en ese momento (`--now`).|
|**systemctl status** _impresora_|Muestra si está activo, su PID y las últimas líneas de su registro. Debe aparecer `active (running)`.|
> Los servicios que instalan los paquetes (CUPS, sshd...) viven en `/lib/systemd/system/`. No se editan ahí, porque una actualización los pisa; usar `systemctl edit nombre`, que crea un override en `/etc`.

## instalar impresora

1. **Instalar el rol en DC1**: En el servidor, en PowerShell elevado:

```powershell
Install-WindowsFeature Print-Services -IncludeManagementTools
```

> En una empresa iría en un servidor miembro aparte, no en un DC. La impresora debe tener **IP fija o reserva DHCP**. Los clientes solo necesitan llegar al servidor (SMB, 445/TCP). El servidor necesita llegar a la impresora (RAW 9100/TCP y, si se usa, SNMP 161/UDP).

> Para administrarlo con RSAT, en PC cliente (powershell elevado): `Add-WindowsCapability -Online -Name Rsat.Print.Management.Tools~~~~0.0.1.0`

2. Instalado el rol, verificamos con `Get-WindowsFeature Print-* ` (muestra los componentes del rol y cuáles están instalados) y `Get-Service Spooler` (comprueba que el servicio de cola de impresión está en ejecución)

![](https://imgur.com/Sc66TMm.png)

3. **Abrir la consola Administración de impresión**. Ejecutar `printmanagement.msc` (o **Server Manager > Tools > Print Management**).
	- **Custom Filters:** vistas predefinidas, como _All Printers_ o _Printers Not Ready_. Son útiles para detectar colas con problemas.
	- **Print Servers > DC1 (local):** el servidor, con drivers, tamaños de papel, puertos por donde envía el trabajo, y las impresoras del servidor
	- **Deployed Printers:** las impresoras desplegadas por GPO desde esta consola.

![](https://imgur.com/FD4HBEv.png)

4. **Iniciar el asistente de nueva impresora**. Clic derecho en **Printers > Add Printer**. 
- **Printer Installation:** seleccionar **Add a TCP/IP or Web Services Printer by IP address or hostname**.
- **Printer Address:**
	- **Type of Device:** TCP/IP Device. Es una impresora que recibe los trabajos directamente por TCP/IP. _Web Services Printer_ es para impresoras que se anuncian con WSD.
	- **Host name or IP address:** la IP de la impresora. El **Port name** se rellena solo.
	- **Auto detect the printer driver to use:** marcar solo si se va a usar el driver que proponga Windows. Para elegir el driver a mano, desmarcar.
- **Additional Port Information Required:** solo aparece si Windows no identifica el dispositivo por SNMP.
	- Si la impresora soporta SNMP: **Standard > Generic Network Card**. Crea un puerto RAW 9100 con SNMP activado.
	- Si la impresora no responde a SNMP: **Custom > Settings…**, con **Protocol: Raw**, **Port Number: 9100** y **SNMP Status Enabled** desmarcado.

> Con SNMP activado, el servidor pregunta periódicamente a la impresora su estado (papel, tóner, errores). Si la impresora no responde, la cola aparece como _Offline_ aunque imprima.

- **Printer Driver:** **Install a new driver** y elegir un driver de **tipo 4**: el del fabricante si existe en versión tipo 4, o un driver de clase de Microsoft (**Microsoft > Microsoft PCL6 Class Driver** o **Microsoft PS Class Driver**).

> con un driver de tipo 4, el cliente no instala nada del servidor. Usa el _Microsoft enhanced Point and Print Compatibility Driver_, que ya trae Windows. Con un driver de **tipo 3**, el cliente necesita una copia **exacta** del driver del servidor. Si no la tiene, o la versión no coincide, intenta instalarla, y desde PrintNightmare (KB5005652) eso solo puede hacerlo un administrador. El resultado es que la impresora no se despliega. Un driver de tipo 3 obliga a preinstalarlo como administrador en cada equipo.

> El tipo se comprueba con `Get-PrinterDriver`, en la columna **MajorVersion** (3 o 4).

- **Printer Name and Sharing Settings:**
	- **Printer Name:** nombre de la cola, con una convención que indique qué es y dónde está (tipo, departamento, número). Ejemplo: `IMP-ECO-01`.
	- **Share this printer:** marcado. Publica la impresora como recurso compartido.
	- **Share Name:** nombre en red (`\\servidor\IMP-ECO-01`), sin espacios ni tildes.
	- **Location:** ubicación física, por ejemplo `Economía - Planta 1`. Los usuarios la ven al buscar impresoras.
	- **Comment:** descripción libre.
- **Printer Found:** revisar el resumen y pulsar **Next**.

> **Publish: No** indica que la impresora no se publica en AD. Publicarla permite buscarla desde _Agregar impresora_, y se activa en **Properties > Sharing > List in the directory**. No es necesario para desplegarla por GPO.

- **Completing:** marcar **Print test page** y pulsar **Finish**. La cola debe quedar vacía: si el trabajo se queda con error, el servidor no llega a la impresora.

![](https://imgur.com/YeuLzG8.png)

## compartir la impresora

Por defecto, **Everyone** tiene permiso **Print**. Se sustituye por un grupo local de dominio que contenga:

- el grupo global de **usuarios** que imprimirán (`G_Economia`);
- el grupo global de **equipos** donde se desplegará la impresora (`G_EQ_Economia`).

> Los equipos necesitan permiso porque, en el despliegue por equipo, la conexión la crea SYSTEM, que se presenta ante el servidor como la cuenta de equipo (`PC-01$`). Sin permiso, el despliegue falla. Para imprimir, Windows sigue comprobando el token del usuario.

1. Crear el grupo DL y añadir los miembros: `DL_IMP_ECO_01_Imprimir` -> Members -> Añadir -> `G_Economia`, `G_EQ_Economia` 

![](https://imgur.com/UcHYasa.png)

2. En **Printers > IMP-ECO-01 > Properties > Security**:
    - **Add** el DL con **Print** permitido.
    - **Remove** Everyone.
    - **Remove** la cuenta de usuario que creó la impresora, si aparece con permisos propios. Ya tiene control como miembro de Administrators, y los permisos deben ir siempre por grupos.
    - Dejar el resto de entradas:
        - **CREATOR OWNER:** cada usuario gestiona sus propios trabajos.
        - **ALL APPLICATION PACKAGES** y **Account Unknown (S-1-15-3-…)**: son los permisos para las aplicaciones de la Tienda. Ese _Account Unknown_ es un _capability SID_, no una cuenta borrada.
        - **Administrators**, **Server Operators** y **Print Operators**: administración.

> **Permisos de impresora:** **Print** permite enviar trabajos y pausar o cancelar los propios. **Manage documents** permite gestionar los trabajos de cualquier usuario y es el permiso típico de un técnico N1. **Manage this printer** da control total sobre propiedades, driver, puerto, uso compartido y permisos.


![](https://imgur.com/tzIp6Qy.png)

3. Desplegar la impresora por GPO: Clic derecho en **IMP-ECO-01 > Deploy with Group Policy**:
	- **GPO name > Browse…** Se abre el explorador de GPOs. En la pestaña **Domains/OUs**, entrar en la OU de los equipos (**LAB > Equipos**), pulsar **Create New Group Policy Object** y llamarla `EQ_Impresoras`. Al crearla dentro de la OU, queda vinculada a ella.
	- Marcar **The computers that this GPO applies to (per machine)**.
		- **Por equipo:** la impresora va ligada al puesto. Tiene sentido para equipos compartidos, salas o un puesto de recepción: cualquiera que se siente en ese PC la tiene.
		- **Por usuario:** la impresora va ligada a la persona y la sigue a cualquier equipo del dominio donde inicie sesión. Es lo coherente con AGDLP y con las unidades de red.
	- Pulsar **Add**, comprobar que aparece en la lista inferior y pulsar **OK**.
	- En `gpmc.msc`, comprobar que `EQ_Impresoras` está vinculada a **LAB/Equipos**. La impresora aparece en **Computer Configuration > Policies > Windows Settings > Deployed Printers**.

![](https://imgur.com/dyPqPhE.png)

4. Restringir Point and Print a los servidores aprobados: Editar `EQ_Impresoras` y configurar **Computer Configuration > Policies > Administrative Templates > Printers**:
	- **Package Point and print - Approved servers:** Enabled. En **Show…**, añadir el nombre corto y el FQDN del servidor (`DC1` y `DC1.november.lab`). Limita desde qué servidores se aceptan paquetes de drivers.
	- **Point and Print Restrictions:** Enabled.
		- **Users can only point and print to these servers:** marcado, con `DC1;DC1.november.lab`.
		- **Users can only point and print to machines in their forest:** desmarcado. La lista de servidores ya es más estricta.
		- **When installing drivers for a new connection:** _Do not show warning or elevation prompt_.
		- **When updating drivers for an existing connection:** _Do not show warning or elevation prompt_.
	- **Limits print driver installation to Administrators:** Enabled. Es la protección de PrintNightmare: los usuarios normales siguen sin poder instalar drivers. Quitar los avisos solo afecta a los administradores y a SYSTEM.
		    
> No se debe desactivar nunca esta protección (`RestrictDriverInstallationToAdministrators=0`) para que un despliegue funcione: reabre la vulnerabilidad.

5. Verificación en el cliente
	- En el cliente, como administrador: `gpupdate /force` y **reiniciar** el equipo.
	- `gpresult /r /scope computer`: en _Applied Group Policy Objects_ debe aparecer `EQ_Impresoras`, y en _security groups_, `G_EQ_Economia` y `DL_IMP_ECO_01_Imprimir`.
	- Iniciar sesión con un usuario del departamento y ejecutar `Get-Printer`: debe aparecer `\\DC1\IMP-ECO-01` con **Type: Connection** y **DriverName: Microsoft enhanced Point and Print Compatibility Driver**.
	- Imprimir una página y comprobar que la cola del servidor queda vacía.

# replicación dc
Para garantizar una alta disponibilidad, se implementa replicación del controlador de dominio. La idea aquí es que dos DC actúen como dos copias: escribes en cualquiera y el otro se pone al día solo. 

> AD es **multimaestro**: altas, bajas y cambios se hacen desde cualquier DC escribible y se replican al resto.

- Arrancar windows server, configurar ip fija, hostname y DNS preferido (IP de DC1), de lo contrario DC2 no encuentra el dominio y la promoción falla. Comprobar con `ping dominio` y `nsloookup dominio`
- Instalar el rol AD DS: Administrador del servidor → Agregar roles → Servicios de dominio de Active Directory -> siguiente, siguiente
- Al terminar, promocionar a DC: Elegir **Agregar un controlador de dominio a un dominio existente** -> Credenciales de un administrador del dominio. (Dejar marcados Servidor DNS y Catálogo global -> Replicar desde: dejar _cualquier DC_ o elegir _DC1_.

> OJO: A la hora de ingresar las credenciales de administrador, utilizar el FQDN (dotted domain\user o bien user@dotted domain). En este ejemplo: november.lab\administrator

- Delegación DNS desmarcada. Instalar desde medios (IFM) desmarcado. Replicar desde: en producción se elige uno concreto (DC cercano o con poca carga). Para este ejemplo, vale cualquier opción.

## próximos pasos

- Comprobar con `net share` que SYSVOL y NETLOGON aparecen, verificar el DNS preferido de DC2 (que sea DC1), y comprobar que las zonas DNS se replicaron correctamente.
- **DHCP:** en la consola DHCP de DC1 → ámbito → **Opciones de ámbito** → **006 Servidores DNS**. Añadir 10.0.0.11 debajo de 10.0.0.10 y, en un cliente, ejecutar **ipconfig /renew** y luego **ipconfig /all** para que reciba ambos dcs como servidores dns

## dhcp failover

Por defecto, el rol DHCP se queda en dc1. Si queremos que dc2 también actúe como servidor DHCP, configuramos el failover (**TCP 647**).

- **Instalar el rol DHCP en DC2:** luego la bandera amarilla con Completar la configuración de DHCP para crear los grupos de seguridad y autorizar el servidor en AD. (**No crear ningún ámbito en DC2.** Se lo pasa DC1)
- En la consola DHCP de DC1 -> click derecho en scope (o en ipv4 para incluir todos los ámbitos) -> Configurar Failover -> Servidor asociado: dc2.november.lab -> Nombre de la relación -> MLCT: 1 hora -> Modo: Equilibrio de carga al 50% -> Intervalo -> opcional -> secreto compartido -> Finalizar.

> OJO: Las opciones de ámbito se replican, las de servidor no (hay que configurar a mano). Si modificamos algo -> click derecho en -ambito -> Replicar Failover scopes.

> Sobre el **Switchover Interval**: es el tiempo que espera en _Communication Interrupted_ antes de pasar solo a _Partner Down_. Viene **desactivado** por defecto (si se activa, propone 60 minutos). Mientras está desactivado, el paso a _Partner Down_ es manual.

- Probar en cliente:
	- `nltest /dsgetdc:november.lab /force` para ver que DC encuentra el cliente
	- **DNS**: Ojo, nslookup pregunta solo al primer dns y entra en timeout. Mejor usar `Resolve-DnsName` o `ping` con el FQDN.
	- **DHCP**: `ipconfig /release` y `ipconfig /renew`. Comprobar en DC2 con `Get-DhcpServer4Failover` 
	- **ADDS**: Crear, modificar o restablecer contraseñas
	- Al encender DC1, consultar con `repadmin /replsummary` 

# proteccion de datos
## shadow copies (instantáneas)

Las **shadow copies** hace fotos programadas de un volumen del servidor. La primera foto marca el estado de partida, y a partir de ahí solo se guardan los bloques que cambian. El usuario recupera él mismo versiones antiguas o archivos borrados desde Previous Versions. 

> Es como un “ctrl + z” a nivel de disco, pero no sustituye a la copia de seguridad: si se pierde el disco, se pierden también las fotos.

1. Abrir el explorador de archivos, ir a **This PC**, hacer clic derecho en el volumen de los datos (C:) y elegir **Configure Shadow Copies...**
2. Seleccionar el volumen y pulsar **Settings...**:
    - **Located on this volume:** dejar el mismo volumen.
    - **Maximum size:** **Use limit**, por ejemplo 2–5 GB en el lab. El mínimo es 300 MB.
3. Pulsar **Schedule...** y revisar la programación. Por defecto son las 7:00 y las 12:00, de lunes a viernes. En el lab se puede dejar así o añadir otra hora. Aceptar.
4. Seleccionar el volumen y pulsar **Enable**. Al confirmar se crea la primera instantánea.
5. Comprobarlo desde PowerShell o CMD como administrador con `vssadmin list shadows`.

![](https://imgur.com/XtUlomm.png)

6. Probar en cliente: crear un archivo de texto, pulsar **create now** en el servidor, luego borrarlo o modificarlo y restaurarlo con click derecho sobre el recurso -> Previous Versions.

![](https://imgur.com/ofPux84.png)


> Cuidado con **Restore** sobre una carpeta entera, porque sobrescribe todo su contenido actual. Lo más seguro es **Open** y copiar solo lo que haga falta.

## file server

> Antes de arrancar la VM, añadir en Proxmox un segundo disco (Hardware > Add > Hard Disk, por ejemplo de 20 GB)

![](https://imgur.com/JDMCaa8.png)

- Levantado el servidor, abrir `ncpa.cpl` y definir ip (gateway, dns) y añadir al dominio como una pc cliente

>  En ADUC, crear la OU **Servidores** dentro de NOVEMBER, mover el objeto FS01 desde **Computers** a **Servidores**.

- En FS01, abrir `diskmgmt.msc`, inicializar (online) el disco nuevo en **GPT** y crear un volumen simple NTFS con la letra **D:** y la etiqueta **Datos**.

![](https://imgur.com/JWx6UKX.png)

- Instalar el rol **File Server**, desde Server Manager en FS1

![](https://imgur.com/zQXNCfw.png)

8. Crear `D:\Recursos` con las subcarpetas `Economia` y `Operaciones` -> Propiedades -> Compartir Recursos: **Advanced Sharing**, Authenticated Users con **Change**. 
9. Permisos NTFS. En Recursos: Authenticated Users con **Read & execute**, **This folder only**. Subcarpetas: quitar la herencia y añadir su DL con **Modify**.
10. Activar ABE para el recurso compartido en Server Manager.
11. Probar en cliente

## windows server backup
Es la herramienta de copias de seguridad que trae Windows Server, y se instala como característica. Puede copiar archivos sueltos, volúmenes enteros, el **System State** (incluye la base de datos de AD y SYSVOL) o  **Bare Metal Recovery** para reconstruir el servidor desde cero. 

Para este caso, configuraremos las copias de seguridad en un servidor de archivos.

- En Proxmox, añadir un disco de 40 GB a FS1 (se puede añadir en caliente)

![](https://imgur.com/xxbllRF.png)

- Abrir `diskmgmt.msc`, poner el disco nuevo **Online** e inicializarlo en **GPT**. No hace falta crear ningún volumen, Windows Server Backup lo formatea.
- Instalar la característica en los dos servidores: **Add Roles and Features > Features > Windows Server Backup**.

![](https://imgur.com/uE0DI6j.png)

- Abrir Tools -> Windows Server Backup (`wbadmin.msc`) > Local Backup > click derecho -> Backup Schedule -> Full server -> Once a day y una hora -> elegir Back up to a hard disk that is dedicated for backups -> Show All Available Disks -> marcar el disco nuevo y aceptar el aviso de formateo.

> Cuando eliges un disco dedicado, Windows Server Backup lo formatea y **le quita la letra de unidad** para que no aparezca en el explorador. Así ningún usuario ni programa escribe ahí por error, y un malware que recorre las unidades tampoco lo encuentra tan fácilmente.

- Terminar el asistente.

![](https://imgur.com/eOw5HYa.png)

- Para no esperar a las 21:00, lanzar **Backup Once...** > **Scheduled backup options** > **Backup** y esperar a que acabe.

![](https://imgur.com/OcI77FT.png)

- Simular el incidente: borrar `D:\Recursos\Economia` desde PC Cliente con acceso
- Pulsar **Recover...** > **This server** > fecha de la copia > **Files and folders**, y seleccionar `D:\Recursos\Economia`.
- Elegir **Original location** y dejar marcado **Restore access control list (ACL) permissions**. Pulsar **Recover**.

![](https://imgur.com/IxJjUum.png)

- Comprobarlo con riri y con chachi: la carpeta vuelve, riri entra y modifica, y chachi no la ve.

## papelera ad

Con la Papelera activada, un objeto borrado se guarda entero (grupos, atributos e incluso la contraseña) durante 180 días en el contenedor **Deleted Objects**. Se activa una vez para todo el bosque, no se puede desactivar y solo protege lo que se borre a partir de ese momento.

A modo de ejemplo, simularemos la eliminación/restauración de un usuario en AD.

- En **Active Directory Administrative Center** (`dsac.exe`) -> seleccionar el dominio -> Panel **Tasks** a la derecha -> **Enable Recycle Bin...** y aceptar el aviso de que es irreversible.

![](https://imgur.com/rSO1lve.png)

- Pulsar **F5**. Si la opción aparece en gris, ya está activada. Si no, esperar a la replicación y refrescar otra vez.
- Crear un usuario de prueba, por ejemplo `prueba01`, en la OU Usuarios. Añadirlo a un grupo, definir **Description** (para poder comprobar después que vuelve con todo)
- Borrar `prueba01` desde ADUC.
- En ADAC, abrir **november (local) > Deleted Objects**. Si no aparece, pulsar F5.
- Clic derecho en `prueba01` > **Restore**. Lo devuelve a su OU original. **Restore To...** sirve para elegir otra.
- Comprobar que el usuario vuelve a la OU Usuarios, con la descripción, como miembro del GG de Economía.

> Si alguien borra una OU entera, se restaura primero la OU y luego su contenido: un usuario no puede volver a una OU que no existe.
## backup gpo

GPMC tiene su propio sistema de copias para las GPO. Guarda en una carpeta las dos partes de cada GPO (la configuración en AD y los archivos de SYSVOL), junto con su security filtering y su delegation. 

> OJO: Lo que **no** guarda son los **vínculos**: esos pertenecen a la OU o al dominio, no a la GPO. Después de restaurar una GPO borrada, hay que volver a vincularla.


- Crear una carpeta para las copias, por ejemplo `C:\GPOBackups`, a la que solo tengan acceso los administradores.
- Abrir `gpmc.msc` > **Group Policy Objects**:
    - Una GPO: clic derecho en la GPO > **Back Up...** > carpeta y descripción > **Back Up**.
    - Todas: clic derecho en **Group Policy Objects** > **Back Up All...**

![](https://imgur.com/Tpbd0Mv.png)

- Borrar esa GPO en **Group Policy Objects** (así se eliminan también sus vínculos)
- En un cliente, ejecutar `gpupdate /force`, cerrar sesión y volver a entrar. Comprobar que no se aplica la GPO.
- Clic derecho en **Group Policy Objects** > **Manage Backups...**, seleccionar la copia y pulsar **Restore**.

![](https://imgur.com/ivo4Fc0.png)

- Volver a vincularla: clic derecho en la OU > **Link an Existing GPO...** > elegir la GPO restaurada.
- En el cliente, `gpupdate /force` y volver a iniciar sesión. La unidad vuelve.

# wsus (anillos de parches)
WSUS (*Windows Server Update Services*) es un servicio que descarga los parches de Microsoft una sola vez y los reparte a los equipos del dominio. Funciona como un almacén central: WSUS se sincroniza con Microsoft Update y mediante GPO, los clientes se apuntan al servidor local en lugar de ir a Internet.

> Los anillos de parches consisten en no parchear todos los equipos a la vez. Primero se parchea un grupo piloto y, si no se rompe nada, el resto.

> OJO: wsus es legacy a partir de 2025. Lo sustituye Windows Update for Business con Intune o Autopatch.
## cómo funciona

| Paso            | Quién                            | Qué pasa                                                                                                                                                                                                                 |
| --------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Sincronización  | WSUS ↔ Microsoft Update          | A la hora programada en **Options > Synchronization Schedule**, WSUS descarga los metadatos de los parches nuevos. **No descarga los archivos.**                                                                         |
| Aprobación      | Administrador o regla automática | Dos formas: automatic approvals o manual. En la primera van las pcs pilotos. En la segunda las pcs produccion. Como configuras aprobación automática, a la hora indicada, wsus descarga metadatos y las actualizaciones. |
| Búsqueda (scan) | Cliente → WSUS                   | El cliente pregunta "¿qué hay aprobado para mi grupo?". Lo hace solo, cada ~22 h o al arrancar. Los pilotos descargan entonces automáticamente.                                                                          |
| Descarga        | Cliente ← WSUS                   | El cliente descarga el parche desde el servidor, en segundo plano. No tiene hora fija. Los pilotos descargan solos, los produccion cuando se aprueben                                                                    |
| Instalación     | Cliente                          | A la hora configurada en la GPO. Si a esa hora aún no lo ha descargado, lo instala al día siguiente.                                                                                                                     |

> **Conclusión**: con sincronización a las 02:00 wsus descarga las actualizaciones. Pasadas 22 horas, los clientes preguntan: los pilotos descargan ahí mismo, los de producción esperan aprobación. Se descarga la actualización en pc client, pero no se actualiza hasta hora programada en GPO.

- **Aprovisionar un disco** con al menos 40 GB libres. Ahí se guardarán los archivos de las actualizaciones. Luego crear la carpeta `U:\WSUS`.
- **Instalar el rol:** Server Manager > Manage > Add Roles and Features > Windows Server Update Services > Role services: WID Connectivity y WSUS Services > Content location: `U:\WSUS` > Install

> WID es la base de datos interna de Windows y basta para entornos pequeños y medianos.

- **Ejecutar Launch Post-Installation tasks** desde la notificación de Server Manager. Esto crea la base de datos y el sitio de IIS en el puerto 8530.
- **WSUS Configuration Wizard**: Server Manager -> Tools -> wsus -> Choose Upstream Server: Synchronize from Microsoft Update -> Specify Proxy Server: sin proxy -> Start Connecting -> Choose Languages: _Download updates only in these languages_ > English -> Choose Products: desmarcar todo y marcar solo Windows 11. Incluye x64 y ARM64 -> Choose Classifications: Critical Updates y Security Updates -> Set Sync Schedule: _Synchronize automatically_, una vez al día a las 02:00 -> Marcar Begin initial synchronization y pulsar Finish.

![](https://imgur.com/6vt8vIv.png)

- **Consola de Update Services** -> En Options -> Computers -> **Use Group Policy or registry settings on computers**. Así cada equipo se coloca en su grupo según su GPO.

> Esperar a que actualice. Tarda un poco

![](https://imgur.com/G2kUm0W.png)

- En **Computers > All Computers**, clic derecho > **Add Computer Group**: crear **Piloto** y **Produccion**. Los nombres tienen que coincidir exactamente con los de las GPO.
- **Crear OUS:** En la OU Grupos, crear dos grupos globales de seguridad: GG_WSUS_PILOTO y GG_WSUS_PRODUCCION, y añadir las cuentas de equipo. Piloto: PC01 y PC03; Producción: PC02 y PC04.
- **Crear GPOs:** EQ_WSUS_PILOTO y EQ_WSUS_PRODUCCION, ambas vinculadas a la OU Equipos -> Security Filtering: quitar _Authenticated Users_ y añadir el grupo del anillo -> Pestaña Delegation: añadir _Authenticated Users_ con permiso Read. 
	- Ruta para ambas GPOS: Computer Configuration > Policies > Administrative Templates > Windows Components > Windows Update
	- Manage updates offered from Windows Server Update Service_ > Specify intranet Microsoft update service location -> `http://fs1.november.lab:8530` en los dos primeros campos
	- Manage updates offered from Windows Server Update Service > Enable client-side targeting (Piloto o produccion)
	- Manage end user experience > Configure Automatic Updates 4 > Auto download and schedule the install, Every day, 03:00
	- Manage end user experience > Turn off auto-restart for updates during active hours -> 8-18

> La cadena es esta: el security filtering aplica la GPO al equipo → la GPO escribe `TargetGroup = Piloto` en el Registro → el cliente le dice a WSUS "soy de Piloto" → WSUS lo coloca en ese grupo. **WSUS no lee AD ni aplica GPO. Solo aplica aprobaciones.**

- **Gestionar aprobaciones automáticas para piloto**: Options > Automatic Approvals > New Rule -> When an update is in a specific classification -> _Set a deadline_ desmarcado -> _any classification_ → Critical Updates y Security Updates -> _all computers_ → Piloto -> nombre, por ejemplo `Auto - Piloto - Criticas y Seguridad`.

![](https://imgur.com/UxDi88B.png)

> Para **Produccion**, a mano, cuando Piloto esté validado: Updates > All Updates > _Approval: Approved_, _Status: Any_ > Refresh > seleccionar los parches > clic derecho > **Approve** > Produccion > **Approved for Install**. 

> Revisar **Supersedence** en los detalles del parche: _Updates superseding this update: None_ → es el más reciente y se aprueba. Desde la 24H2, Windows 11 usa **acumulativas de referencia (checkpoint)**. Si un parche no aparece como reemplazado, no se rechaza: puede ser la base que necesitan los siguientes.

- **Probar en cliente**: Actualizar GPOs (`gpupdate /force`) -> verificar que se aplica la GPO del anillo (`gpresult /r`) -> Verificar que existe la clave `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` con los valores `WUServer` y `TargetGroup` -> Settings -> Windows Update -> Check for updates -> En la consola de WSUS, el equipo debe aparecer en su grupo

> Para Produccion, aprobar a mano pasados unos días. En Updates > Security Updates, filtrar por _Approval: Unapproved_ y _Status: Needed_, y luego clic derecho > Approve > Produccion > _Approved for Install_.

![](https://imgur.com/rwMqCja.png)

> Realizar mantenimiento mensual: **Options > Server Cleanup Wizard**. Rechaza las actualizaciones reemplazadas (superseded) y borra archivos sin usar.

# bitlocker
Para este caso, vamos a activar Bitlocker en clientes y activar una GPO vinculada a la OU de Equipos que almacene estas claves de recuperación en el DC.

- Comprobar estado de bitlocker en cliente con `tpm.msc` (o `tpmtool getdeviceinformation`).

![](https://imgur.com/bgDQ0ND.png)

- En DC1 instalar el rol: **Server Manager → Manage → Add Roles and Features** -> **Features** → **Remote Server Administration Tools → Feature Administration Tools → BitLocker Drive Encryption Administration Utilities** → marcar **BitLocker Recovery Password Viewer**

> En un cliente RSAT: **Settings → System → Optional features → Add** → _RSAT: BitLocker Drive Encryption Administration Utilities_.

![](https://imgur.com/ZARvRrv.png)

- En GPMC, crear una GPO en OU Equipos -> **Computer Configuration → Policies → Administrative Templates → Windows Components → BitLocker Drive Encryption → Operating System Drives** -> **Choose how BitLocker-protected operating system drives can be recovered** → _Enabled_: 
	- _Save BitLocker recovery information to AD DS for operating system drives_
	- _Store recovery passwords and key packages_
	- _Do not enable BitLocker until recovery information is stored to AD DS for operating system drives_

> Si algún cliente tiene D:, configurar también el mismo ajuste en **Fixed Data Drives** (_Choose how BitLocker-protected fixed drives can be recovered_)

![](https://imgur.com/QMyVJ2V.png)

- Comprobar en cliente: `gpupdate /force` y comprobar con `gpresult /r /scope computer`.
- Luego activar BitLocker: **Control Panel → BitLocker Drive Encryption → Turn on BitLocker** -> Guardar la clave -> New encryption mode -> Run Bitlocker system check -> Start Encrypting -> Reiniciar si lo pide.

> El orden importa: si se cifra antes de que la GPO se aplique, la clave no sube a AD.

- Verificar en cliente: `manage-bde -status C:` y luego `manage-bde -protectors -get C:`. Aparecerá **TPM** y **Numerical Password**. 

![](https://imgur.com/YhNjjtZ.png)

- En ADUC, abrir las propiedades del **equipo** → pestaña **BitLocker Recovery**. Comparar los IDs.

> Nota: si un equipo ya estaba cifrado antes de la GPO, la clave no sube sola. Hay que subirla con `manage-bde -protectors -adbackup C: -id {ID}`

![](https://imgur.com/M2UM1Fy.png)

# gpos avanzadas

## bloquear SMB saliente
Para este caso, la idea es impedir que los equipos de la empresa se conecten a servidores SMB que estén en Internet (puerto 445 TCP saliente).

> Cuando Windows abre una ruta `\\servidor\recurso`, **intenta autenticarse automáticamente** con las credenciales del usuario (NTLM), lo que puede aprovechar un atacante para descifrarlas.

1. **Crear la GPO.** En GPMC, clic derecho sobre la OU de los equipos cliente › _Create a GPO in this domain, and Link it here_ › nombre: `EQ_FW_SMB_SALIENTE`.
2. **Editar la GPO** _Edit_ › _Computer Configuration › Policies › Windows Settings › Security Settings › Windows Defender Firewall with Advanced Security › Windows Defender Firewall with Advanced Security › Outbound Rules_ › _New Rule_.
3. **Rule Type:** _Port_.
4. **Protocol and Ports:** _TCP_, _Specific remote ports_: `445`. En una regla saliente, el puerto que importa es el del destino.
5. **Action:** _Block the connection_.
6. **Profile:** marcar _Domain_, _Private_ y _Public_. La protección tiene que seguir activa cuando el portátil sale de la oficina.
7. **Name:** `Bloquear SMB saliente a Internet`.
8. **Limitar el destino a Internet.** En las propiedades de la regla › _Scope_ › _Remote IP address_ › _These IP addresses_ › _Add_ › _This IP address range_, añadir estos cuatro rangos:
    - `0.0.0.0` – `9.255.255.255`
    - `11.0.0.0` – `172.15.255.255`
    - `172.32.0.0` – `192.167.255.255`
    - `192.169.0.0` – `255.255.255.255`

> Es todo el espacio de direcciones excepto los rangos privados (10.x, 172.16–31.x y 192.168.x). 
    
9. **Aplicar GPO y comprobar en pc01:**
```powershell
gpupdate /force
Get-NetFirewallRule -PolicyStore ActiveStore -DisplayName "Bloquear SMB saliente a Internet" |
  Format-Table DisplayName, Enabled, Direction, Action, Profile
```

11. **Comprobar que el SMB interno sigue funcionando:** abrir `\\dc1\sysvol` desde pc01.

## rule merging
El firewall de cada equipo aplica dos listas de reglas (*ActiveStore*): las **locales** (*PersistentStore*) y las de **GPO** (*RSOP*). El ajuste _Apply local firewall rules_ decide si se aplican las dos o solo las de GPO. 

> Recordar: Bloqueo gana a permiso, y si no hay regla, se aplica la acción por defecto: entrante bloqueado y saliente permitido.

- En GPMC, editar la GPO › _Computer Configuration › Policies › Windows Settings › Security Settings › Windows Defender Firewall with Advanced Security_.
- Clic derecho en _Windows Defender Firewall with Advanced Security_ › _Properties_.
- En la pestaña del perfil (_Domain Profile_, _Private Profile_ o _Public Profile_): _Settings › Customize_ › _Rule merging_ › _Apply local firewall rules_: **No**.
- En la misma pestaña: State -> Firewall State: On -> Inbound connections: Block -> Outbound connections: Allow.

> Hacer esto para los tres perfiles

![](https://imgur.com/ppvePeI.png)

- Aplicar la directiva con `gpupdate /force`.
- Comprobar: Crear una regla local (por ejemplo, que permita ping desde cualquier origen) y verifica que existe pero no se aplica.
## firewall log
Es un documento que registra paquetes descartados. Se almacena generalmente en `C:\System32\LogFiles\Firewall\pfirewall.log`

> Se configura por perfil. Si solo se activa en Dominio y el equipo cae en Público, no registra nada. Además, el log registre **qué** se bloque, pero no la regla.

Para este caso emplearemos la regla [SMB saliente](servicios-infraestructura-windows-server#bloquear-smb-saliente) implementada anteriormente.

- Editar la GPO -> _Computer Configuration > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security_.
2. Clic derecho en el nodo **Windows Defender Firewall with Advanced Security** > **Properties**.
3. Pestaña **Domain Profile** > sección **Logging** > **Customize**.
4. Configurar:
    - **Name**: dejar la ruta por defecto, `%systemroot%\system32\LogFiles\Firewall\pfirewall.log`. Si se cambia, el servicio del firewall tiene que tener permiso de escritura en la nueva carpeta, y si no lo tiene no se crea el log.
    - **Size limit (KB)**: `16384`.
    - **Log dropped packets**: **Yes**.
    - **Log successful connections**: **No**. (Con Yes el log se llena enseguida y cuesta encontrar nada)

![700](https://imgur.com/a0LNwD1.png)

5. Repetir el paso 4 en las pestañas **Private Profile** y **Public Profile** > **OK**.
6. En un cliente, ejecutar `gpupdate /force` y comprobar el resultado con `Get-NetFirewallProfile -PolicyStore ActiveStore | Select Name, LogBlocked, LogFileName, LogMaxSizeKilobytes`. 

![](https://imgur.com/HLE254t.png)

7. Provocar el bloqueo del caso 2 desde el cliente: `Test-NetConnection` _IP_externa_ `-Port 445`.

![](https://imgur.com/U4GTzYf.png)

8. Buscarlo en el log desde una consola elevada: `Select-String -Path C:\Windows\System32\LogFiles\Firewall\pfirewall.log -Pattern " 445 "`. Tiene que salir una línea **DROP TCP** con la IP del cliente como origen, el 445 como puerto de destino y **SEND** como dirección.

![](https://imgur.com/twisJNQ.png)

## user rights assignment
Definen qué puede hacer una cuenta en un equipo: iniciar sesión en local, por RDP, apagarlo, etc. Cada derecho es una lista de usuarios y grupos, locales o de dominio, que se guarda en el propio equipo. 

> Si se define por GPO, la lista **sustituye** a la local, no se suma a ella. **Deny** prevalece sobre **Allow**.

En este caso, limitaremos el acceso por RDP a los administradores del dominio solamente.

1. En un cliente, añadir un usuario normal del dominio al grupo local **Remote Desktop Users** y comprobar que puede entrar por RDP. Así la prueba final demuestra que el derecho manda sobre la pertenencia al grupo.
2. En GPMC, editar la GPO de administración remota vinculada a la OU de los clientes.
3. Ir a _Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment_.
4. Abrir **Allow log on through Remote Desktop Services** > marcar **Define these policy settings** > **Add User or Group**:
    - `Administrators`
5. **OK** y cerrar el editor.

![](https://imgur.com/NexMNCQ.png)

6. En el cliente: `gpupdate /force`.
7. Comprobar en el cliente con `secpol.msc` > _User Rights Assignment_: el derecho aparece en gris con solo esos dos grupos.
8. Probar por RDP:
    - Con el usuario normal del paso 1 → rechazado (_the user account is not authorized for remote login_).
    - Con un miembro de Administrators → entra.

![](https://imgur.com/y9AL6wF.png)


## administradores locales
Es una buena práctica meter en el grupo de administradores locales a los técnicos administradores del dominio. De esta manera los técnicos son administradores en todos los PCs sin tener que tocarlos uno a uno ni conocer la contraseña de LAPS. 

En este caso, crearemos un grupo G_Helpdesk, y lo añadiremos por AGDLP al grupo de administradores locales con GPP.

1. En la OU de grupos: **New > Group** > `G_Helpdesk_Admins`, ámbito **Global**, tipo **Security** -> añadimos miembros (adm-nix)
2. **New > Group** > `DL_PC_Admins`, ámbito **Domain local**, tipo **Security**. _Members_: `G_Helpdesk_Admins`.

![](https://imgur.com/UVow1C3.png)

3. En GPMC, clic derecho en la OU de los equipos > **Create a GPO in this domain, and Link it here** > `EQ_Admins_Locales`.
4. Editar > _Computer Configuration > Preferences > Control Panel Settings > Local Users and Groups_ > **New > Local Group**.
5. Configurar:
    - **Action**: Update.
    - **Group name**: `Administrators (built-in)`, elegir en el desplegable.
    - **Delete all member users** y **Delete all member groups**: sin marcar. Si los marcas, se vacía el grupo y se pierden Domain Admins y la cuenta de LAPS.
    - **Add** > `NOVEMBER\DL_PC_Admins` > acción **Add to this group** > OK.

![](https://imgur.com/YUnSdS6.png)

6. En PC-01: `gpupdate /force` y luego `net localgroup Administrators`. Debe aparecer `NOVEMBER\DL_PC_Admins`.
7. Pruebas:
    - RDP a PC-01 con `adm-nix` → entra, porque tiene el derecho por ser de Administrators. Dentro, `whoami /groups` 
    - Debe mostrar `BUILTIN\Administrators`.


![](https://imgur.com/17qPKgz.png)

## despliegue de software

### startup script

En este escenario configuraremos un script de inicio de sesión que instale openssh en todas las pcs del dominio, arranque el servicio y lo configure como automático.

> Previamente descargamos el .msi y lo copiamos a la ruta C:\Windows\SYSVOL\sysvol\november.lab\openssh

1. Crear la GPO
- Abrir gpmc.msc -> clic derecho sobre la OU Equipos > Crear un GPO en este dominio y vincularlo aquí -> EQ_INSTALACION_OPENSSH.

2. Crear un script Install-OpenSSH.ps1

```powershell
$msi = '\\november.lab\NETLOGON\openssh\openssh-x64.msi'
if (-not (Get-Service sshd -ErrorAction SilentlyContinue)) {
    Start-Process msiexec.exe -ArgumentList "/i `"$msi`" /qn /norestart ADDLOCAL=Client,Server" -Wait
}
Set-Service sshd -StartupType Automatic
Start-Service sshd
```

3. Añadirlo a la GPO
	- Clic derecho en la GPO > Editar.
	- Configuración del equipo > Directivas > Configuración de Windows > Scripts (inicio o apagado) > Inicio.
	- Pestaña Scripts de PowerShell > Mostrar archivos…: se abre una carpeta, pega ahí el .ps1.
	- Cierra esa carpeta, pulsa Agregar… > Examinar y elige el .ps1.

![](https://imgur.com/ieUU5Go.png)

4. Esperar a la red: Configuración del equipo > Plantillas administrativas > Sistema > Inicio de sesión > Esperar siempre a la red al iniciar el equipo y al iniciar sesión > Habilitada. 

> Si no, el script puede arrancar antes de que haya red y fallar.

![](https://imgur.com/XHeGE5v.png)

5. Firewall: Configuración del equipo > Directivas > Configuración de Windows > Configuración de seguridad > Firewall de Windows con seguridad avanzada > Reglas de entrada > Nueva regla > Puerto > TCP 22 > Permitir > perfiles Dominio (y Privado si quieres).

6. Probar
- Comprobar Get-Service sshd y, desde otro equipo, Test-NetConnection *ip* -Port 22.

![](https://imgur.com/okncMco.png)

### softwara installation
El segundo escenario es desplegar un msi directamente. Para este caso instalaremos 7zip

1. Descargar y copiar
	- Bajar el MSI x64 desde 7-zip.org 
	- Copiarlo a C:\Windows\SYSVOL\sysvol\november.lab\scripts\7zip\ en dc1.

2. Crear la GPO: gpmc.msc > clic derecho en una OU de prueba que contenga solo un PC > Crear un GPO en este dominio y vincularlo aquí > nómbrala 7-Zip - Instalación.

3. Añadir el paquete
	- Clic derecho en la GPO > Editar.
	- Configuración del equipo > Directivas > Configuración de software > Instalación de software.
	- Clic derecho > Nuevo > Paquete….
	- En el cuadro de archivo, escribir la ruta UNC a mano: \\november.lab\NETLOGON\7zip\7zip-x64.msi -> Asignada 

> Importante, la ruta debe ser UNC, no ruta local.

![](https://imgur.com/2gXOeey.png)

> ampliar la espera de red en el arranque (120 s) para que el equipo no procese las GPO antes de tener conexión: Computer Configuration > Administrative Templates > System > Group Policy > Specify startup policy processing wait time > Enabled > Amount of time to wait (in seconds), escribir 120.

4. Probar
- En el PC de prueba: gpupdate /force y reiniciar. La instalación ocurre durante el arranque, y la primera vez puede tardar más de lo normal.
- Comprobar que 7-Zip aparece en Aplicaciones instaladas y en el menú contextual.
4. Probar la desinstalación (opcional)
- En la GPO: Instalación de software > clic derecho en el paquete > Todas las tareas > Quitar… > Desinstalar inmediatamente el software de los usuarios y equipos.
- Reinicia el PC y comprueba que 7-Zip desaparece.
## security options
Se trata de los ajustes de seguridad de cada equipo: cómo se comporta la pantalla de inicio de sesión, qué protocolos antiguos se permiten, qué pasa si dejas el equipo desatendido.

> Están en la misma GPO que los derechos de usuario (_Local Policies > Security Options_). 

Para este caso, configuraremos el bloqueo por inactividad, un mensaje de bienvenida antes de iniciar sesión, que la pantalla no muestre quién fue el último que inició sesión, y desactivaremos SMBv1.

1. En GPMC, clic derecho en la OU **Equipos** > **Create a GPO in this domain, and Link it here** > `EQ_Seguridad_Base`.
2. Editar > _Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > **Security Options**_.
	- **Interactive logon: Machine inactivity limit** > `900` segundos (15 minutos). Para la prueba puedes poner `60` y subirlo después.
	- **Interactive logon: Message title for users attempting to log on** > por ejemplo, `Aviso legal`.
	- **Interactive logon: Message text for users attempting to log on** > por ejemplo, `Este equipo es propiedad de November. Su uso está restringido a personal autorizado y puede ser monitorizado.`
	- **Interactive logon: Don't display last signed-in** > **Enabled**.

![](https://imgur.com/kOgnqZB.png)

- Comprobar en cliente con `gpupdate /force`

![](https://imgur.com/CniXG4b.png)






---


**A. Comprobar la política de bloqueo**

1. En el DC o con RSAT, en PowerShell: `Get-ADDefaultDomainPasswordPolicy`. Fíjate en `LockoutThreshold`, `LockoutDuration` y `LockoutObservationWindow`.
2. Si `LockoutThreshold` es 0, no hay bloqueo. En GPMC → _Default Domain Policy_ → Editar → _Configuración del equipo_ → _Directivas_ → _Configuración de Windows_ → _Configuración de seguridad_ → _Directivas de cuenta_ → _Directiva de bloqueo de cuenta_:
    - Umbral de bloqueo: 3 intentos.
    - Duración del bloqueo: 15 minutos.
    - Restablecer contador: 15 minutos.
3. Aplicarlo con `gpupdate /force` en el DC y repetir el paso 1 para confirmar.
4. Comprobar que no haya una FGPP que lo pise: `Get-ADFineGrainedPasswordPolicy -Filter *`. Si hay una que aplique al usuario de prueba, manda ella.

**B. Comprobar la auditoría**

5. En el DC: `auditpol /get /subcategory:"User Account Management","Kerberos Authentication Service"`. Los eventos 4740 y 4771 salen de ahí, y deben tener auditados _Success_ y _Failure_ respectivamente. Corrección a lo que dije antes: el 4740 no depende de la subcategoría _Account Lockout_, sino de _User Account Management_.
6. En el cliente donde irá la tarea: `auditpol /get /subcategory:"Logon"` y comprobar que audita _Failure_.

**C. Crear el usuario**

7. `New-ADUser -Name "usr.lockout" -SamAccountName usr.lockout -UserPrincipalName usr.lockout@november.lab -AccountPassword (Read-Host -AsSecureString) -Enabled $true`

**D. Crear la tarea en el cliente**

8. Crear la carpeta `C:\Temp`. Abrir el Programador de tareas → _Crear tarea_ (no la básica).
9. Pestaña _General_: nombre `TareaOlvidada`, _Ejecutar tanto si el usuario inició sesión como si no_. En _Cambiar usuario o grupo_, indicar `NOVEMBER\usr.lockout`.
10. Pestaña _Desencadenadores_: nuevo → Diariamente, repetir cada 1 minuto, indefinidamente.
11. Pestaña _Acciones_: programa `cmd.exe`, argumentos `/c echo ok >> C:\Temp\tarea.log`.
12. Aceptar e introducir la contraseña del usuario cuando la pida.
13. **Validar antes de seguir.** Ejecutar la tarea a mano y comprobar que `tarea.log` se crea y que _Último resultado_ es `0x0`. Si da un error de tipo de inicio de sesión (`0x80070569`), a la cuenta le falta el derecho _Iniciar sesión como trabajo por lotes_; añadirlo en la directiva local del cliente.

**E. Provocar el bloqueo**

14. Sin tocar la tarea, restablecer la contraseña desde ADUC (sin marcar _Desbloquear la cuenta_ ni _El usuario debe cambiar la contraseña_), o con `Set-ADAccountPassword -Identity usr.lockout -Reset -NewPassword (Read-Host -AsSecureString)`.
15. Esperar 3-4 minutos (umbral de 3 × intervalo de 1 minuto).
16. Comprobar el bloqueo: `Get-ADUser usr.lockout -Properties LockedOut,LockoutTime | Select Name,LockedOut,LockoutTime`.

A partir de ahí, la investigación es tuya: no desbloquees la cuenta ni abras el Programador de tareas del cliente todavía. Si desbloqueas antes de arreglar el origen, la tarea volverá a bloquearla en pocos minutos, lo que sirve para comprobar que la solución es correcta.

No, redacta los pasos pero asume que no he hecho nada de lo previo

**A. Auditoría en los DC**

1. En GPMC, editar _Default Domain Controllers Policy_ → _Configuración del equipo_ → _Directivas_ → _Configuración de Windows_ → _Configuración de seguridad_ → _Configuración de directiva de auditoría avanzada_ → _Directivas de auditoría_:
    - _Administración de cuentas_ → _Auditar administración de cuentas de usuario_: Correcto y Error.
    - _Inicio de sesión de cuenta_ → _Auditar servicio de autenticación Kerberos_: Correcto y Error.
    - _Inicio de sesión de cuenta_ → _Auditar validación de credenciales_: Error (cubre los intentos por NTLM).
2. En la misma directiva, _Directivas locales_ → _Opciones de seguridad_ → _Auditoría: forzar la configuración de subcategorías de la directiva de auditoría..._: Habilitada. Así la auditoría básica heredada no pisa la avanzada.
3. En el DC: `gpupdate /force` y comprobar con `auditpol /get /subcategory:"User Account Management","Kerberos Authentication Service","Credential Validation"`.

**B. Política de bloqueo**

4. En PowerShell: `Get-ADDefaultDomainPasswordPolicy` y revisar `LockoutThreshold`. Si es 0, no hay bloqueo.
5. Editar _Default Domain Policy_ → _Configuración del equipo_ → _Directivas_ → _Configuración de Windows_ → _Configuración de seguridad_ → _Directivas de cuenta_ → _Directiva de bloqueo de cuenta_:
    - Umbral de bloqueo: 3.
    - Duración del bloqueo: 15 minutos.
    - Restablecer contador: 15 minutos.
6. `gpupdate /force` en el DC y repetir el paso 4 para confirmar.
7. Comprobar que ninguna FGPP pise el valor: `Get-ADFineGrainedPasswordPolicy -Filter *`.

**C. Usuario de prueba**

8. `New-ADUser -Name "usr.lockout" -SamAccountName usr.lockout -UserPrincipalName usr.lockout@november.lab -AccountPassword (Read-Host -AsSecureString) -Enabled $true`

**D. Cliente**

9. En un cliente unido al dominio, auditar los fallos de inicio de sesión: `auditpol /set /subcategory:"Logon" /failure:enable` (consola elevada).
10. Crear `C:\Temp`.
11. Abrir el Programador de tareas → _Crear tarea_ (no la básica).
12. Pestaña _General_: nombre `TareaOlvidada`, _Ejecutar tanto si el usuario inició sesión como si no_, y en _Cambiar usuario o grupo_ indicar `NOVEMBER\usr.lockout`.
13. Pestaña _Desencadenadores_: nuevo → Diariamente, repetir cada 1 minuto, indefinidamente.
14. Pestaña _Acciones_: programa `cmd.exe`, argumentos `/c echo ok >> C:\Temp\tarea.log`.
15. Aceptar e introducir la contraseña del usuario.
16. Validar: ejecutar la tarea a mano, comprobar que `tarea.log` se crea y que _Último resultado_ es `0x0`. Si aparece `0x80070569`, falta el derecho _Iniciar sesión como trabajo por lotes_ para ese usuario en la directiva local del cliente.

**E. Provocar el bloqueo**

17. Sin tocar la tarea, restablecer la contraseña desde ADUC (sin marcar _Desbloquear la cuenta_ ni _El usuario debe cambiar la contraseña_), o con `Set-ADAccountPassword -Identity usr.lockout -Reset -NewPassword (Read-Host -AsSecureString)`.
18. Esperar 3-4 minutos.
19. Comprobar: `Get-ADUser usr.lockout -Properties LockedOut,LockoutTime | Select Name,LockedOut,LockoutTime`.

La investigación empieza aquí, sin desbloquear la cuenta ni abrir el Programador de tareas del cliente. Si desbloqueas antes de corregir el origen, la tarea volverá a bloquearla en pocos minutos, lo que sirve luego para validar la solución.

---

## Archivo: troubleshooting/001-ruta-no-persistente.md

# RDP falla desde el Mac tras reiniciar: ruta estática no persistente

| Campo              | Valor                             |
| ------------------ | --------------------------------- |
| Ticket             | TS-001                            |
| Tipo               | Incidencia                        |
| Categoría          | Red > Enrutamiento                |
| Urgencia / Impacto | Media                             |
| Prioridad          | Media                             |
| Estado             | Cerrado                           |
| Abierto / Resuelto | 2016-10-7 10:10 / 2016-10-7 10:43 |

## Resumen

Tras reiniciar el mac, falla la conexión RDP con la VM de proxmox. La ruta estática configurada se borró durante el reinicio. Se solucionó instalando una ruta persistente.

## Entorno

En proxmox la interfaz vmbr0 es la predeterminada, y la que conecta con la LAN doméstica. Sin embargo, existe una segunda interfaz (bridge) vmbr1 dentro de proxmox para las vms. En proxmox se configuró una regla NAT para darle salida a las vms a través de vmbr0

| Equipo          | ip            | subred         |
| --------------- | ------------- | -------------- |
| mac-mini        | 192.168.1.100 | 192.168.1.0/24 |
| Router LAN      | 192.168.1.1   | 192.168.1.0/24 |
| Proxmox (vmbr0) | 192.168.1.99  | 192.168.1.0/24 |
| Proxmox (vmbr1) | 10.10.10.1    | 10.10.10.0/24  |
| VM 102          | 10.10.10.10   | 10.10.10.0/24  |


![](https://imgur.com/27dg3aj.png)


Las interfaces quedan detalladas a continuación:

En el t480:

```
root@november:~# ip a | grep vmbr1
5: vmbr1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    inet 10.10.10.1/24 scope global vmbr1
28: fwpr102p0@fwln102i0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master vmbr1 state UP group default qlen 1000
```

```
root@november:~# ip a | grep vmbr0
2: nic0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master vmbr0 state UP group default qlen 1000
4: vmbr0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    inet 192.168.1.99/24 scope global vmbr0
root@november:~#
```

En el mac-mini:

```
cesar@cesars-Mac-mini ~ % ifconfig en1
en1: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
options=6460<TSO4,TSO6,CHANNEL_IO,PARTIAL_CSUM,ZEROINVERT_CSUM>
ether d0:11:e5:e1:36:f9
inet6 fe80::c9c:92df:133a:3232%en1 prefixlen 64 secured scopeid 0x10 
inet 192.168.1.100 netmask 0xffffff00 broadcast 192.168.1.255
nd6 options=201<PERFORMNUD,DAD>
media: autoselect
status: active
cesar@cesars-Mac-mini ~ %
```
## Síntoma

1. Se conecta el cable ethernet al t480

> El cable debe atravesar un pasillo a lo largo de la casa. Durante la noche se desconecta para que no estorbe.

2. Se inicia la vm y se comprueba su operatividad

```bash
root@november:~# qm list
      VMID NAME                 STATUS     MEM(MB)    BOOTDISK(GB) PID       
       100 win11-template       stopped    4096              64.00 0         
       101 deb13-01             stopped    1024              22.00 0         
       102 win-server-DC1       stopped    4096              64.00 0         
      9000 debian13-template    stopped    1024              22.00 0         
     10000 win-server-template  stopped    4096              64.00 0         
root@november:~#
root@november:~# qm start 102
swtpm_setup: Not overwriting existing state file.
root@november:~# qm status 102
status: running
root@november:~#
```

3. Al intentar conectar por RDP a través de la Windows App, la app lanza un error de conexión

![](https://imgur.com/2Yus0Ch.png)

## Contexto previo

Durante la implementación de la red, se estableció una ruta no persistente en el mac mediante el siguiente comando:

```
sudo route -n add -net 10.10.10.0/24 192.168.1.99
```

> Esto permitía al mac-mini enviar los paquetes de la red interna (vmbr1) a la ip de proxmox en la LAN doméstica (vmbr0), y este se encargaba de enrutar hacia la red interna

El día anterior la conexión se realizaba sin problemas. La última acción realizada fue una actualización del DC1, tras lo cual se apagó y se retiró el cable ethernet. 

Adicionalmente, tras un comportamiento errático del mac-mini (no respondía la barra de búsqueda Spotlight Search), se decidió reiniciar el mac-mini.

## Diagnóstico paso a paso

1. El primer paso consiste en comprobar la conectividad desde el mac mini hacia el puerto 3389 de RDP

```
cesar@cesars-Mac-mini ~ % nc -vz 10.10.10.10 3389
nc: connectx to 10.10.10.10 port 3389 (tcp) failed: Operation timed out
cesar@cesars-Mac-mini ~ %
```

2. El puerto no responde. Verificamos (desde la consola de proxmox) que la opción Remote Desktop no haya quedado deshabilitada

![](https://imgur.com/L5f51ko.png)


3. La opción Remote Desktop está activada. Comprobamos que el mac-mini tiene conectividad con la VM 102

```
cesar@cesars-Mac-mini ~ % ping 10.10.10.10
PING 10.10.10.10 (10.10.10.10): 56 data bytes
Request timeout for icmp_seq 0
Request timeout for icmp_seq 1
Request timeout for icmp_seq 2
--- 10.10.10.10 ping statistics ---
4 packets transmitted, 0 packets received, 100.0% packet loss
```

4. El ping falla. Una primera hipótesis sugiere que el firewall de windows puede estar bloqueando las conexiones. Para comprobarlo, verificamos conectividad con el gateway de proxmox en vmbr1

```
cesar@cesars-Mac-mini ~ %
cesar@cesars-Mac-mini ~ % ping 10.10.10.1
PING 10.10.10.1 (10.10.10.1): 56 data bytes
Request timeout for icmp_seq 0
Request timeout for icmp_seq 1
Request timeout for icmp_seq 2
--- 10.10.10.1 ping statistics ---
4 packets transmitted, 0 packets received, 100.0% packet loss
```

5. El segundo ping también falla (el DC1 y su actualización no son la causa). La hipótesis del firewall queda descartada. Comprobamos conectividad directa con proxmox a través de su ip en vmbr0

```
cesar@cesars-Mac-mini ~ % ping 192.168.1.99
PING 192.168.1.99 (192.168.1.99): 56 data bytes
64 bytes from 192.168.1.99: icmp_seq=0 ttl=64 time=4.028 ms
64 bytes from 192.168.1.99: icmp_seq=1 ttl=64 time=3.679 ms
64 bytes from 192.168.1.99: icmp_seq=2 ttl=64 time=8.368 ms
64 bytes from 192.168.1.99: icmp_seq=3 ttl=64 time=8.172 ms
--- 192.168.1.99 ping statistics ---
4 packets transmitted, 4 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 3.679/6.062/8.368/2.213 ms
cesar@cesars-Mac-mini ~ %
```

6. La evidencia demuestra que el mac-mini es capaz de llegar a proxmox (el cable y la LAN funcionan), pero no logra comunicar con la red interna. Una segunda hipótesis sugiere que se deba a un problema de enrutamiento (el mac mini no sabe a dónde enviar los paquetes de la red 10.10.10.0/24).

```
cesar@cesars-Mac-mini ~ % netstat -rn | grep 10.10.10 
cesar@cesars-Mac-mini ~ %
```

7. Efectivamente, el mac-mini ha perdido la ruta no persistente que tenía para llegar a la red 10.10.10.0/24 tras el reinicio.

## Causa raíz

El mac-mini perdió la ruta no persistente hacia la red interna de proxmox (vmbr1) a causa de un reinicio del sistema.

## Solución

1. El primer paso para aplicar una ruta persistente es determinar el nombre exacto de las interfaces

```
cesar@cesars-Mac-mini ~ % networksetup -listallnetworkservices
An asterisk (*) denotes that a network service is disabled.
Ethernet
Thunderbolt Bridge
Wi-Fi
cesar@cesars-Mac-mini ~ %
```

2. El mac está conectado por wifi al router. Seleccionamos la interfaz wifi y añadimos la ruta adecuada.

```
cesar@cesars-Mac-mini ~ % sudo networksetup -setadditionalroutes "Wi-Fi" 10.10.10.0 255.255.255.0 192.168.1.99
```

> `-setadditionalroutes` sobrescribe las rutas existentes para el servicio Wi-Fi. Es buena práctica consultar (`-getadditionalroutes`) las rutas que ya existían y añadirlas también con el comando `-setadditionalroutes`
## Verificación

1. Reiniciamos el mac mini y verificamos que la ruta, efectivamente, ha quedado instalada de forma persistente y que la ruta está activa en la tabla de rutas.

```
cesar@cesars-Mac-mini ~ % sudo networksetup -getadditionalroutes "Wi-Fi"
10.10.10.0 255.255.255.0 192.168.1.99

cesar@cesars-Mac-mini ~ % netstat -rn | grep 10.10.10 
10.10.10/24        192.168.1.99       UGSc                  en1       
cesar@cesars-Mac-mini ~ %
```

2. Verificamos ping a proxmox en la red interna y a la vm 102

```
cesar@cesars-Mac-mini ~ % ping 10.10.10.1
PING 10.10.10.1 (10.10.10.1): 56 data bytes
64 bytes from 10.10.10.1: icmp_seq=0 ttl=64 time=8.764 ms
64 bytes from 10.10.10.1: icmp_seq=1 ttl=64 time=3.683 ms
64 bytes from 10.10.10.1: icmp_seq=2 ttl=64 time=3.866 ms
^C
--- 10.10.10.1 ping statistics ---
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 3.683/5.438/8.764/2.353 ms

cesar@cesars-Mac-mini ~ % ping 10.10.10.10
PING 10.10.10.10 (10.10.10.10): 56 data bytes
64 bytes from 10.10.10.10: icmp_seq=0 ttl=127 time=8.475 ms
64 bytes from 10.10.10.10: icmp_seq=1 ttl=127 time=3.507 ms
64 bytes from 10.10.10.10: icmp_seq=2 ttl=127 time=8.037 ms
^C
--- 10.10.10.10 ping statistics ---
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 3.507/6.673/8.475/2.246 ms
```

> Windows responde con TTL 128; al atravesar Proxmox, que enruta entre vmbr1 y vmbr0, el TTL baja a 127. Esto confirma un salto de capa 3 en el camino

3. Verificamos conexión con el puerto RDP

```
cesar@cesars-Mac-mini ~ % nc -vz 10.10.10.10 3389
Connection to 10.10.10.10 port 3389 [tcp/ms-wbt-server] succeeded!
cesar@cesars-Mac-mini ~ %
```

4. Finalmente, conectamos con VM 102 desde Windows App

![](https://imgur.com/0wGpcYZ.png)

## Prevención y lecciones aprendidas

1. Instalar rutas persistentes que sobrevivan a un reinicio para garantizar la operatividad del servicio
2. Comenzar el diagnóstico desde el equipo que falla. Diagnosticar de abajo arriba cada capa del modelo OSI. En el punto 2 del **diagnóstico paso a paso** comencé revisando Remote Desktop (capa 7), cuando debí comenzar por capa 3.














---

## Archivo: troubleshooting/002-sincronizacion-carpetas-redirigidas.md

# Conflicto de sincronización en carpetas redirigidas (Archivos sin conexión)
## Resumen

| Campo              | Valor                                 |
| ------------------ | ------------------------------------- |
| Ticket             | TS-002                                |
| Tipo               | Incidencia                            |
| Categoría          | Almacenamiento > Carpetas redirigidas |
| Urgencia / Impacto | Media / Bajo                          |
| Prioridad          | Baja                                  |
| Estado             | Cerrado                               |
| Abierto / Resuelto | 2026-11-09 12:17 / 2026-11-09 12:23   |
Un archivo del Escritorio redirigido (`incidencias.txt`) muestra contenido distinto en PC-01 y PC-02. Las dos copias se editaron mientras el servidor de archivos no estaba disponible. Al volver el servidor, Archivos sin conexión detectó un conflicto que solo se ve en el Centro de sincronización del equipo que sincronizó en segundo lugar.
## Entorno
- Dominio: `november.lab`
- DC1 (10.10.10.10): AD DS, DNS, DHCP, servidor de archivos. Recurso compartido oculto `\\DC1\Redireccion$` (ABE).
- Clientes: PC-01 (10.10.10.100) y PC-02 (10.10.10.101), Windows 11, unidos al dominio.
- GPO `U_Redireccion_Carpetas`, vinculada a `LAB/Usuarios`: Folder Redirection Basic de Documents y Desktop → `\\DC1\Redireccion$\%USERNAME%`.
- Archivos sin conexión: activado por defecto en los clientes. Las carpetas redirigidas quedan disponibles sin conexión automáticamente.
- Usuario afectado: `grisel`.
## Síntoma
- El usuario ve un contenido distinto en `incidencias.txt` según la PC desde la que inicia sesión.
- Desde el punto de vista del usuario: "he perdido cambios" o "en cada PC tengo un archivo diferente".
- Otros cambios hechos en el mismo periodo (una carpeta y un archivo nuevo dentro de ella) sí aparecen en las dos PCs.

> En PC-01

![](https://imgur.com/GNL5YGH.png)

> En PC-02

![](https://imgur.com/3gR6hnU.png)
## Contexto previo

1. DC1 se apagó (`qm stop 102`) con `grisel` con la sesión iniciada en PC-01 y PC-02.
2. Con el servidor no disponible, en las dos PCs:
    - se editó `incidencias.txt` con un texto distinto en cada una;
    - en una de ellas se creó una carpeta con un archivo dentro.
3. Se volvió a encender DC1 (`qm start 102`) y las dos PCs pasaron a estar en línea.
## Diagnóstico paso a paso
1. **¿El cambio afecta a todo o solo a un archivo?** La carpeta nueva y su contenido aparecen en las dos PCs, así que la sincronización funciona en general. El problema está limitado a `incidencias.txt`.
2. **¿Qué tiene de distinto ese archivo?** La carpeta nueva solo existía en un lado, así que no hay nada que comparar. El txt ya existía y se modificó en dos sitios a la vez desde la última sincronización.
3. **Centro de sincronización en la primera PC:** _Panel de control → Centro de sincronización → Ver conflictos de sincronización_. No hay conflictos.
4. **Centro de sincronización en la segunda PC:** aparece un conflicto en `incidencias.txt`:
    - _On this computer_: 58 bytes, modificado a las 3:10.
    - `\\DC1\Redireccion$\grisel\Desktop`: 75 bytes, modificado a las 3:12.
5. **Interpretación:** solo ve el conflicto la PC que sincronizó en segundo lugar. Cuando la primera conectó, el servidor aún tenía el archivo original, así que subió su versión sin problema. Cuando conectó la segunda, el archivo había cambiado tanto en el servidor como en su caché local.

![](https://imgur.com/XfJkTDc.png)
## Causa raíz
Archivos sin conexión compara **archivos completos**, no líneas, y no combina contenidos. Si el mismo archivo se modifica en dos cachés locales mientras el servidor no está disponible:

- la **primera** PC que vuelve a conectar sube su versión al servidor sin conflicto;
- la **segunda** encuentra cambios en los dos lados y genera un conflicto que el usuario tiene que resolver.

La versión que se queda en el servidor depende del **orden de sincronización**, no de cuál es más reciente.
## Solución
1. En la PC con el conflicto, se abrió _Centro de sincronización → Ver conflictos de sincronización_.
2. Se seleccionó el archivo y se pulsó **Resolver**.
3. Se eligió **Keep both versions**. La versión local se renombró a `incidencias (grisel v1).txt` y se conservaron ambas.
4. El usuario revisó las dos versiones, combinó a mano lo que necesitó y borró la que sobraba.
## Verificación
- El Centro de sincronización de las dos PCs no muestra conflictos.
- En `\\DC1\Redireccion$\grisel\Desktop` están los archivos que espera el usuario.
- Después de pulsar F5 en el Explorador, las dos PCs muestran el mismo contenido.
## Prevención y lecciones aprendidas
- Evitar editar el mismo archivo desde varias PCs mientras el servidor no está disponible.
- Ante un "he perdido cambios" en carpetas redirigidas, revisar el Centro de sincronización **en todas las PCs** del usuario: el conflicto solo aparece en la que sincronizó en segundo lugar.
- Las horas de los archivos aparecían en horario del Pacífico (3:10 frente a las 12:10 de Madrid): las VMs tienen mal la zona horaria. Se corrigió (`tzutil /s "Romance Standard Time"`) para que las horas de los archivos y de los eventos puedan leerse correctamente.














---

## Archivo: troubleshooting/003-ajuste-zona-horaria.md

# Hora y zona horaria incorrectas en el dominio
## Resumen

|Campo|Valor|
|---|---|
|Ticket|TS-003|
|Tipo|Incidencia|
|Categoría|Sistema > Hora y fecha|
|Urgencia / Impacto|Baja / Medio|
|Prioridad|Baja|
|Estado|Cerrado|
|Abierto / Resuelto|2026-11-09 12:19 / 2026-11-09 13:15|

Las horas de modificación de los archivos y de la sincronización aparecen 9 horas por detrás de la hora real (3:10 AM en lugar de 12:10). El análisis encontró dos problemas independientes:

1. Todas las VMs tienen configurada la zona horaria del Pacífico (UTC-8) en lugar de la de Madrid.
2. DC1, que tiene el rol de emulador de PDC, no sincroniza con ninguna fuente externa: usa su propio reloj (`Local CMOS Clock`).

Se corrigió la fuente de hora del PDC con NTP público y la zona horaria de los clientes mediante GPO.

## Entorno

- Dominio: `november.lab`
- DC1 (10.10.10.10): emulador de PDC, AD DS, DNS, DHCP y servidor de archivos. VM 102 en Proxmox VE.
- Clientes: PC-01 (10.10.10.100) y PC-02 (10.10.10.101), Windows 11, en `LAB/Equipos`.
- Salida a Internet del lab: NAT de Proxmox (vmbr1 → vmbr0).
- Todas las VMs se crearon a partir de plantillas.

## Síntoma

- El Centro de sincronización muestra las horas de modificación de los archivos 9 horas por detrás de la hora real.
- `w32tm /query /status` en el cliente muestra _Last Successful Sync Time: 3:19 AM_ cuando en Madrid son las 12:19.
- El reloj de la barra de tareas también está mal. No se notó antes porque las VMs se usan por consola.

## Contexto previo

- Las plantillas se instalaron con la zona horaria por defecto (Pacific Standard Time), y todas las VMs creadas a partir de ellas la heredaron.
- Desde que se promovió, DC1 nunca se ha configurado con una fuente NTP externa.

## Diagnóstico paso a paso

1. **¿Es la hora o la zona horaria?** La diferencia es de exactamente 9 horas, que es la que hay entre UTC-8 (Pacífico) y UTC+1 (Madrid). Eso apunta a la zona horaria, no a un reloj desfasado.
2. **Fuente de hora del cliente:**
    - `w32tm /query /source` con un usuario normal devuelve _Access is denied (0x80070005)_, porque este comando necesita permisos de administrador.
    - `w32tm /query /status` funciona sin permisos de administrador:
        - _Source: DC1.november.lab_ (ReferenceId 10.10.10.10): el cliente toma la hora del DC, como es normal en un dominio (NT5DS).
        - _Stratum: 4_.
3. **Fuente de hora de DC1** (consola de administrador):
    - `w32tm /query /source` devuelve **Local CMOS Clock**.
    - `w32tm /query /status` devuelve **Stratum 1**.
    - DC1 se anuncia como reloj de referencia usando el reloj de la VM, que depende del reloj del host Proxmox.
4. **Incoherencia en el Stratum:** si DC1 es Stratum 1, el cliente debería ser 2, no 4.
    - En PC-01, como administrador: `w32tm /resync` y después `w32tm /query /status`.
    - Resultado: **Stratum 2**. El 4 era un valor de una sincronización anterior.

## Causa raíz

- **Zona horaria:** es una configuración local de cada equipo y no se sincroniza por el dominio. Las plantillas tenían Pacific Standard Time y todas las VMs la heredaron.
- **Fuente de hora:** el emulador de PDC es la raíz de la jerarquía de hora del dominio. Sin una fuente externa configurada, todo el dominio depende del reloj de una sola máquina, que en este caso es una VM.

> NTP y Kerberos trabajan en UTC, así que una zona horaria mal configurada no rompe la autenticación. Sí la rompe un desfase de hora real superior a 5 minutos entre cliente y DC.

## Solución

**1. NTP externo en el PDC (DC1)**

```
w32tm /config /manualpeerlist:"0.es.pool.ntp.org,0x8 1.es.pool.ntp.org,0x8 2.es.pool.ntp.org,0x8 3.es.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
w32tm /resync
```

- **0x8**: modo cliente, el que esperan los servidores NTP públicos. La primera vez se usó **0x1** (intervalo fijo), que no define el modo de consulta y con el que algunos servidores del pool no responden. Las dos flags se pueden combinar (0x9).
- `/reliable:yes`: DC1 se anuncia como fuente de hora fiable del dominio.

**2. Zona horaria**

- DC1, a mano (está en Domain Controllers y no recibe la GPO de LAB/Equipos). Primero se consultó la correlación entre el nombre y el id interno

```
tzutil /l
```

-  Brussels, Copenhagen, Madrid, Paris (UTC+01:00) corresponde a
Romance Standard Time. Se ajustó en DC1:


```
  tzutil /s "Romance Standard Time"
```


- Seguidamente, se configuró una GPO de Equipos:
    1. Se creó la GPO **C_Zona_Horaria** y se vinculó a `LAB/Equipos`.
    2. En se configuró lo siguiente: _Computer Configuration > Preferences > Control Panel Settings > Scheduled Tasks_ → _New > Immediate Task (At least Windows 7)_.
    3. Usuario: `NT AUTHORITY\System`, con **Run with highest privileges** marcado.
    4. Acción: `tzutil.exe` con los argumentos `/s "Romance Standard Time"`.

![](https://imgur.com/Js6ROuZ.png)

![](https://imgur.com/IxXjMlh.png)

- En el cliente se ejecutó `gpupdate /force` 

![](https://imgur.com/o4kbFvy.png)

- Finalmente, se confirmó la zona horaria

![](https://imgur.com/I31GycC.png)

## Prevención y lecciones aprendidas

- **La hora se sincroniza; la zona horaria no.** NTP iguala la UTC de todos los equipos, pero cada uno muestra esa hora según su zona horaria local.
- Configurar la zona horaria **en la plantilla**, antes de clonar, y mantenerla además por GPO para corregir cambios manuales.
- El **emulador de PDC** debe tener siempre una fuente NTP externa. Si se usa Local CMOS Clock, todo el dominio depende del reloj de una sola máquina.
- `w32tm /query /source` necesita permisos de administrador; `/status` no.
- El Stratum que muestra un cliente puede corresponder a una sincronización anterior. Forzar `w32tm /resync` antes de sacar conclusiones.
- Para fuentes NTP públicas, usar la flag **0x8** y no 0x1.

---

## Archivo: troubleshooting/004-confianza-rota.md

# Relación de confianza rota entre PC-01 y el dominio

| Campo     | Valor                                                  |
| --------- | ------------------------------------------------------ |
| Ticket    | TS-004                                                 |
| Tipo      | Incidente                                              |
| Categoría | Active Directory / Inicio de sesión                    |
| Prioridad | Media (un usuario sin acceso, sin impacto en el resto) |
| Estado    | Resuelto                                               |
| Fecha     | 2026-11-10                                             |

## Resumen

Un usuario de dominio no puede iniciar sesión en PC-01: Windows muestra _"The trust relationship between this workstation and the primary domain failed"_. La contraseña de la cuenta de equipo (PC-01$) no coincide con la guardada en AD. Se restablece el canal seguro desde el propio equipo, sin sacarlo del dominio.
## Entorno

|Elemento|Detalle|
|---|---|
|Dominio|november.lab|
|DC|DC1.november.lab — 10.10.10.10 — Windows Server 2025, todos los roles FSMO|
|Cliente|PC-01 — Windows 11, unido al dominio|
|Hipervisor|Proxmox VE (ThinkPad T480)|
|Cuentas usadas|`localadmin` (admin local de PC-01), `NOVEMBER\adm-cesar` (admin de dominio)|

## Síntoma

- En la pantalla de inicio de sesión, con un usuario de dominio: _"The trust relationship between this workstation and the primary domain failed."_
- Hora del fallo: 10:37.

![](https://imgur.com/6be4uG4.png)
## Contexto previo

Al restaurar un snapshot o una imagen antigua del equipo, el PC volvió con una contraseña de equipo que AD ya había sustituido.
## Diagnóstico paso a paso

1. **Se entró al equipo.** Las cuentas de dominio fallan, así que se inicia sesión con la cuenta local `localadmin`.
2. **Se descartó DNS y red** antes de culpar a la confianza y luego se procedió a verificar el canal seguro

![](https://imgur.com/5fwyi86.png)

3. Con DNS y red correctos, `False` apuntó a la confianza y no a un problema de conectividad. Se verificó además el visor de eventos en DC.

![](https://imgur.com/iaNW3j8.png)

## Causa raíz

La contraseña de la cuenta de equipo PC-01$ guardada en PC-01 no coincide con la de AD (restablecida desde ADUC). Sin esa contraseña el equipo no puede abrir el canal seguro con el DC, y sin canal seguro el DC rechaza los inicios de sesión de dominio en ese equipo.
## Solución

1. En PC-01, con `localadmin`, se abrió PowerShell **elevado** y se restableció el canal seguro con credenciales de dominio:

![](https://imgur.com/qLn9TVY.png)

> Otra solución consistía en sacar el equipo a un grupo de trabajo, reiniciar, volver a unirlo al dominio y reiniciar. Sin embargo, habría que reiniciar dos veces y puede dar problemas con el perfil.

## Verificación

powershell

```powershell
Test-ComputerSecureChannel   # True
```

Cierre de sesión e inicio con un usuario de dominio: correcto.

## Prevención y lecciones aprendidas

- **Orden de diagnóstico:** primero DNS y red, después el canal seguro. `Test-ComputerSecureChannel` también devuelve `False` si el equipo no llega al DC.
- **Snapshots:** no restaurar snapshots antiguos de equipos del dominio sin contar con que la confianza puede romperse.
- **Reparar en lugar de sacar y volver a unir:** es más rápido y no afecta al perfil.

---

## Archivo: troubleshooting/005-desfase-horario-kerberos.md

# Desfase horario en PC-01 y comportamiento de Kerberos

| Campo     | Valor                                      |
| --------- | ------------------------------------------ |
| Ticket    | TS-005                                     |
| Tipo      | Incidente (simulado en lab)                |
| Categoría | Active Directory / Kerberos / Hora         |
| Prioridad | Baja (no llegó a producir fallo)           |
| Estado    | Cerrado: el fallo esperado no se reprodujo |
| Fecha     | 2026-11-10                                 |

## Resumen

Se desfasa el reloj de PC-01 unos 30 minutos respecto a DC1 para provocar el fallo de Kerberos por desfase horario (límite teórico: 5 min). **El fallo no se reprodujo**: el cliente siguió obteniendo TGT y tickets de servicio, y el DC no registró ningún rechazo (sin evento 4771). Durante la prueba se analizaron los tickets con `klist`, lo que deja varias lecciones sobre Kerberos y sobre sesiones SMB.

## Entorno

|Elemento|Detalle|
|---|---|
|Dominio|november.lab|
|DC|DC1.november.lab — 10.10.10.10 — Windows Server 2025, todos los roles FSMO (PDC incluido)|
|Cliente|PC-01 — Windows 11, unido al dominio, acceso por RDP|
|Cuentas usadas|`NOVEMBER\cesar` (usuario estándar), `NOVEMBER\adm-cesar` (admin de dominio, ventanas elevadas)|

## Síntoma

Ninguno: con 30 minutos de desfase, el acceso a `\\november.lab\SYSVOL` y `\\DC1\RECURSOS` siguió funcionando.

## Contexto previo

### Jerarquía de hora (línea base)

En DC1:

![](https://imgur.com/P9ykBkn.png)

En PC1:

![](https://imgur.com/x5Dkoeq.png)

> Cadena: pool NTP externo → DC1 (PDC) → PC-01.
### Cómo se provocó el desfase

En DC1:

![](https://imgur.com/4YzBcLO.png)

En PC1:

![](https://imgur.com/Ewbw3cO.png)

> Resultado: PC-01 a las 12:56, DC1 a las 13:25.

## Diagnóstico paso a paso

1. **Sesión nueva tras el desfase**

![](https://imgur.com/Bl1YtnY.png)

> La hora de los tickets es la de **DC1** (12:59), no la de PC-01.

2. **Buscar el rechazo en DC1** (log Security, evento **4771** con Failure Code **0x25** = KRB_AP_ERR_SKEW): no aparece.

- Se activa la auditoría

![](https://imgur.com/bbRKmmN.png)

- Se repite con `klist purge` + `dir \\november.lab\SYSVOL`:

![](https://imgur.com/7lwQV5h.png)


- Se demuestra que la auditoría funciona y la petición llegó al DC. (**Ningún 4771**: el DC no rechazó la petición por desfase)

![](https://imgur.com/ieCb0N8.png)

## Causa raíz

No hubo fallo. Hechos comprobados:

- Con ~30 min de desfase, PC-01 obtuvo TGT y tickets de servicio de DC1 sin error.
- El DC emitió los tickets (4768/4769) sin registrar ningún rechazo previo (4771).
- Las horas de los tickets corresponden al reloj del DC.

> **Mecanismo no confirmado:** El cliente Kerberos de Windows compensa por su cuenta el desfase con el KDC. No verificado.

## Solución

Restaurar la hora:

![](https://imgur.com/XujthGB.png)

> Verificación: la hora de PC-01 coincide con la de DC1.

## Hallazgos adicionales durante la prueba

### 1. `klist purge` y `net use /delete` no cortan una sesión SMB ya autenticada

```powershell
net use * /delete         # desaparece R: \\DC1\RECURSOS
klist purge
dir \\DC1\Recursos        # funciona
klist                     # Cached Tickets: (0) — ni siquiera TGT
```

En DC1 no hubo un **4624** nuevo de cesar a esa hora: no hubo autenticación nueva, y el acceso reutilizó la sesión SMB que seguía viva por debajo. Más tarde, los tickets volvieron a aparecer.

**Consecuencia práctica:** para que un usuario estrene permisos (por ejemplo, tras añadirlo a un grupo), lo fiable es **cerrar sesión en Windows** (o reiniciar).

### 2. `klist sessions` frente a `quser`

|Comando|Qué muestra|
|---|---|
|`quser`|Sesiones de **escritorio** reales (quién está conectado ahora)|
|`klist sessions`|Sesiones de **inicio** de la LSA: servicios, red, ventanas elevadas y restos aún no liberados|

En PC-01, `klist sessions` mostraba dos sesiones de localadmin (Session 2), pero `quser` solo mostraba a cesar: eran sesiones de inicio no liberadas, no un escritorio abierto.
## Prevención y lecciones aprendidas

- **Comprobar siempre la hora** en problemas de autenticación, pero que funcione no demuestra que la hora esté bien.
- **No dar por buena una hipótesis sin evidencia:** buscar el evento que la confirme (4771 / 0x25) y verificar antes que la auditoría está activa (`auditpol`).
- **Dejar activada en el DC la auditoría de fallos de Kerberos:** será útil para los bloqueos de cuenta (tema 9).
- **Deshabilitar w32time, no solo detenerlo,** si se quiere congelar la hora; en Manual puede arrancar por evento.
- **Distinguir sesión de escritorio y sesión de inicio** (`quser` frente a `klist sessions`).

---

## Archivo: troubleshooting/006-dns-roto.md

# DNS mal configurado

| Campo     | Valor                        |
| --------- | ---------------------------- |
| Ticket    | TS-006                       |
| Tipo      | Incidente (simulado en lab)  |
| Categoría | Red / DNS / Active Directory |
| Prioridad | Media                        |
| Estado    | Resuelto                     |
| Fecha     | 2026-11-10                   |

## Resumen

Se cambia el DNS de PC-01 de DC1 (10.10.10.10) a un DNS público (8.8.8.8). El equipo deja de localizar el DC del dominio: fallan `gpupdate` y `\\november.lab\SYSVOL`, mientras que el acceso por nombre corto (`\\DC1`) y por IP sigue funcionando. Esto da la falsa impresión de que "la red va". La causa es que el DNS público no conoce los registros SRV de november.lab. Se resuelve volviendo a apuntar el DNS del cliente a DC1.

## Entorno

|Elemento|Detalle|
|---|---|
|Dominio|november.lab|
|DC / DNS|DC1.november.lab — 10.10.10.10 — Windows Server 2025|
|Cliente|PC-01 — Windows 11, unido al dominio, acceso por RDP (por IP)|
|Cuentas usadas|`NOVEMBER\adm-cesar` (ventana elevada)|

## Síntoma

|Prueba|Resultado|
|---|---|
|`gpupdate /force`|Falla (equipo y usuario): _"Windows could not resolve the computer name / user name… Name Resolution failure on the current domain controller"_|
|`dir \\november.lab\SYSVOL`|Falla: _"Cannot find path… because it does not exist"_|
|`dir \\DC1\RECURSOS`|Funciona|
|`dir \\10.10.10.10\Recursos`|Funciona|
![](https://imgur.com/suVlTBD.png)
## Contexto previo

Configuración original antes de provocar el fallo:

![](https://imgur.com/B0NX61i.png)

Fallo provocado: Se configura un nuevo servidor DNS, y se purga la caché dns y los tickets de Kerberos:

![](https://imgur.com/xcrwCR3.png)

![](https://imgur.com/n7bsRXv.png)
## Diagnóstico paso a paso

1. **¿Por qué `\\DC1` funciona sin un DNS válido?** Se compara una consulta que solo pregunta al DNS con la resolución completa de Windows:

![](https://imgur.com/3vLYSZJ.png)

> El DNS falla, pero Windows resuelve el nombre corto por **mDNS** (sufijo `.local`): DC1 responde en la red local con sus IP, y Windows prefiere la IPv6 link-local. El acceso a `\\DC1` también pudo reutilizar una sesión SMB abierta anteriormente, no se determinó cuál de las dos lo hizo posible.
    
2. **¿Puede el cliente localizar el DC del dominio?** Consulta del registro SRV a cada servidor DNS y se localiza el DC (NETLOGON)

![](https://imgur.com/UkptNxe.png)

> DC1 tiene los registros correctos; el DNS configurado en el cliente no.

> `nltest` no es capaz de encontrar el DC del dominio. OJO: utilizar `/force` par evitar datos cacheados de Netlogon
## Causa raíz

PC-01 usaba como DNS un servidor público que no conoce la zona november.lab. Sin los registros **SRV** (`_ldap._tcp.dc._msdcs.november.lab`), el DC Locator no encuentra ningún DC, y fallan todas las funciones que lo necesitan: GPO, rutas de dominio (`\\november.lab`), localización del KDC para Kerberos e inicios de sesión nuevos (sin caché).

## Solución

Vover a configurar el servidor DNS en cliente

![](https://imgur.com/iew8I1K.png)

## Verificación
Salida de `nltest` con el DNS correcto (flags de DC1): `PDC GC DS LDAP KDC TIMESERV GTIMESERV WRITABLE DNS_DC DNS_DOMAIN DNS_FOREST CLOSE_SITE …`

| Flag                 | Significado                                               |
| -------------------- | --------------------------------------------------------- |
| PDC                  | Tiene el rol FSMO de emulador de PDC                      |
| KDC                  | Emite tickets Kerberos                                    |
| TIMESERV / GTIMESERV | Fuente de hora / fuente de hora de referencia del dominio |
| GC                   | Catálogo global                                           |
| WRITABLE             | DC de escritura (no RODC)                                 |
| CLOSE_SITE           | Está en el mismo sitio de AD que el cliente               |
## Prevención y lecciones aprendidas

- **En un equipo del dominio, el DNS siempre debe apuntar a los DC**, nunca al router ni a un DNS público. La salida a internet se configura en el DC con reenviadores DNS.
- **Que funcione por nombre corto o por IP no demuestra que el DNS esté bien.** Para probar el DNS: `nslookup` o `Resolve-DnsName`, nunca `ping`.
- **`ERROR_NO_SUCH_DOMAIN` (1355)** con `nltest`: lo primero que hay que mirar es el DNS del cliente.
- **Usar `nltest /dsgetdc /force`**: sin `/force` puede devolver un DC en caché y ocultar el problema.
- **No nombrar nunca un dominio de AD con `.local`:** conflicto con mDNS.
- **Desactivar LLMNR y NetBIOS** en entornos corporativos, por seguridad.
- **"Me va a medias"** (acceso por IP o nombre corto sí, GPO o rutas de dominio no): sospechar del DNS.

---

## Archivo: troubleshooting/007-acceso-directo-escritorio.md

# Acceso directo de Edge que el usuario no puede borrar del escritorio

| Campo              | Valor                                                         |
| ------------------ | ------------------------------------------------------------- |
| Ticket             | TS-007                                                        |
| Tipo               | Petición                                                      |
| Categoría          | Escritorio > Directivas de grupo (plantillas administrativas) |
| Urgencia / Impacto | Baja / Bajo                                                   |
| Prioridad          | Baja                                                          |
| Estado             | Resuelto                                                      |
| Abierto / Resuelto | 2026-11-11 11:16 / 2026-11-11 12:15                           |

## Resumen

El usuario quiere quitar el acceso directo de Microsoft Edge de su escritorio. Al enviarlo a la papelera, Windows le pide credenciales de administrador. El acceso directo no está en su escritorio, sino en el **escritorio público** (`C:\Users\Public\Desktop`), donde los usuarios estándar solo tienen lectura. Además, si no se hace nada más, Edge puede volver a crearlo al reinstalarse o actualizarse.

La solución combina dos cosas. Primero, una GPO con las plantillas administrativas de Edge Update, que impide que el acceso directo se cree o vuelva a aparecer. Segundo, el borrado manual en remoto del `.lnk` para que desaparezca, sin esperar a la próxima actualización.

## Entorno

| Elemento         | Detalle                                                                                         |
| ---------------- | ----------------------------------------------------------------------------------------------- |
| Dominio          | november.lab                                                                                    |
| DC               | DC1.november.lab — 10.10.10.10 — Windows Server 2025 (AD DS, DNS, DHCP, archivos)               |
| Cliente afectado | PC-02 — 10.10.10.101 — Windows 11, equipo de usuario                                            |
| Usuario          | `NOVEMBER\chachi`, con redirección de Documentos y Escritorio a `\\DC1\Redireccion$\%USERNAME%` |
| Cuentas usadas   | `NOVEMBER\adm-cesar` (admin de dominio)                                                         |
## Síntoma

- El usuario arrastra el acceso directo de Edge a la papelera y aparece el aviso "Necesitas permiso de administrador para eliminar este archivo".
- El usuario no sabe que, aunque se borre, Edge puede volver a crearlo al reinstalarse o actualizarse.

## Contexto previo

- El usuario no quiere desinstalar Edge, solo quitar el acceso directo.
- Ese equipo solo lo usa el usuario.
- En el dominio todavía no existía un almacén central de plantillas administrativas (`PolicyDefinitions` en SYSVOL).

## Diagnóstico paso a paso

1. **Dónde vive el `.lnk`.** Clic derecho sobre el acceso directo → _Propiedades → General → Ubicación_. Devuelve `C:\Users\Public\Desktop`.

![400](https://imgur.com/a0ZO42k.png)

2. **De dónde sale el escritorio que ve el usuario.** El escritorio que se muestra es la suma de dos carpetas:
    - El escritorio del usuario: en este caso, redirigido al servidor. Ahí el usuario es propietario y tiene control total.
    - El escritorio público, `C:\Users\Public\Desktop`, que se muestra a **todos los usuarios** que inician sesión en ese equipo.
    - La redirección de carpetas no mezcla las dos. Solo mueve la carpeta del usuario al servidor.
3. **Permisos.** En `C:\Users\Public\Desktop`, los usuarios estándar solo tienen lectura; modificar requiere ser administrador. Eso explica la ventana de UAC.
4. **Qué pasa si se borra.** Solo hay un archivo, así que borrarlo lo quita para todos los usuarios del equipo, no solo para el usuario. Como el equipo es solo suyo, el impacto es aceptable.
5. **Si volverá a aparecer.** El acceso directo lo crea el instalador de Edge. La directiva de Edge Update que lo controla indica que, sin configurar, se crea en cada instalación. Y existe otra directiva específica para eliminarlo al actualizar, lo que indica que las actualizaciones pueden volver a ponerlo. 

> Conclusión: borrarlo a mano no basta; hay que controlarlo por GPO.

## Causa raíz

El acceso directo de Edge se instala en el **escritorio público** (`C:\Users\Public\Desktop`), que es común a todos los usuarios del equipo y en el que un usuario estándar no puede escribir. Además, Edge puede volver a crearlo al reinstalarse o actualizarse si ninguna directiva lo impide.

## Solución

### Descargar las plantillas de directiva de Edge

1. En la página de **Microsoft Edge para empresas**, se descargaron los archivos de directiva (_policy files_). Se descargó un `.cab`.

![](https://imgur.com/KRplkNk.png)

2. Dentro del `.cab` hay un `.zip`, `MicrosoftEdgePolicyTemplates`. Se extrajeron.
3. Dentro hay dos carpetas:
    - `admx`: es el formato actual y la que se usa.
    - `adm`: es el formato antiguo (XP / Server 2003). Se ignora.
4. Contenido de `admx`:
    - En la raíz, los archivos `.admx`: `msedge.admx` (navegador), `msedgeupdate.admx` (actualizador) y `msedgewebview2.admx` (WebView2).
    - Subcarpetas de idioma (`en-US`, `es-ES`…) con los `.adml`.

> **Qué son las plantillas administrativas.** Un `.admx` describe un conjunto de directivas: qué opciones aparecen en el editor de GPO y qué clave del registro escribe cada una en el cliente. Un `.adml` contiene los textos de esas directivas en un idioma concreto. Hacen falta los dos. Por sí solas no aplican nada; son como la carta de un restaurante. Lo que eliges al editar la GPO se guarda en su `Registry.pol`, en SYSVOL.
> 
> **No todas las aplicaciones tienen plantillas**: solo las publican los fabricantes de software orientado a empresas (Edge, Chrome, Firefox, Office, Adobe Reader, Zoom…). Si una aplicación no las tiene, se configura con GPP de registro o con scripts.

### Crear el almacén central en SYSVOL

Sin almacén central, el editor de GPO usa las plantillas locales del equipo desde el que se edita (`C:\Windows\PolicyDefinitions`). Así, cada administrador ve directivas distintas según su máquina. El almacén central es una única carpeta en SYSVOL que usan todos.

1. En DC1, se copió la carpeta entera `C:\Windows\PolicyDefinitions` dentro de `C:\Windows\SYSVOL\sysvol\november.lab\Policies\`.

> Si el cliente desde el que se administra tiene una versión de Windows más reciente que el DC, es mejor copiarla desde el cliente, porque sus plantillas son más nuevas.

2. Se comprobó que existe `\\november.lab\SYSVOL\november.lab\Policies\PolicyDefinitions`.
### Añadir las plantillas de Edge al almacén central

1. Se copió `msedgeupdate.admx` a `...\Policies\PolicyDefinitions\`.
2. Se copió `msedgeupdate.adml` a `...\Policies\PolicyDefinitions\en-US\`. 

> Si los equipos de administración están en español, copiar también a `es-ES`.

![](https://imgur.com/2ni5ekA.png)

### Crear el grupo de equipos

1. En ADUC, en `LAB/Grupos`, se creó `G_EQ_Edge_SinAccesoDirecto`, con ámbito **Global** y tipo **Seguridad**.
2. En _Miembros → Agregar → Tipos de objeto_, se marcó **Equipos** y se añadió `PC-02`.

![400](https://imgur.com/UNJ6BAm.png)

### Crear la GPO

1. En la GPMC, se creó `C_Edge_SinAccesoDirecto` y se vinculó a `LAB/Equipos`.

![](https://imgur.com/4pf9Nio.png)

2. Se editó la GPO y se comprobó que el nodo aparece como _Plantillas administrativas: definiciones de directiva (archivos ADMX) recuperadas del almacén central_. 

![](https://imgur.com/HRTwACI.png)

> Si no lo pone, el editor no está leyendo `PolicyDefinitions` de SYSVOL.

2. Luego en _Configuración del equipo → Directivas → Plantillas administrativas → Microsoft Edge Update → Applications_ se configuró:

| Directiva                                    | Valor                                                          | Efecto                                                                                           |
| -------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Create desktop shortcut upon install default | Deshabilitada                                                  | No se crea el acceso directo al instalar Edge. No afecta si Edge ya está instalado.              |
| Remove Desktop Shortcuts upon update default | Habilitada → _Force delete system-level Desktop Shortcuts_ (1) | Borra el acceso directo del escritorio público cuando Edge se actualiza o el equipo se reinicia. |

- No usar la opción (2) _system-level and user-level_: borraría también los accesos directos a Edge que los usuarios se hayan creado ellos mismos en su escritorio, y eso va más allá de lo que pide el ticket.
- Comprobar que las directivas equivalentes del canal (_Applications → Microsoft Edge_) están en _No configurada_, porque si lo están mandan sobre las _default_.

![](https://imgur.com/UqYpUMX.png)

4. **Filtrado de seguridad** (pestaña _Ámbito_): se quitó _Usuarios autentificados_ y se añadió `G_EQ_Edge_SinAccesoDirecto`.
5. Pestaña _Delegación_: _Usuarios autentificados_ se conservó **Lectura**, sin "Aplicar directiva". Sin ese permiso, ningún equipo puede leer la GPO y no se aplica a nadie.

![](https://imgur.com/GPrUQvd.png)

> Se filtra por **equipo**, no por el usuario, porque son directivas de _Configuración del equipo_: las procesa el equipo al arrancar, antes de que nadie inicie sesión.
### Aplicar la directiva

1. Se reinició PC-02 para que su cuenta de equipo recoja la pertenencia a `G_EQ_Edge_SinAccesoDirecto`.
2. En PC-02, se ejecutó `gpupdate /force`.
### Borrar el acceso directo en remoto

El usuario quiere que desaparezca ya, sin esperar a la próxima actualización de Edge. Por lo tanto, en DC se ejecutó lo siguiente:

![](https://imgur.com/nnQZusL.png)

> `Public\Desktop` es el escritorio común a **todos los usuarios** del equipo. Borrar de ahí quita el acceso directo a todo el que inicie sesión en PC-02. En este caso es correcto, porque el equipo solo lo usa el usuario. Si fuera un equipo compartido, habría que confirmarlo antes.

## Verificación

1. En PC-02, `gpresult /r /scope computer`: `C_Edge_SinAccesoDirecto` aparece en las GPO aplicadas y `G_EQ_Edge_SinAccesoDirecto` en los grupos del equipo.
2. `gpresult /h informe.html` (elevado): en la sección _Microsoft Edge Update_ aparecen las dos directivas con su valor.
3. En el registro de PC-02 están los valores en `HKLM\SOFTWARE\Policies\Microsoft\EdgeUpdate`.
4. `C:\Users\Public\Desktop` ya no contiene `Microsoft Edge.lnk`, y el usuario no lo ve en su escritorio.
5. Edge sigue instalado y funciona.

## Prevención y lecciones aprendidas

- El escritorio que ve un usuario es la suma de su escritorio y de `C:\Users\Public\Desktop`. Si no puede borrar un icono, lo primero es mirar dónde vive el `.lnk` (_Propiedades → General → Ubicación_), no a qué apunta.
- `Public\Desktop` es de todos los usuarios del equipo: lo que se borra ahí desaparece para todos.
- Borrar a mano algo que un instalador vuelve a crear es una solución temporal. Hay que buscar la directiva que lo controla.
- Las plantillas administrativas son `.admx` (las directivas) más `.adml` (los textos por idioma). Hacen falta las dos. La carpeta `adm` es legacy.
- Solo publican plantillas los fabricantes de software orientado a empresas. Para el resto: GPP de registro o scripts.
- Crea el almacén central (`PolicyDefinitions` en SYSVOL) para que todos los administradores editen con las mismas plantillas. Se comprueba con el texto "recuperadas del almacén central" en el editor.
- Lee siempre la ayuda de la directiva. Aquí revela que "Create desktop shortcut…" está en positivo (para impedirlo se deshabilita) y que no afecta si Edge ya está instalado.
- Las directivas de _Configuración del equipo_ se filtran por cuentas de equipo, y la nueva pertenencia a un grupo requiere reiniciar el equipo.
- Al quitar _Usuarios autentificados_ del filtrado de seguridad, hay que dejarle **Lectura** en _Delegación_.

---

## Archivo: troubleshooting/008-credenciales-en-promocion.md

# Credenciales incorrectas al promocionar un DC adicional

| Campo              | Valor                               |
| ------------------ | ----------------------------------- |
| Ticket             | TS-008                              |
| Tipo               | Incidencia                          |
| Categoría          | Active Directory / Autenticación    |
| Urgencia / Impacto | Media / Media                       |
| Prioridad          | Media                               |
| Estado             | Resuelto                            |
| Abierto / Resuelto | 16/11/2026 22:28 / 16/11/2026 23:34 |
## Resumen

Al promocionar DC2 como controlador de dominio adicional de _november.lab_, el asistente de AD DS rechazaba las credenciales de _NOVEMBER\Administrator_ con el mensaje de usuario o contraseña incorrectos, aunque la contraseña era correcta.

**Causa raíz:** DC2 aún no estaba en el dominio. Con el formato NetBIOS (_NOVEMBER\usuario_) no podía localizar el KDC, así que no usaba Kerberos y recurría a NTLM sin avisar. Windows protege las rutas SYSVOL y NETLOGON (_Hardened UNC Paths_) exigiendo autenticación mutua, y NTLM no la ofrece. Resultado: acceso denegado, mostrado por el asistente como "credenciales incorrectas".

**Solución:** usar el formato UPN, _administrator@november.lab_.

## Entorno

|Elemento|Detalle|
|---|---|
|Hipervisor|Proxmox VE|
|Dominio|november.lab (NetBIOS: NOVEMBER)|
|DC1|10.0.0.10, AD DS + DNS + DHCP, todos los roles FSMO|
|DC2|10.0.0.11, clonado de una plantilla de Windows Server generalizada con sysprep, en grupo de trabajo, DNS apuntando a DC1|
|Operación|Add a domain controller to an existing domain|
## Síntoma

- El asistente de promoción rechaza las credenciales _NOVEMBER\Administrator_ con el aviso de que son incorrectas.
- La contraseña se comprobó escribiéndola en el Bloc de notas de ambos DC, e incluso se cambió por la misma. El fallo persistía.
- Desde DC2, el acceso a \dc1\sysvol también fallaba.
## Diagnóstico

El método fue descartar capas de abajo arriba: red, DNS, hora, identidad del equipo, credenciales, autenticación y autorización.

### Red y DNS: descartados

```
PS C:\> nslookup november.lab
Server:  dc1.november.lab
Address:  10.0.0.10

Name:    november.lab
Address:  10.0.0.10
```

DC2 resuelve el dominio a través de DC1 y tiene conectividad con él y con Internet.

### Hora: descartada

Al principio **Get-Date** mostraba 9 horas de diferencia entre DC1 y DC2:

```
DC2: Monday, November 16, 2026 1:31:50 PM
DC1: Monday, November 16, 2026 10:32:05 PM
```

Nueve horas exactas es la diferencia entre Pacific Time, la zona por defecto de una instalación en inglés, y Madrid. La zona horaria se había corregido a mano, pero esa sesión de PowerShell estaba abierta desde antes del cambio y seguía mostrando la hora vieja. Kerberos compara la hora en UTC, así que una zona horaria distinta no provoca desfase.

Medición real del desfase:

```
PS C:\> w32tm /stripchart /computer:dc1.november.lab /samples:3 /dataonly
23:01:53, +00.5176724s
23:01:55, +00.5173108s
23:01:57, +00.5171763s
```

> Medio segundo, muy por debajo del límite de 5 minutos de Kerberos.

### SID duplicado: descartado

Un clon sin sysprep tendría el mismo SID de máquina que DC1, y por tanto el mismo SID que el dominio, lo que rompe la autenticación.

```
DC1 - (Get-ADDomain).DomainSID : S-1-5-21-2406216165-4216629343-421595617
DC2 - SID local (whoami /user) : S-1-5-21-1952344775-1730565551-2401558512-500
```

Son distintos: el sysprep de la plantilla funcionó.

### Puertos: descartados

**Test-NetConnection** desde DC2 hacia DC1: los puertos 88 (Kerberos), 389 (LDAP) y 445 (SMB) responden con **TcpTestSucceeded: True**.

> _dc1_ se resolvía a una IPv6 de enlace local (fe80::). Como DC2 estaba en un grupo de trabajo, no tenía sufijo DNS; el nombre corto no lo resolvía el DNS sino **LLMNR**, y Windows prefiere IPv6. No era la causa, pero era una pista de que los nombres cortos no pasaban por el DNS.

### Credenciales: válidas

La directiva de auditoría de DC1 solo registraba los **éxitos** en _Credential Validation_ y _Kerberos Authentication Service_, así que los fallos no dejaban rastro. Se activó la auditoría de fallos:

```
auditpol /set /subcategory:"Credential Validation" /failure:enable
auditpol /set /subcategory:"Kerberos Authentication Service" /failure:enable
```

Tras un nuevo intento, DC1 registró:

```
Event 4776 - The computer attempted to validate the credentials for an account.
Logon Account:       administrator
Source Workstation:  WIN-HSNJPK1MKEI
Error Code:          0x0
```

**Error Code 0x0 = validación correcta.** La contraseña estaba bien y DC1 la aceptaba.

### Autenticación: correcta, pero con NTLM

```
PS C:\> net use \\dc1.november.lab\sysvol /user:november\Administrator
Enter the password for 'november\Administrator' to connect to 'dc1.november.lab':
System error 5 has occurred.

Access is denied.
```

No dice "contraseña incorrecta", dice **acceso denegado**. En DC1 apareció el inicio de sesión:

```
Event 4624 - An account was successfully logged on.
Logon Type:              3
Account Name:            Administrator
Account Domain:          NOVEMBER
Workstation Name:        WIN-HSNJPK1MKEI
Source Network Address:  10.0.0.11
Authentication Package:  NTLM
Package Name:            NTLM V2
```

La sesión se crea, pero **con NTLM, no con Kerberos**. Además, **klist** en DC2 mostraba 0 tickets.

### Autorización: el fallo solo afecta a SYSVOL y NETLOGON

|Recurso|Resultado|
|---|---|
|\dc1.november.lab\c$|Acceso correcto|
|\dc1.november.lab\netlogon|Acceso denegado|
|\dc1.november.lab\sysvol|Acceso denegado|

Las GPO del dominio quedaron descartadas: estaban vinculadas a la OU _Equipos_, no a _Domain Controllers_, y DC2 aún no estaba en el dominio.
## Causa raíz

- **Hardened UNC Paths.** Desde Windows 10 y Server 2016, el cliente exige por defecto **autenticación mutua e integridad** para \*\SYSVOL y \*\NETLOGON. Con NTLM el servidor no demuestra su identidad, así que el cliente rechaza la conexión aunque la sesión sea válida. Por eso C$ funcionaba y SYSVOL no.
- **¿Por qué NTLM?** El reino de Kerberos es el nombre DNS del dominio (NOVEMBER.LAB), y el KDC se localiza por DNS con el registro SRV **_kerberos._tcp.november.lab**. Un equipo unido al dominio sabe que NOVEMBER equivale a november.lab. Un equipo en grupo de trabajo no. Con NOVEMBER\Administrator, DC2 no encontraba el KDC y recurría a NTLM.
- **El asistente de AD DS** necesita acceder a SYSVOL y chocaba con lo mismo, pero lo mostraba como "credenciales incorrectas".

## Solución

Usar el formato **UPN**:

```
net use \\dc1.november.lab\sysvol /user:administrator@november.lab *
```

El acceso a SYSVOL funcionó y **klist** ya mostraba tickets de Kerberos. En el asistente se pulsó **Change...**, se usaron las credenciales _administrator@november.lab_ y la promoción terminó sin errores.

## Verificación posterior

```
PS C:\> repadmin /replsummary
Source DSA          largest delta    fails/total %%   error
 DC1                       09m:11s    0 /   5    0
 DC2                          :12s    0 /   5    0

PS C:\> w32tm /query /source
dc1.november.lab
```

Replicación de las 5 particiones sin errores, DC2 marcado como GC (IS_GC) y tomando la hora de DC1.

## Lecciones aprendidas

- **Desde un equipo que no está en el dominio, usar UPN** (_usuario@dominio.fqdn_) **o FQDN**, nunca el nombre NetBIOS.
- **"Credenciales incorrectas" no siempre significa contraseña incorrecta.** Distinguir el mensaje real: _password is invalid_ frente a _access denied_ (error 5).
- **Mirar el problema desde el servidor.** Los eventos 4776, 4624 y 4625 de DC1 dijeron más que cualquier mensaje del cliente.
- **Comprobar qué se audita antes de concluir que no hay eventos.** Por defecto, varios fallos de autenticación no se registran.
- **Una zona horaria distinta no es un desfase de hora.** Medir con **w32tm /stripchart** y no fiarse de una sesión de PowerShell abierta antes del cambio.
- **Usar siempre el FQDN en un dominio.** Un nombre corto puede resolverse por LLMNR y llevar a NTLM.

---

## Archivo: troubleshooting/009-bitlocker-unidad-cambiada.md

# Disco de datos cifrado con BitLocker bloqueado tras moverlo a otro equipo

| Campo                  | Valor                                 |
| ---------------------- | ------------------------------------- |
| **Ticket**             | TS-009                                |
| **Tipo**               | Incidencia                            |
| **Categoría**          | Hardware / Almacenamiento – BitLocker |
| **Urgencia / Impacto** | Media / Bajo (un usuario)             |
| **Prioridad**          | Media                                 |
| **Estado**             | Resuelto                              |
| **Abierto / Resuelto** | 2026-11-20 / 2026-11-20               |

## Resumen

El equipo de un usuario (PC03) queda fuera de servicio y su disco de datos D: se instala en un equipo provisional (PC04). En PC04, D: aparece bloqueado por BitLocker. Se desbloquea con la clave de recuperación guardada en AD, buscándola por su ID, y se configura el desbloqueo automático en el equipo nuevo.

## Entorno

|Elemento|Detalle|
|---|---|
|Dominio|november.lab|
|DC|DC1 (Windows Server 2025) con _BitLocker Recovery Password Viewer_ instalado|
|Equipo origen|PC03 (Windows 11, VM en Proxmox VE con vTPM 2.0)|
|Equipo destino|PC04 (Windows 11, VM en Proxmox VE con vTPM 2.0)|
|Disco afectado|D: (30 GB, volumen de datos)|
|Cuentas usadas|Administrator del dominio|
|Requisito previo|GPO de BitLocker con guardado de claves en AD DS para _Operating System Drives_ y _Fixed Data Drives_|

## Síntoma

Tras instalar en PC04 el disco D: procedente de PC03, la unidad aparece en el Explorador con un candado. Al abrirla, BitLocker pide una contraseña para desbloquearla.
## Contexto previo

- GPO vinculada a la OU de equipos, en **Computer Configuration → Policies → Administrative Templates → Windows Components → BitLocker Drive Encryption**:
    - **Operating System Drives → Choose how BitLocker-protected operating system drives can be recovered**: guardar en AD DS y no activar BitLocker hasta que la clave esté en AD DS.
    - **Fixed Data Drives → Choose how BitLocker-protected fixed drives can be recovered**: los mismos ajustes para discos de datos.
- C y D: cifrado en PC03, con protectores **TPM** y **Numerical Password** y desbloqueo automático.

![](https://imgur.com/COsC0t2.png)

- C: cifrado en PC04 por comandos y con desbloqueo automático:
    Protectores de D: en PC03: **Numerical Password** y **External Key (Required for automatic unlock)**.

![](https://imgur.com/fYhj3eV.png)

- Simulación del traslado: con las dos VM apagadas, en Proxmox **PC03 → Hardware → disco → Disk Action → Reassign Owner → PC04**.
## Diagnóstico paso a paso

1. **Comprobar el estado de la unidad en PC04:** en el Explorador, doble clic en D: → **More options → Enter recovery key**. La ventana muestra el **Key ID**.

![](https://imgur.com/kMwPoJ2.png)

2. **Buscar la clave en AD:** en ADUC, la clave aparece en el objeto de equipo **PC03**, no en PC04, porque se guarda en el equipo donde se cifró la unidad.

![](https://imgur.com/iRIoGE0.png)

> Es buena práctica buscar por ID desde el dominio que revisar equipo por equipo.
## Causa raíz

El desbloqueo automático de D depende de una **External Key** que Windows guarda en el registro de **C de PC03**, protegida por el cifrado de ese C. En PC04 esa llave no existe. El único protector de D que se puede usar en otro equipo es la **Numerical Password** (clave de recuperación de 48 dígitos).

**Esto no es un fallo**: es el comportamiento esperado de BitLocker. Un disco de datos que sale de su equipo queda protegido hasta que alguien presente una llave válida.
## Solución

1. Desbloquear D: con la clave de recuperación obtenida de AD:
    - GUI: Explorador → D: → **More options → Enter recovery key** → introducir los 48 dígitos → **Unlock**.

![](https://imgur.com/asGJ7B5.png)

2. Finalmente, activar el desbloqueo automático en PC04 

![](https://imgur.com/fYhj3eV.png)

3. Eliminar la External Key de PC03:

![](https://imgur.com/3RKAEEm.png)

## Verificación

![](https://imgur.com/YKlxOn5.png)

- _Lock Status: Unlocked_
- _Automatic Unlock: Enabled_
- _Protection Status: Protection On_
- Una **Numerical Password** y una sola **External Key**, la de PC04.

Reiniciar PC04 y comprobar que D: se abre sin pedir clave.

## Prevención y lecciones aprendidas

- **Configurar _Fixed Data Drives_ en la GPO antes de cifrar discos de datos.** Con solo _Operating System Drives_, la clave de D: no sube a AD y el disco queda irrecuperable fuera de su equipo.
- **No borrar ni recrear el objeto de equipo de origen** hasta haber recuperado los datos. Las claves de BitLocker son objetos hijos del equipo y se van con él (salvo Papelera de reciclaje de AD).
- **Activar BitLocker en C: no cifra D:.** BitLocker funciona por volumen, y cada unidad se activa por separado.
- **El auto-unlock de un disco de datos requiere el C: del equipo cifrado con BitLocker**, porque la External Key se guarda protegida en ese C:.
- **Buena práctica:** una clave de recuperación usada o expuesta debería rotarse (añadir una nueva, subirla a AD con `-adbackup` y borrar la antigua). En AD local no rota sola.

---

## Archivo: troubleshooting/010-ssh-con-rule-merging.md

# Regla local ssh de firewall habilitada que no se aplica (rule merging)

## Resumen

|Campo|Valor|
|---|---|
|Ticket|TS-010|
|Tipo|Incidencia|
|Categoría|Red > Firewall de Windows|
|Urgencia / Impacto|Baja / Bajo (un equipo)|
|Prioridad|Baja|
|Estado|Resuelto|
|Abierto / Resuelto|23/11/2026 / 23/11/2026|

Un usuario con permisos de administrador local instala el servidor OpenSSH en su equipo. El instalador crea una regla local de entrada para el TCP 22, pero no es posible conectarse desde otro equipo. Hay dos causas encadenadas: la regla se crea por defecto para el perfil Private solamente, y la GPO del dominio impide aplicar reglas locales (_rule merging_ desactivado). La solución es crear la regla en una GPO, limitada al equipo y al origen autorizados.

## Entorno

| Elemento             | Detalle                                                                                                                                                                        |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Dominio              | november.lab                                                                                                                                                                   |
| DC                   | DC1 (10.0.0.10, Windows Server 2025)                                                                                                                                           |
| Cliente afectado     | pc01 (10.0.0.105, Windows 11 para ARM, VM de Parallels)                                                                                                                        |
| Equipo de origen     | pc02 (10.0.0.106, reserva DHCP creada durante la resolución)                                                                                                                   |
| GPO de firewall base | EQ_FW_RULE_MERGING: _State_ configurado en los tres perfiles (firewall activado, entrada bloqueada y salida permitida) y _Apply local firewall rules: No_ en los tres perfiles |
| Cuentas usadas       | Administrador (elevación en pc01), usuario de dominio en pc02                                                                                                                  |
| Requisito previo     | El usuario tiene permisos de administrador local en pc01                                                                                                                       |

## Síntoma

"Soy desarrollador, tengo permisos de administrador en mi equipo. He activado el servidor SSH para conectarme desde otro equipo y no funciona."

## Contexto previo

- El usuario instala la característica OpenSSH Server en pc01 desde una consola elevada.
- El instalador crea la regla local de entrada `OpenSSH SSH Server (sshd)` (TCP 22, _Allow_), pero solo para el perfil **Private**.
- pc01 está en el perfil **Domain**.

## Diagnóstico paso a paso

1. **Primer intento de solución (técnico).** Como pc01 está en Domain, se añade el perfil Domain a la regla local. La regla queda con `Profile: Domain, Private`. Sigue sin funcionar.

![](https://imgur.com/mZfgRXt.png)

2. **Comprobar la conectividad desde pc02:**

![](https://imgur.com/BlLPs9z.png)

> Resultado: el ping falla, pero pc01 (10.0.0.105) aparece en la tabla ARP con su MAC (`00-1c-42-79-1e-f9`). El equipo está encendido y es alcanzable en capa 2, así que el tráfico se filtra en pc01. 

3. Comprobar conectividad en puerto 22

![](https://imgur.com/M7XShoO.png)


> `Test-NetConnection` devuelve `TcpTestSucceeded: False`. (El ping falla porque la regla ICMP de la GPO solo admite el origen 10.0.0.10.)

4. **Descartar que el servicio no esté escuchando.** En pc01:

![](https://imgur.com/QyB8BOX.png)

> Resultado: `sshd` en estado _Running_ y escuchando en el 22 en IPv4 (`0.0.0.0`) y en IPv6 (`::`). El servicio funciona.
  
5. **Comparar la regla en el almacén local y en la directiva efectiva:**

![](https://imgur.com/fc2lNOp.png)



| Campo                 | PersistentStore | ActiveStore                       |
| --------------------- | --------------- | --------------------------------- |
| Enabled               | True            | True                              |
| Profile               | Domain, Private | Domain, Private                   |
| PrimaryStatus         | OK              | **Inactive**                      |
| EnforcementStatus     | NotApplicable   | **LocalFirewallRulesNotAllowed**  |
| PolicyStoreSourceType | Local           | Local                             |

> La regla existe, está habilitada, tiene el perfil correcto y la acción correcta, pero no se aplica.

6. **Comprobar si los perfiles admiten reglas locales:**

![](https://imgur.com/iMVx3xS.png)


> Resultado: `AllowLocalFirewallRules: False` en Domain, Private y Public. La GPO tiene el _rule merging_ desactivado en los tres perfiles.
## Causa raíz

Dos causas encadenadas:

1. **La regla del instalador se crea solo para el perfil Private.** pc01 está en Domain, así que la regla nunca habría coincidido con el perfil activo, ni siquiera con el _rule merging_ activado.
2. **La GPO desactiva el _rule merging_** (_Apply local firewall rules: No_). Las reglas locales siguen guardadas en el equipo (PersistentStore), pero no se aplican. Por eso, al corregir el perfil de la regla local, la conexión sigue fallando.

> Sin ninguna regla de permiso aplicada, el tráfico entrante al TCP 22 cae en la acción por defecto del perfil: bloquear.

## Solución

Crear una GPO limitada al equipo de destino y al origen autorizado.

1. **Reserva DHCP para el equipo de origen** (pc02, 10.0.0.106), para que la IP usada en la regla no cambie.

![](https://imgur.com/np9zEt6.png)

2. **Grupo de equipos** `G_EQ_SSH_ENTRANTE` en la OU de grupos, con pc01 como miembro.

![](https://imgur.com/O027epc.png)


3. **Nueva GPO** `EQ_PUERTO_22_PC01`, vinculada a la OU de equipos:
    - _Security Filtering:_ `G_EQ_SSH_ENTRANTE` (se quita _Authenticated Users_).
    - _Delegation:_ _Authenticated Users_ con permiso de lectura.

![](https://imgur.com/gtnDEg4.png)

4. **Regla de entrada en la GPO** (_Computer Configuration › Policies › Windows Settings › Security Settings › Windows Defender Firewall with Advanced Security › Inbound Rules_):
    - _Rule Type:_ Port, TCP 22.
    - _Action:_ Allow the connection.
    - _Profile:_ Domain.
    - _Scope › Remote IP address:_ 10.0.0.106.
    - _Name:_ `SSH entrante de pc02 hacia pc01`.

![](https://imgur.com/40FjQx8.png)


![](https://imgur.com/7VehTuF.png)

5. **Actualizar la directiva y la pertenencia al grupo en pc01:** `gpupdate /force` y reinicio del equipo. El reinicio renueva el ticket Kerberos de la cuenta del equipo, que pasa a incluir el nuevo grupo. Sin reiniciar, se consigue lo mismo con `klist purge -li 0x3e7` antes del `gpupdate /force`.

## Verificación

- En pc01, la regla de la GPO aparece en la directiva efectiva y se aplica:

![](https://imgur.com/OmCk9lD.png)

- Desde pc02:

![](https://imgur.com/6OQy954.png)

> `TcpTestSucceeded: True`, con origen 10.0.0.106.

- Inicio de sesión por SSH desde pc02 a pc01 correcto.

![](https://imgur.com/S4ETRUw.png)
## Prevención y lecciones aprendidas

- **`Enabled: True` no significa que la regla funcione.** Lo que importa es `PrimaryStatus` y `EnforcementStatus` en el ActiveStore. `EnforcementStatus` indica la causa exacta (`LocalFirewallRulesNotAllowed`, `ProfileInactive`).
- **PersistentStore y ActiveStore no son lo mismo.** El primero contiene solo las reglas locales guardadas en el equipo. El segundo es la directiva efectiva: GPO, reglas locales y temporales.
- **El _rule merging_ controla las reglas, no la configuración del perfil.** Sin el _State_ configurado en la GPO, un administrador local podría poner la entrada en _Allow_ o apagar el firewall. Hay que fijar las dos cosas en los tres perfiles.
- **Configurar el _rule merging_ en los tres perfiles.** Si se deja solo en Domain, una regla local volvería a funcionar en cuanto el equipo cayera en Private o Public.
- **Al desactivar el _rule merging_ también se ignoran las reglas predefinidas de Windows** (_Core Networking_ y otras). Las necesarias deben recrearse en la GPO.
- **Los instaladores pueden crear reglas limitadas a ciertos perfiles.** Hay que revisar siempre el perfil de la regla frente al perfil activo del equipo (`Get-NetConnectionProfile`).
- **Antes de culpar al firewall, comprobar que el servicio escucha.** Usar `Get-Service` y `Get-NetTCPConnection -State Listen`.
- **ARP para saber si un equipo está vivo cuando no responde al ping.** Si aparece en `arp -a` con su MAC, está en la red y el filtrado es local.
- **Una regla con origen por IP necesita una IP fija** para ese origen (reserva DHCP).

---

## Archivo: troubleshooting/011-dongle-usb-agota-dhcp.md

# Pool DHCP agotado por BAD_ADDRESS: adaptador USB-C a Ethernet que responde a ARP de IPs ajenas

| Campo              | Valor                                                            |
| ------------------ | ---------------------------------------------------------------- |
| Ticket             | TS-011                                                           |
| Tipo               | Incidencia                                                       |
| Categoría          | Red / DHCP                                                       |
| Urgencia / Impacto | Alta / Alto (todos los clientes sin reserva se quedan sin red)   |
| Prioridad          | Alta                                                             |
| Estado             | Resuelto (solución definitiva pendiente: sustituir el adaptador) |
| Abierto / Resuelto | 24/11/2026 ~11:30 / 24/11/2026 13:24                             |

## Resumen

Los clientes del dominio no obtienen dirección IP y caen en APIPA (169.254.x.x). El ámbito DHCP se llena de entradas **BAD_ADDRESS** ("This address is already in use"). La causa es el adaptador USB-C a Ethernet de una Surface recién unida al dominio: responde a peticiones ARP de direcciones que no son suyas, así que cada cliente rechaza la IP recibida (DHCPDECLINE) y el servidor la marca como BAD_ADDRESS. Se desconecta el adaptador y se amplía el rango del ámbito para recuperar el servicio. Queda sin explicar un efecto secundario en el servidor DHCP (ver Causa raíz).

## Entorno

|Elemento|Detalle|
|---|---|
|Dominio|november.lab|
|DC1|Windows Server 2025. AD DS, DNS y DHCP. 10.0.0.10|
|Ámbito DHCP|LAB, 10.0.0.100–10.0.0.200 (ampliado a .250 durante la resolución), concesión de 8 días|
|Reserva|PC-02 → 10.0.0.106|
|Router|OpenWrt, 10.0.0.1|
|PC-01, PC-02|Windows 11, VMs en Parallels (Mac mini)|
|PC-03, PC-04|Windows 11, VMs en Proxmox (ThinkPad T480)|
|Surface|Surface Go 2 física, unida al dominio esa mañana. Adaptador USB-C a Ethernet "SZNX LAN 100M" (Naxiang, VID 35B5 / PID 3500), MAC ec-9a-0c-15-79-58|

## Síntoma

- PC-03 cambia de IP a cada arranque y no es accesible por RDP. Cae en APIPA, obtiene otra IP y vuelve a caer, una y otra vez.
- En la consola DHCP aparecen decenas de entradas BAD_ADDRESS consecutivas (desde la .102), una cada 13–14 segundos.
- PC-04, PC-01 y la Surface acaban también en APIPA. `ipconfig /renew` termina por timeout.
- Eventos en DC1 (registro System, origen DHCP-Server): **1342** (el rango del ámbito LAB se ha quedado sin direcciones) y **1063** (no hay direcciones disponibles para el ámbito LAB).

## Contexto previo

- Esa mañana se unió al dominio la Surface, conectada al router OpenWrt con un adaptador USB-C a Ethernet. Durante un rato funcionó con normalidad (concesión .108).

![](https://imgur.com/1QHUM3R.png)

- Se crearon dos GPO de equipo (`EQ_Admins_Locales` y `EQ_Seguridad_Base`). No afectan al servidor DHCP.

## Diagnóstico paso a paso

1. **Reiniciar PC-03.** No aporta nada: pide otra IP y quema una más del pool. Lo correcto habría sido recoger antes la evidencia (`ipconfig /all`, eventos, consola DHCP).
2. **Encender PC-04 (Proxmox).** También cae en APIPA, así que el problema no es solo de PC-03.
3. **Encender PC-01 y PC-02 (Parallels).** PC-01 cae en APIPA, así que el problema no depende del hipervisor.
4. **`ipconfig /release` y `/renew` en la Surface.** En la consola DHCP aparece la .151 como BAD_ADDRESS. Esto demuestra que **las peticiones sí llegan al servidor**: el DC no es inalcanzable.
5. **Mecanismo de BAD_ADDRESS.** Tras recibir el DHCPACK, el cliente envía un **ARP Probe** (origen 0.0.0.0) preguntando por la IP recibida. Si alguien responde, el cliente envía un **DHCPDECLINE** y el servidor marca la dirección como BAD_ADDRESS (estado _Declined_). La detección la hace el cliente, no el servidor. La comprobación con ping del servidor (_Conflict detection attempts_) viene desactivada por defecto.

![](https://imgur.com/Hp9zExD.png)



6. **Tabla ARP de DC1 (`arp -a`).** Casi todas las direcciones BAD_ADDRESS están asociadas a la MAC `ec-9a-0c-15-79-58`, y algunas a `bc-24-11-47-85-e2`.
    - `bc-24-11-…` es el prefijo de las VMs de Proxmox. Es la MAC de PC-03: **víctima**, no culpable (son sus propios intentos con cada IP recibida).
    - `ec-9a-0c-15-79-58` coincide con la concesión de la Surface (.108, columna _Unique ID_). OUI de Shenzhen Naxiang Technology. Es la **culpable**.
    - En las entradas BAD_ADDRESS, el _Unique ID_ no es una MAC, sino la IP en hexadecimal invertida (`8000000a` → 10.0.0.128).


![](https://imgur.com/xLcvQgX.png)

![](https://imgur.com/MM24Jld.png)

7. **Desconectar el adaptador de la Surface.** No aparecen BAD_ADDRESS nuevas.
8. **Limpieza del pool.** Las BAD_ADDRESS no se borran: ni desde la consola (Delete), ni con `Remove-DhcpServerv4Lease -ScopeId 10.0.0.0 -BadLeases`, ni por IP. No da ningún error y la hora de concesión no cambia, así que no se están recreando. **Reconcile** indica que la base de datos es coherente.
9. **Los clientes siguen sin IP (timeout).** PC-02, con reserva, completa el DORA (`/release` + `/renew`), lo que descarta el servicio DHCP parado y el camino de red. El fallo afecta solo a los clientes que tienen que sacar su IP del pool.
10. **Contradicción en el servidor.** `Get-DhcpServerv4ScopeStatistics` indica 48 direcciones libres, pero a cada petición se registran nuevos 1342 y 1063. Sin directivas (Policies), filtros (Allow/Deny) ni failover configurados.

![](https://imgur.com/ow7n9PC.png)

![](https://imgur.com/ZCveiB8.png)

![](https://imgur.com/sD5kKNX.png)

11. **Ampliar el rango del ámbito a .250.** PC-01 obtiene la .201 al instante. Esto confirma que el servidor trataba la .152–.200 como no disponible.

## Causa raíz

- **Confirmada:** el adaptador USB-C a Ethernet de la Surface (Naxiang "SZNX LAN 100M", chip propio, sin web oficial con drivers) responde a ARP de direcciones IP ajenas. Cada cliente rechaza la IP ofrecida con un DHCPDECLINE y el servidor va marcando el pool entero como BAD_ADDRESS.
- **Sin confirmar:** por qué el adaptador responde. La hipótesis es un fallo del firmware o del driver en las funciones de descarga del adaptador (respuesta a ARP en reposo). No se comprobó en qué estado de la Surface ocurre.
- **Efecto secundario sin explicar:** el servidor DHCP no repartía la .152–.200 aunque sus estadísticas las daban por libres, y no permitía borrar las BAD_ADDRESS.

## Solución

1. Desconectar el adaptador USB-C a Ethernet de la Surface (solución temporal).
2. Ampliar el rango del ámbito LAB de .200 a .250 (antes se comprobó que no hay IPs fijas en .201–.250).
3. **Pendiente:** sustituir el adaptador por uno con chip conocido (ASIX o Realtek, compatible con los drivers integrados de Windows) antes de volver a conectar la Surface por cable.

## Verificación

- PC-01 obtiene 10.0.0.201 por DHCP y aparece en _Address Leases_ como `pc01.november.lab`.
- No aparecen BAD_ADDRESS nuevas tras los `ipconfig /renew`.
- Pendiente: confirmar PC-03 y PC-04, y comprobar el 02/12/2026 si caducan las BAD_ADDRESS (.102–.151) y si el servidor vuelve a repartir la .152–.200.

## Prevención y lecciones aprendidas

- El cliente DHCP comprueba con ARP la IP recibida antes de usarla, y si alguien responde, la rechaza (DHCPDECLINE). Una cascada de BAD_ADDRESS indica que **algo responde a ARP por esas IPs**, no que el servidor falle.
- La consola DHCP solo muestra lo que ese servidor ha repartido: que una IP no aparezca en _Leases_ no significa que nadie la use.
- `arp -a` en un equipo del mismo segmento (DC1) identifica rápido la MAC que responde. Se cruza con la columna _Unique ID_ de las concesiones.
- Recoger la evidencia antes de reiniciar. Aislar cambiando una sola variable cada vez (otro cliente, otro hipervisor, cliente con reserva frente a cliente sin reserva).
- No descartar un evento porque contradiga otro dato: el 1342 / 1063 era correcto aunque las estadísticas dijeran otra cosa.
- Antes de conectar hardware nuevo a la red, revisar el adaptador (VID/PID en _Device Manager > Details > Hardware Ids_). Usar adaptadores con chip conocido.

---

## Archivo: troubleshooting/012-equipo-perfil-public-no-dc.md

# Equipo sin red al arrancar con el DC apagado

## Resumen

| Campo              | Valor                            |
| ------------------ | -------------------------------- |
| Ticket             | TS-012                           |
| Tipo               | Incidencia                       |
| Categoría          | Red > DHCP / Firewall de Windows |
| Urgencia / Impacto | Alta / Bajo (un equipo)          |
| Prioridad          | Media                            |
| Estado             | Resuelto                         |
| Abierto / Resuelto | 21/11/2026 / 21/11/2026          |

El usuario enciende su equipo mientras DC1, el único DC disponible, está apagado. Como DC1 también es el servidor DHCP, el equipo arranca con una dirección APIPA y se queda sin red. Al restablecer la conectividad, el equipo queda en el perfil de firewall Public y no vuelve a Domain aunque DC1 esté de nuevo en línea, hasta que se fuerza una nueva detección de la red.

## Entorno

| Elemento                 | Detalle                                                                                                                                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dominio                  | november.lab                                                                                                                                                                                      |
| DC                       | DC1 (10.0.0.10, Windows Server 2025): AD DS, DNS y DHCP, con DHCP failover configurado con DC2. DC2 (10.0.0.11) apagado durante toda la incidencia                                                |
| Cliente afectado         | pc01 (Windows 11, VM de Parallels con adaptador VirtIO)                                                                                                                                           |
| Equipo de administración | DC1                                                                                                                                                                                               |
| Puerta de enlace         | OpenWrt (10.0.0.1, opción 003 del ámbito)                                                                                                                                                         |
| DNS del cliente          | 10.0.0.10 y 10.0.0.11                                                                                                                                                                             |
| GPO implicada            | EQ_ADMINISTRACION_REMOTA: reglas ICMPv4-In, Remote Desktop, Windows Remote Management (HTTP-In) y File and Printer Sharing (SMB-In), solo para el perfil Domain y con origen limitado a 10.0.0.10 |
| Cuentas usadas           | Administrador del dominio (elevación en pc01)                                                                                                                                                     |
| Requisito previo         | El usuario de dominio ha iniciado sesión antes en pc01, por lo que tiene credenciales en caché                                                                                                    |

## Síntoma

> "He encendido el ordenador y no tengo Internet."

El usuario inicia sesión con credenciales en caché, pero el equipo no tiene red.

## Contexto previo

- DC1 amaneció apagado. La causa no se ha determinado; una posibilidad es un reinicio por actualizaciones. DC2 también estaba apagado.
- Antes de la incidencia, pc01 tenía una concesión DHCP vigente (10.0.0.100), el perfil `DomainAuthenticated` y la administración remota desde DC1 funcionando (ping, RDP, `Enter-PSSession` y `\\pc01\c$`).

## Diagnóstico paso a paso

1. **Comprobar la configuración IP del cliente:**

![](https://imgur.com/oN4YaDg.png)

> Resultado: dirección APIPA (169.254.x.x). El equipo no ha obtenido una dirección del servidor DHCP.

2. **Revisar el registro del cliente DHCP.** En _Event Viewer › Applications and Services Logs › Microsoft › Windows › Dhcp-Client › Admin_ aparece el evento **1001** con el error **0x79** (_timeout_): el equipo no ha recibido respuesta del servidor DHCP. No hay ningún evento de validación con la puerta de enlace.

![](https://imgur.com/iIQpYvA.png)

3. **Comprobar si se mantiene la concesión al reiniciar el adaptador** (sin reiniciar el equipo). Se deshabilita y se vuelve a habilitar el adaptador de red: el equipo sigue en APIPA.
4. **Aislar el problema con una IP estática temporal** (10.0.0.100/24, puerta de enlace 10.0.0.1, DNS 10.0.0.10) y comprobar la puerta de enlace:

> Resultado: el OpenWrt responde. La red física y la puerta de enlace funcionan, así que el problema está en el servicio DHCP (DC1).

5. **Comprobar el perfil de red con la IP estática:**

![](https://imgur.com/9CAql0m.png)

> Resultado: `NetworkCategory: Public`, `DomainAuthenticationKind: None` y nombre de red `Network` en lugar de `november.lab`. Con este perfil, las reglas de administración remota de la GPO (solo Domain) no se aplican.

6. **Encender DC1** sin tocar pc01 y volver a comprobar el perfil al cabo de unos minutos. El equipo sigue en Public.

![](https://imgur.com/x5o5mot.png)

7. **Descartar un problema de conectividad con el DC:**
 
![](https://imgur.com/7UYqG1x.png)

> Resultado: localiza `\\dc1.november.lab` (10.0.0.10) con los flags `LDAP`, `KDC` y `DNS_DC`. El DNS, la localización del DC y la conectividad funcionan, pero el perfil sigue siendo Public. NLA (Network Location Awareness) no ha vuelto a evaluar la red.

8. **Forzar una nueva detección de red** desconectando y volviendo a conectar el adaptador de red de la VM en Parallels (equivale a desconectar el cable) y comprobar el perfil:

![](https://imgur.com/ZUoTJZ9.png)

> Resultado: `NetworkCategory: DomainAuthenticated`, `DomainAuthenticationKind: Ldap` y nombre de red `november.lab`.

![](https://imgur.com/x5o5mot.png)

## Causa raíz

Hay dos causas encadenadas:

1. **Sin DHCP, el equipo se queda sin IP.** DC1 concentra DHCP, DNS y AD, y DC2 (el socio de failover) también estaba apagado. Al arrancar, el cliente no recibe respuesta DHCP y pasa a APIPA, aunque su concesión seguía vigente y la puerta de enlace respondía.

> Según [documentación consulatada](https://learn.microsoft.com/en-us/windows-server/troubleshoot/how-to-use-automatic-tcpip-addressing-without-a-dh), el comportamiento clásico documentado por Microsoft es conservar la IP si responde la puerta de enlace. Este comportameiento no se cumplió en este entorno.

2. **NLA no vuelve a evaluar la red cuando el DC regresa.** NLA determina el perfil cuando detecta un cambio en la red, y para asignar el perfil Domain necesita autenticarse contra un DC. Sin DC disponible, la red quedó como Public. Cuando DC1 volvió, para el cliente no había cambiado nada en la red, así que NLA no repitió la detección y el equipo siguió en Public, con las reglas de la GPO sin aplicarse.

## Solución

1. Encender DC1 y comprobar que los servicios DHCP y DNS están en ejecución.
2. Forzar una nueva detección de red en el cliente. De menor a mayor impacto:
    - **Sin permisos de administrador** (instrucciones al usuario por teléfono): desconectar el cable de red y volver a conectarlo (en un portátil, desactivar y activar el Wi-Fi) y, si no se recupera, reiniciar el equipo.
    - **Con permisos de administrador** (por ejemplo, tras entrar con Asistencia rápida, que funciona en Public porque la conexión sale desde el equipo del usuario): `Restart-Service NlaSvc -Force` o deshabilitar y habilitar el adaptador.
3. Devolver el adaptador a DHCP para retirar la IP estática temporal.

> En el lab solo se comprobó la desconexión y reconexión del adaptador. El reinicio del servicio NLA no se probó.

## Verificación

- `Get-NetConnectionProfile` devuelve `DomainAuthenticated`, `Ldap` y `november.lab`.
- Con el adaptador de nuevo en DHCP, el equipo obtiene una concesión de DC1 (10.0.0.104).

![](https://imgur.com/sz8sLAL.png)

## Prevención y lecciones aprendidas

- **No apagar nunca todos los DC a la vez.** El parcheo de los DC se hace de forma escalonada (anillos de parches).
- **Concentrar DHCP, DNS y AD en un único servidor es un punto único de fallo.** El DHCP failover solo protege si el servidor socio está encendido.
- **Una concesión vigente no garantiza conservar la IP en el arranque.** En Windows 11 (en este caso, con un adaptador VirtIO de Parallels) el equipo pasó a APIPA con la concesión vigente y la puerta de enlace respondiendo. No se descarta que el adaptador influya.
- **Si el perfil es Public pero `nltest` encuentra el DC, el problema es la detección de NLA, no la conectividad.**
- **No poner un DNS público como secundario en los clientes.** Mantendría la navegación cuando caen los DC, pero rompería la localización del DC a diario. La salida a Internet se resuelve con reenviadores en los DC.
- **No administrar clientes con una cuenta Domain Admin.** Al elevar en pc01 con la cuenta de administrador del dominio, sus credenciales quedaron en la caché del equipo. Por eso la elevación funcionó con los DC apagados. En los clientes se usa una cuenta de administración de equipos sin privilegios de dominio o la cuenta local gestionada por Windows LAPS.

---

## Archivo: troubleshooting/013 - rdp-inaccesible.md

# Escritorio Remoto (RDP) inaccesible por múltiples bloqueos de configuración

| Campo     | Valor                                |
| --------- | ------------------------------------ |
| Ticket    | TS-013                               |
| Tipo      | Incidente (simulado en lab)          |
| Categoría | Red / Firewall / Servicios / Windows |
| Prioridad | Media                                |
| Estado    | Resuelto                             |
| Fecha     | 2026-11-28                           |

## Resumen

Al intentar conectar por Escritorio Remoto (RDP) desde macOS (`192.168.1.100`) con Windows App hacia un equipo Windows 10 Enterprise LTSC (`192.168.1.141`), la conexión falla por *timeout* en el puerto 3389. La conectividad de red básica y el acceso remoto administrativo por SSH (puerto 22) funcionan con normalidad. El bloqueo responde a tres capas deshabilitadas de forma independiente en el destino: las reglas de entrada del Firewall de Windows, los servicios del sistema detenidos y el interruptor lógico `fDenyTSConnections` bloqueado en el Registro de Windows. Se resuelve habilitando las reglas TCP/UDP en el perfil Privado, levantando los servicios asociados y estableciendo `fDenyTSConnections` a `0`.

## Entorno

| Elemento      | Detalle                                                    |
| ------------- | ---------------------------------------------------------- |
| Red           | Subred local `192.168.1.0/24` (Perfil de red: Privado)     |
| Equipo remoto | Host Windows (`192.168.1.141`) — Windows Enterprise LTSC   |
| Cliente       | Mac mini (`192.168.1.100`) — macOS con cliente Windows App |
| Acceso aux.   | OpenSSH Server activo en puerto `22/TCP` (sesión elevada)  |

## Síntoma

| Prueba                                      | Resultado                                                                                   |
| ------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Conexión desde Windows App (macOS)          | Falla al iniciar sesión: error de tiempo de espera agotado al conectar con `192.168.1.141`  |
| `nc -vz 192.168.1.141 3389` (desde macOS)   | Falla: _`nc: connectx to 192.168.1.141 port 3389 (tcp) failed: Operation timed out`_        |
| `nc -vz 192.168.1.141 22` (desde macOS)     | Funciona: _`Connection to 192.168.1.141 port 22 [tcp/ssh] succeeded!`_                      |

## Contexto previo

El equipo remoto con Windows Enterprise LTSC dispone de soporte nativo para servidor RDP, pero viene con la característica de Escritorio Remoto completamente desactivada por defecto (servicios detenidos, firewall cerrado y clave del registro en estado de denegación). 

Antes de diagnosticar por consola, se intentan habilitar manualmente las reglas en el Firewall de Windows (`TCP-In` y `UDP-In` en perfil Privado) y arrancar los servicios desde `services.msc`, pero el cliente sigue sin poder conectar.

## Diagnóstico paso a paso

1. **Comprobación de conectividad en capa 4 y estado de escucha del puerto:**
   Desde el cliente macOS se lanza un escaneo de puertos con `netcat` para descartar un corte total de red y confirmar que el host responde en otros servicios:

![](https://imgur.com/z4HW5WN.png)

> El puerto `22` responde al instante, lo que confirma conectividad IP correcta y descarta problemas de enrutamiento o aislamiento en el switch/router.

2. **Verificación del perfil de red y sockets activos en el host Windows (vía SSH):** Al haber habilitado las reglas del firewall únicamente para el perfil **Privado**, se comprueba si Windows tiene catalogada la interfaz de red como Pública y si algún proceso está realmente escuchando en el `3389`

![](https://imgur.com/YMtb5Jv.png)

> `netstat` no devuelve ninguna línea en estado `LISTENING`. Aunque el firewall dejara pasar el tráfico, no hay ningún proceso atendiendo peticiones en el puerto `3389`.

3. **Inspección de los servicios de Escritorio Remoto:** Se verifica el estado de los servicios implicados en la pila RDP (`TermService`, `UmRdpService` y `SessionEnv`)

![](https://imgur.com/09rmasi.png)

> Inicialmente estaban detenidos. Tras iniciarlos manualmente, pasan a estado `Running`, pero `netstat -ano | findstr :3389` sigue sin mostrar el puerto en escucha.

4. **Comprobación del bloqueo lógico en el Registro de Windows:** Se consulta la clave que controla si el servicio `TermService` debe abrir o no el socket de red

![](https://imgur.com/ludZGQC.png)

> El valor `fDenyTSConnections` está en `1` (conexiones denegadas). Por diseño, `TermService` puede estar en ejecución (`Running`), pero no abrirá el puerto `3389` mientras esta clave valga `1`.

## Causa raíz

El acceso por Escritorio Remoto estaba bloqueado en tres niveles distintos que deben estar operativos de forma simultánea:

1. **Registro de Windows:** La propiedad `fDenyTSConnections` estaba establecida en `1`, impidiendo que el servicio de Escritorio Remoto abriera el socket en el puerto `3389`.
    
2. **Servicios del sistema:** Los servicios `TermService` (Servicios de Escritorio remoto) y `UmRdpService` (Redirector de puertos en modo usuario) estaban detenidos.
    
3. **Firewall de Windows:** Las reglas de entrada para el puerto `3389` (`Escritorio remoto - Modo de usuario (TCP-In)` y `(UDP-In)`) estaban deshabilitadas para el perfil de red Privado.

## Solución

Se aplican los cambios en las tres capas desde una consola elevada (PowerShell como Administrador vía SSH):

1. Habilitar RDP en el Registro y reiniciar el servicio para abrir el puerto

![](https://imgur.com/6vnfqgk.png)

2. Asegurar el inicio automático de los servicios dependientes:

![](https://imgur.com/5kZJiGU.png)

3. Habilitar las reglas de entrada TCP y UDP en el Firewall (perfil Privado):

![](https://imgur.com/bco523S.png)

> En la consola gráfica: habilitar únicamente `TCP-In` y `UDP-In` en el perfil Privado; descartar `TCP-WS-In`, `WSS-In` y `Shadow`

## Verificación

1. **Comprobación del puerto en escucha en Windows:** Al ejecutar `netstat -ano | findstr :3389`, el sistema ya muestra el proceso escuchando tanto en TCP como en UDP

![](https://imgur.com/34a1ivk.png)

2. Comprobación de conectividad desde macOS:

![](https://imgur.com/hvwjDg1.png)

3. **Validación de transporte UDP en Windows App:** Al iniciar sesión gráfica desde Windows App en macOS y pulsar sobre el icono de calidad de conexión en la barra superior, se confirma que el transporte rápido está activo (**UDP habilitado**).

![](https://imgur.com/fdTcGqD.png)

## Prevención y lecciones aprendidas

- **Activar RDP desde la interfaz gráfica (`sysdm.cpl`) ahorra pasos:** al marcar la casilla en la GUI, Windows modifica automáticamente `fDenyTSConnections = 0`, arranca los servicios y abre el grupo de reglas en el firewall. Si se configura por script o consola, hay que tocar las tres cosas.
- **Un servicio en estado `Running` no garantiza que haya un puerto abierto:** `TermService` lee el registro antes de enlazar el socket; comprobar siempre con `netstat -ano | findstr :3389` o `Get-NetTCPConnection -LocalPort 3389`.
- **El firewall no abre puertos, solo filtra tráfico:** crear o activar reglas en el firewall es inútil si no hay un proceso en estado `LISTENING` detrás.
- **Revisar siempre el perfil de red (`Get-NetConnectionProfile`):** si Windows detecta la red como `Public` en lugar de `Private`, bloqueará el puerto `3389` aunque las reglas del perfil privado estén activas.
- **Ediciones de Windows:** Windows Home no incluye servidor RDP de forma nativa; es necesario contar con ediciones Pro, Enterprise (incluyendo LTSC), Education o Server.