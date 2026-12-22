# 02 · Hardware, almacenamiento y arranque

[Desarrollo del bloque en 7 lecciones](temas/02/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](01-fundamentos.md)

El equipo enciende, pero Windows no aparece. Importa distinguir qué fue lo último que se vio en pantalla.

## Conceptos

La **CPU** ejecuta instrucciones. La **RAM** conserva temporalmente datos en uso y pierde su contenido al cortar la alimentación. Un **SSD** guarda datos de forma persistente en memoria flash. Un **HDD** utiliza discos magnéticos. La placa base conecta los componentes y la fuente proporciona energía. Un byte son ocho bits. Una capacidad de 1 GiB equivale a 1024 MiB.

Al encender, el firmware de la placa, normalmente UEFI en equipos actuales, inicializa componentes y realiza comprobaciones de arranque (POST). Después elige una entrada de arranque, carga un gestor y este inicia el sistema operativo. BIOS es la tecnología anterior a UEFI. Si aparece el inicio de sesión, el equipo ya ha superado buena parte de esa cadena.

Un disco físico se puede dividir en **particiones**. Un volumen es una unidad lógica de almacenamiento. Un sistema de archivos como NTFS organiza archivos, carpetas y permisos dentro del volumen. C: y D: pueden pertenecer al mismo disco físico.

## Ejercicio

En Windows, abrir el Administrador de tareas y consultar Rendimiento. Después abrir Administración de discos con `diskmgmt.msc` y observar dónde aparece C: sin inicializar ni formatear nada. Anotar memoria instalada, tipo de disco y número de particiones.

## Pregunta de repaso

¿Un SSD de 512 GB con 5 GB libres se arregla ampliando la RAM?

<details><summary>Ver respuesta razonada</summary>

Ampliar la RAM no aumenta el espacio disponible. Primero hay que identificar qué ocupa el volumen. Si el problema es lentitud con mucha memoria en uso, hay que medir también la actividad del disco y del procesador.

</details>

[Continuar →](03-redes.md)
