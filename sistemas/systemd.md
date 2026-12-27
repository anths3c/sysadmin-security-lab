# Diagnóstico de una unidad de systemd

Cuando un servicio entra en un bucle de reinicios, el último mensaje suele describir el reintento. El primer fallo del registro aporta más información.

```bash
systemctl status terreta-dhcp-relay --no-pager -l
journalctl -u terreta-dhcp-relay -n 25 --no-pager
systemctl cat terreta-dhcp-relay
command -v dnsmasq
```

## Interpretar 203/EXEC

systemd no pudo ejecutar el programa. Comparar la ruta exacta del registro con la del binario instalado. Si coinciden, revisar permisos de ejecución y, para un script, el intérprete de la primera línea.

En Terreta fallaba ExecStartPre por una errata en la ruta. El ejecutable correcto era /usr/sbin/dnsmasq. Mientras falle el paso previo, ExecStart no llega a iniciar el agente.

| Estado o acción | Significado |
| --- | --- |
| enabled | La unidad está habilitada para el arranque correspondiente |
| active (running) | El proceso está en ejecución |
| active (exited) | Puede ser normal en una unidad que aplica reglas y termina |
| daemon-reload | systemd vuelve a leer las definiciones de unidades |
| restart | Detiene e inicia el servicio para aplicar el cambio |

Después de editar una unidad, recargar su definición y reiniciar el servicio durante la ventana de mantenimiento. Si solo cambia el archivo de la aplicación, comprobar qué mecanismo de recarga admite.

## Comprobar el resultado

En este caso hay tres pruebas distintas. La opción --test valida la sintaxis de dnsmasq, systemctl muestra si el agente se mantiene activo y el cliente demuestra si llega una concesión. Si las dos primeras pasan y la tercera falla, revisar la interfaz de escucha, el ámbito, la ruta de retorno y el firewall.

[Incidencia en Terreta](https://github.com/anths3c/terreta/blob/main/incidencias/README.md#inc-003)
