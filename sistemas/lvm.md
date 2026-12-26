# LVM y capacidad de almacenamiento

El disco virtual marca la capacidad que ve el invitado. El instalador puede dedicar particiones al arranque y usar otra como volumen físico (PV). Un grupo de volúmenes (VG) reúne espacio de uno o varios PV. Cada volumen lógico (LV) toma espacio del grupo y puede contener un sistema de archivos.

## Cómo interpretar el espacio libre

En un grupo de 26,945 GiB con un único volumen lógico de 20 GiB quedan unos 6,945 GiB sin asignar. Si la raíz se llena, esa reserva sigue disponible en el grupo. Para aprovecharla en la raíz hay que ampliar el volumen lógico y su sistema de archivos.

| Consulta | Qué muestra |
| --- | --- |
| `lsblk -f` | Dispositivos, sistemas de archivos y puntos de montaje |
| `sudo pvs` | Volúmenes físicos y grupo al que pertenecen |
| `sudo vgs` | Capacidad y reserva del grupo en VFree |
| `sudo lvs` | Tamaño asignado a cada volumen lógico |
| `df -h /` | Espacio que puede usar la raíz actualmente |

Una reserva en el VG da flexibilidad para repartir espacio. Si la raíz y los registros comparten sistema de archivos, el crecimiento de los registros también consume espacio de la raíz.
