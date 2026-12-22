# 12 · Virtualización y recuperación

[Desarrollo del bloque en 6 lecciones](temas/12/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](11-infraestructura.md)

Un usuario ha sobrescrito un archivo. La versión actual sigue accesible, pero necesita la de ayer.

## Conceptos

Un hipervisor permite ejecutar máquinas virtuales sobre un equipo físico. Cada invitado tiene CPU virtual, RAM, disco y adaptadores virtuales. Con recursos limitados conviene arrancar solo las máquinas necesarias y reservar memoria al anfitrión.

Una instantánea conserva un estado de la máquina y puede depender del almacenamiento original. RAID puede mantener la disponibilidad ante determinados fallos de disco, según su nivel. Ninguno garantiza recuperar una versión anterior tras perder el almacenamiento.

El objetivo de punto de recuperación (RPO) indica cuántos datos se admite perder, expresados en tiempo. El objetivo de tiempo de recuperación (RTO) indica cuánto puede tardar en volver el servicio.

## Ejercicio

Crear un archivo de prueba con el texto «versión A». Copiarlo a otra ubicación. Cambiar el original a «versión B» y recuperar la copia con otro nombre. Abrir ambos y comparar. Dos carpetas del mismo disco sirven para ensayar, pero comparten el riesgo de fallo físico.

## Pregunta de repaso

Con copia diaria a las 02:00 y fallo a las 17:00, ¿cuántas horas pueden faltar?

<details><summary>Ver respuesta razonada</summary>

Hasta 15 horas de cambios si la última copia válida fue a las 02:00. El tiempo de restauración se mide aparte.

</details>

[Continuar →](13-linux.md)
