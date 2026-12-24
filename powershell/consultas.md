[Índice](../README.md) · [Comandos por tarea](comandos.md)

# PowerShell · Cómo construir una consulta

## Leer un comando

```powershell
Get-Service -Name VBoxService
```

| Parte | Qué significa |
| --- | --- |
| `Get-Service` | Cmdlet. El verbo indica la acción y el sustantivo indica sobre qué actúa. |
| `-Name` | Parámetro que permite indicar el nombre del servicio. |
| `VBoxService` | Valor del parámetro. Aquí identifica el servicio de integración de VirtualBox. |

`Get` consulta, `New` crea, `Set` configura y `Rename` cambia un nombre. Antes de ejecutar un cmdlet desconocido, se puede revisar su sintaxis con `Get-Help Get-Service -Examples`.

## ¿Qué hace la barra vertical?

PowerShell trabaja con objetos. Un adaptador de red, por ejemplo, tiene propiedades como nombre, estado y velocidad. El operador `|` pasa los objetos al siguiente comando.

Para ver únicamente los adaptadores activos y tres de sus propiedades:

```powershell
Get-NetAdapter |
    Where-Object { $_.Status -eq 'Up' } |
    Select-Object Name, InterfaceIndex, LinkSpeed
```

1. **Obtener** · `Get-NetAdapter` devuelve los adaptadores.
2. **Filtrar** · `Where-Object` conserva los objetos que cumplen la condición. `$_` es el adaptador que se está evaluando, el punto da acceso a una propiedad y `-eq` compara por igualdad.
3. **Seleccionar** · `Select-Object` elige las propiedades que interesan.

Una forma rápida de recordarlo es pensar en una tabla. ¿Qué filas necesito? `Where-Object`. ¿Qué columnas quiero ver? `Select-Object`.

Para descubrir los nombres de las propiedades disponibles:

```powershell
Get-NetAdapter | Get-Member -MemberType Properties
```

## Crear una columna calculada

```powershell
Get-CimInstance Win32_PhysicalMemory |
    Select-Object DeviceLocator, @{Name='GiB'; Expression={$_.Capacity / 1GB}}
```

`Get-CimInstance` consulta una clase de administración de Windows. `Win32_PhysicalMemory` devuelve un objeto por módulo. La propiedad `Capacity` llega en bytes.

- `@{...}` agrupa el nombre de la columna y la operación que calcula su valor.
- `Name='GiB'` pone un título a la columna.
- `Expression={...}` calcula un valor para cada módulo.
- En PowerShell, `1GB` equivale a 1 073 741 824 bytes. Así, 17 179 869 184 bytes divididos por `1GB` dan 16 GiB.

## Variables y parámetros

```powershell
$indice = 5
Get-NetIPAddress -InterfaceIndex $indice -AddressFamily IPv4 |
    Select-Object IPAddress, PrefixLength, PrefixOrigin, AddressState
```

La variable `$indice` guarda un valor que se puede reutilizar. El 5 era el índice de Ethernet en DC01. En otro equipo se consulta primero con `Get-NetAdapter`.

En una consola interactiva, `PS C:\>` es el indicador de entrada y `>>` aparece cuando queda una instrucción pendiente, por ejemplo tras una barra vertical. Al copiar comandos se omiten ambos.
