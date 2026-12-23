# Evaluación final · Apertura de una nueva oficina

[Inicio](README.md) · [Plantilla](plantilla.md)

Simulación de 45 minutos con apuntes cerrados. Una nueva sede ficticia de Terreta abre con seis empleados, dos impresoras y un único TPV. Recepción debe consultar contratos y administración debe poder modificarlos. Los invitados necesitan únicamente Internet.

Guardar el resultado de esta evaluación como simulación en el [proyecto Terreta](https://github.com/anths3c/terreta).

## Entregables

1. **Red, 10 minutos.** Dibujar tres subredes sin solapamiento. Reservar direcciones para infraestructura, indicar DHCP y DNS y justificar el acceso entre redes.
2. **Identidad, 10 minutos.** Proponer OU, grupos y permisos. Describir una prueba de lectura y una de escritura denegada con cuenta de recepción.
3. **Soporte, 10 minutos.** El TPV no entrega recibo y una empleada ha perdido la unidad Z. Priorizar, indicar qué preguntar y redactar una actualización para la oficina.
4. **Recuperación, 10 minutos.** Se sobrescribe un contrato a las 12:00. La última copia válida es de las 08:00 y el RPO es de dos horas. Explicar el impacto y cómo recuperar una versión sin sobrescribir la actual.
5. **Seguridad, 5 minutos.** La empleada recibe una petición de MFA inesperada. Describir qué cambia en la priorización y qué se registra.

<details>
<summary>Corrección orientativa · dos puntos por apartado</summary>

- **Red** · Un punto por separar puestos, servidores e invitados con rangos válidos. Otro por justificar la resolución interna, gateway y política de comunicaciones.
- **Identidad** · Un punto por delegar mediante grupos. Otro por comprobar el acceso efectivo en SMB y NTFS con dos perfiles.
- **Soporte** · Un punto por verificar el estado del pago antes de cualquier reintento. Otro por comparar la ruta UNC con la asignación de la unidad y comunicar el siguiente paso.
- **Recuperación** · Un punto por detectar cuatro horas posibles de pérdida y el incumplimiento del RPO. Otro por restaurar en una ruta distinta y verificar contenido con la persona responsable.
- **Seguridad** · Un punto por rechazar la solicitud y escalar sin esperar al cierre del resto de avisos. Otro por conservar hora, cuenta y contexto sin pedir códigos.

Repetir cada apartado que no se pueda justificar. La puntuación mide la resolución de este supuesto. Las prácticas ejecutadas se registran aparte.

</details>
