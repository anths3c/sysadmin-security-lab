# 14 · Soporte y gestión de incidencias

[Desarrollo del bloque en 7 lecciones](temas/14/README.md) · [Índice general](README.md)

[Índice](README.md) · [Tema anterior](13-linux.md)

Una oficina dice que «todo está caído». Antes de intervenir hay que convertir esa frase en un síntoma reproducible.

## Conceptos

Una incidencia es una interrupción o degradación inesperada. Una solicitud de servicio pide algo previsto, por ejemplo un alta. El impacto describe a quién afecta y la urgencia cuánto puede esperar. Ambos orientan la prioridad.

Registrar hora, operación, mensaje literal, alcance, último momento de funcionamiento y cambios recientes. Comparar un puesto afectado con otro que funciona ayuda a aislar diferencias. Probar una sola hipótesis cada vez.

Antes de cambiar algo conviene conocer el efecto, la autorización necesaria y cómo volver atrás. El cierre requiere repetir la operación original y documentar el resultado. Si se escala, se entregan pruebas y preguntas pendientes.

## Ejercicio

Completar la [plantilla](plantilla.md) con el [caso de impresión](casos/01-impresion.md). Separar hechos de hipótesis y redactar una actualización comprensible para recepción.

## Pregunta de repaso

¿Qué atender antes, una impresora sin tóner o un TPV que no cobra?

<details><summary>Ver respuesta razonada</summary>

Depende del impacto real. Si es el único TPV y queda otra impresora disponible, el cobro tiene prioridad. Si hay varios TPV y la impresión es obligatoria para operar, puede cambiar el orden.

</details>

[Continuar →](15-seguridad.md)
