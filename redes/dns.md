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

## ¿Por qué una consulta SRV devuelve también una IP?

Una respuesta DNS puede incluir varios registros. En Terreta se preguntó una sola vez por LDAP y se recibieron dos secciones.

- **Answer** responde a la pregunta. El SRV indica el servidor de destino en `NameTarget` y el puerto en `Port`.
- **Additional** aporta datos relacionados. El servidor incluyó la IPv4 del destino en un registro A. Esta sección es opcional, por lo que su ausencia no demuestra que falte el registro A.

El **TTL** indica durante cuántos segundos se puede conservar cada registro en caché. Los 600 segundos del SRV equivalen a 10 minutos y los 3600 del A a una hora. En la salida de alta del PTR, `TimeToLive = 01:00:00` expresa esa misma hora en formato horas, minutos y segundos. Cuando caduca la copia en caché, el registro sigue en la zona DNS. Si se corrige el destino de un PTR, un cliente podría seguir viendo la respuesta anterior hasta que expire su copia.

Con varios destinos SRV se intenta primero la prioridad numérica más baja. Entre destinos de igual prioridad, el peso influye en la selección relativa. Un peso de 100 no equivale por sí solo al 100 % del tráfico.

[Descripción de los registros SRV · RFC 2782](https://www.rfc-editor.org/rfc/rfc2782.html)

## ¿Cuándo sirve la resolución inversa?

Si un registro del cortafuegos muestra una conexión a `10.10.20.10`, ¿qué servidor recibió el tráfico? Con el PTR correcto, el DNS devuelve `dc01.ad.terreta.es`. Eso orienta la investigación hacia los eventos de DC01. Si el suceso es antiguo, conviene contrastar la asignación de la IP en ese momento porque el DNS refleja el registro actual.

La zona inversa de `10.10.20.0/24` permite guardar los PTR de toda la subred de servidores. Para localizar un controlador de dominio, el cliente consulta los SRV y después resuelve el nombre del destino. Ese proceso ya funcionaba desde DC01 antes de crear la zona inversa.

## Cómo se divide una dirección entre la zona inversa y el PTR

Para una red /24, los tres primeros octetos identifican la red. En DNS inverso se escriben en orden inverso seguidos de `in-addr.arpa`. El último octeto identifica el registro dentro de esa zona.

| Dato | Ejemplo |
| --- | --- |
| Red | 10.10.20.0/24 |
| Zona inversa | 20.10.10.in-addr.arpa |
| Nombre relativo del PTR para 10.10.20.10 | 10 |
| Nombre completo consultado | 10.20.10.10.in-addr.arpa |
| Destino del PTR | dc01.ad.terreta.es. |

La zona es el espacio donde se guardan las entradas. Crear la zona después de tener el registro A no garantiza que aparezca el PTR de ese equipo. Hay que comprobarlo antes de añadirlo.

### Qué comprueba cada consulta

El nombre completo de la consulta inversa de 10.10.20.10 es `10.20.10.10.in-addr.arpa.`. Se forma anteponiendo el último octeto, `10`, a la zona `20.10.10.in-addr.arpa.`.

- [Consultar los PTR almacenados](../powershell/comandos.md#consultar-los-registros-ptr-en-el-servidor-local) permite comprobar qué entradas tiene el servidor.
- Preguntar al DNS con `Resolve-DnsName -Name 10.10.20.10 -Type PTR -Server 10.10.20.10 -DnsOnly` permite comprobar qué respuesta recibe quien consulta. La primera IP es la que se quiere identificar y la segunda es el servidor DNS. Aquí coinciden porque DC01 cumple ambas funciones.

### Cómo leer la respuesta de Resolve-DnsName

En una consulta PTR de IPv4, `Name` muestra la dirección escrita en orden inverso dentro de `in-addr.arpa`. El nombre del equipo se lee en **NameHost**.

| Campo | Ejemplo | Interpretación |
|---|---|---|
| Name | 10.20.10.10.in-addr.arpa | Consulta de la IP 10.10.20.10 |
| Section | Answer | El registro forma parte de la respuesta directa a la pregunta |
| NameHost | dc01.ad.terreta.es | Nombre publicado para esa dirección |
| TTL | 3600 | Una hora de caché |

Para comprobar la coherencia, se consulta el registro A del nombre devuelto y se comprueba que entre las direcciones figure la IP inicial. Si se indicó `-Server`, la prueba verifica ese DNS concreto. Otro equipo podría tener configurado un DNS diferente.
