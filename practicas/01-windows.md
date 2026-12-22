# Práctica 01 · Inspección de un puesto Windows

[Fundamentos](../01-fundamentos.md) · [Índice](../README.md)

**Duración orientativa** · 20 minutos. Se necesita un equipo Windows y PowerShell en una sesión normal. Las consultas son de lectura. No hace falta tener impresora ni conectarse a un dominio.

## 1. Identificar el sistema

Abrir PowerShell desde Inicio. Ejecutar cada línea por separado.

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, LastBootUpTime
Get-CimInstance Win32_ComputerSystem | Select-Object PartOfDomain, TotalPhysicalMemory
```

El símbolo `|` pasa el resultado a la siguiente orden. Aquí se seleccionan columnas. Caption identifica el sistema, LastBootUpTime indica el último arranque registrado y TotalPhysicalMemory se expresa en bytes. Para obtener GiB, dividir entre 1 073 741 824.

PartOfDomain indica pertenencia a un dominio clásico de Active Directory. Un resultado False es habitual en casa y por sí solo no aclara si existe una vinculación con Entra ID.

## 2. Observar un proceso

Abrir el Bloc de notas sin escribir datos personales. Ejecutar la consulta, cerrar el Bloc y repetirla.

```powershell
Get-Process -Name notepad -ErrorAction SilentlyContinue | Select-Object Id, ProcessName, WorkingSet64
```

Anotar qué PID aparece y qué cambia tras cerrar la ventana. WorkingSet64 mide memoria física residente en bytes. La salida puede quedar vacía si no hay coincidencias. Si quedan otras ventanas o procesos, comprobarlos en el Administrador de tareas con Ctrl + Mayús + Esc. La opción SilentlyContinue oculta errores no terminantes, por lo que conviene quitarla si la salida desconcierta.

## 3. Consultar el servicio de impresión

```powershell
Get-Service -Name Spooler | Select-Object Name, DisplayName, Status
```

Running significa que el servicio está en ejecución. Stopped significa que está detenido. Ninguno de estos datos indica cuánto papel queda. No es necesario modificar el servicio.

## 4. Registrar el resultado

| Dato | Resultado observado | Qué permite afirmar |
| --- | --- | --- |
| Sistema y versión | Pendiente | |
| Memoria total en GiB | Pendiente | |
| Proceso antes y después | Pendiente | |
| Estado de Spooler | Pendiente | |

**Criterio de finalización.** Explicar con un ejemplo la diferencia entre programa, proceso y servicio. Anotar una pregunta que quede sin resolver tras las consultas.

[Aplicar el diagnóstico a una incidencia →](../casos/01-impresion.md)
