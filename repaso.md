# Repaso · Primera sesión

[Índice](README.md) · [Volver a fundamentos](01-fundamentos.md)

Responder primero sin consultar la solución. Para cada caso, anotar una observación que podría cambiar la respuesta.

1. ¿Qué diferencia hay entre el lector instalado y el lector abierto?
2. ¿Puede un servidor ser a la vez cliente? Dar un ejemplo.
3. ¿Qué diferencia hay entre iniciar sesión y poder modificar un documento?
4. ¿Qué hace DHCP y qué hace DNS?
5. ¿Qué demuestra el estado Running de Spooler?
6. ¿Por qué es útil probar la misma impresora desde otro puesto?
7. ¿Qué dato permite comparar un fallo con un evento del sistema?
8. ¿Qué prueba permite cerrar una incidencia de impresión?

<details><summary>Comparar con las respuestas</summary>

1. El programa queda almacenado en el disco. Al ejecutarlo aparecen uno o más procesos con sus propios identificadores.
2. Un servidor de archivos puede solicitar la resolución de un nombre a DNS.
3. La primera operación comprueba la identidad. La segunda requiere autorización para la escritura.
4. DHCP proporciona configuración de red. DNS permite consultar registros asociados a nombres.
5. El servicio local se está ejecutando. Todavía se desconoce el destino del trabajo y el estado de la impresora.
6. Si funciona, interesa comparar ambos puestos. Si falla en ambos, se investigan primero las dependencias comunes.
7. La hora del fallo con su zona horaria, junto con el equipo y la aplicación afectados. Una coincidencia de hora aislada no demuestra causalidad.
8. Repetir la operación desde la aplicación y el puesto afectados, comprobar la salida correcta y obtener confirmación.

</details>

[Siguiente sesión · Hardware y almacenamiento](02-hardware.md)
