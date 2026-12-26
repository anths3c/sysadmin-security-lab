# Rutas conectadas en Linux

Al configurar 10.10.20.1/24 en una interfaz activa, Linux normalmente añade una ruta al prefijo 10.10.20.0/24.

```text
10.10.20.0/24 dev enp0s8 proto kernel scope link src 10.10.20.1
```

- **dev** indica por dónde salen los paquetes.
- **proto kernel** indica que el núcleo creó la ruta.
- **scope link** indica que los destinos se alcanzan directamente por ese enlace.
- **src** es el origen preferido cuando el propio equipo genera tráfico hacia esa red.

## Diagnóstico

```bash
ip -br link
ip -br a
ip route
ip route get 10.10.20.10
sysctl net.ipv4.ip_forward
sudo nft list ruleset
```

La primera consulta permite cotejar las MAC con el hipervisor. Las siguientes muestran las direcciones y rutas. La consulta con `get` resuelve la salida elegida sin comprobar que el destino responda.

Un router aislado puede alcanzar sus redes conectadas sin ruta por defecto. Para que un cliente de otra subred llegue al servidor hay que comprobar las puertas de enlace de ambos extremos, el reenvío IPv4 y las reglas de filtrado. Una prueba desde el router hasta el servidor solo cubre parte del recorrido.
