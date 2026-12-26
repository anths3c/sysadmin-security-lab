[Índice](../README.md) · [Sintaxis de PowerShell](consultas.md)

# PowerShell · Comandos por tarea

## Identificar el equipo y Windows

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, OSArchitecture, LastBootUpTime

Get-ComputerInfo |
    Select-Object CsName, CsDomain, CsDomainRole
```

`Caption` identifica la edición instalada. `BuildNumber` es la compilación. `LastBootUpTime` indica el último arranque registrado. `CsName` es el nombre interno del equipo, `CsDomain` indica el dominio o grupo de trabajo y `CsDomainRole` describe su función. Un servidor llamado DC01 puede seguir siendo `StandaloneServer`.

## Procesador, memoria y almacenamiento

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, VirtualizationFirmwareEnabled

Get-CimInstance Win32_ComputerSystem |
    Select-Object HypervisorPresent, @{Name='RAM_GiB'; Expression={[math]::Round($_.TotalPhysicalMemory / 1GB, 2)}}

Get-Disk | Select-Object Number, BusType, PartitionStyle, OperationalStatus
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, BusType, HealthStatus
Get-Volume | Where-Object DriveLetter |
    Select-Object DriveLetter, FileSystem, @{Name='Libre_GiB'; Expression={[math]::Round($_.SizeRemaining / 1GB, 2)}}
```

`[math]::Round(valor, 2)` redondea a dos decimales. Para saber dónde cabe una VM interesa el espacio libre del volumen, que puede ser muy inferior a la capacidad del disco. [Conceptos de hardware](../sistemas/virtualizacion.md).

## Consultar roles y características en Windows Server

```powershell
Get-WindowsFeature | Where-Object Installed

Get-WindowsFeature |
    Where-Object { $_.Installed -and $_.FeatureType -eq 'Role' } |
    Select-Object DisplayName, Name, InstallState
```

La primera consulta recoge todos los componentes instalados. La segunda limita el resultado a roles. [Cómo interpretar el filtro y la jerarquía](../sistemas/roles.md).

## Instalar un rol con sus herramientas

En Windows Server, desde PowerShell elevado, este ejemplo modifica el equipo local.

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

`-Name` identifica el rol y `-IncludeManagementTools` incluye sus herramientas de administración. Para consultar el estado sin repetir la instalación se usa `Get-WindowsFeature -Name AD-Domain-Services`. [Instalación y promoción](../sistemas/active-directory.md).

## Validar un bosque antes de crearlo

```powershell
Test-ADDSForestInstallation -DomainName "ad.terreta.es" -DomainNetbiosName "TERRETA" -InstallDNS
```

`-DomainName` define el nombre DNS del dominio raíz, `-DomainNetbiosName` su nombre corto y `-InstallDNS` incluye el servicio DNS en la comprobación. La prueba solicita la contraseña DSRM de forma interactiva. No la guarda como contraseña definitiva ni promociona el servidor.

`RebootRequired` se refiere a la operación que acaba de ejecutarse. La promoción con `Install-ADDSForest` es un paso independiente. [Cómo interpretar el aviso de delegación](../sistemas/active-directory.md).

## Consultar dominio y bosque

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DomainMode
Get-ADForest | Select-Object Name, RootDomain, ForestMode, Domains
```

`DNSRoot` identifica el dominio por su nombre DNS y `NetBIOSName` muestra el nombre corto. En el bosque, `Name` y `RootDomain` coinciden. `Domains` enumera todos sus dominios. [Interpretación de los niveles funcionales](../sistemas/active-directory.md).

## Consultar un controlador y expandir una colección

```powershell
Get-ADDomainController -Identity DC01 |
    Select-Object Name, HostName, IPv4Address, Domain, Forest,
        IsGlobalCatalog, IsReadOnly, OperationMasterRoles
