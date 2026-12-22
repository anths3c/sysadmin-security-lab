# 03 · Fundamentos de redes

[Desarrollo del bloque en 9 lecciones](temas/03/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](02-hardware.md)

Un puesto necesita enviar un contrato a una impresora. ¿Puede llegar directamente o necesita un router?

## Conceptos

Una **red local** conecta dispositivos cercanos. Una interfaz de red tiene una dirección de enlace, como la MAC en Ethernet, y puede tener varias direcciones IP. Un **switch** reenvía tramas dentro de la red local. Un **router** mueve paquetes entre redes. Un punto de acceso conecta clientes inalámbricos a una red.

Con IPv4, la dirección identifica una interfaz y el prefijo indica qué bits corresponden a la red. En `192.168.10.25/24`, los primeros 24 bits son la parte de red. La máscara es `255.255.255.0`. En esta subred, `.0` identifica la red, `.255` es la difusión y `.1` a `.254` son direcciones de host.

En una configuración sencilla, el equipo busca la MAC de un destino local mediante ARP. Para otra red, si no hay una ruta más específica, entrega el paquete a su puerta de enlace predeterminada. TCP ofrece un flujo ordenado y fiable. UDP envía datagramas sin garantizar su entrega. Los puertos permiten distinguir servicios dentro de cada protocolo.

## Ejercicio

Ejecutar `ipconfig` en Windows. Identificar el adaptador activo, IPv4, máscara y puerta de enlace. Dibujar solo con valores ficticios qué salto daría el tráfico hacia otra red.

## Pregunta de repaso

Con el puesto anterior, ¿qué ocurre al imprimir en 192.168.10.80 y en 192.168.20.80?

<details><summary>Ver respuesta razonada</summary>

La primera IP pertenece a la misma subred. La segunda requiere una ruta a otra red. Que exista una ruta no demuestra que la impresora acepte trabajos.

</details>

[Continuar →](04-windows.md)
