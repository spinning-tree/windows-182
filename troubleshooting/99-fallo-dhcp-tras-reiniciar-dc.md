## DHCP Server no autorizado tras reiniciar el DC: consola en rojo y clientes en APIPA

| Campo              | Valor                                                       |
| ------------------ | ----------------------------------------------------------- |
| Ticket             | TS-013                                                      |
| Tipo               | Incidencia                                                  |
| Categoría          | Red > DHCP                                                  |
| Urgencia / Impacto | Alta / Medio (un cliente en el lab; en producción, todos)   |
| Prioridad          | Alta                                                        |
| Estado             | Resuelto                                                    |
| Abierto / Resuelto | 17/12/2026 / 17/12/2026                                     |

### Resumen

Tras reiniciar DC1, pc01 no obtiene IP y cae en APIPA (169.254.x.x). En DC1 el servicio DHCP Server figura como `Running` y el servidor aparece autorizado en AD, pero en la DHCP console el nodo IPv4 sale en rojo. El log System muestra los eventos **1059** y **1046**: el servicio DHCP no encontró AD al arrancar, se marcó como no autorizado y dejó de servir clientes. `Restart-Service DHCPServer` lo recupera (evento **1044**). Como prevención se retrasa el arranque del servicio con `delayed-auto`.

### Entorno

| Elemento       | Detalle                                                                           |
| -------------- | --------------------------------------------------------------------------------- |
| Dominio        | december.lab                                                                      |
| DC1            | Windows Server 2025. AD DS, DNS y DHCP. 10.0.0.10                                 |
| Ámbito DHCP    | 10.0.0.0/24, concesión de 8 días (691200 s), router 10.0.0.1 (opción 003)         |
| pc01           | Windows 11 Pro, unido al dominio. Usuario afectado: chachi                        |
| glpi-server    | Debian, 10.0.0.50, IP estática.                       |
| Cuentas usadas | `DECEMBER\Administrator` en DC1                                                   |

### Síntoma

- pc01 sin red tras el reinicio de DC1. `ipconfig` muestra una dirección APIPA y `ipconfig /renew` falla.
- En la DHCP console de DC1, el nodo IPv4 del servidor aparece con la flecha roja.

### Contexto previo

- El ámbito 10.0.0.0/24 estaba configurado y activado desde el 14/12/2026.
- DC1 se reinició sin haber comprobado el estado del servicio DHCP después.
- El usuario avisa por teléfono: pc01 no puede abrir el ticket por sí mismo, porque en APIPA no llega a glpi-server (otra subred). El ticket lo abre el técnico con Request source en Phone.

### Diagnóstico paso a paso

1. **Comprobar la configuración IP de pc01** (`ipconfig`) y **forzar una nueva petición** con `ipconfig /renew`. Falla: pc01 no contacta con ningún servidor DHCP.

