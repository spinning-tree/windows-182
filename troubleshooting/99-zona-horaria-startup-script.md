## La GPO de zona horaria no se aplica con un startup script

| Campo     | Valor                           |
| --------- | ------------------------------- |
| Ticket    | TS-014                          |
| Tipo      | Incidencia (simulada en lab)    |
| Categoría | Sistema > Hora y fecha / GPO    |
| Prioridad | Baja                            |
| Estado    | Resuelto                        |
| Fecha     | 2026-12-25                      |

### Resumen

La GPO `EQ_UTC` debía poner `Romance Standard Time` en los equipos mediante un startup script con `tzutil`, pero `pc01` seguía en `Pacific Standard Time`. La GPO se aplicaba y el script se ejecutaba, pero fallaba con `Insufficient privileges` (código 5). Se resolvió sustituyendo el script por una tarea programada que corre como `SYSTEM` al arrancar.

### Entorno

- Dominio: `december.lab`
- DC: `dc1` (10.0.0.10), Windows Server 2025
- Cliente: `pc01`, Windows 11 Pro 26H2, en `DECEMBER > Computers`
- GPO: `EQ_UTC`

### Síntoma

Tras `gpupdate /force`, `tzutil /g` en `pc01` devuelve `Pacific Standard Time`.

### Diagnóstico paso a paso

1. **¿El ID de zona es correcto?** El primer intento usaba `"Standard Time Zone"`, que no existe. Se corrigió a `"Romance Standard Time"` (`tzutil /l` lista los válidos).
2. **¿Se aplica la GPO?** `gpresult /r /scope computer` muestra `EQ_UTC` en *Applied Group Policy Objects*.

![](https://imgur.com/kmxF51o.png)

3. **¿Se ejecuta el script?** `gpresult /h` muestra `adjust_utc.bat` con **Last Run**. Que haya Last Run no significa que haya terminado bien.

![](https://imgur.com/2PImyS5.png)

4. **¿Funciona a mano?** En una consola de administrador, `tzutil /s` cambia la zona y devuelve `0`.

![](https://imgur.com/bAo5Y6l.png)

5. **¿Ajuste automático pisando el valor?** *Set time zone automatically* estaba en **Off**. Descartado.

![](https://imgur.com/ZRe5tbb.png)

6. **Log dentro del startup script:**

![](https://imgur.com/QznBKHh.png)

Resultado: `TZUTIL: Insufficient privileges to set the current time zone`, código `5`, cuenta `nt authority\system`, y `SeTimeZonePrivilege` no aparece en la lista de privilegios.

![](https://imgur.com/8AAYtkR.png)

7. **Intento descartado:** definir **Change the time zone** (User Rights Assignment) con `Administrators`, `LOCAL SERVICE` y `SYSTEM`. El error se mantuvo.

![](https://imgur.com/E4nG5VE.png)

### Causa raíz

El startup script se ejecuta como `SYSTEM`, pero con un token sin `SeTimeZonePrivilege`. Hereda el token del servicio Group Policy Client (`gpsvc`), limitado a los privilegios que el servicio declara. `sc.exe qprivs gpsvc` devuelve los mismos 13 que `whoami /priv` en el log, sin `SeTimeZonePrivilege`. Por eso cambiar User Rights Assignment no tiene efecto.

![](https://imgur.com/wevF2Ya.png)

### Solución

En `EQ_UTC`:

1. **Computer Configuration > Preferences > Control Panel Settings > Scheduled Tasks > New > Scheduled Task (At least Windows 7)**.
2. **General**: Action `Update`, nombre `adjust_utc`, cuenta `SYSTEM`, **Run with highest privileges**.

![](https://imgur.com/LRZogHX.png)

3. **Triggers**: **At startup**.

![](https://imgur.com/KQdNElk.png)

4. **Actions**: `tzutil.exe` con argumentos `/s "Romance Standard Time"`.

![](https://imgur.com/jK4AR4n.png)

5. Quitar `adjust_utc.bat` de **Scripts > Startup**.
6. Devolver **Change the time zone** a **Not Defined** y comprobar la lista en `secpol.msc`.

### Verificación

Con `pc01` en `Pacific Standard Time`: `gpupdate /force`, reinicio y `tzutil /g`. La zona queda en `Romance Standard Time`.

### Prevención y lecciones aprendidas

- **GPO aplicada y script ejecutado no significa que el cambio se haya hecho:** registrar salida y código de error en un log.
- **Probar a mano como administrador no equivale a probar como lo ejecuta la GPO.**
- **`gpupdate` no ejecuta startup scripts:** solo corren al arrancar.
- **Definir un user right sustituye la lista entera,** no añade a la que había.