```

`-Identity` identifica el controlador que se quiere consultar. `HostName` es su nombre completo (FQDN). `OperationMasterRoles` contiene una colección de [roles FSMO](../sistemas/active-directory.md). Si PowerShell muestra puntos suspensivos, se pueden obtener los elementos de la colección por separado:

```powershell
Get-ADDomainController -Identity DC01 | Select-Object -ExpandProperty OperationMasterRoles
```

`-ExpandProperty` devuelve directamente los valores de la propiedad. No cambia la configuración ni transfiere roles.

### Contrastar la lista con Netdom

```powershell
netdom query fsmo
```

Netdom es una utilidad de línea de comandos que se puede ejecutar desde PowerShell. Las dos consultas responden a preguntas complementarias.

- **¿Qué roles tiene este controlador?** La propiedad `OperationMasterRoles` de `Get-ADDomainController -Identity DC01` enumera las funciones de DC01.
- **¿Quién tiene cada rol?** `netdom query fsmo` muestra el nombre del servidor titular de cada función del bosque y del dominio consultado.

En Terreta, la lista expandida incluyó `InfrastructureMaster`, que Netdom identifica como «Maestro de infraestructura». Las cinco filas apuntaban a `DC01.ad.terreta.es`. Con varios controladores, las funciones podrían estar repartidas.

## Consultar el servicio y las zonas DNS

```powershell
Get-Service DNS
Get-DnsServerZone |
    Select-Object ZoneName, ZoneType, IsDsIntegrated, IsReverseLookupZone
```

`Get-Service` comprueba el estado del proceso administrado como servicio. `Get-DnsServerZone` enumera las zonas que aloja el servidor. Para comprobar qué responde a una consulta se utiliza `Resolve-DnsName`. [Ejemplos y campos de salida](../redes/dns.md).

### Mostrar el puerto de un registro SRV

```powershell
Resolve-DnsName -Name _ldap._tcp.dc._msdcs.ad.terreta.es -Type SRV -Server 10.10.20.10 -DnsOnly |
    Where-Object Type -eq 'SRV' |
    Format-List NameTarget, Port, Priority, Weight

Resolve-DnsName -Name dc01.ad.terreta.es -Type A -Server 10.10.20.10 -DnsOnly |
    Format-List Name, IPAddress, Section
```

`Where-Object` conserva la respuesta SRV. `Format-List` coloca cada propiedad en una línea para evitar columnas ocultas por el ancho de la consola. Se usa al final de la consulta. La segunda orden pregunta por la IPv4 directamente.

### Crear una zona inversa IPv4

Ejemplo de administración que modifica el DNS local. Comprobar antes que la zona no existe.

```powershell
Add-DnsServerPrimaryZone -NetworkId "10.10.20.0/24" -ReplicationScope Domain -DynamicUpdate Secure -PassThru
```

- `-NetworkId` recibe la red en su orden habitual. Windows calcula el nombre de la zona inversa.
- `-ReplicationScope Domain` integra la zona en AD para replicarla entre los servidores DNS del dominio que participan en ese ámbito.
- `-DynamicUpdate Secure` permite solo actualizaciones dinámicas seguras.
- `-PassThru` devuelve el objeto creado en la consola.

[Zona inversa y PTR](../redes/dns.md) · [Referencia de Microsoft](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverprimaryzone?view=windowsserver2025-ps)

### Consultar los registros PTR en el servidor local

```powershell
Get-DnsServerResourceRecord -ZoneName "20.10.10.in-addr.arpa" -RRType PTR |
    Select-Object HostName, @{Name="Destino";Expression={$_.RecordData.PtrDomainName}}
