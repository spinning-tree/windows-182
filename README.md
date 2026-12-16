# windows-182

# Laboratorio Windows Server y Active Directory sobre Proxmox

Laboratorio propio para practicar administración de sistemas y soporte IT.

## Entorno
- Hipervisor: Proxmox VE
- DC1: Windows Server 2025 (AD DS, DNS, DHCP)
- Clientes Windows unidos al dominio
- GLPI sobre Debian 13, integrado con AD

## Índice
| Guía | Contenido |
|---|---|
| [PowerShell](00-comandos-powershell.md) | Comandos de referencia |
| [Proxmox](01-instalacion-proxmox.md) | Instalación |
| [Windows](02-instalacion-windows-proxmox.md) | Cliente en Proxmox |
| [Windows Server](03-instalacion-windows-server-proxmox.md) | Instalación en Proxmox |
| [Configuración básica](04-configuracion-basica-windows-server.md) | DC, DNS, NTP, DHCP, OUs, delegación |
| [Configuración avanzada](05-configuracion-avanzada-windows-server.md) | GPO, FGPP, SMB/NTFS, redirección de carpetas, RSAT |
| [Servicios y diagnóstico](06-servicios-infraestructura-windows-server.md) | Auditoría y Event Viewer |
| [GLPI](07-glpi.md) | Ticketing e inventario |
| [Troubleshooting](troubleshooting/) | Casos de incidencias |