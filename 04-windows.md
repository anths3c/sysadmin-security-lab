# 04 · Windows de escritorio

[Desarrollo del bloque en 7 lecciones](temas/04/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](03-redes.md)

Un empleado señala que el ordenador lleva diez minutos lento. La palabra «lento» todavía no identifica qué operación tarda.

## Conceptos

Un perfil de usuario guarda las preferencias y archivos de una cuenta. Un problema puede afectar a ese perfil, a una aplicación o al equipo completo. Windows separa tareas ordinarias de operaciones que requieren elevación de privilegios.

El Administrador de tareas permite comparar CPU, memoria, disco y red. Un pico breve al abrir un programa puede ser normal. Interesa comprobar si el consumo se mantiene durante la operación que tarda y qué proceso coincide con él.

El Visor de eventos (`eventvwr.msc`) organiza registros por origen. Aplicación ayuda a localizar cierres inesperados. Sistema recoge incidencias de servicios o dispositivos. La hora, el origen y el identificador de evento permiten contrastar un aviso con el fallo.

## Ejercicio

Cronometrar la apertura de una aplicación conocida dos veces. Observar los recursos y anotar qué cambia. Consultar el intervalo en el Visor de eventos. Si no hay errores, registrar también esa observación.

## Pregunta de repaso

¿Un proceso que consume mucha RAM es necesariamente el culpable?

<details><summary>Ver respuesta razonada</summary>

Puede usar memoria disponible de manera útil. Hacen falta datos sobre presión de memoria, actividad de disco y coincidencia con el síntoma.

</details>

[Continuar →](05-servidor.md)
