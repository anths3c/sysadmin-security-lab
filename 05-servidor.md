# 05 · Windows Server

[Desarrollo del bloque en 6 lecciones](temas/05/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](04-windows.md)

Una oficina comparte una carpeta y una impresora. Una intervención sobre la máquina que las aloja puede afectar a ambos servicios.

## Conceptos

Windows Server es un sistema operativo orientado a proporcionar servicios centralizados. Un **rol** reúne funciones para una finalidad, como servir archivos. Una **característica** añade capacidades complementarias. Un servicio concreto es una unidad que Windows puede iniciar o detener.

El Administrador del servidor permite consultar roles y estado. En un inventario conviene separar el nombre del equipo, su función, la dirección de red, las dependencias, los usuarios afectados y la forma de comprobar que funciona.

En AnthCorp, DC01 ofrece directorio y DNS. FS01 aloja contratos. Un fallo de DNS puede impedir localizar FS01 aunque el servidor siga encendido. Una prueba realizada desde un puesto aporta información distinta a mirar la consola del servidor.

## Ejercicio

Dibujar una tabla de dependencias para DC01 y FS01. En un laboratorio con Windows Server y el módulo ServerManager se pueden consultar los roles instalados mediante `Get-WindowsFeature | Where-Object Installed`. Sin servidor basta con el ejercicio en papel.

## Pregunta de repaso

¿Qué comprobar antes de reiniciar FS01?

<details><summary>Ver respuesta razonada</summary>

Alcance del fallo, sesiones y archivos abiertos, dependencias, autorización, ventana de mantenimiento y recuperación prevista. Tras la intervención, verificar una lectura real desde un cliente autorizado.

</details>

[Continuar →](06-directorio.md)
