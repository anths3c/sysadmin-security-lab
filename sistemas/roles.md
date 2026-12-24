[Índice](../README.md) · [PowerShell por tarea](../powershell/comandos.md)

# Windows Server · Roles y características

## Qué significa cada nivel

| Concepto | Qué representa | Ejemplo |
| --- | --- | --- |
| Rol | Función que el servidor puede prestar | Servicios de archivos y almacenamiento |
| Servicio de rol | Parte concreta de un rol | Servicios de almacenamiento |
| Característica | Componente de apoyo o funcionalidad adicional | .NET Framework 4.8 |
| Servicio de Windows | Componente cuyo estado administra Windows | VBoxService, que puede estar en ejecución o detenido |

El inventario de componentes responde a «¿qué está instalado?». Para averiguar si un servicio está en ejecución se consulta `Get-Service`. Para confirmar que un recurso funciona hace falta una prueba de uso.

## Por qué dos consultas devuelven cantidades distintas

```powershell
Get-WindowsFeature | Where-Object Installed

Get-WindowsFeature |
    Where-Object { $_.Installed -and $_.FeatureType -eq 'Role' } |
    Select-Object DisplayName, Name, InstallState
```

- `Where-Object Installed` conserva los objetos cuya propiedad booleana `Installed` es verdadera. Equivale aquí a `Where-Object { $_.Installed }`.
- `$_` representa el componente actual. `-and` exige que se cumplan las dos condiciones. `-eq 'Role'` compara el tipo con el valor que identifica un rol.
- `Select-Object` elige las columnas. `DisplayName` es la etiqueta traducida, `Name` es el identificador interno y `InstallState` indica el estado de instalación.

En DC01 había 14 entradas instaladas, pero solo una era de tipo `Role`. Las sangrías muestran la jerarquía. Para consultar el tipo de cada entrada sin depender de la sangría se puede añadir `FeatureType`:

```powershell
Get-WindowsFeature | Where-Object Installed |
    Select-Object Name, FeatureType, InstallState
```

## Línea base

Una línea base es una referencia tomada antes de un cambio. Conviene registrar equipo, fecha, consulta y resultados. Al repetir la misma consulta tras instalar un rol se pueden distinguir los componentes nuevos de los que ya estaban presentes.

**Ejemplo de entrevista.** ¿Encontrar `FileAndStorage-Services` demuestra que hay una carpeta compartida accesible para un usuario? Solo acredita la instalación del rol. Para comprobar el acceso habría que identificar el recurso compartido y probar la operación con la cuenta correspondiente.