```

`-RRType PTR` filtra por tipo de registro. La columna calculada extrae el nombre de destino de cada objeto. En esta zona /24, la fila con `HostName` igual a `10` corresponde a 10.10.20.10. Una consulta sin filas y sin errores indica que no se han encontrado PTR en la zona. Un error de consulta requiere diagnóstico aparte.

[Referencia de Microsoft](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=windowsserver2025-ps)

### Crear un PTR para una IPv4 fija

Tras comprobar que falta la entrada y que el nombre corresponde a la IP, se puede crear el registro en el servidor DNS.

```powershell
Add-DnsServerResourceRecordPtr -ZoneName "20.10.10.in-addr.arpa" -Name "10" -PtrDomainName "dc01.ad.terreta.es." -PassThru
```

En esta zona /24, `-Name` es el último octeto de 10.10.20.10. El punto final en `-PtrDomainName` indica un nombre DNS absoluto. `-PassThru` muestra el registro creado. Para comprobar la respuesta del servidor se hace una consulta inversa independiente.

[Referencia de Microsoft](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecordptr?view=windowsserver2025-ps)

## Consultar SYSVOL y NETLOGON

```powershell
Get-SmbShare -Name SYSVOL, NETLOGON |
    Select-Object Name, Path, Description
```

`Name` identifica el recurso compartido. `Path` indica la carpeta local que publica el servidor. Por ejemplo, si el nombre es NETLOGON y el servidor es DC01, la ruta de red es `\\DC01\NETLOGON`.

Para comprobar que la cuenta actual puede conectarse a ambos recursos y leerlos, se puede ejecutar [DCDiag](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag) desde PowerShell con privilegios de administrador.

```powershell
dcdiag /test:NetLogons
```

`dcdiag` es un ejecutable de diagnóstico. El parámetro `/test:NetLogons` selecciona la prueba de acceso. Un resultado correcto desde el controlador con una cuenta administradora deja pendiente verificar el acceso desde un cliente con su propia cuenta.

### ¿Por qué aparece Connectivity si solo pedí NetLogons?

DCDiag ejecuta primero una comprobación obligatoria de conectividad. Antes de probar el acceso a los recursos, necesita localizar el controlador y comunicarse con Active Directory mediante LDAP y RPC.

- Si falla `Connectivity`, revisar primero la resolución DNS del controlador y la comunicación con él.
- Si pasa `Connectivity` y falla `NetLogons`, comprobar qué recursos publica el servidor y probar la lectura de `\\DC01\SYSVOL` y `\\DC01\NETLOGON` con la cuenta afectada.
- Si ambas pasan, el resultado se limita al equipo y la cuenta de la prueba. Las líneas que enumeran particiones como `Schema` y `Configuration` son encabezados. Para saber qué prueba se superó, buscar la línea de resultado con su nombre.

## Investigar un fallo de DFSREvent

`dcdiag /q` muestra los errores de las pruebas ejecutadas. El modificador `/q` reduce la salida. Si falla `DFSREvent`, DCDiag ha encontrado advertencias o errores en el registro de replicación DFS durante las últimas 24 horas. Una incidencia ya resuelta puede seguir apareciendo dentro de ese intervalo.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'DFS Replication'
    StartTime = (Get-Date).AddHours(-24)
} | Sort-Object TimeCreated |
    Format-List TimeCreated, Id, LevelDisplayName, Message
```

- `LogName` selecciona el registro y `StartTime` establece el comienzo del intervalo.
- `Sort-Object` ordena los eventos del más antiguo al más reciente. Se conservan los informativos para buscar una posible recuperación del mismo componente.
- `Format-List` permite leer el mensaje completo. Comparar la hora, el identificador, la carpeta afectada y el texto de los eventos antes de decidir si hay un problema activo.

Si también falla `SystemLog`, separar los mensajes por prueba. Por ejemplo, PowerShell convierte `[int]0x00000709` a 1801. Un mensaje de arranque seguro con ese identificador pertenece al registro del sistema y no identifica el error de DFSR.

