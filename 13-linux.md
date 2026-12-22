# 13 · Administración básica de Linux

[Desarrollo del bloque en 6 lecciones](temas/13/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](12-copias.md)

Una aplicación de Ubuntu Server deja de responder. El primer paso es comprobar si el sistema está operativo y qué servicio presta la aplicación.

## Conceptos

Linux organiza los archivos desde la raíz `/`. En Ubuntu, `/etc` contiene configuración, `/var/log` suele contener registros y `/home` aloja directorios personales. Las rutas distinguen mayúsculas de minúsculas.

Los permisos de lectura, escritura y ejecución se distinguen para propietario, grupo y otros. En un directorio, ejecutar significa poder atravesarlo. `ls -ld /var/log` muestra los permisos del directorio en sí.

En sistemas con systemd, una unidad representa un recurso gestionado. `systemctl status` muestra el estado de una unidad y `journalctl` permite consultar sus mensajes. Los registros visibles dependen de la cuenta.

## Ejercicio

En el servidor Ubuntu de Anthwatch, ejecutar las consultas de lectura siguientes.

```bash
uptime
free -h
df -h /
systemctl status ssh.service --no-pager
journalctl -u ssh.service -n 10 --no-pager
```

Anotar tiempo encendido, memoria disponible, espacio libre y estado de SSH. Si la unidad no existe, comprobar cómo se ofrece SSH en ese sistema.

## Pregunta de repaso

¿Un servicio activo garantiza que un cliente remoto pueda entrar?

<details><summary>Ver respuesta razonada</summary>

Quedan por verificar conectividad, dirección de escucha, reglas de red y autenticación. La falta de mensajes visibles también puede deberse a permisos de lectura.

</details>

[Continuar →](14-soporte.md)
