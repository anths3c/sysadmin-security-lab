# 08 · Permisos, recursos compartidos y GPO

[Desarrollo del bloque en 7 lecciones](temas/08/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](07-dns-dhcp.md)

Una carpeta se abre desde el explorador, pero al guardar aparece «Acceso denegado».

## Conceptos

Una ruta UNC como `\\FS01\Contratos` identifica un servidor y un recurso compartido. En un acceso por red mediante SMB intervienen los permisos del recurso compartido y los del sistema de archivos NTFS. La operación debe estar permitida por ambos.

Los permisos se pueden heredar de la carpeta superior o asignar directamente. Lectura permite consultar contenido. Modificar normalmente incluye escribir y eliminar. Antes de cambiar permisos hay que revisar grupos, herencia y las entradas de permiso y denegación aplicables.

Una **GPO** contiene configuraciones para usuarios o equipos. Puede vincularse a sitios, dominios y OU. Una directiva puede mostrar una unidad de red aunque la cuenta carezca de permisos sobre los archivos.

## Ejercicio

En un supuesto de laboratorio, construir una matriz con dos grupos y tres operaciones, leer, editar y borrar. En un cliente de dominio, `gpresult /r` resume las directivas aplicadas en el contexto disponible.

## Pregunta de repaso

El recurso permite lectura y NTFS permite modificar. ¿Se puede guardar por red?

<details><summary>Ver respuesta razonada</summary>

En este supuesto, el recurso compartido limita el acceso a lectura. Cambiar solo NTFS no permite guardar.

</details>

[Continuar →](09-nube.md)
