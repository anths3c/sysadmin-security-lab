[Índice](README.md)

# Preparación del equipo para VirtualBox

Antes de instalar el servidor comprobé qué recursos tenía el **anfitrión**, el ordenador físico que ejecuta VirtualBox. El sistema instalado dentro de la máquina virtual es el **invitado**.

## Cómo consulté el hardware

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, VirtualizationFirmwareEnabled

Get-CimInstance Win32_PhysicalMemory |
    Select-Object DeviceLocator, @{Name='GiB'; Expression={$_.Capacity / 1GB}}
```

- `Get-CimInstance` consulta información que Windows expone sobre el sistema. La barra `|` pasa los objetos a `Select-Object`, que elige las propiedades que se muestran.
- `$_` representa el módulo de memoria que se procesa en ese momento. Dividir su capacidad en bytes por `1GB` en PowerShell da el tamaño en GiB.
- El Ryzen 9 3900 tiene **12 núcleos físicos y 24 procesadores lógicos**. Con SMT, cada núcleo puede trabajar con dos hilos de hardware que comparten recursos. La RAM instalada suma 32 GiB en dos módulos de 16.

## Por qué tuve que activar SVM

El procesador admitía virtualización, pero `VirtualizationFirmwareEnabled` devolvía `False`. Comprobé también `HypervisorPresent` y la salida de `systeminfo`. Windows no detectaba un hipervisor activo y confirmaba que la virtualización estaba deshabilitada en el firmware.

En la UEFI de la placa ASUS activé **Advanced → CPU Configuration → SVM Mode**. Tras reiniciar repetí la consulta del procesador y obtuve `True`. Después pude arrancar DC01 en VirtualBox.

## Disco físico y volumen

```powershell
Get-Disk | Select-Object Number, BusType, PartitionStyle, OperationalStatus
Get-Volume | Where-Object DriveLetter |
    Select-Object DriveLetter, FileSystem, @{Name='LibreGiB'; Expression={[math]::Round($_.SizeRemaining / 1GB, 2)}}
```

En el SSD externo distinguí tres cosas. USB es la conexión, MBR organiza las particiones del disco y NTFS organiza los archivos del volumen E:. El volumen tenía 810,26 GiB libres. Pude usarlo sin formatear para guardar el laboratorio en `E:\Projects\Terreta`.

[Incidencia de virtualización](https://github.com/anths3c/terreta/blob/main/incidencias/README.md#inc-001) · [Instalación de DC01](02-dc01.md)