![](https://imgur.com/Z31HxDB.png)

> Resultado: `169.254.240.227`, máscara `255.255.0.0`, sin Default Gateway ni DNS suffix. pc01 no ha recibido ninguna oferta de DHCP.

2. **Comprobar que el DNS de DC1 responde** desde glpi-server, que tiene IP estática: `resolvectl query dc1.december.lab`.

![](https://imgur.com/TiCPt7u.png)

> Resultado: `dc1.december.lab: 10.0.0.10`. DC1 está encendido y su DNS contesta, así que el fallo no es que el DC esté caído.

3. **Mirar la DHCP console en DC1.** El nodo IPv4 está en rojo.

![](https://imgur.com/lDVhoQL.png)


4. **Estado del servicio y autorización en AD** (`Get-Service DHCPServer; Get-DhcpServerInDC`):

![](https://imgur.com/bCRgJ3K.png)

> Resultado: el servicio está `Running` y dc1.december.lab (10.0.0.10) figura como servidor autorizado. Aun así, la consola lo da por no autorizado.

5. **Log `Microsoft-Windows-DHCP-Server/Operational`.** No sirve para este caso: solo contiene cambios de configuración del ámbito del 14/12/2026 (eventos 70, 73, 75 y 76). El log `Admin` no existe en este servidor.

![](https://imgur.com/xR5fGxM.png)

6. **Log System filtrado por el proveedor DHCP:**

`Get-WinEvent -FilterHashtable @{LogName="System"; ProviderName="Microsoft-Windows-DHCP-Server"} -MaxEvents 10 | FT TimeCreated, Id, Message -Wrap`

![](https://imgur.com/my6u5Be.png)

> Resultado: tras el último arranque aparecen el **1059** (_The DHCP service failed to see a directory server for authorization_) y el **1046** (_not authorized to start. It has stopped servicing clients_).

7. **Reparar:** `Restart-Service DHCPServer`. Se vuelve a leer el log System.

![](https://imgur.com/Gid6gEt.png)

> Resultado: evento **1044** (_authorized to start. It is servicing clients now_). El 1056 (sin credenciales para Dynamic DNS en un DC) y el 10020 (IPv6 dinámica) son avisos ajenos a este fallo.

8. **Refrescar la DHCP console** con F5: IPv4 pasa a verde.

![](https://imgur.com/w5kepp0.png)

9. **Renovar en pc01** (`ipconfig /renew` y `ipconfig`):

![](https://imgur.com/ENmqf3x.png)

> Resultado: `10.0.0.100/24`, Default Gateway `10.0.0.1` y DNS suffix `december.lab`.

### Causa raíz

- **Confirmada:** tras el reinicio, el servicio DHCP no pudo validar su autorización contra AD (eventos 1059 y 1046) y dejó de servir clientes, aunque el servicio seguía `Running`. Al reiniciarlo con AD ya disponible, la comprobación pasa (1044).
- **Probable, no demostrada:** DHCP Server arranca antes de que AD DS responda. El fallo es intermitente: en uno de los tres arranques registrados el servicio se autorizó solo, lo que encaja con una carrera de arranque. No se midió el orden exacto de inicio de los servicios.

### Solución

1. **Inmediata:** `Restart-Service DHCPServer` en DC1.
2. **Prevención:** arranque retrasado del servicio.

```powershell
sc.exe config DHCPServer start= delayed-auto
```

> El espacio tras `=` es obligatorio. El mismo ajuste se hace en `services.msc` (Properties de DHCP Server, Startup type: Automatic (Delayed Start)).

### Verificación

- `Get-Service` no sirve para esto: en Windows PowerShell 5.1 muestra `Automatic` tanto con arranque normal como retrasado. Se comprueba con services.msc

![](https://imgur.com/soDgEIq.png)

- Dos reinicios de DC1 sin recurrencia: log System con 1044 y sin 1046, y DHCP console en verde.
- Muestra pequeña: el fallo era intermitente, así que dos arranques correctos no lo descartan.

### Registro en GLPI

1. **Apertura:** ticket creado por el técnico con Request source en Phone, Requester chachi y el asset pc01.

![](https://imgur.com/rimvLBx.png)

2. **Followups:** evidencias del diagnóstico (APIPA, evento 1059 / 1046, perfil de red) y de la reparación (evento 1044, pc01 con IP).

![](https://imgur.com/O0yxTZO.png)

3. **Cierre:** solution con causa, resolución inmediata y prevención. Estado Solved y después Closed.

![](https://imgur.com/0tgoadv.png)

### Prevención y lecciones aprendidas

- **`Running` no significa autorizado.** Con clientes en APIPA, mirar la DHCP console, `Get-DhcpServerInDC` y los eventos 1046 / 1044 del log System.
- **La autorización no está en el log Operational de DHCP.** Está en System, con origen Microsoft-Windows-DHCP-Server.
- **Si todos los clientes caen en APIPA, comprobar el servidor DHCP antes de tocar los clientes.** El cliente solo confirma el síntoma.
- **Recoger la evidencia antes de reiniciar el servicio**: después ya no se puede reproducir.
- **DHCP en el mismo servidor que AD DS depende de AD en cada arranque.** El arranque retrasado reduce el riesgo, no lo elimina.
- **`Get-Service` no distingue el arranque retrasado en Windows PowerShell 5.1.** Comprobarlo en el registro o en `services.msc`.  