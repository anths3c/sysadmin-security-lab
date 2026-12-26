# Filtrado con nftables

## ¿A dónde va el paquete?

| Ejemplo | Cadena | Motivo |
| --- | --- | --- |
| Una consola abre SSH hacia el propio router | input | El destino es una dirección local |
| Un cliente consulta el DNS de otro segmento | forward | El router debe pasar el paquete a otra red |
| El router inicia una consulta DNS | output | El proceso emisor se ejecuta en el router |

Una política `drop` descarta los paquetes que llegan al final de la cadena sin una decisión. Con seguimiento de conexiones, `ct state established,related accept` admite respuestas y tráfico asociado. Una conexión nueva necesita una regla que la permita.

## Limitar SSH por interfaz y origen

```nft
iifname "enp0s10" ip saddr 10.10.99.0/24 tcp dport 22 accept
```

En input, la regla exige que coincidan la interfaz de entrada, la subred IPv4 de origen y el puerto TCP de destino. Una dirección de origen por sí sola no identifica el enlace de llegada. Para identificar una interfaz virtual se puede comparar la MAC de `ip -br link` con la del hipervisor.

## Comprobar el resultado

1. Validar el archivo sin cargarlo con `sudo nft -c -f /etc/nftables.conf`.
2. Consultar el estado de la unidad con `systemctl status nftables`. Si el proceso de carga terminó correctamente, puede aparecer como `active (exited)`.
3. Leer las reglas que aplica el kernel con `sudo nft list ruleset`.
4. Probar una conexión nueva desde un origen autorizado y otra desde un origen restringido. Correlacionar el resultado con contadores o registros para distinguir un descarte de un fallo de ruta.

Un ping al propio router prueba input. Para comprobar forward hacen falta extremos en redes distintas y una ruta de retorno.
