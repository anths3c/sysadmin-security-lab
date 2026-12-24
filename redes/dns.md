[Índice](../README.md) · [Active Directory](../sistemas/active-directory.md)

# DNS · Cómo encuentra un equipo al controlador de dominio

Una **zona** es una parte del espacio de nombres DNS administrada por un servidor. Un **registro** es una entrada concreta dentro de esa zona. Que una zona exista no garantiza que contenga todos los registros que necesita un cliente.

## Interpretar Get-DnsServerZone

```powershell
Get-Service DNS
Get-DnsServerZone |
    Select-Object ZoneName, ZoneType, IsDsIntegrated, IsReverseLookupZone
```

| Propiedad | Qué indica |
| --- | --- |
| ZoneName | Nombre de la zona. |
| ZoneType | Primary identifica una zona principal. Si se integra en AD, varios controladores de escritura pueden mantener copias actualizables. |
| IsDsIntegrated | True indica que la zona se guarda en Active Directory y puede replicarse mediante AD DS. |
| IsReverseLookupZone | True identifica una zona de búsqueda inversa, que permite consultar nombres a partir de direcciones. |

En Terreta, `ad.terreta.es` contiene los nombres del dominio y `_msdcs.ad.terreta.es` aloja registros que permiten localizar controladores y otros servicios del directorio. Ambas son zonas directas integradas en AD.

Windows DNS crea habitualmente las zonas inversas 0.in-addr.arpa, 127.in-addr.arpa y 255.in-addr.arpa. Que aparezcan tres zonas inversas no implica que exista una para la red de servidores del laboratorio.

## ¿Qué diferencia hay entre SRV, A y PTR?

| Pregunta | Tipo | Ejemplo esperado |
| --- | --- | --- |
| ¿Qué servidor ofrece LDAP y en qué puerto? | SRV | DC01.ad.terreta.es, TCP 389 |
| ¿Qué IPv4 corresponde al nombre de DC01? | A | 10.10.20.10 |
| ¿Qué nombre está publicado para esa IPv4? | PTR | DC01.ad.terreta.es, si se ha creado el registro inverso |

En IPv4 se invierte el orden de los octetos para construir el nombre de la consulta inversa. Para 10.10.20.10 se pregunta por `10.20.10.10.in-addr.arpa`. La zona habitual para 10.10.20.0/24 sería `20.10.10.in-addr.arpa`. La resolución directa y la inversa se comprueban por separado.

## Leer una consulta SRV

En `_ldap._tcp.dc._msdcs.ad.terreta.es`, el servicio es LDAP, el transporte es TCP y se buscan controladores del dominio ad.terreta.es.

```powershell
Resolve-DnsName -Name _ldap._tcp.dc._msdcs.ad.terreta.es -Type SRV -Server 10.10.20.10 -DnsOnly
Resolve-DnsName -Name DC01.ad.terreta.es -Type A -Server 10.10.20.10 -DnsOnly
```

`-Server` dirige la consulta al DNS indicado. `-DnsOnly` evita recurrir a otros mecanismos de resolución como LLMNR o NetBIOS. En la primera respuesta interesan NameTarget y Port. En la segunda, IPAddress. TCP 389 es el puerto que anuncia el registro para LDAP. La consulta DNS se dirige al puerto 53 y no abre una sesión LDAP.

**Diagnóstico.** Si el nombre responde con una IPv4 correcta pero no se obtiene el SRV, el cliente puede conocer la IP del servidor y aun así tener problemas para descubrir un controlador. Primero comprobar qué DNS consulta el cliente y después revisar el registro de servicio.

[Referencia de Microsoft sobre registros SRV](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-srv-dns-records-have-been-created)
