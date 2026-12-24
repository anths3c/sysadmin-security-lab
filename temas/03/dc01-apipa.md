[Redes](README.md) · [DHCP](../07/07.md) · [Práctica P09](../../practicas/p09.md)

# DC01 · De una IP automática a una dirección fija

**Terreta · 24/12/2026** · [Comprobaciones y capturas del servidor](https://github.com/anths3c/terreta/blob/main/fases/03-windows-server/evidencias/P09.md)

## ¿Por qué cambió la IP al quitar NAT?

| Momento | IPv4 de DC01 | Puerta de enlace IPv4 | Qué ocurrió |
| --- | --- | --- | --- |
| Instalación con NAT | 10.0.2.15 | 10.0.2.2 | VirtualBox proporcionaba la configuración de red. |
| Primer arranque en TERRETA-LAB | 169.254.168.187 | Vacía | Ethernet estaba activa, pero en el segmento todavía no había DHCP. |
| Configuración manual | 10.10.20.10/24 | Vacía | DC01 tiene una dirección estable dentro de la red de servidores. |

**DHCP** permite que un equipo solicite una configuración de red. El servidor concede el uso de una dirección durante un tiempo y puede comunicar la máscara, el router y los DNS. A ese préstamo temporal se le llama *concesión*.

**APIPA** significa *Automatic Private IP Addressing*. Si Windows está configurado para obtener la IPv4 automáticamente y no consigue una concesión DHCP, puede asignarse una dirección local de enlace del bloque `169.254.0.0/16`. Dos equipos con direcciones de este tipo en el mismo enlace pueden comunicarse entre sí. Los routers no reenvían ese tráfico a otras redes.

En DC01 el adaptador marcaba `Up` a 1 Gbps. Eso confirma que hay enlace virtual. Obtener una concesión requiere además que las solicitudes lleguen al servicio DHCP y sus respuestas vuelvan al equipo.

### Cómo lo explicaría en una entrevista

> Si veo 169.254.x.x, sospecho que Windows se ha asignado una dirección mediante APIPA. Miraría en `ipconfig /all` si la interfaz usa DHCP y si la dirección aparece como autoconfigurada. Después comprobaría si afecta a un puesto o a varios del mismo segmento. En Terreta apareció al pasar de NAT a una red interna sin DHCP y era esperable.

Si solo falla un equipo, revisaría su enlace, configuración y pertenencia a la red correcta. Si afecta a varios, comprobaría el servicio DHCP, si quedan direcciones disponibles y, cuando el servidor esté en otra red, el agente de retransmisión. Una 169.254.x.x por sí sola no demuestra una caída del servidor.

## ¿Por qué 10.10.20.10?

Hay dos decisiones distintas. Primero se elige la subred y luego una dirección libre dentro de ella.

- **10.10.20.0/24** es la subred privada elegida para servidores. En el diseño de Terreta el tercer número recuerda el segmento 20. Este convenio facilita leer el plano. La dirección IP por sí sola no crea una VLAN.
- **.10** se reservó para DC01 porque interesa que los clientes localicen siempre su futuro servicio DNS en la misma IP. También habría servido .11 si estuviera libre y se actualizara el plan. Para evitar conflictos, las IP fijas deben quedar fuera de las asignaciones dinámicas.
- **.1** es la primera dirección utilizable. Se ha reservado para el futuro router. Hasta que exista, la puerta de enlace queda vacía. Dos equipos de esta subred en el mismo enlace pueden hablar directamente.

## Cómo calcular red, broadcast y hosts

IPv4 tiene cuatro grupos de ocho bits. En `10.10.20.10/24`, los primeros 24 bits identifican la red. La máscara es `255.255.255.0`. En este caso concreto se mantienen los tres primeros números y varía el último.

1. Quedan **32 − 24 = 8 bits** para los equipos.
2. Con 8 bits hay **2⁸ = 256** combinaciones, numeradas de 0 a 255.
3. Todos los bits de host a cero dan **10.10.20.0**, que identifica la red completa.
4. Todos los bits de host a uno dan **10.10.20.255**, el *broadcast* o destino de difusión a todos los equipos de esta subred.
5. Se reservan esos dos extremos. Quedan **256 − 2 = 254 direcciones utilizables**, desde **10.10.20.1** hasta **10.10.20.254**.

Los 254 incluyen la dirección de DC01 y la reservada para el futuro router. Si solo se apartan esas dos, quedan 252 para otras asignaciones.

### ¿Siempre acaba en .0 la dirección de red?

Depende del prefijo. Con /26 quedan 6 bits, es decir, bloques de 64 direcciones. En el último octeto, cada bloque empieza en 0, 64, 128 o 192.

| Dirección del equipo | Red | Broadcast | Rango de equipos | Hosts utilizables |
| --- | --- | --- | --- | ---: |
| 10.10.20.10/24 | 10.10.20.0 | 10.10.20.255 | .1 a .254 | 254 |
| 10.10.20.78/26 | 10.10.20.64 | 10.10.20.127 | .65 a .126 | 62 |

El cálculo de restar dos se aplica a subredes IPv4 convencionales como estas. Los prefijos /31 y /32 tienen usos especiales.

## Cómo lo comprobé en Windows Server 2025

```powershell
Get-NetAdapter | Select-Object Name, InterfaceIndex, Status, LinkSpeed
Get-NetIPConfiguration
```

En esta VM, Ethernet tiene el índice 5. El índice puede variar entre equipos. Este fue el cambio que apliqué una sola vez en la consola local de DC01:

```powershell
New-NetIPAddress -InterfaceIndex 5 -IPAddress 10.10.20.10 -PrefixLength 24
```

Para revisar el resultado sin cambiar nada:

```powershell
Get-NetIPConfiguration
Get-NetIPAddress -InterfaceIndex 5 -AddressFamily IPv4 |
    Select-Object IPAddress, PrefixLength, PrefixOrigin, AddressState
```

| Campo observado | Interpretación |
| --- | --- |
| IPAddress = 10.10.20.10 | Coincide con la asignación del servidor. |
| PrefixLength = 24 | Máscara 255.255.255.0. |
| PrefixOrigin = Manual | La configuración es manual. |
| AddressState = Preferred | Windows puede usar la dirección. |
| IPv4DefaultGateway vacío | No se configuró salida predeterminada IPv4. |

El perfil seguía apareciendo como «Red no identificada». La IP manual quedó aplicada. La conectividad con otro equipo y la resolución DNS requieren pruebas propias.

## Repaso

Para un puesto de prueba con `10.10.10.30/24`, ¿qué dirección representa la red? ¿Cuál es el broadcast? ¿Sería obligatorio que el router usara la primera IP?

<details>
<summary>Ver respuesta</summary>

Red 10.10.10.0, broadcast 10.10.10.255 y 254 direcciones utilizables. El router puede usar cualquier IP libre válida de esa subred. En Terreta se reserva 10.10.10.1 por convenio.

</details>