[Cómo revisar los eventos de DFSR en el Visor de eventos](../sistemas/active-directory.md#diagnóstico-gráfico-de-dfsr)

## Comprobar un servicio

```powershell
Get-Service -Name VBoxService | Select-Object Name, Status, StartType
```

`Status` dice si funciona ahora. `StartType` indica cómo puede iniciarse. Un servicio configurado como automático puede estar detenido. El estado `Running` tampoco acredita por sí solo que el portapapeles compartido funcione.

## Diagnosticar la red

```powershell
Get-NetAdapter | Select-Object Name, InterfaceIndex, Status, LinkSpeed
Get-NetIPConfiguration
Get-NetIPAddress -AddressFamily IPv4 |
    Select-Object InterfaceAlias, IPAddress, PrefixLength, PrefixOrigin, AddressState
```

| Pregunta | Dato que interesa |
| --- | --- |
| ¿Hay enlace? | `Status = Up` indica enlace activo. |
| ¿Qué adaptador estoy revisando? | Comparar el nombre y el índice de la interfaz. |
| ¿Qué IP y máscara tengo? | `IPAddress` y `PrefixLength`. Por ejemplo, 10.10.20.10 y 24. |
| ¿De dónde viene la configuración? | `PrefixOrigin = Manual` indica un prefijo configurado manualmente. |
| ¿Puede usarse la dirección? | `Preferred` indica que está disponible para su uso. |
| ¿Qué salida y DNS están configurados? | `IPv4DefaultGateway` y `DNSServer` en la interfaz correcta. |

[Interpretar una 169.254.x.x](../redes/apipa.md) · [Calcular la subred](../redes/subredes.md)

## Comandos que modifican el equipo

Ejemplos independientes usados en la consola local del laboratorio con permisos de administrador. El primero reinicia Windows. El segundo cambia la configuración de red y puede interrumpir una sesión remota. Comprobar antes la interfaz y que la IP esté libre.

```powershell
Rename-Computer -NewName 'DC01' -Restart
```

```powershell
New-NetIPAddress -InterfaceIndex 5 -IPAddress 10.10.20.10 -PrefixLength 24
```

El segundo comando crea una IP manual y desactiva DHCP para IPv4 en esa interfaz si estaba habilitado. Se omitió la puerta de enlace porque aún no había router. Para consultar una IP ya configurada se usa `Get-NetIPAddress`.

## Consultar cuentas y grupos

```powershell
Get-ADUser -Identity jesus.verdejo -Properties pwdLastSet, PasswordNeverExpires |
    Select-Object SamAccountName, UserPrincipalName, DistinguishedName, Enabled,
        PasswordNeverExpires, @{Name='CambioPendiente';Expression={$_.pwdLastSet -eq 0}}
```

En una cuenta habilitada sin excepción de caducidad, `pwdLastSet = 0` indica cambio obligatorio al iniciar sesión. `PasswordNeverExpires = False` deja la caducidad sujeta a la política aplicable.

```powershell
Get-ADGroup -Filter 'Name -like "GG_*" -or Name -eq "DL_Contratos_Lectura"' |
    Select-Object Name, GroupScope, GroupCategory
Get-ADGroupMember -Identity GG_Recepcion
```

Una vez creado y anidado el grupo de lectura, comparar estas consultas:

```powershell
Get-ADGroupMember -Identity DL_Contratos_Lectura
Get-ADGroupMember -Identity DL_Contratos_Lectura -Recursive
```

La primera muestra miembros directos, como GG_Recepcion. La segunda recorre el anidamiento hasta los miembros finales. Para comprobar acceso efectivo también hay que revisar los permisos del recurso y probar la sesión de usuario.

### Interpretar los resultados de grupos

| Propiedad o consulta | Pregunta que responde |
| --- | --- |
| `GroupScope` | ¿Cuál es el ámbito real del grupo? Los prefijos GG y DL son una convención. |
| `GroupCategory` | ¿Es un grupo de seguridad apto para asignar permisos? |
| `ObjectClass` | ¿La fila corresponde a un grupo o a un usuario? |
| `Get-ADGroupMember` | ¿Qué objetos se añadieron directamente al grupo? |
| `Get-ADGroupMember -Recursive` | ¿Qué miembros finales se alcanzan a través del anidamiento? |

Si el resultado directo es `GG_Recepcion` y el recursivo muestra a Jesús, la cadena de pertenencia está comprobada. Para completar AGDLP hay que conceder el permiso al grupo de dominio local en la carpeta y probar la lectura y la escritura con las cuentas del piloto. Un usuario que no figure en esa cadena aún podría tener acceso por otra entrada de la lista de permisos.
