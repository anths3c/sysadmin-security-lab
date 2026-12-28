# 08. Wazuh, auditoría y respuesta a incidentes

[Anterior](07-administracion.md) · [Índice](README.md) · [Siguiente](09-diagnostico.md)

## 1. Tecnologías y arquitectura

Un SIEM centraliza y normaliza eventos para búsqueda, correlación y alertas. EDR observa y responde a actividad de endpoints. XDR integra señales de varios dominios; SOAR orquesta flujos de respuesta. Wazuh es una plataforma de seguridad con capacidades de SIEM y protección/monitorización de endpoints, no solo un panel.

En el diseño de Terreta, los agentes de DC01 y PC01 remiten eventos a MON01. El servidor Wazuh analiza, el indexador almacena los datos indexados y el dashboard facilita búsqueda y visualización. Los componentes pueden desplegarse juntos en un laboratorio. En el diseño se prevén 1514/TCP para eventos de agentes, 1515/TCP para registro y HTTPS 443 para el panel restringido a gestión; la configuración real debe verificarse.

**Estado:** reglas y revisión periódica preparadas; MON01 y su integración siguen pendientes de validación. No afirmar que existe una alerta recibida si solo se ha probado un patrón sintético.

## 2. Evento, alerta e incidente

Un evento es un registro de una actividad. Una alerta es una señal producida por una regla u otro mecanismo de detección. Un incidente es una situación evaluada que afecta o amenaza la seguridad y requiere tratamiento. Una alta autorizada en un grupo puede activar una alerta sin constituir un incidente.

| ID Windows Security | Significado |
| --- | --- |
| 4728 / 4729 | Alta / baja en grupo global de seguridad |
| 4732 / 4733 | Alta / baja en grupo local de seguridad (incluye ámbito local de dominio) |
| 4624 / 4625 | Inicio de sesión correcto / fallido |
| 4663 | Acceso a objeto con derechos registrados, si se cumplen requisitos de auditoría y SACL |

En los eventos de cambio de grupo distinguir Subject (actor), Member (miembro afectado) y grupo objetivo (Target). Un 4728 demuestra un alta registrada, no que la persona añadida leyó contratos. Comprobar canal Security, proveedor, datos, hora y equipo.

## 3. Detección del acceso indebido a contratos

| Regla Terreta | Señal prevista |
| --- | --- |
| 110902 | 4728 sobre GG_Recepcion |
| 110903 | 4732 sobre DL_Contratos_Lectura |
| 110901 | Revisión recursiva del grupo que concede lectura detecta un miembro inesperado |

La revisión periódica complementa al evento: cubre pertenencias indirectas presentes en el momento de consultar. Puede perder cambios fugaces, repetir avisos de un desvío persistente o no identificar por qué camino está anidada la cuenta. Las reglas de alta ayudan a identificar quién cambió el grupo. El diseño no cubre automáticamente todos los cambios posibles en ACL; una concesión directa en NTFS requiere otra comprobación.

Validar con control positivo (cambio simulado) y negativo (grupo ajeno o estado autorizado), comprobar campos reales, llegada al manager y alerta. wazuh-logtest sirve para validar reglas/decodificación de entradas, pero no demuestra que el agente envía eventos reales. Las pruebas planificadas son solo para objetos autorizados del laboratorio.

## 4. Investigación SOC

1. Identificar hora UTC, regla, agente, actor, miembro y objetivo.
2. Verificar cambio y composición recursiva; consultar eventos de baja y otros registros útiles.
3. Comparar ACL efectiva y autorización prevista. No afirmar lectura sin evidencia de acceso.
4. En el laboratorio retirar la pertenencia indebida autorizadamente, renovar sesiones y comprobar recuperación.
5. Documentar resultado y limitaciones. Preservar evidencia original.

**Preguntas:** ¿Qué diferencia hay entre SIEM y EDR? ¿Qué demuestra un 4732? ¿Por qué necesitas el script recursivo además de las reglas de Windows? ¿Cómo probarías que una regla funciona sin falsos supuestos?

[Plan de detección](https://github.com/anths3c/terreta/blob/main/seguridad/README.md)
