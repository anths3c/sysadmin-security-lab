# Ruta de estudio · Terreta

Teoría aplicada a la infraestructura de un supermercado ficticio. El objetivo es poder explicar y diagnosticar cada componente sin depender de un guion de comandos.

La ruta se puede leer de principio a fin sin Internet. Los enlaces a Terreta y a documentación externa son ampliaciones; las explicaciones, preguntas y respuestas están aquí.

## Itinerario

| Tema | Contenido | Tiempo orientativo |
| --- | --- | --- |
| [01. Arquitectura y virtualización](01-arquitectura.md) | Máquinas, segmentos, BIOS/UEFI, almacenamiento | 20 min |
| [02. Redes y firewall](02-redes-firewall.md) | IPv4, rutas, NAT, VLAN, nftables | 30 min |
| [03. DNS y DHCP](03-dns-dhcp.md) | Descubrimiento del dominio y concesiones | 30 min |
| [04. Windows Server y Active Directory](04-active-directory.md) | AD DS, bosque, cuentas, autenticación, delegación | 30 min |
| [05. Grupos y permisos](05-permisos.md) | AGDLP, ACL, NTFS, SMB, tokens | 30 min |
| [06. GPO](06-gpo.md) | Ámbito, precedencia, diagnóstico | 20 min |
| [07. Administración y recuperación](07-administracion.md) | PowerShell, Linux, registros, copias | 25 min |
| [08. Wazuh y respuesta a incidentes](08-wazuh.md) | SIEM, auditoría, reglas, investigación | 35 min |
| [09. Diagnóstico e entrevista](09-diagnostico.md) | Casos que cruzan varias tecnologías | 25 min |
| [Autoevaluación](repaso.md) | Preguntas de los nueve temas | 30 min |
| [Soluciones](soluciones.md) | Respuestas razonadas y criterios de evidencia | — |

## Prioridad de repaso

- [ ] 01 y 02: dibujar la arquitectura y explicar cómo circula el tráfico.
- [ ] 03 y 04: contar cómo PC01 encuentra DC01 e inicia sesión.
- [ ] 05 y 06: preparar las pruebas R06 y R07 de lectura y GPO.
- [ ] 07 y 08: entender cómo se recopilan evidencias y preparar R11.
- [ ] 09 y autoevaluación: responder sin consultar las soluciones.

Para cada tema: leer, cerrar el archivo, explicar en voz alta, contestar las preguntas y contrastar las respuestas. Marcar los temas cuando se puedan explicar, no solo al terminar de leerlos.

## Estado de referencia (28/12/2026)

La documentación del laboratorio registra 3 de 12 criterios de aceptación cerrados. PC01 ya tiene concesión DHCP y se ha unido al dominio; faltan la comprobación específica del canal seguro, las pruebas efectivas de permisos y GPO, el despliegue y validación de Wazuh, y otras pruebas de red. Los ejercicios previstos no son evidencias ejecutadas.

- [Proyecto Terreta](https://github.com/anths3c/terreta) · [Criterios](https://github.com/anths3c/terreta/blob/main/docs/requisitos.md)
- [Apuntes generales](../README.md)

Las direcciones, identidades y situaciones corresponden al laboratorio. Los comandos de diagnóstico se plantean para ese entorno autorizado. Las soluciones no sustituyen las pruebas reales.
