# 01 · Fundamentos de sistemas

[Desarrollo del bloque en 7 lecciones](temas/01/README.md) · [Índice general](README.md)

[Índice](README.md) · [Práctica de Windows](practicas/01-windows.md)

Una empleada abre un contrato guardado en una carpeta compartida. Puede leerlo, pero al pulsar **Imprimir** no sale papel. ¿Qué partes del sistema han funcionado ya? ¿Cuáles quedan por comprobar?

## 1. Qué forma un sistema informático

Un sistema informático combina equipos, programas, datos y personas que siguen procedimientos para realizar una tarea. En esta oficina, la tarea consiste en consultar, editar e imprimir contratos.

| Elemento | Ejemplo | Función |
| --- | --- | --- |
| Hardware | Procesador, memoria, disco, tarjeta de red, impresora | Ejecutar instrucciones, almacenar datos y comunicarse |
| Software | Windows, lector PDF, controlador de impresora | Coordinar el equipo y realizar tareas |
| Datos | Contrato PDF, configuración de impresión | Contenido que se procesa y opciones que se aplican |
| Personas y procedimientos | Empleada, soporte, procedimiento de alta | Determinar quién puede hacer qué y cómo se resuelven los fallos |

Un **periférico** permite introducir o recibir información. Un teclado introduce texto, una pantalla muestra resultados y una impresora multifunción hace ambas cosas al escanear e imprimir.

## 2. Qué hace el sistema operativo

Al abrir un PDF, el lector pide al sistema operativo que lea el archivo. Windows comprueba el acceso, reserva memoria y reparte tiempo de procesador entre el lector y el resto de programas. Un **controlador** permite que el sistema se comunique con un dispositivo concreto.

El **núcleo** o *kernel* es la parte central del sistema operativo. Gestiona recursos como el procesador y la memoria. El escritorio y la terminal son interfaces desde las que se solicitan tareas.

| Término | Significado | Ejemplo |
| --- | --- | --- |
| Programa | Instrucciones almacenadas | El lector de PDF instalado |
| Proceso | Instancia de un programa en ejecución | Un lector abierto con un identificador de proceso o PID |
| Servicio | Función que el sistema puede gestionar en segundo plano | La cola de impresión de Windows, llamada Spooler |
| Archivo | Conjunto de datos con un nombre y una ubicación | contrato.pdf |
| Registro de eventos | Historial de sucesos que guarda el sistema o una aplicación | Error de impresión con fecha y hora |

Un programa puede iniciar varios procesos. Un proceso puede alojar varios servicios. Cerrar la ventana del lector no implica que se hayan cancelado los trabajos de impresión pendientes.

## 3. Cliente y servidor

**Cliente** es quien solicita un servicio. **Servidor** es quien lo ofrece. Son funciones que dependen de la operación. El servidor de impresión recibe encargos de los puestos y a su vez puede consultar a un servidor DNS para localizar la impresora.

Una misma máquina puede alojar varios servicios. También puede ejecutar máquinas virtuales, cada una con su propio sistema operativo.

```mermaid
flowchart TD
    PC["Puesto de oficina"] -->|Configuración de red| DHCP["DHCP"]
    PC -->|Consulta de nombres| DNS["DNS"]
    PC -->|Inicio de sesión de dominio| AD["Controlador de dominio"]
    PC -->|Lectura del contrato| FS["Servidor de archivos"]
    PC -->|Envío del trabajo| PRINT["Cola de impresión"]
    PRINT --> IMP["Impresora"]
```

El dibujo muestra dependencias. El equipo puede conservar una configuración de red vigente o una respuesta DNS en caché, por lo que algunas operaciones se omiten en una sesión concreta.

## 4. Desde el encendido hasta la impresión

1. **Arranque.** El firmware inicializa el hardware. El gestor de arranque inicia la carga de Windows.
2. **Conexión.** El equipo conecta con la red y puede obtener su configuración mediante DHCP.
3. **Identidad.** En un dominio, el equipo utiliza DNS para localizar servicios del directorio. La autenticación comprueba la identidad de la persona. Windows también puede permitir un inicio de sesión con información almacenada localmente.
4. **Acceso.** Al abrir la carpeta, el servidor comprueba los permisos. Esta decisión se llama autorización. Poder leer un documento no implica poder borrarlo.
5. **Impresión.** El lector genera un trabajo, la cola organiza su envío y la impresora necesita papel, consumibles y una conexión operativa.

## 5. Qué se puede concluir

Si el documento se acaba de leer desde el servidor, hay evidencia de que esa lectura funcionó en ese momento. Todavía quedan por comprobar la impresora seleccionada, la cola, la conexión con el dispositivo y su estado físico.

La primera pregunta útil es si otro puesto puede imprimir en la misma impresora. Si puede, conviene comparar la configuración de los dos puestos. Si fallan todos, gana peso una causa compartida. Una prueba reduce las posibilidades y orienta la siguiente.

**Ejercicio.** Alguien puede abrir el documento pero recibe «Acceso denegado» al guardar. ¿Qué operación falla? ¿Sería útil reiniciar la impresora?

<details><summary>Comprobar el razonamiento</summary>

Falla una operación de escritura. Conviene comprobar si el archivo está bloqueado, si admite edición y si la cuenta puede crear o modificar archivos en esa carpeta. La impresora no interviene en el guardado.

</details>

[Continuar con hardware y arranque →](02-hardware.md)
