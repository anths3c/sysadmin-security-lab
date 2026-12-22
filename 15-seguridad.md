# 15 · Seguridad aplicada a sistemas

[Desarrollo del bloque en 7 lecciones](temas/15/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](14-soporte.md)

Una persona comunica que ha recibido una solicitud de autenticación que no reconoce.

## Conceptos

El mínimo privilegio consiste en conceder solo los permisos necesarios para una tarea y durante el tiempo necesario. Una cuenta administrativa se reserva para intervenciones que lo requieran. Los cambios de puesto también exigen revisar accesos anteriores.

Un evento registra algo ocurrido. Una alerta llama la atención sobre uno o varios eventos. Un incidente requiere valorar qué ocurrió y su impacto. Un EDR aporta información del equipo y permite responder. Un SIEM reúne registros de varias fuentes y los correlaciona.

Ante un aviso inesperado de acceso, la persona debe rechazar la solicitud y avisar por un canal conocido. Soporte registra hora, aplicación y alcance, verifica la identidad mediante el procedimiento corporativo y escala al equipo responsable. No se piden códigos ni contraseñas.

## Ejercicio

En [Anthwatch](https://github.com/anths3c/anthwatch-soc-lab), revisar el caso de acceso SSH tras intentos fallidos. Separar hechos observados, posibles explicaciones y comprobaciones pendientes. Comparar las zonas horarias antes de ordenar los eventos.

## Pregunta de repaso

¿Varios fallos y un éxito demuestran que se robó una contraseña?

<details><summary>Ver respuesta razonada</summary>

La secuencia justifica investigar. También puede corresponder a errores legítimos. Conviene contrastar la actividad con el titular, el origen esperado y las acciones posteriores.

</details>

[Continuar →](repaso.md)
