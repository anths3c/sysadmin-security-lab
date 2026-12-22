# Caso 01 · El contrato que no se imprime

[Índice](../README.md) · [Plantilla](../plantilla.md)

**Simulación de soporte.** Los nombres y las observaciones son ficticios.

A las 09:12, recepción avisa de que puede abrir los contratos, pero la impresora no entrega papel. Hay dos puestos y una sola impresora física. Quedan clientes esperando.

## Primera decisión

¿Qué comprobar antes de tocar la cola de impresión? ¿Qué riesgo tendría mandar cinco veces el mismo documento?

<details><summary>Prueba 1 · Delimitar el alcance</summary>

Preguntar qué ocurrió tras pulsar Imprimir y si afecta a ambos puestos. Desde PC02 acaba de salir una página de prueba sin datos personales. El dispositivo funciona al menos por esa ruta. Reenviar contratos puede producir duplicados con información confidencial.

</details>

## Segunda decisión

En PC01, Spooler figura como Running. ¿Qué información falta para seguir el recorrido del trabajo?

<details><summary>Prueba 2 · Identificar el destino</summary>

El cuadro de impresión de PC01 muestra Microsoft Print to PDF. La empleada confirma que aparecía una ventana para elegir dónde guardar un archivo y que la cancelaba. La cola de la impresora física no recibió ese trabajo.

</details>

## Cierre

¿Qué cambio mínimo permite confirmar la causa sin alterar la configuración del resto de la oficina?

<details><summary>Resolución propuesta</summary>

Seleccionar la impresora de recepción en la aplicación, comprobar que no haya trabajos duplicados y hacer una prueba sin datos sensibles. Confirmar con la empleada que puede imprimir desde la aplicación original. Si la selección cambia al volver a abrirla, revisar sus preferencias y la impresora predeterminada.

**Ejemplo de anotación** · 09:20. Solo PC01 estaba afectado. El lector enviaba la salida a PDF. Tras seleccionar la impresora física, recepción confirma la salida de una página de prueba. No se reiniciaron servicios.

</details>
