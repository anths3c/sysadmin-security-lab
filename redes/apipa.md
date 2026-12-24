[Índice](../README.md) · [Cálculo de subredes](subredes.md)

# DHCP y APIPA · ¿Por qué aparece 169.254.x.x?

**DHCP** es el protocolo que permite obtener automáticamente una configuración de red. El servidor concede una dirección IP durante un tiempo determinado y puede indicar la máscara, la puerta de enlace y los servidores DNS. Ese préstamo temporal se llama **concesión**.

## Qué hace Windows cuando no recibe una concesión

Si una interfaz está configurada para obtener IPv4 automáticamente y no consigue una concesión válida, Windows puede asignarse una dirección local de enlace mediante **APIPA** (*Automatic Private IP Addressing*).

La finalidad es que equipos del mismo enlace puedan comunicarse localmente aunque no tengan un servidor DHCP disponible. Para ello, Windows elige una dirección del bloque 169.254.0.0/16 y comprueba mediante ARP si ya está en uso. Sigue intentando obtener una concesión DHCP.

| Pregunta | Respuesta |
| --- | --- |
| ¿Quién asigna la dirección APIPA? | El propio equipo. |
| ¿Cómo se reconoce? | Suele aparecer como 169.254.x.x con máscara 255.255.0.0. |
| ¿Puede haber comunicación local? | Sí, con otros equipos compatibles en el mismo enlace, si el cortafuegos lo permite. |
| ¿Permite salir por un router usando esa dirección? | Las direcciones locales de enlace no se enrutan. |
| ¿Significa que el servidor DHCP se ha caído? | Es una hipótesis. También puede faltar conectividad hasta el servidor, un ámbito con IP libres o un agente de retransmisión entre redes. |

## Diagnóstico en Windows

```powershell
Get-NetAdapter | Select-Object Name, Status, LinkSpeed
ipconfig /all
Get-NetIPConfiguration
```

1. **Identificar la interfaz afectada.** Un equipo puede tener varias. Si Ethernet marca `Up`, hay enlace, pero eso no confirma que DHCP responda.
2. **Comprobar el origen de la IP.** En `ipconfig /all`, buscar DHCP habilitado, dirección IPv4 de autoconfiguración, máscara y puerta de enlace. El prefijo por sí solo no descarta que alguien haya puesto la IP manualmente.
3. **Delimitar el fallo.** Si afecta a un puesto, revisar su configuración, enlace y segmento. Si afecta a varios del mismo segmento, revisar el ámbito DHCP, el servicio y la ruta hasta él. Un *relay* reenvía las peticiones DHCP cuando el servidor está en otra red.
4. **Verificar la solución.** Si se esperaba DHCP y la causa ya está corregida, solicitar una renovación con `ipconfig /renew "Ethernet"` y comprobar que la concesión pertenece a la subred esperada. En un equipo con IP fija se comprueba su configuración manual.

## Ejemplo · Ethernet activa sin concesión

Al cambiar DC01 de NAT a una red interna, Ethernet seguía activa a 1 Gbps y apareció **169.254.168.187** sin puerta de enlace. En ese segmento todavía no había DHCP. Se asignó **10.10.20.10/24** porque el diseño requería una dirección estable para el servidor. Esto resolvió el direccionamiento de DC01 sin necesidad de desplegar DHCP.

## Respuesta de entrevista

> Si veo una 169.254.x.x, sospecho que el equipo no ha conseguido una concesión DHCP y Windows se ha asignado una IP mediante APIPA. Lo comprobaría con ipconfig /all y miraría si falla solo ese equipo o también otros del mismo segmento.
