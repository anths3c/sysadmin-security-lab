# 03. DNS y DHCP en un dominio

[Anterior](02-redes-firewall.md) · [Índice](README.md) · [Siguiente](04-active-directory.md)

## 1. DNS

DNS convierte nombres en datos de recursos. No solo traduce nombre a IP: los registros A indican una IPv4, AAAA una IPv6, PTR ayudan a resolver IP a nombre y SRV anuncian servicios, puerto, prioridad, peso y nombre de destino.

Una **zona** contiene información administrada por un servidor. Una zona integrada en AD almacena sus datos en el directorio y puede replicarlos a otros servidores apropiados. Un reenviador recibe consultas que el servidor interno no resuelve localmente. El caché guarda respuestas según TTL.

PC01 debe consultar al DNS del dominio (DC01, 10.10.20.10); escoger un DNS público como "alternativo" puede provocar fallos intermitentes para nombres internos. AD usa registros SRV como _ldap._tcp.dc._msdcs.ad.terreta.es para descubrir controladores. Después resuelve su nombre a IP. DNS no autentica al usuario.

## 2. DHCP

DHCP asigna automáticamente configuración de red. La primera negociación IPv4 típica es DORA:

1. Discover: cliente busca servidores normalmente mediante broadcast.
2. Offer: un servidor ofrece una dirección y opciones.
3. Request: el cliente solicita la oferta escogida.
4. ACK: el servidor confirma la concesión.

El ámbito define el rango y opciones para una subred. Una exclusión evita asignar ciertas IP dinámicamente; una reserva asocia una dirección a la identidad del cliente. La concesión tiene duración y el cliente intenta renovarla. Opciones habituales: 003 (router), 006 (DNS), 015 (sufijo DNS).

El broadcast inicial no cruza un router normalmente. FW01 actúa como relay: recibe la solicitud del cliente, la retransmite a DC01 y aporta información del segmento de origen (giaddr en DHCPv4) para seleccionar el ámbito adecuado. DC01 responde al relay y este entrega la respuesta al cliente. PC01 obtiene 10.10.10.30/24, puerta de enlace 10.10.10.1 y DNS 10.10.20.10 según la evidencia del laboratorio. El servidor no está en la misma red que PC01. En las renovaciones posteriores puede haber tráfico directo al servidor.

Una IP 169.254.x.x (APIPA) en Windows puede aparecer al no recibir una configuración DHCP usable. No prueba exactamente dónde está la avería.

## 3. Puertos que conviene conocer

| Servicio | Transporte y puerto |
| --- | --- |
| DNS | UDP/TCP 53 |
| DHCPv4 | UDP 67 servidor/relay; 68 cliente |
| Kerberos | UDP/TCP 88 |
| NTP | UDP 123 |
| LDAP | TCP/UDP 389 (incluye localización de DC por CLDAP) |
| SMB | TCP 445 |

## 4. Diagnóstico

```powershell
ipconfig /all
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.ad.terreta.es
Resolve-DnsName dc01.ad.terreta.es
nltest /dsgetdc:ad.terreta.es
```

ipconfig /renew solicita renovación DHCP; /release libera la concesión (puede cortar la sesión); /flushdns limpia la caché DNS local, no modifica registros del servidor ni soluciona una ruta. Ante APIPA, comprobar enlace y relay antes de culpar a DNS. Ante DNS erróneo, revisar la opción DHCP 006 y confirmar la respuesta de DC01.

**Preguntas:** ¿Por qué hace falta un relay? ¿Qué diferencia hay entre reservar una IP y configurarla estáticamente? ¿Por qué google.com podría resolver mientras falla el inicio de sesión de dominio?

[DHCP relay](../redes/dhcp-relay.md) · [DNS](../redes/dns.md) · [APIPA](../redes/apipa.md)
