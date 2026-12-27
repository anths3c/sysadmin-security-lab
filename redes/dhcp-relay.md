# DHCP entre subredes

Un puesto nuevo necesita una dirección antes de poder hablar con su puerta de enlace. Por eso el primer mensaje DHCPv4 suele ser una difusión local. Un router separa esos dominios de difusión. Si el servidor está en otra subred, un agente de retransmisión recoge la petición y la envía al servidor.

## Qué decide el servidor

| Concepto | Qué resuelve | Ejemplo |
| --- | --- | --- |
| Ámbito | Qué red y parámetros gestiona | 10.10.10.0/24 |
| Intervalo | Qué direcciones puede entregar | .30 a .200, ambas incluidas |
| Exclusión | Qué parte del intervalo se aparta de la asignación dinámica | Una dirección ya configurada manualmente |
| Reserva | Qué dirección corresponde a un identificador de cliente | PC01 recibe .30 por DHCP |
| Concesión | Durante cuánto tiempo se puede usar la dirección | 8 días, equivalentes a 691200 segundos |

Una reserva sigue dependiendo de DHCP. Si se cambia el adaptador de la máquina virtual, conviene comparar su identificador con el de la reserva. Una IP fija configurada en el propio sistema no requiere solicitar una concesión.

## Los cuatro mensajes de una asignación inicial

1. **Discover**. El cliente busca servidores.
2. **Offer**. Un servidor propone una dirección y unas opciones.
3. **Request**. El cliente indica qué oferta acepta.
4. **ACK**. El servidor confirma la concesión.

El agente introduce la dirección de la interfaz del segmento cliente en el campo giaddr. En Terreta es 10.10.10.1. El servidor 10.10.20.10 puede elegir así el ámbito de usuarios aunque reciba el paquete por la red de servidores.

## Por qué intervienen dos cadenas del firewall

| Paquete visto en FW01 | Puertos UDP | Cadena |
| --- | --- | --- |
| Cliente → agente local | 68 → 67 | input |
| Agente local → servidor | 67 → 67 | output |
| Servidor → agente local | 67 → 67 | input |
| Agente local → cliente | 67 → 68 | output |
| Cliente con IP → servidor en una renovación directa | 68 → 67 | forward |

El tráfico que genera un proceso del router pasa por output. Un paquete dirigido a otro equipo que solo atraviesa el router pasa por forward. Las respuestas de una conexión permitida pueden quedar cubiertas por el seguimiento de estado.

Un equipo que ya tiene dirección puede renovar por unicast. Si se libera antes la concesión, se empieza de nuevo. Por tanto, obtener IP tras liberar y renovar no prueba que funcione el recorrido unicast.

## Leer ipconfig /all

- La opción 003 entrega la puerta de enlace del cliente, en este caso 10.10.10.1.
- La 006 entrega el DNS que conoce el dominio, 10.10.20.10.
- La 015 proporciona el sufijo ad.terreta.es. Tener ese sufijo no demuestra pertenencia al dominio.
- La 051 define la duración de la concesión en segundos.

**Pregunta de repaso** · Si el PC recibe la dirección correcta pero no encuentra el dominio, ¿qué consultaría primero?

Revisaría el DNS que ha recibido y consultaría los registros SRV del dominio. Una concesión válida confirma DHCP, pero el descubrimiento de Active Directory tiene sus propias dependencias.

[APIPA](apipa.md) · [Filtrado con nftables](nftables.md) · [Práctica P14](../practicas/p14.md)
