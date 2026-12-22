# Administración de sistemas desde cero

Apuntes de [Anthony Zamora · anths3c](https://github.com/anths3c) sobre el trabajo diario de un técnico de sistemas. El hilo conductor es AnthCorp, una oficina ficticia con puestos Windows, una carpeta de contratos y una impresora compartida.

**Primera sesión** · [Entender el sistema](01-fundamentos.md) → [Observar un equipo Windows](practicas/01-windows.md) → [Resolver una incidencia de impresión](casos/01-impresion.md) → [Repasar sin mirar los apuntes](repaso.md).

## Temario

| Bloque | Pregunta de partida |
| --- | --- |
| [01 · Fundamentos](01-fundamentos.md) | ¿Qué ocurre desde que abro un contrato hasta que lo imprimo? |
| [02 · Hardware y almacenamiento](02-hardware.md) | ¿En qué momento se detiene el arranque? |
| [03 · Redes](03-redes.md) | ¿Cómo llega una petición a otro equipo? |
| [04 · Windows](04-windows.md) | ¿Por qué va lento un puesto? |
| [05 · Windows Server](05-servidor.md) | ¿Qué depende de un servidor? |
| [06 · Active Directory](06-directorio.md) | ¿Cómo se organiza una oficina por departamentos? |
| [07 · DNS y DHCP](07-dns-dhcp.md) | ¿Por qué funciona una dirección IP y falla un nombre? |
| [08 · Permisos y GPO](08-permisos.md) | ¿Por qué puedo leer un archivo y no modificarlo? |
| [09 · Entra ID y Microsoft 365](09-nube.md) | ¿Qué necesita una incorporación para trabajar? |
| [10 · PowerShell](10-powershell.md) | ¿Cómo filtro datos de varios procesos? |
| [11 · Redes empresariales](11-infraestructura.md) | ¿Qué separa dos departamentos? |
| [12 · Virtualización y copias](12-copias.md) | ¿Cómo compruebo que puedo recuperar un archivo? |
| [13 · Linux](13-linux.md) | ¿Cómo compruebo el estado de un servicio? |
| [14 · Soporte](14-soporte.md) | ¿Qué registro al atender una incidencia? |
| [15 · Seguridad aplicada](15-seguridad.md) | ¿Cuándo conviene escalar un aviso? |

Los ejercicios son propuestas de laboratorio. Los casos con resultados simulados están identificados como tales. Para documentar pruebas reales, uso la [plantilla de intervención](plantilla.md) y sustituyo nombres, identificadores y datos de red por valores ficticios antes de publicar.

## Proyectos relacionados

- [SOC Analyst Playbook](https://github.com/anths3c/soc-analyst-playbook/tree/main/01-networking) amplía los fundamentos de redes.
- [Anthwatch SOC Lab](https://github.com/anths3c/anthwatch-soc-lab) aplica el análisis de registros a un entorno Linux con Wazuh.
