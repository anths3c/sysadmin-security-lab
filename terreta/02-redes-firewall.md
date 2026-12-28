# 02. Redes, routing y firewall

[Anterior](01-arquitectura.md) · [Índice](README.md) · [Siguiente](03-dns-dhcp.md)

## 1. Capas y direccionamiento

Ethernet transporta tramas y usa direcciones MAC en un enlace. IP identifica origen y destino lógico de los paquetes y permite encaminarlos entre redes. TCP ofrece un flujo fiable de bytes con establecimiento de conexión; UDP envía datagramas sin garantizar entrega u orden. DNS y DHCP son protocolos de aplicación. ARP relaciona IPv4 con MAC dentro del enlace.

Una red /24 (máscara 255.255.255.0) contiene 256 direcciones, normalmente 254 asignables. Para 10.10.10.0/24: red .0, broadcast .255 y hosts .1 a .254. PC01 (.30) y DC01 (10.10.20.10/24) pertenecen a distintas subredes. PC01 entrega al gateway 10.10.10.1 las tramas destinadas fuera de su prefijo; la dirección IP de destino sigue siendo DC01. FW01 elige ruta y crea la trama del siguiente enlace.

Una ruta conectada se deriva de la dirección y máscara de una interfaz. Una ruta por defecto cubre destinos sin una ruta más específica. El kernel elige el prefijo coincidente más largo. El mero hecho de tener rutas no implica que reenvíe paquetes: en Linux se necesita habilitar forwarding y permitir el tráfico en el firewall.

## 2. Filtrado stateful

nftables permite definir tablas, cadenas, reglas, conjuntos y contadores. En Terreta:

| Cadena | Tráfico |
| --- | --- |
| input | Destinado al propio FW01, p. ej. SSH de gestión o peticiones al relay DHCP |
| forward | Tráfico encaminado, p. ej. PC01 hacia DC01 |
| output | Originado por el propio FW01 |

Un firewall con seguimiento de conexiones distingue, entre otros estados, new, established y related. Una política por defecto drop obliga a autorizar flujos necesarios; las respuestas de conexiones admitidas pueden permitirse mediante su estado. Que FW01 responda a ping no prueba que autorice tránsito en forward. Una regla puede permitir un puerto aunque no exista un servicio escuchando.

**NAT no es lo mismo que firewall.** NAT modifica direcciones o puertos; el filtrado decide permitir o denegar. La salida de FW01 está documentada, pero eso no confirma salida de PC01 ni aislamiento de la red doméstica.

## 3. VLAN

Una VLAN separa dominios de broadcast en capa 2. Un puerto de acceso pertenece normalmente a una VLAN y un enlace troncal puede transportar varias VLAN etiquetadas con 802.1Q. Para comunicar VLAN se requiere routing de capa 3 y una política de acceso. Terreta usa redes virtuales separadas y una interfaz por red, sin troncales reales. La equivalencia prevista en Packet Tracer es VLAN 10 usuarios, 20 servidores, 30 invitados, 99 gestión.

## 4. Diagnóstico

| Comando | Pregunta que responde |
| --- | --- |
| Windows: ipconfig /all | ¿IP, máscara, gateway y DNS correctos? |
| Windows: route print | ¿Qué ruta tiene el cliente? |
| Windows: Test-NetConnection 10.10.20.10 -Port 445 | ¿Se establece TCP hacia SMB? |
| Linux: ip -br a; ip route | ¿Interfaces y rutas? |
| Linux: sysctl net.ipv4.ip_forward | ¿Reenvío IPv4 habilitado? |
| Linux: sudo nft list ruleset | ¿Qué reglas y contadores hay? |

Un ping fallido puede deberse a ICMP filtrado aunque TCP funcione. Para demostrar aislamiento, confirmar que el servicio está operativo desde un origen autorizado y comparar el flujo no autorizado; revisar los registros/contadores correspondientes.

**Preguntas:** ¿ARP busca la MAC de DC01 desde PC01? ¿Qué cadena filtra PC01→DC01? ¿En qué se diferencian VLAN y subred? ¿Por qué un puerto TCP abierto no acredita autenticación?

[Subredes](../redes/subredes.md) · [nftables](../redes/nftables.md) · [Red Terreta](https://github.com/anths3c/terreta/blob/main/docs/red.md)
